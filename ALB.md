
## 𝗔𝗽𝗽𝗹𝗶𝗰𝗮𝘁𝗶𝗼𝗻 𝗟𝗼𝗮𝗱 𝗕𝗮𝗹𝗮𝗻𝗰𝗲𝗿 (𝗔𝗟𝗕) & 𝗔𝗺𝗮𝘇𝗼𝗻 𝗘𝗖𝟮 𝗔𝘂𝘁𝗼 𝗦𝗰𝗮𝗹𝗶𝗻𝗴

<img width="1280" height="1089" alt="image" src="https://github.com/user-attachments/assets/ba48333f-262e-47ba-96d0-9051a3ef6c67" />

𝗪𝗵𝗮𝘁 𝗜 𝗯𝘂𝗶𝗹𝘁:
✅ Designed and deployed a highly available VPC architecture with public and private subnets across two Availability Zones (AZs).
✅ Deployed an internet-facing Application Load Balancer (ALB) in public subnets to securely distribute HTTP traffic.
✅ Hosted NGINX web servers on Amazon EC2 instances in private subnets, preventing direct internet access.
✅ Configured a NAT Gateway with an Elastic IP for outbound internet access from private EC2 instances.
✅ Created a Launch Template with Amazon Linux 2023, IMDSv2, encrypted gp3 storage, detailed monitoring, and automated NGINX installation.
✅ Configured a Target Group with HTTP health checks using /health.html.
✅ Deployed an Amazon EC2 Auto Scaling Group (ASG) integrated with the Launch Template and Application Load Balancer.
✅ Configured a Target Tracking Scaling Policy to maintain 50% average CPU utilization using Amazon CloudWatch metrics.
✅ Generated CPU load using stress-ng and validated automatic scale-out from one to two EC2 instances.
✅ Removed the workload and validated automatic scale-in.
✅ Simulated an application failure by stopping the NGINX service and validated Auto Scaling self-healing by automatically replacing the unhealthy EC2 instance.
✅ Verified that the Application Load Balancer routed client requests only to healthy EC2 instances across both Availability Zones.

𝗞𝗲𝘆 𝗧𝗮𝗸𝗲𝗮𝘄𝗮𝘆𝘀:
✅ Private subnets improve security by preventing direct internet access while allowing inbound traffic only through the Application Load Balancer.
✅ Application Load Balancer distributes traffic across healthy EC2 instances in multiple Availability Zones, improving availability and fault tolerance.
✅ Amazon EC2 Auto Scaling automatically adjusts capacity based on demand and replaces unhealthy EC2 instances, enabling self-healing.
✅ Combining Application Load Balancer, Amazon EC2 Auto Scaling, Amazon CloudWatch, a NAT Gateway, and Target Group health checks creates a secure, resilient, highly available architecture aligned with AWS Well-Architected Framework principles.
