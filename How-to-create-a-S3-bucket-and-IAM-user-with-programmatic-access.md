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


Once it is completed, we need a IAM user with programmatic access to access it. Let's see that.

To create an IAM user with programmatic access in AWS, you can follow these steps:
---

1. Sign in to the AWS Management Console.
2. Open the IAM service by searching for "IAM" in the AWS services search bar and selecting it.
3. In the IAM console, click on "Users" in the sidebar menu.
4. Click on the "Add user" button to start creating a new IAM user.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/29cf9b56-ee13-42b1-8ef8-04ad9c35e356"></p>

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/c065c104-e4cb-45ae-8f3f-24b7b755f1bb"></p>

For setting programmatic access click on the created user above >> Security Credentials >> Create Access keys. On that option, select others.

Then you will get a page like below. Please copy or download the Access key as well as the Secret access key.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/33e1cbec-8660-4459-b6bf-94cd3c3b3d41"></p>

once it is created click on the user >> Permissions >> Permissions Policies >> Add Permissions. Here select Attach policies directly and select AmazonS3FullAccess.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/d13357a3-c285-4d72-a1d4-2c2d9bbea379"></p>

Now the permissions is added to the user.

Then install awcli on your local machine. Once it is installed we need to configure the user with the credentials which we have.

On your local machine's terminal type the following command.
```
$aws configure 
```
Then it will ask you for the Access key and Secret access key like below. Please make change according to yours. 
```
$aws configure 
AWS Access Key ID [None]: AKIAXRTVESVVUL7YXG7J
AWS Secret Access Key [None]: /IOgTATpaSAfz9TFHEbXrq/ew7XBWgjmRiqD4kj1
Default region name [None]: ap-south-1
Default output format [None]: jason
```
Now you can access the S3 from the terminal via the following command.
```
$aws s3 ls
2023-06-06 18:08:33 alex.jijin.online
2023-06-06 17:34:26 images.blog.jijin.online
2023-06-06 18:07:16 kevin.jijin.online
2023-06-05 18:19:49 mysite.jijinmichael.online
2023-06-06 20:35:25 test.jijin.online
```
Accessing the created bucket.
```
$aws s3 ls s3://test.jijin.online
2023-06-06 20:47:17      45940 blog-3-370x270.jpg
2023-06-06 20:47:18      52229 blog-6-370x270.jpg
2023-06-06 20:47:18     229319 blog-image-fullscren-1-1920x700.jpg
2023-06-06 20:47:19      61873 offer-2-370x270.jpg
2023-06-06 20:47:20      43553 offer-4-370x270.jpg
2023-06-06 20:47:19      74693 offer-6-370x270.jpg
```

Hope the blog is helpful ! 





