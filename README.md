# First-Instance-Setup
My AWS Server
# My AWS Server - First Instance Setup

## Project Overview

This project documents the process of creating my first cloud server instance on Amazon Web Services (AWS). The instance is named **"My AWS Server"**, and it demonstrates my ability to deploy and manage a virtual machine in the cloud.

---

## Platform Used

* Amazon Web Services (AWS)
* EC2 (Elastic Compute Cloud)

---

## Steps I Followed

### 1. Created an AWS Account

I signed up on AWS and logged into the management console.

---

### 2. Navigated to EC2 Dashboard

* Searched for **EC2** in the AWS console
* Clicked on **Launch Instance**

---

### 3. Configured the Instance

* **Instance Name:** My AWS Server
* **Operating System:** Ubuntu Server
* **Instance Type:** t2.micro (Free Tier eligible)

---

### 4. Created a Key Pair

* Generated a new key pair for secure login
* Downloaded the `.pem` file and stored it safely

---

### 5. Configured Network Settings

* Allowed:

  * SSH (Port 22) → for remote access
  * HTTP (Port 80) → for web traffic

---

### 6. Launched the Instance

* Reviewed all settings
* Clicked **Launch Instance**

---

### 7. Connected to the Instance

Used SSH to connect:

```bash
ssh -i my-key.pem ubuntu@your-public-ip
```

---

## Outcome

* Successfully launched and connected to my AWS EC2 instance
* Verified that the server is running and accessible

---

## Challenges Faced

* Understanding how key pairs work
* Configuring security groups correctly

---

## What I Learned

* Basics of cloud computing
* How to launch and manage EC2 instances
* Importance of security in cloud environments

---

## Future Improvements

* Host a website on the server
* Install a web server like Apache or Nginx
* Set up a domain name

---

## Conclusion

This project marks my first step into cloud computing using AWS. It has helped me understand how real-world servers are deployed and managed.

---

## Author

**Sheban Kaingu**

---
