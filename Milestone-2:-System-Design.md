Our project will involve setting up a cloud computing environment for SecureCare Clinic, a small clinical organization containing sensitive patient information.  For the purpose of this project, we will focus on five departments of SecureCare Clinic (see diagram below for more details on each of these departments):
1. Clinical services (administrative)
2. Finance
3. Pharmacy management
4. Human resources and staff management
5. IT and technical support

Our process can be divided into two phases:
1. We will create a mock environment with little security and demonstrate how an adversary could obtain sensitive information from such an environment.
2. We will enhance security using methods we have learned in class and create a secure website for SecureCare Clinic that can ensure patients' privacy.

# Task 1: Create a diagram for the proposed test environment

Link: [Test environment diagram](https://drive.google.com/file/d/18gZN6TqWMT9fjgtDKC5138T4w5oTmMgh/view?usp=drive_link)

<img width="985" alt="Screenshot 2024-08-11 at 9 29 58 PM" src="https://github.com/user-attachments/assets/d935cb6f-65b0-477e-8f23-fa9c0478f605">


# Task 2: Develop a plan to deploy systems

The following points outline our plan for deploying systems needed to set up our cloud environment.

* Amazon VPC
  * This virtual network will allow us to host all of our information in one place.
  * VPC subnets will be used to represent each of our five departments, allowing departments to interact and exchange private information securely.

* AWS SSH Keys
  * When sending sensitive patient information from one department of another, we encrypt data using our own SSH keys to create a mock scenario mimicking secure practices.

* Security Group configuration
  * We will edit AWS security groups (including inbound and outbound rules) when enhancing the security on our instances as needed.