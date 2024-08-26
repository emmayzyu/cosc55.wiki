# Cloud security solutions
## Statement of security issues we address
Our S3 buckets from Milestone 3, which hold sensitive information in our SecureCare Clinic scenario, are accessible by anyone.  We need to enhance security to ensure that only the appropriate departments are able to access the information, and only the information that they need.

## An overview of security solution
Our plan is to implement 3 security controls to our SecureCare environment.  Our security solution utilizes security groups, bucket policies, and SSE-KMS for bucket encryption to ensure that only respective instances (departments) can access the information, and only through our jump box.

## Implementing our solution
### Security groups to our jump box

First we began by renamed security groups to try to make it easier when assigning them later on, although AWS kept the default security group name and ID.  Next, we began looking into how we can use instances to assign inbound rules, rather than specific IP addresses, to make it easier for us as we work and have to stop and restart AWS.  We saw that this is possible, and we can assign security group IDs from their respective instances.

To ensure we are allowing inbound rules from our jump box only, we assign the “source” to our department instances to the security group of our jump box.

<img width="400" alt="Screenshot 2024-08-23 at 10 51 14 AM" src="https://github.com/user-attachments/assets/29204be3-c57e-4352-9c0a-2031f25a70d3">

Following this, we tested our new rule.

To test, first we get into the jump box to get into Clinical Services. Again, we want to ensure that only the jump box can be used to access the Clinical Services instances.

<img width="400" alt="Screenshot 2024-08-23 at 10 52 04 AM" src="https://github.com/user-attachments/assets/145ae2b8-d1cb-4529-b8a3-57960086664c">

Next, we created a test instance to see if it could be used to access the Clinical Services instance (i.e. an adversary attempting to access the instance). This should be unsuccessful, and our "adversary" should not be able to access the instance.

And it worked!

<img width="400" alt="Screenshot 2024-08-23 at 10 53 05 AM" src="https://github.com/user-attachments/assets/173ede24-0ac8-4bb5-b4d2-0a6de53709fc">

Because our jump box security group inbound rule was successful, we added it to all of our other instances to ensure that they can all only be accessed from our jump box.

In the process, we did realize that perhaps access was restricted because the instance was not associated with the VPC.  To test our security to make sure it actually is effective, we created an instance in the jump box VPC subnet with its unique security group and IP address to test if it could access our “departments.”

First, we removed our inbound rule from our Clinical Services security group to see if our new test “adversary jump box instance” could access it.  This was successful.

<img width="400" alt="Screenshot 2024-08-23 at 10 53 31 AM" src="https://github.com/user-attachments/assets/0b43d6e6-c200-4a10-84f4-5b585f6ce50f">

Next, we included the inbound rule again only allowing access from our jump box security group and tried to access our Clinical Services instance, to ensure that the security group was effective.  And it worked!

<img width="400" alt="Screenshot 2024-08-23 at 10 53 57 AM" src="https://github.com/user-attachments/assets/c752048d-6aa5-465b-9c79-6e1c21ae9b80">

Therefore, we can safely say that our new security group implementation tightened up our security such that an adversary could not access our instances with their own jump box in our public VPC subnet.  Thus, we have completed our first security control.

### Bucket policies, IAM roles, VPC endpoints

Next, we looked into bucket policies to see how to restrict access to a bucket by subnets (each department has its own subnet with the exception of our combined subnet of finance and HR departments — we allow these the same access to information for simplicity reasons).

#### Trying with private IP addresses

