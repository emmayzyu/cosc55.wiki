## Milestone 1 References
* [AWS web application-related references](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) - to get familiar with the AWS WAF, Shield, and Firewall Manager 
* [AWS S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/tutorials.html) - guide to using AWS S3
* [YouTube tutorial on creating an S3 bucket](https://www.youtube.com/watch?v=mDRoyPFJvlU&t=20s) - getting started with S3
* [YouTube tutorial on setting up an AWS firewall](https://www.youtube.com/watch?v=-n15VR9HWiI) - learning how to protect our web app using WAF

## Milestone 2 References
* [AWS Virtual Private Cloud](https://docs.aws.amazon.com/toolkit-for-visual-studio/latest/user-guide/vpc-tkv.html) - using VPC to set up our cloud environment network, with VPC subnets representing each department

## Milestone 3 References
* [Understanding Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) - trying to troubleshoot S3 bucket creation with VPC subnets
* [Granting EC2 Instance Access to S3 Bucket](https://repost.aws/knowledge-center/ec2-instance-access-s3-bucket) - trying to connect our instances (departments) with buckets
* [Setting up a Bastion Host/Jump Box](https://dev.to/aws-builders/aws-bastion-host-jump-box-5h87) - creating a jump box to create a "connected" environment with our private subnet and their respective instances
* [Understanding SSH-Agent](https://www.ssh.com/academy/ssh/agent) - used to help us ssh into our instances

## Milestone 4 References
* [Editing Bucket Policies](https://docs.aws.amazon.com/AmazonS3/latest/userguide/S3OutpostsBucketPolicyEdit.html) - used to look into how we can utilize bucket policies to restrict S3 bucket access per instance (applicable to our second implemented security control)
* [Private IP Addresses](https://repost.aws/questions/QUWvNXU2CpS6q88c8H2SiYAA/private-ip-address-change-effect-s) - used to confirm that private IP addresses do not change
* [Limiting access using bucket policies and IP addresses](https://repost.aws/knowledge-center/block-s3-traffic-vpc-ip) - used to look into how we could potentially use private IP addresses and bucket policies to give limited access to our S3 buckets
* [How to limit access to S3 via interface-type VPC endpoints](https://stackoverflow.com/questions/76730095/how-to-limit-access-to-s3-via-interface-type-vpc-endpoints) - troubleshooting to limiting access with S3 buckets
* [Accessing Amazon S3 by Private IP with the Connected VPC](https://vmc.techzone.vmware.com/resource/designlet-accessing-amazon-s3-private-ip-connected-vpc#summary-and-considerations) - looking into incorporating VPC endpoints
* [YouTube tutorial for KMS encryption/decryption](https://www.youtube.com/watch?v=eG9AvaOmK6M) - used to demonstrate use of symmetric keys and KMS for encryption/decryption