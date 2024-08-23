# Task 1: Cloud security solutions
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

### Bucket policies/ACLs/IAM roles

### SSE-KMS bucket encryption


# Task 2: Project Site Finalization