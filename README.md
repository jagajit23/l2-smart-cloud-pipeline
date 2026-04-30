# 🚀 L2 Project – Smart Cloud Pipeline

## 📌 Project Title

**Smart Pipeline: Local-to-Cloud Automation using S3, Lambda, RDS & SNS**

---

## 📖 Introduction

This project demonstrates an automated cloud-based data pipeline where files from a local system are uploaded to AWS and processed using serverless architecture. The pipeline integrates multiple AWS services to enable real-time data processing, storage, and notification.

---

## 🎯 Objectives

* Automate file upload from local system to Amazon S3
* Trigger AWS Lambda automatically on file upload
* Process uploaded file data
* Store processed data in Amazon RDS (MySQL)
* Send notification alerts using Amazon SNS

---

## 🛠️ AWS Services Used

* **Amazon S3** – Storage for uploaded files
* **AWS Lambda** – Serverless processing
* **Amazon RDS (MySQL)** – Database storage
* **Amazon SNS** – Notification service
* **Amazon CloudWatch** – Monitoring & logs

---

## 💻 Tools & Technologies Used

* **Visual Studio Code (VS Code)** – Code editor for Lambda development
* **AWS Console** – Service configuration
* **Command Prompt** – Running scripts
* **Git & GitHub** – Version control

---

## 💡 Development Environment

* Used VS Code to write and manage Lambda function code (Python)
* Used terminal in VS Code / Command Prompt for testing scripts
* Managed and uploaded project files to GitHub repository

---

## 🏗️ Architecture Diagram

```mermaid
flowchart LR
    A[Local System] -->|Upload File| B[S3 Bucket]
    B -->|Trigger Event| C[Lambda Function]
    C -->|Process Data| D[RDS MySQL Database]
    C -->|Send Notification| E[SNS Email]
    C -->|Logs| F[CloudWatch]
```

---

## ⚙️ Implementation Steps

### 1️⃣ Create S3 Bucket

* Created S3 bucket to store uploaded files
* Uploaded test file

---

### 2️⃣ Create Lambda Function

* Created Python Lambda function
* Added logic to:

  * Read file from S3
  * Process data
  * Insert into RDS

---

### 3️⃣ Configure S3 Trigger

* Connected S3 bucket to Lambda
* Trigger event: File upload (PUT)

---

### 4️⃣ Setup RDS Database

* Created MySQL database in RDS
* Enabled port **3306** in security group
* Created table:

```sql
CREATE TABLE customers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

---

### 5️⃣ Connect Lambda to RDS

* Used database endpoint in Lambda
* Connected using Python MySQL library
* Inserted processed data

---

### 6️⃣ Configure SNS

* Created SNS topic
* Added email subscription
* Sent notification from Lambda

---

### 7️⃣ CloudWatch Monitoring

* Used for Lambda logs
* Debugged errors and monitored execution

---

## 🧪 Testing & Output

* File uploaded to S3
* Lambda triggered automatically
* Data successfully stored in RDS
* Email notification received via SNS

---

## ⚠️ Challenges Faced

* RDS connection issues (Security Group / Port 3306)
* Lambda execution errors
* S3 trigger configuration problems
* SNS email delay
* Debugging using CloudWatch logs

---

## 📚 Lessons Learned

* Understanding of event-driven architecture
* AWS service integration
* Importance of IAM roles and security
* Debugging using CloudWatch
* Real-time cloud automation

---

## ✅ Conclusion

This project successfully demonstrates a serverless cloud pipeline integrating AWS services. It provides hands-on experience in building scalable, automated, and real-time data processing systems.

---

## 📂 Project Structure

```
l2-smart-cloud-pipeline/
│
├── README.md
├── lambda-function/
│   └── lambda.py
├── vb-script/
│   └── upload.vbs
├── architecture/
│   └── diagram.png
```

---

## 👨‍💻 Author

**Jagajit B**

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
