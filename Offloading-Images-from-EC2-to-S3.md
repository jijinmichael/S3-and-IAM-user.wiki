Offloading images from EC2 to S3 can optimize your infrastructure, improve cost-efficiency, and enhance the scalability and durability of your image storage solution.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/d7085650-4659-4ed2-8b1d-ab91813e68f5"></p>

This will reduces the workload on your EC2 instances. By separating the storage of static assets like images, you can allocate more resources to the application logic and processing tasks of your EC2 instances, improving their overall performance.

Let's go through this how we can offload the images from an Ec2 instance and load it from a S3 bucket.

To offload images from an Amazon EC2 instance to Amazon S3 (Simple Storage Service), you can follow these general steps once you launch an instance with the following packages and upload a simple website. You can use https://www.tooplate.com/ to upload a sample site to the default document root dir /var/www/html.
```
# yum install httpd -y
# systemctl enable httpd -y
# systemctl restart httpd
```

1. Set up an IAM role/user with S3 permissions. [Click here to see how to create a IAM user with S3 permission.](https://github.com/jijinmichael/S3-and-IAM-user/wiki/Custom-IAM-user-Policies#heres-an-overview-of-how-you-can-create-custom-iam-user-policies)

IAM Bucket Policy To Make Bucket Public.
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::ENTER-YOUR-BUCKET-NAME/*"
            ]
        }
    ]
}
```

2. Install and configure the AWS CLI on the EC2 instance. [Click here to see how to configure AWS CLI on the Ec2 Instance](https://github.com/jijinmichael/S3-and-IAM-user/wiki/How-to-create-a-S3-bucket-and-IAM-user-with-programmatic-access#to-create-an-iam-user-with-programmatic-access-in-aws-you-can-follow-these-steps)

3. In your EC2 instance, use the AWS CLI to upload the images to S3. The basic command syntax for uploading files to S3 using the AWS CLI is as follows:
```
aws s3 sync <source_file_path> s3://<bucket_name>/<destination_key>
```
Replace <source_file_path> with the path to your image file on the EC2 instance, <bucket_name> with the name of your S3 bucket, and <destination_key> with the desired key (path) where you want to store the image in S3.

Example command:
```
aws s3 sync /path/to/images s3://my-bucket
```
Once the above steps are done, open the httpd.conf file and add the following lines at the bottom of the file.
```
# vim /etc/httpd/conf/httpd.conf
RewriteEngine On
RewriteRule ^/images/(.*)$  https://s3.ap-south-1.amazonaws.com/YOUR-S3-BUCKET-NAME/$1 [L]
# systemctl restart httpd
```

After this, the whole images under the /var/www/html/images on the site will offload to the S3 bucket and it will load from there rather than the Ec2.

Hope the blog is helpful ! 

