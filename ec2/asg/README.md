# AWS Auto Scaling Group (ASG) with Application Load Balancer (ALB)

A step-by-step guide to deploying a scalable, load-balanced EC2 infrastructure on AWS — including how to properly deploy a demo Express.js application across all instances.

---

## 🏗 Architecture Overview

```
User → ALB → Target Group → EC2 Instances (ASG)
```

**Components:**

- VPC
- Public Subnets (2 Availability Zones recommended)
- Application Load Balancer (ALB)
- Target Group
- Launch Template
- Auto Scaling Group (ASG)

---

## ✅ Step 1: Create a Launch Template

1. Go to **EC2 Console → Launch Templates**
2. Click **Create launch template**

**Configure:**

- **AMI:** Amazon Linux 2
- **Instance Type:** t2.micro (Free tier eligible)
- **Key Pair:** Select existing
- **Security Group:**
  - Allow HTTP (port 80) from `0.0.0.0/0`
  - Allow SSH (port 22) from your IP

**User Data (basic web server):**

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Deployed via ASG</h1>" > /var/www/html/index.html
```

Click **Create launch template**.

---

## ✅ Step 2: Create a Target Group

1. Go to **EC2 → Target Groups**
2. Click **Create target group**

**Configure:**

- Target type: **Instances**
- Protocol: HTTP
- Port: 80
- VPC: Select your VPC
- Health check path: `/`

Click **Create**.

---

## ✅ Step 3: Create an Application Load Balancer

1. Go to **EC2 → Load Balancers**
2. Click **Create Load Balancer → Application Load Balancer**

**Configure:**

- Scheme: **Internet-facing**
- IP type: IPv4
- Listeners: HTTP (port 80)
- Select at least **2 public subnets**

**Security Group:**

- Allow HTTP (port 80) from `0.0.0.0/0`

**Routing:**

- Select the Target Group created in Step 2

Click **Create** and wait until ALB state becomes **Active**.

---

## ✅ Step 4: Create the Auto Scaling Group

1. Go to **EC2 → Auto Scaling Groups**
2. Click **Create Auto Scaling Group**

| Step             | Setting                                  |
| ---------------- | ---------------------------------------- |
| Launch Template  | Select template from Step 1              |
| Network          | Same VPC, at least 2 subnets             |
| Load Balancer    | Attach to existing Target Group          |
| Desired Capacity | 2                                        |
| Minimum          | 2                                        |
| Maximum          | 4                                        |
| Scaling Policy   | Target tracking — CPU utilization at 50% |

Click **Create Auto Scaling Group**.

---

## ✅ Step 5: Test the Setup

1. Go to **EC2 → Load Balancers**
2. Copy the **DNS name**
3. Open it in your browser

You should see:

```
Deployed via ASG
```

---

## 🔥 Step 6: Test Auto Scaling

SSH into an instance and run a CPU stress test:

```bash
sudo yum install -y stress
stress --cpu 2 --timeout 300
```

When CPU > 50%:

- ASG launches a new instance
- Instance registers in the Target Group
- ALB starts routing traffic to it

---

## 🚀 Deploying a Demo Express App

> ⚠️ **Important:** SSHing into one instance and running an Express app will **NOT** deploy it to other instances. Each ASG instance is independent. Manual changes are lost on termination.

### The Correct Way: User Data in Launch Template

Update your Launch Template's **User Data** with the following script. Every new instance launched by ASG will automatically run it.

```bash
#!/bin/bash
yum update -y

# Install Node.js
curl -sL https://rpm.nodesource.com/setup_18.x | bash -
yum install -y nodejs git

# Create app directory
mkdir -p /home/ec2-user/app
cd /home/ec2-user/app

# Create Express app
cat <<EOF > app.js
const express = require('express');
const os = require('os');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from ' + os.hostname());
});

app.listen(80, () => {
  console.log('Server running on port 80');
});
EOF

# Install dependencies
npm init -y
npm install express

