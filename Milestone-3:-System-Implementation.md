# Task 1: Deploying a functional cloud environment for SecureCare

## Day 1
### Setting up the environment in AWS

First, we selected “Creating the VPC plus other VPC resources.”

<img width="400" alt="Screenshot 2024-08-18 at 10 43 38 PM" src="https://github.com/user-attachments/assets/af670263-e6a0-4fa5-a0c0-0b095e2fb430">

<img width="400" alt="Screenshot 2024-08-18 at 10 44 31 PM" src="https://github.com/user-attachments/assets/5fea6195-4fc3-4725-8c5b-f3691e7b67e8">

<img width="400" alt="Screenshot 2024-08-18 at 10 45 24 PM" src="https://github.com/user-attachments/assets/2dfb8e0c-c4af-436e-9d6a-30beb443a3c7"> \.

Next, we created a VPC with 4 private subnets for departments, combining our HR and finance departments for the sake of simplicity.

<img width="400" alt="Screenshot 2024-08-18 at 10 46 27 PM" src="https://github.com/user-attachments/assets/3ca7c513-46c3-411a-b2a7-70bedc58053c">


We then created EC2 instances for each subnet, one for each department, and created two instances in the HR/finance subnet.  Each instance and department has its own key pair.

<img width="400" alt="Screenshot 2024-08-18 at 10 49 20 PM" src="https://github.com/user-attachments/assets/9cd696d8-115e-4194-bc95-af63ec7ebd49">


When you’re done, it should look something like this! :)

<img width="400" alt="Screenshot 2024-08-18 at 10 49 51 PM" src="https://github.com/user-attachments/assets/36ee4d51-7210-450a-b333-e47953b72fd6">

## Day 2

Next, we are going to create a S3 bucket to hold data for Clinical Serves.

<img width="400" alt="Screenshot 2024-08-18 at 10 50 06 PM" src="https://github.com/user-attachments/assets/82c0d7cb-20eb-46b9-9ffe-08e49e9161e5">


We will keep default settings, including server-side encryption with Amazon S3 management keys (SSE-S3).  As part of our Phase 2 as detailed in our Milestone 1, we will change it to AWS Key Management Service keys (SSE-KMS) for Milestone 4 to demonstrate enhanced security and control.

<img width="400" alt="Screenshot 2024-08-18 at 10 50 20 PM" src="https://github.com/user-attachments/assets/c2fa7cdc-83ff-44b3-b355-d525d9164ed0">



Once we created our S3 bucket, we weren’t able to connect it with our Clinical Services VPC subnet due to AWS restrictions (we were trying to learn more with [this link](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)), so we plan to consult the professor and TAs later.

<img width="400" alt="Screenshot 2024-08-18 at 10 50 35 PM" src="https://github.com/user-attachments/assets/8c5c82e1-d736-4920-8460-24d1ad708e0a">


