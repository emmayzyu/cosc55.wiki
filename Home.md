Welcome to our COSC55 24X final project wiki!

This project was completed as part of the COSC55: Security and Privacy course in August 2024.  Using AWS, we researched, designed, and implemented a cloud security solution over the span of 4 weeks. We created an example organization, SecureCare Clinic, with clinical services, pharmacy management, human resources and staff management, finance, and IT and technical support departments, and implemented various features to enhance security. Our deployed environment utilizes AWS services including Amazon Virtual Private Cloud (VPC) and VPC subnets, Amazon Elastic Computer Cloud (EC2) Red Hat instances, and Amazon Simple Storage Service (S3) buckets, and our security solution involves security groups, bucket policies, Identity and Access Management (IAM) roles, VPC endpoints, and server-side encryption with Amazon KMS keys (SSE-KMS).  We documented our work throughout this process, broken down into 4 milestones.  (Note: some of our initial plans from previous milestones were changed to best fit our security solution and the scope of our project.)

## Key features
SecureCare Clinic resides in a VPC, where departments are private EC2 RedHat instances inside private subnets.  Using security group rules, these instances can only be accessed from our jump box instance in a public VPC subnet.  Editing bucket policies, IAM roles, and VPC endpoints, S3 buckets can only be accessed by certain departments (i.e. patient information can only be accessed by clinical services and pharmacy management, simplified for the scope of our project).  Additionally, SSE-KMS was used to enhance security surrounding bucket information and ensure that only the appropriate departments can access the information needed to carry out processes.

Please see the navigation menu on the right to view our work from each milestone and any references.  Thanks for checking it out! :)


-Arshi Nagra and Emma Yu