# Install PM2 for process management
npm install -g pm2
pm2 start app.js
pm2 startup
pm2 save
```

> **Why PM2?** Without it, the Node process runs in the foreground and stops on reboot. PM2 keeps your app alive and restarts it automatically.

### Refresh and Verify

Open the ALB DNS in your browser and refresh multiple times. You should see:

```
Hello from ip-10-0-x-x
Hello from ip-10-0-y-y
```

Different hostnames confirm traffic is being routed across multiple instances.

### After Updating the Launch Template

1. Create a **new Launch Template version**
2. Update the ASG to use the new version
3. Terminate existing instances — ASG will relaunch them with the updated config

---

## 🧠 How It Works

| Component       | Role                                                  |
| --------------- | ----------------------------------------------------- |
| ALB             | Distributes incoming traffic across instances         |
| Target Group    | Monitors instance health                              |
| Launch Template | Defines instance configuration & startup script       |
| ASG             | Maintains desired instance count and scales on demand |

---

## 🐄 ASG Golden Rule

> **Instances are cattle, not pets.**

Never manually configure ASG instances. All setup must be automated via:

- Launch Template User Data
- A baked custom AMI
- A CI/CD deployment pipeline (e.g., CodeDeploy)

---

## 🏆 Production Deployment Options

| Option              | Description                                        |
| ------------------- | -------------------------------------------------- |
| **User Data**       | Simple scripts in Launch Template (good for demos) |
| **Custom AMI**      | Pre-bake Node + app into an AMI for faster boot    |
| **CodeDeploy + S3** | Push deployments without replacing instances       |
| **Docker + ECS**    | Best modern approach for containerized apps        |

---

## 🚀 Best Practices (Production)

- Use **HTTPS** with an SSL certificate via ACM
- Enable a **Health Check Grace Period**
- Place EC2 instances in **Private Subnets**
- Enable **CloudWatch Alarms** for monitoring
- Configure **Scaling Cooldowns** to prevent thrashing
- Attach **IAM Roles** to instances instead of hardcoding credentials

---

## 💰 Cost Awareness

This setup may incur charges for:

- EC2 instance hours
- ALB hourly + LCU charges
- Data transfer

Always terminate resources after testing to avoid unexpected bills.

---

## 📚 Further Reading

- [AWS Auto Scaling Documentation](https://docs.aws.amazon.com/autoscaling/)
- [AWS ALB Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
- [AWS CodeDeploy](https://docs.aws.amazon.com/codedeploy/)

---

# Deploying a Demo Express App in an Auto Scaling Group (ASG)

> ⚠️ **Common Misconception:** SSHing into one instance and running an Express app will **NOT** deploy it to other instances. Each EC2 instance in an ASG is independent — you must make deployment part of the **Launch Template**.

---

## ✅ Proper Deployment Options

| Option | Method                       | Best For          |
| ------ | ---------------------------- | ----------------- |
| 1      | User Data in Launch Template | Quick demos       |
| 2      | Bake a custom AMI            | Faster boot times |
| 3      | CI/CD + S3 + CodeDeploy      | Team workflows    |
| 4      | Docker + ECS                 | Modern production |

---

## 🚀 Option 1 — User Data in Launch Template (Recommended for Demo)

Every time ASG launches an instance, it runs the **User Data script** automatically.

### Step 1 — Update Launch Template → User Data

Edit your Launch Template and replace the User Data with the following script:

```bash
#!/bin/bash
yum update -y

# Install Node.js
curl -sL https://rpm.nodesource.com/setup_18.x | bash -
yum install -y nodejs git

# Create app directory
mkdir -p /home/ec2-user/app
cd /home/ec2-user/app

# Create simple Express app
cat <<EOF > app.js
const express = require('express');
const os = require('os');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello from ' + os.hostname());
});

app.listen(80, () => {
  console.log('Server running on port 80');
});
EOF

# Initialize project and install dependencies
npm init -y
npm install express

# Start app
node app.js
```

---

### Step 2 — Create a New ASG Version

After updating the Launch Template:

1. Create a **new Launch Template version**
2. Update the ASG to use the new version
3. Terminate existing instances manually
4. ASG will automatically launch fresh instances

Each new instance will:

- Install Node.js
- Create the Express app
- Start the server
- Respond on port 80

---

### Step 3 — Verify

1. Open the **ALB DNS name** in your browser
2. Refresh multiple times

You should see responses like:

```
Hello from ip-10-0-1-25
Hello from ip-10-0-2-47
```

Different hostnames confirm traffic is being distributed across multiple instances. ✅

---

## ⚠️ Why the SSH Method Does NOT Work

If you manually SSH into an instance and run your app:

- Other instances remain untouched
- If that instance terminates → your app is gone
- Auto Scaling will break your manual configuration

> 🐄 ASG instances are **cattle, not pets** — never manually configure them in production.

---

## 🧠 Better Production Methods

### Option 2 — Bake a Custom AMI

- Install Node.js and your app on an EC2 instance
- Create a custom AMI from that instance
- Use the AMI in your Launch Template

**Benefit:** Faster instance startup — no install time on boot.

---

### Option 3 — CI/CD + S3 + CodeDeploy

Using:

- **AWS CodeDeploy** — automates application deployments
- **Amazon S3** — stores deployment artifacts

**Benefit:** Proper deployment pipeline with rollback support.

---

### Option 4 — Docker + ECS (Best Modern Way)

Using:

- **Amazon ECS** — managed container orchestration

**Benefit:** Immutable, portable, and scalable deployments.

---

## 🚨 Important Improvement — Use PM2

The basic script above starts Node.js in the **foreground**. If the instance reboots, the app stops.

**Fix this with PM2** (a Node.js process manager):

```bash
npm install -g pm2
pm2 start app.js
pm2 startup
pm2 save
```

PM2 ensures your app restarts automatically after reboots.

---

## 🏗 Interview-Level Explanation

**Q: How do you deploy an app in an Auto Scaling Group?**

**A:**

- The application must be baked into an AMI **or** installed via Launch Template User Data
- Never manually configure individual instances
- Instances must be **stateless**
- The ALB handles traffic routing
- The ASG handles instance scaling

---

## 📚 Related Topics

- 🔥 Production-grade Node.js deployment in ASG
- 🐳 Containerized deployment with Docker + ECS
- 📦 Full CI/CD pipeline with CodePipeline + CodeDeploy
- 🧪 Simulating auto-scaling with CPU stress tests