First, we thought that we could look into using VPC subnets to restrict bucket policy, but we could not find a straightforward work-around for that.  However, we decided an easier way would be to utilize the private IP address of each instance.  We were initially hesitant to use IP addresses because we were not sure if they would change when we stop and restart AWS, but we learned that the private IP address never changes from [this source](https://repost.aws/questions/QUWvNXU2CpS6q88c8H2SiYAA/private-ip-address-change-effect-s).  

Below is a screenshot of our bucket policy for our Clinical Services bucket before editing.

<img width="300" alt="Screenshot 2024-08-25 at 10 38 49 PM" src="https://github.com/user-attachments/assets/f5ff0d55-f3fe-44de-884c-66f816e22ec1">

Next, we edited the statement and added the `aws:Ec2InstanceSourcePrivateIPv4` condition, changing our bucket policy to the following:

<img width="300" alt="Screenshot 2024-08-25 at 10 39 24 PM" src="https://github.com/user-attachments/assets/a43ee5a4-6305-4401-b338-26fb75e59cd0">

We also edited “Principle” such that there is only access to the appropriate instance with the proper IAM role.

<img width="300" alt="Screenshot 2024-08-25 at 10 39 50 PM" src="https://github.com/user-attachments/assets/1f66741d-32d3-41af-9faa-6776fc1227dc">

After we edited our bucket policy, we tested it out by trying to curl into our S3 bucket, like we did at the end of Milestone 3.  However, this was unsuccessful, and access was denied, so we began to troubleshoot.

An issue we ran into from research was the private IP addresses of our instances; because our instances reside in private subnets, they only have private IP addresses, limiting our ability to grant access.  We thought we may be able to directly edit bucket policies and provide the private IP addresses, but upon further reading from various sources including [this AWS link](https://repost.aws/knowledge-center/block-s3-traffic-vpc-ip), we realized we would have to incorporate more IAM roles.

#### Editing IAM roles

Below is our previous IAM role created during Milestone 3:

<img width="300" alt="Screenshot 2024-08-25 at 10 40 26 PM" src="https://github.com/user-attachments/assets/a9f30142-7226-4570-874e-79d429c300da">

We decided to look into the IAM permission policies.  We initially had the IAM role at AdministratorAccess but decided to see what would happen with AmazonS3FullAccess.

<img width="400" alt="Screenshot 2024-08-25 at 10 40 54 PM" src="https://github.com/user-attachments/assets/f8a41bae-fe40-4075-b890-9574ec0e7c23">

#### Trying again with multiple conditions

We still weren’t sure if we would be able to do this exclusively within our bucket policy, but after emailing our professor, we decided to try with multiple conditions based on formatting from [this source](https://stackoverflow.com/questions/76730095/how-to-limit-access-to-s3-via-interface-type-vpc-endpoints), combining `aws:VpcSourceIp` condition with the `aws:SourceVPC` condition.  However, we were still running into issues, this time with syntax errors on AWS saying that this was a private IP address.

<img width="300" alt="Screenshot 2024-08-25 at 10 41 40 PM" src="https://github.com/user-attachments/assets/400689c7-92f6-4153-86f2-89300d4a618f">

So we began looking more into VPC endpoints.  From the start, it looked promising from [this source](https://vmc.techzone.vmware.com/resource/designlet-accessing-amazon-s3-private-ip-connected-vpc#summary-and-considerations) specifically referencing VPC subnets and private IP addresses.

However, before looking into this, we decided to look into removing our bucket policy and assigning an IAM role instead, referring to [this source](https://stackoverflow.com/questions/46723020/restrict-access-to-s3-bucket-only-to-specific-ec2-instances).

#### IAM Roles

Using the link above to reference formatting, we updated our IAM role accordingly.  However, we still faced several syntax issues we weren’t able to resolve, so we resorted to looking at VPC endpoints.

#### VPC endpoints

First, we created our VPC endpoint by selecting AWS services and S3 as our service.  We then selected our SecureCare VPC and the Clinical Services subnet within it.

<img width="400" alt="Screenshot 2024-08-25 at 10 42 36 PM" src="https://github.com/user-attachments/assets/1e41c415-f12f-4ca4-b3e3-f45a8137b3cd">

Next, we selected the default security group to ensure our security group rules would not interfere; our thought process is that we are already enhancing security and limiting access by restricting this endpoint to a specific subnet.

After creating our endpoint, we went to edit our bucket policy following the format in the article.

<img width="300" alt="Screenshot 2024-08-25 at 10 42 59 PM" src="https://github.com/user-attachments/assets/a280e147-61ff-4253-88bf-b811e02767ee">

After editing the bucket policy, we sshed into our instance and tried to access the bucket, but it was forbidden :(

<img width="400" alt="Screenshot 2024-08-25 at 10 43 39 PM" src="https://github.com/user-attachments/assets/9fb4be80-d544-48e6-b31f-b5f41c1db36a">

We were really stuck trying to figure out how to enhance this security control, as we were facing issues from each of our approaches.  After troubleshooting for a considerable amount of time, we reached out to the professor again.  We understood that the purpose of this security control was to enhance security for data at rest, and we were brainstorming if there were other possible solutions.

Before trying something completely different and potentially messing up, we started a new day by reviewing what we had made the previous day..  After looking through several AWS consoles, we found another VPC endpoint that had already been created a couple of weeks ago.  This VPCE was already connected to our subnets, so we used that VPCE ID instead in our bucket policy, as detailed in our screenshots below.

Throughout this process, we have been utilizing our AWS route map to see the connections and interactions in our environment, as seen below.

<img width="400" alt="Screenshot 2024-08-26 at 6 55 45 PM" src="https://github.com/user-attachments/assets/8e05d4cc-50cb-4133-8ea3-fa4cb0aea3c6">

Below is a screenshot of our VPCE policy allowing custom access to our S3 bucket (previously created one).

<img width="400" alt="Screenshot 2024-08-26 at 6 56 03 PM" src="https://github.com/user-attachments/assets/8cfd8b29-bbf8-49b4-8fe6-a29eb4974bba">

Below is a screenshot of our updated bucket policy with the updated VPCE ID.

<img width="300" alt="Screenshot 2024-08-26 at 6 56 17 PM" src="https://github.com/user-attachments/assets/4ae41ed6-11a1-492a-9f13-9535ce3ce056">

We SSHed into the clinical services instance, and it worked!

<img width="400" alt="Screenshot 2024-08-26 at 6 56 37 PM" src="https://github.com/user-attachments/assets/2ba1846f-85d1-49be-82f5-6cfa6e76a2a3">

While this VPCE is connected to all of our subnets, we predict that our IAM role restricts access to the specific instance/department.  To test this, we SSHed into the finance instance, and it was forbidden, as predicted! :) This indicates that we were successful in limiting S3 bucket access to only the clinical services instance.

<img width="400" alt="Screenshot 2024-08-26 at 6 56 54 PM" src="https://github.com/user-attachments/assets/e965b5aa-2084-421b-8bcf-39d21fe3500a">

Now that we confirmed access to the bucket, we tested if we could actually view the contents, as this would be relevant for our third and final security control.  We put `vi SecureCare.txt` into our command line and were able to successfully view our file in the bucket!

<img width="400" alt="Screenshot 2024-08-26 at 6 57 31 PM" src="https://github.com/user-attachments/assets/b5d624f5-ce30-4620-986a-4d2f65f69807">

### SSE-KMS bucket encryption
This step of our implementation was something similar to what we did in our class lab in Module 8-2 covering S3 encryption.  Our plan was to encrypt bucket content and enhance security for data in transit, applicable to scenarios in our example organization when departments are sending each other sensitive information.

Because we already have a bucket, we started by navigating to the AWS Key Management Service (KMS) and creating a symmetric key.  After creating an alias for our key, we selected our IAM user “arshi_emma_55” and IAM role “ae-clinical-services” for the “Key Administrators” and “Key Usage Permissions,” and successfully created our KMS key.

<img width="400" alt="Screenshot 2024-08-26 at 6 58 34 PM" src="https://github.com/user-attachments/assets/8a903e33-6352-4aa8-b911-38879dab7fb8">

Next, we created a new file in the S3 bucket to then encrypt with our AWS KMS key.  When adding server-side encryption, we selected to override bucket settings for default encryption and connected our KMS key.

Screenshot when adding encryption to our file:

<img width="300" alt="Screenshot 2024-08-26 at 6 58 54 PM" src="https://github.com/user-attachments/assets/0696d002-8dab-4a28-9dd5-c26c62c1c72e">

Screenshot of our settings after adding the new file with key to our bucket:

<img width="400" alt="Screenshot 2024-08-26 at 6 59 14 PM" src="https://github.com/user-attachments/assets/1fa3f317-ad3b-439e-9bb6-9bc47ee461f4">

When curling into the file, we saw that we still had access, with notes of our SSE KMS key, indicating that our implementation was successful.

<img width="400" alt="Screenshot 2024-08-26 at 6 59 45 PM" src="https://github.com/user-attachments/assets/4d8e9167-3b8b-477c-853e-692ed1d5983e">

When trying to view the text using `vi [link to file]`, we got the following message, indicating that specific authorization was required to view the contents, so the message was not able to be viewed, and we successfully encrypted the file.

<img width="400" alt="Screenshot 2024-08-26 at 7 00 14 PM" src="https://github.com/user-attachments/assets/2895d2f2-10f8-4de6-bef1-d2067a7f8a47">

Thus, we have incorporated our three security controls into our environment, utilizing security groups, bucket policies, IAM roles, and VPC endpoints. :)