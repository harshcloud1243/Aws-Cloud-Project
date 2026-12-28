# 🚀 AWS CLOUD COMPUTING – 3 HANDS-ON PROJECTS

# 📌 PROJECT OVERVIEW

This repository contains 3 hands-on projects developed using Amazon Web Services (AWS).

These projects helped me understand cloud computing, website hosting, server management, serverless computing, and cloud database management.

🛠️ AWS SERVICES AND TECHNOLOGIES USED

- Amazon S3
- AWS Lambda
- Amazon EC2
- Amazon DynamoDB
- AWS IAM
- Amazon Linux 2023
- Nginx Web Server
- Python
- HTML

---

# 🚀 PROJECT 1: PORTFOLIO HOSTING USING AWS S3 AND LAMBDA

📖 PROJECT DESCRIPTION

In this project, I hosted my portfolio website using Amazon S3 and AWS Lambda.

I uploaded my portfolio website files to an S3 bucket and created a Lambda function to retrieve website content from S3. I configured a Lambda Function URL to access the website through a web browser.

🛠️ AWS SERVICES USED

- Amazon S3
- AWS Lambda
- AWS IAM
- Lambda Function URL

⚙️ IMPLEMENTATION STEPS

1. Created an S3 bucket.
2. Uploaded portfolio website files into the S3 bucket.
3. Created an IAM policy with S3 read-only permissions.
4. Created an AWS Lambda function.
5. Configured the Lambda function to read files from the S3 bucket.
6. Configured the Lambda execution role.
7. Created a Lambda Function URL.
8. Tested the website using a web browser.

🏗️ ARCHITECTURE

Developer → Amazon S3 → AWS Lambda → Lambda Function URL → Web Browser

🧪 TESTING RESULTS

- S3 bucket created successfully.
- Portfolio website files uploaded successfully.
- Lambda function executed successfully.
- Lambda Function URL generated successfully.
- Website accessed successfully through the browser.

📸 PROJECT SCREENSHOTS

<img width="1919" height="1079" alt="Screenshot 2026-12-24 165215" src="https://github.com/user-attachments/assets/ae2017a3-7c0d-4c30-b789-52025e980b32" />




<img width="1919" height="1075" alt="Screenshot 2026-12-27 144945" src="https://github.com/user-attachments/assets/4a4d2ab7-37ec-4eea-8b18-282c174ea5f5" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 152049" src="https://github.com/user-attachments/assets/b997a39d-dcb5-417d-a92d-a3f5fc234024" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 152148" src="https://github.com/user-attachments/assets/d3a61f08-fc65-41b2-b44c-ff59b5c578c8" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 152213" src="https://github.com/user-attachments/assets/fe8c3975-e9cd-49d9-bd0b-3c0524435340" />


<img width="1919" height="1074" alt="Screenshot 2026-12-27 152451" src="https://github.com/user-attachments/assets/ecf2b9c3-568b-47d3-ab21-4b5be2a948a6" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 152005" src="https://github.com/user-attachments/assets/2421b669-e322-4140-870e-1e76e59a1ce3" />


# 🚀 PROJECT 2: LINUX WEB SERVER HOSTING USING AWS EC2 AND NGINX

📖 PROJECT DESCRIPTION

In this project, I launched a Linux EC2 instance using Amazon Linux 2023 and installed Nginx Web Server.

I configured the security group and hosted my HTML website on the EC2 instance. I accessed the website using the Public IPv4 address.

🛠️ AWS SERVICES USED

- Amazon EC2
- Amazon Linux 2023
- Nginx Web Server
- AWS Security Groups

⚙️ IMPLEMENTATION STEPS

1. Opened the AWS Management Console.
2. Navigated to Amazon EC2.
3. Launched a new EC2 instance.
4. Selected Amazon Linux 2023 AMI.
5. Selected an eligible instance type.
6. Created and downloaded a key pair.
7. Configured Security Group inbound rules.
8. Allowed SSH traffic on port 22 from My IP.
9. Allowed HTTP traffic on port 80.
10. Connected to the EC2 instance.
11. Installed Nginx Web Server.
12. Started the Nginx service.
13. Enabled Nginx to start automatically.
14. Used my existing index.html website file.
15. Accessed the website using the Public IPv4 address.

🏗️ ARCHITECTURE

Developer → AWS EC2 → Amazon Linux → Nginx Web Server → Web Browser

🧪 TESTING RESULTS

- EC2 instance launched successfully.
- Linux server connected successfully.
- Nginx installed successfully.
- Nginx service started successfully.
- HTML website hosted successfully.
- Website accessed using Public IPv4 address.

# 🔐 SECURITY GROUP PORT CONFIGURATION

The EC2 Security Group controls incoming network traffic to the Linux server.

Required Ports and Their Uses

Port| Protocol| Purpose
22| SSH| Used to securely connect to the EC2 Linux instance and manage the server.
80| HTTP| Used to access the hosted website through a web browser.
443| HTTPS| Used to access the website securely through encrypted communication using SSL/TLS.

Why Are These Ports Important?

