# **AWS Auto Scaling Group with Application Load Balancer**

## **Introduction :**
In modern cloud environments, applications must be highly available, scalable, and resilient to traffic fluctuations. AWS services like Auto Scaling Groups (ASG) and Application Load Balancers (ALB) help achieve these goals. This project demonstrates the deployment of an Auto Scaling Group integrated with an Application Load Balancer to automatically scale EC2 instances based on demand while efficiently distributing incoming traffic. This architecture ensures high availability, fault tolerance, improved performance, and cost optimization, making it ideal for production-ready web applications on AWS.

---
## **Project Overview :**
This project implements a scalable and highly available web application using AWS Auto Scaling Group (ASG) and Application Load Balancer (ALB). The ALB distributes traffic across EC2 instances in multiple Availability Zones, while ASG automatically scales instances based on demand. This architecture ensures reliability, performance, and cost efficiency for production workloads.

---
## **Architecture Summary :** 
* 3 Launch Templates: Home, Laptop, Mobile
* 3 Auto Scaling Groups:
1.Mobile → Static scaling
2.Laptop → Scheduled scaling
3.Home → Dynamic scaling
* Application Load Balancer to distribute traffic
* Target Groups for routing traffic to ASGs
* Listener Rules for path-based routing

![](./img/ASG%20with%20ALB.png)

---
## **Service Used :** 
* Amazon EC2
* Application Load Balancer (ALB)
* Auto Scaling Group (ASG)
* Target Groups
* Launch Template
* Amazon VPC
* Security Groups
* Amazon Cloudwatch 
* Amazon Linux
---
## **Step by Step Implementation :** 

**Step 1 : Create Launch Template :** 
Create three launch templates with required configurations such as AMI, instance type, security group, and user data.
1. Home-LT
2. Laptop-LT
3. Mobile-LT

Each launch template represents a different application environment.
![](./img/Screenshot%202025-12-20%20135314.png)

---

**Step 2 : Add User Data :**
**1. Home**
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd
 sudo systemctl enable httpd 
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html

```
**2. Mobile**
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd sudo systemctl enable httpd
sudo mkdir /var/www/html/mobile 
echo "<h1>This is mobile page $(hostname -f)</h1>" > /var/www/html/mobile/index.html
```
**3. Laptop**
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd 
sudo systemctl start httpd 
sudo systemctl enable httpd
sudo mkdir /var/www/html/laptop 
echo "<h1>This is laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```
---

**Step 2: Create Auto Scaling Groups :**
Create three Auto Scaling Groups using the launch templates created earlier.

**1. Mobile Auto Scaling Group (Static Scaling)**
* Name: Mobile-ASG
* Uses Mobile-LT
* Fixed number of instances (Min = Desired = Max)
* Ensures consistent capacity for mobile users
<br>

**2. Laptop Auto Scaling Group (Scheduled Scaling)**
* Name: Laptop-ASG
* Uses Laptop-LT
* Scaling is based on time schedules
* Increases capacity during peak hours and reduces it during off-hours
<br>

**3. Home Auto Scaling Group (Dynamic Scaling)**
* Name: Home-ASG
* Uses Home-LT
* Scaling is based on CloudWatch metrics
* Automatically scales in and out based on CPU utilization

![](./img/Screenshot%202025-12-20%20142735.png)
<br>

---

 **Step 3: Create Target Groups :**
* Create separate target groups to manage traffic for each Auto Scaling Group.

1. Mobile-TG
2. Laptop-TG
3. Home-TG

* Each target group uses:
Protocol: HTTP
Health checks to monitor instance health


![](./img/Screenshot%202025-12-20%20150015.png)

---

**Step 4: Register Auto Scaling Groups with Target Groups :**
Attach each Auto Scaling Group to its respective target group.
* Mobile-ASG → Mobile-TG
* Laptop-ASG → Laptop-TG
* Home-ASG → Home-TG
This allows the load balancer to route traffic to instances managed by ASG

---

**Step 5: Create Application Load Balancer :**
Create an Application Load Balancer (ALB) with the following configuration:
* Internet-facing
* Runs in multiple Availability Zones
* Uses appropriate security groups
* Linked to all target groups

![](./img/Screenshot%202025-12-20%20151758.png)

---

**Step 6: Configure Listener and Listener Rules :**
Configure an HTTP listener on port 80 and add path-based routing rules.
Example listener rules:
* /mobile/* → Mobile-TG
* /laptop/* → Laptop-TG
* /home/* → Home-TG
These rules ensure that traffic is routed to the correct Auto Scaling Group

---

**Step 7: Test the Application in the Browser :**
After completing the load balancer and listener configuration, test the setup using the Application Load Balancer DNS name.
1. Copy the ALB DNS name from the EC2 → Load Balancers section.
2. Open a web browser and access the application using path-based URLs.

![](./img/Screenshot%202025-12-20%20154816.png) 

![](./img/Screenshot%202025-12-20%20154833.png)


---

## **Conclusion :**
This project showcases the practical implementation of Auto Scaling Groups with different scaling policies integrated with an Application Load Balancer. It highlights how AWS services can be used to build a scalable, reliable, and cost-optimized architecture for real-world application.