Next, we tried to grant EC2 instance access to the S3 bucket referencing [this source](https://repost.aws/knowledge-center/ec2-instance-access-s3-bucket).  First, we navigated to Identity and Access Management (IAM) Console and created a role, selecting AWS > EC2 as the trusted entity type.

<img width="400" alt="Screenshot 2024-08-18 at 10 51 24 PM" src="https://github.com/user-attachments/assets/dbe4012b-61b2-45ea-b0ff-6dedf3f8b5e7">


We selected AdministratorAccess as our permission policy to grant full access to the Clinical Services department.

<img width="400" alt="Screenshot 2024-08-18 at 10 51 39 PM" src="https://github.com/user-attachments/assets/5257d475-3e0f-4437-9f56-237297d5a203">


Next, we created the role.

<img width="400" alt="Screenshot 2024-08-18 at 10 51 54 PM" src="https://github.com/user-attachments/assets/7e78a168-fbe9-4368-bfbe-8c6fb5721347">


Next, we navigated to the EC2 console > [our Clinical Services instance] > Actions > Security > Modify IAM role to attach our IAM instance role to our Clinical Services instance.

<img width="400" alt="Screenshot 2024-08-18 at 10 52 07 PM" src="https://github.com/user-attachments/assets/5e30cd8f-1913-4aa0-9dd9-b3a0a71dabbc">


We are currently troubleshooting issues with verifying access to our S3 bucket, but we are meeting with the professor to remedy this.  Regardless, we have deployed our general environment and will verify systems are running in Task 2.

### Our big learning moment
When trying to access our Clinical Services EC2 instance’s IP address, we ran into issues getting a public IP address because we placed the instance in a private subnet.  To troubleshoot, we tried creating a public subnet instead, revisiting our earlier processes in this milestone.  We then created a Clinical Services EC2 instance to connect to that public subnet.  We learned that when assigning the VPC subnet to the instance, we needed to click “enable auto-assign public IP address” to get an IP address that we could ssh into.

Unfortunately :( we faced more issues when trying to ssh into our new public IP address . . . so we are also meeting with the professor to troubleshoot this.  Once we solve this problem, our next steps are to implement our learned changes to our other departments so that we are able to access them, create web pages for our respective departments, and verify that apache will run smoothly.

## Day 3

After our conversation with our professor, we learned we can create a jump box or bastion host via a public subnet that we could ssh into, from which we could ssh into our private subnets with private IP addresses.  For milestone 4, we plan to tighten up security to only allow SSH from the private IP address of the jump box, such that only way someone can SSH into the server is by connecting to the jump box to access the other servers.

We also learned a little bit more about our S3 buckets.  To solve our previous issue, we could use bucket policies S3 Access Control Lists (ACLs) to restrict access to a bucket based on its source IP address.

We realized that we are now at the point to implement Task 2.  To wrap up our milestone 3, we plan to create a jump box so that we can access all instances.  To test the functionality of our environment, we will then use this jump box to ssh into our instances/departments.  For our S3 buckets, we plan to start with publicly accessible S3 buckets for this milestone but will enhance security for milestone 4.

# Task 2: Test the functionality of our test environment
## Day 3

Following the plan above, we first made our jump box by changing our public subnet from yesterday (used to test if our issues were due to a public vs. private subnet) to our public jump box.

### Another big learning moment: solving our SSH issue
We realized … we had still needed to update our permissions with our new keys with the following command:

`chmod 400 /path_if_needed/your_file.pem`

After updating permissions, we were able to successfully ssh into our test instance.

<img width="400" alt="Screenshot 2024-08-20 at 9 21 29 PM" src="https://github.com/user-attachments/assets/5e1875c4-b0b0-417a-b81a-98bc779dfe40">


However, we still ran into issues when trying to ssh into our jump box, leading us to route to an internet gateway to try to fix this.

<img width="400" alt="Screenshot 2024-08-20 at 9 22 11 PM" src="https://github.com/user-attachments/assets/d4742151-d889-486d-b72b-4f644fbe206d">

We then attached the internet gateway to the jump box subnet, by adding a route with a destination of 0.0.0.0/0 and a target of the internet gateway ID

<img width="400" alt="Screenshot 2024-08-20 at 9 22 30 PM" src="https://github.com/user-attachments/assets/48d34b23-86ce-4266-a78e-b93035fddf27">

It worked!!

<img width="400" alt="Screenshot 2024-08-20 at 9 23 12 PM" src="https://github.com/user-attachments/assets/dab0a22a-67a0-4c0b-a564-caf214ca4a26">

Now we have SSHed into our jump box.  Our next steps were to SSH into our instances/departments in our private subnets while in this jump box.

First, we tested this with our Clinical Services instance, using its private IP address, but permissions were denied.  So next, we tried it with another key to see if there was some conflict with our jump box key and Clinical Services key being the same, still with no luck.

<img width="400" alt="Screenshot 2024-08-20 at 9 23 47 PM" src="https://github.com/user-attachments/assets/546005c6-ee6c-453c-93fd-fb9de0cf6c36">

We then had to figure out how to access an instance in a private subnet via our Jumpbox. We could copy the keys over to the jumpbox or [use ssh-agent](https://www.ssh.com/academy/ssh/agent), which is a helper program that keeps track of keys.

We decided to use ssh-agent to keep track of keys, and it worked!  Below are screenshots from our testing (with each instance having its own key).

### Testing our instances in the jump box

Testing Clinical EC2 instance:

<img width="400" alt="Screenshot 2024-08-20 at 9 25 04 PM" src="https://github.com/user-attachments/assets/75fc6e0d-cf06-41d7-a7dd-b3d39aeb777a">

Testing IT/Tech Support EC2 instance:

<img width="400" alt="Screenshot 2024-08-20 at 9 25 35 PM" src="https://github.com/user-attachments/assets/d2dca67b-f6a1-4aea-af5c-8311ba32bdc9">

Testing Finance EC2 instance:

<img width="400" alt="Screenshot 2024-08-20 at 9 25 53 PM" src="https://github.com/user-attachments/assets/83baab7b-2aa8-4656-b930-9e08d0a88d0e">

Testing Pharmacy Management EC2 instance:

<img width="400" alt="Screenshot 2024-08-20 at 9 26 40 PM" src="https://github.com/user-attachments/assets/16a63925-6d8b-4cb3-bf8d-e3f41ed6e210">

Testing HR/Staff Management EC2 instance:

<img width="400" alt="Screenshot 2024-08-20 at 9 28 24 PM" src="https://github.com/user-attachments/assets/60f09bc0-5b0d-45ef-afeb-570ff271a414">

## Testing our S3 buckets
We then SSHed into our Clinical Services instance.  We ran into some troubleshooting involving disabling "block all public access" and editing our bucket policy to allow for access to bucket contents.  Finally, we were able to run `curl -I [URL of bucket item]` inside our instance and receive a response packet with status code 200, indicating that we were able to successfully access our item!

<img width="400" alt="Screenshot 2024-08-20 at 10 31 52 PM" src="https://github.com/user-attachments/assets/504514cb-e146-4fc2-8647-4ea30203e84d">

Thus, we were able to successfully test our environment!