- Port 22 (SSH): Allows administrators to remotely access and manage the Linux server.
- Port 80 (HTTP): Allows users to access the Nginx-hosted website.
- Port 443 (HTTPS): Provides secure and encrypted communication between the browser and the web server.

Security Configuration

- SSH (22): Source restricted to My IP.
- HTTP (80): Allowed for website access.
- HTTPS (443): Allow when HTTPS/SSL is configured.

📸 PROJECT SCREENSHOTS

<img width="1919" height="1079" alt="Screenshot 2026-12-27 153550" src="https://github.com/user-attachments/assets/f0d57281-f4fc-4c16-ac17-21b5e3c2c1bd" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 153530" src="https://github.com/user-attachments/assets/cb5285c2-74ad-438f-a71c-6c93b5782067" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 154015" src="https://github.com/user-attachments/assets/38565232-6db8-41c0-b3e4-be2be613bdb9" />

<img width="1917" height="1079" alt="Screenshot 2026-12-27 155149" src="https://github.com/user-attachments/assets/dcbd4112-7154-491f-9251-92c7f4b340dd" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 154631" src="https://github.com/user-attachments/assets/547069fe-812a-4a4f-a2d7-ee7b4936e9f1" />


<img width="1919" height="1079" alt="Screenshot 2026-12-27 155038" src="https://github.com/user-attachments/assets/b73ea5a1-832d-4685-8cbc-66524ffed044" />



# 🚀 PROJECT 3: STUDENT MANAGEMENT DATABASE USING AWS DYNAMODB

📖 PROJECT DESCRIPTION

In this project, I created a Student Management Database using Amazon DynamoDB.

I created a DynamoDB table and performed CRUD operations such as Create, Read, Update, and Delete to manage student records.

🛠️ AWS SERVICES USED

- Amazon DynamoDB

⚙️ IMPLEMENTATION STEPS

1. Opened the AWS Management Console.
2. Navigated to Amazon DynamoDB.
3. Created a DynamoDB table named students.
4. Configured Id as the Partition Key.
5. Added student records to the table.
6. Added attributes such as Name, Course, College, and Year.
7. Used the Scan operation to view student records.
8. Updated student information.
9. Deleted a student record.
10. Verified the final records using the Scan operation.

🏗️ ARCHITECTURE

User → AWS Management Console → Amazon DynamoDB → Students Table

🧪 TESTING RESULTS

- DynamoDB table created successfully.
- Student records added successfully.
- Student records viewed successfully.
- Student information updated successfully.
- Student record deleted successfully.
- Final records verified using Scan operation.

📸 PROJECT SCREENSHOTS

Add your DynamoDB table screenshot here.
<img width="1917" height="1075" alt="Screenshot 2026-12-27 155826" src="https://github.com/user-attachments/assets/f4e2e99b-bae4-414d-a451-eda9a0f5be8b" />

Add your Create Item screenshot here.
<img width="1919" height="1079" alt="Screenshot 2026-12-27 160658" src="https://github.com/user-attachments/assets/fac8fdf6-85d9-4d0a-a87a-5ce422b70bd8" />
<img width="1919" height="1079" alt="Screenshot 2026-12-27 160904" src="https://github.com/user-attachments/assets/c8e445bc-24a0-4cff-b071-78b84fef90f4" />

Add your Scan results screenshot here.
<img width="1919" height="1079" alt="Screenshot 2026-12-27 161142" src="https://github.com/user-attachments/assets/344cd41d-2e08-4361-b6b9-2f6e1393ae91" />

Add your Update and Delete screenshots here.
<img width="1919" height="1079" alt="Screenshot 2026-12-27 161201" src="https://github.com/user-attachments/assets/2038c6c6-8e60-4354-8ac7-0fefd68abf3c" />
<img width="1919" height="1079" alt="Screenshot 2026-12-27 161248" src="https://github.com/user-attachments/assets/0551e70a-b367-430a-946b-2315632ea1f6" />
<img width="1919" height="1079" alt="Screenshot 2026-12-27 161315" src="https://github.com/user-attachments/assets/754c0a32-2f0d-4081-88dc-5422cd282f2d" />

---

📊 PROJECT SUMMARY

Project| AWS Services| Status
Portfolio Hosting| S3 + Lambda| Completed
Linux Web Server| EC2 + Nginx| Completed
Student Database| DynamoDB| Completed

---

🎯 LEARNING OUTCOMES

- Learned AWS Cloud fundamentals.
- Learned website hosting using Amazon S3.
- Learned serverless computing using AWS Lambda.
- Learned IAM permissions and roles.
- Learned EC2 instance creation and management.
- Learned Linux server administration.
- Learned Nginx Web Server installation and configuration.
- Learned DynamoDB table creation and management.
- Practiced CRUD operations in DynamoDB.
- Gained practical hands-on experience with AWS services.

---

👨‍💻 AUTHOR

Name: Harsh Chavan

Domain: AWS Cloud Computing

Projects: 3 Hands-on AWS Projects

---

⭐ CONCLUSION

Successfully completed three hands-on AWS Cloud projects covering website hosting, Linux web server management, and NoSQL database management.

These projects helped me gain practical knowledge and experience with Amazon Web Services (AWS).
