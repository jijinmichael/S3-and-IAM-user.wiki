To create an S3 bucket in AWS, you can follow these steps:
---

1. Sign in to the AWS Management Console.
2. Open the S3 service by searching for "S3" in the AWS services search bar and selecting it.
3. Once in the S3 console, click on the "Create bucket" button.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/edbde288-fc95-43fe-86ac-baabc2a11932"></p>

**Please note:** By default all S3 buckets files are private. To access those we can either use ACL or awscli from the terminal. ACL is deprecated from the AWS. So here I'm showing how an IAM user can access the full S3 buckets from the terminal.

For this I'm uploading some files to the bucket that I created above.

- Click on the bucket.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/cce1d6e4-5838-4fcf-a568-22b9a8a5e3c0"></p>

- Click on the upload button

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/6ce7548b-34b9-417c-8f01-57e1c9954a77"></p>

- Click Add files and upload it from the local machine.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/05d26d14-39b6-4dd9-a5e1-c77112a9d34e"></p>


Once it is completed, we need a IAM user to access it. Let's see that.

IAM




