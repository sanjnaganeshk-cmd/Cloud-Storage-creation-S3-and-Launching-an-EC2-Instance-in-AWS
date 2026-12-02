# Cloud-Storage-creation-S3-and-Launching-an-EC2-Instance-in-AWS
Ex.2 Cloud storage creation (S3) and launching an (Ec2) instance in AWS
Aim:
To create a Simple Storage Service (S3) in AWS and to launch an EC2 instance in AWS. 
Procedure
a)	Steps to Create a first S3 Bucket:
Step 1: Sign in to the AWS Management Console
Go to https://console.aws.amazon.com/s3.
Step 2: Open the S3 Service
In the console, type S3 in the search bar and select S3 to open the service dashboard.
Step 3: Create Bucket
Click the Create bucket button.
Step 4: Configure Bucket Settings
•	Bucket name: Choose a globally unique name.
•	AWS Region: Select the region where you want to store your data.
Step 5: Object Ownership
Choose between:
	ACLs disabled (recommended) – Bucket owner has full control.
	ACLs enabled – Control access via access control lists.
Step 6: Block Public Access Settings
By default, all public access is blocked. Leave it as-is unless you need public access.
Step 7: Bucket Versioning (optional)
Choose whether to enable versioning for objects in the bucket.
Step 8: Encryption (optional)
Select encryption options (SSE-S3, SSE-KMS, or none).
Step 9: Advanced Settings (optional)
Add tags, configure logging, etc.
Step 10: Create the Bucket
Click Create bucket at the bottom of the page.
b)	i. Steps to launch an EC2 Instance
1.	Go to the EC2 Dashboard in AWS Console.
2.	Click on “Launch Instance”.
3.	Choose an Amazon Machine Image (AMI) (e.g., Amazon Linux).
4.	Select an instance type (e.g., t2.micro for Free Tier).

5.	Create or choose a key pair for SSH access.
6.	Configure network settings (use default VPC/subnet).
7.	Configure storage (default root volume is fine).
8.	Review the settings and click “Launch Instance”.
9.	Wait for the instance to enter the running state.

c)	Step 3: Connect to Your Instance
•	Linux: Use SSH command with your .pem key.
•	Windows: Use RDP with decrypted admin password.

d)	Steps to Clean Up (Terminate the Instance)
1.	Go to EC2 Instances.
2.	Select your instance → Instance State → Terminate.


Snap Shots:
 

<img width="1125" height="725" alt="Screenshot 2026-12-02 182210" src="https://github.com/user-attachments/assets/9b01d44e-2ced-4988-89a9-29f4b0c5cebd" />

<img width="1121" height="707" alt="Screenshot 2026-12-02 182344" src="https://github.com/user-attachments/assets/eaad52c0-1174-46e5-ad8b-e722ce728d53" />
<img width="1122" height="710" alt="Screenshot 2026-12-02 182553" src="https://github.com/user-attachments/assets/083c383b-789b-4771-8063-6eb548287c58" />

<img width="1121" height="712" alt="Screenshot 2026-12-02 182731" src="https://github.com/user-attachments/assets/f13d26ee-48f4-4c64-abd6-c52a5c2f123b" />
<img width="1117" height="716" alt="Screenshot 2026-12-02 182811" src="https://github.com/user-attachments/assets/36345e83-2271-44ba-9d33-b89b2961d754" />







<img width="1122" height="722" alt="Screenshot 2026-12-02 182907" src="https://github.com/user-attachments/assets/4ac9624f-427b-4b17-beab-a7c093f571ce" />


<img width="1117" height="727" alt="Screenshot 2026-12-02 182951" src="https://github.com/user-attachments/assets/89cec99e-081b-421d-8d50-12aa503d2ddf" />
<img width="1126" height="722" alt="Screenshot 2026-12-02 183051" src="https://github.com/user-attachments/assets/901128d2-fd2c-4d59-8641-0aaef5b7f558" />

<img width="1117" height="702" alt="Screenshot 2026-12-02 183106" src="https://github.com/user-attachments/assets/f60e2ac9-5180-4831-a44a-1a93aea733a5" />
<img width="1127" height="713" alt="Screenshot 2026-12-02 183239" src="https://github.com/user-attachments/assets/cf1b3446-dbe1-4164-9827-2f99f8975edd" />


<img width="1346" height="533" alt="Screenshot 2026-12-02 183355" src="https://github.com/user-attachments/assets/bfa514a6-878e-49f7-824f-b782c4ab930a" />
<img width="1473" height="630" alt="Screenshot 2026-12-02 183415" src="https://github.com/user-attachments/assets/a9b28834-73a0-4cda-a154-164b28aeabd7" />














Result:
Thus, a Simple Storage Service (S3) and EC2 (Elastic Compute Cloud) - instance has been successfully created and launched in AWS
 
