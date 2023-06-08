An S3 bucket policy is a set of permissions that define who can access your Amazon S3 bucket and what actions they can perform. The policy is written in JSON format and can be attached to an S3 bucket to control access at the bucket level.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/8ed26996-a9b3-4061-ad1f-6f29f1e1274b"></p>

Here's an example of an S3 bucket policy:
---
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowPublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    },
    {
      "Sid": "DenyUnauthorizedDelete",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
```
Let's break down this example:

* **Version:** Specifies the version of the policy language being used (in this case, it's the latest version "2012-10-17").

* **Statement:** An array containing individual policy statements.

* **Sid:** A statement ID for identification purposes.

* **Effect:** Specifies whether the statement allows or denies the specified actions.

* **Principal:** Defines the AWS identity (user, group, or role) to which the policy applies. In this example, "*" indicates all users.

* **Action:** Specifies the permitted actions. For example, "s3:GetObject" allows retrieving objects, and "s3:DeleteObject" denies deleting objects.

* **Resource:** Specifies the Amazon Resource Name (ARN) of the bucket or objects to which the policy applies. "arn:aws:s3:::your-bucket-name/*" allows access to all objects in the bucket.

Now I'm removing the access of the alex user to the bucket alex.jijin.online which is granted in the following link.

[Granting permissions to the bucket named alex.jijin.online for the user Alex](https://github.com/jijinmichael/S3-and-IAM-user/wiki/Custom-IAM-user-Policies#granting-permissions-to-the-bucket-named-alexjijinonline-for-the-user-alex)


Let's create a bucket policy for the bucket named alex.jijin.online to the user named alex.

**Please note** that Bucket policies allow you to define granular access controls at the bucket level. Bucket policies support cross-account access, allowing you to grant permissions to users, groups, or roles from other AWS accounts. This is particularly useful when collaborating with external teams or sharing data between different accounts while maintaining control over the level of access provided.

To create an S3 bucket policy, you can follow these steps:
---

1. Open the Amazon S3 console: Go to the AWS Management Console (https://console.aws.amazon.com/), navigate to the S3 service, and open the S3 console.

2. Select the desired bucket: From the list of buckets in the S3 console, click on the name of the bucket for which you want to create a policy.

3. Open the bucket's properties: Once inside the bucket, click on the "Properties" tab.

4. Access the bucket policy editor: Scroll down to the "Permissions" section and click on the "Bucket Policy" button. This will open the bucket policy editor.

5. Define the bucket policy: In the bucket policy editor, you can enter or paste your JSON-formatted policy. Ensure that your policy is valid JSON syntax. Here's an example of a simple bucket policy:
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::518862968171:user/alex"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::alex.jijin.online",
                "arn:aws:s3:::alex.jijin.online/*"
            ]
        }
    ]
}
```
<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/867d8fbf-57e7-45fe-9ae6-05c682b817f5"></p>

6. Validate and save the policy: After entering your bucket policy, click on the "Save" button to validate and save the policy. The S3 console will check the policy syntax and display any errors or warnings if found.

7. Review and test the policy: Once saved, review the policy to ensure it meets your requirements. You can also test the policy by attempting to access objects or perform actions according to the defined permissions.

Now the user named Alex can access the alex.jijin.online bucket.
```
#aws s3 ls s3://alex.jijin.online --profile=alex
2023-06-06 18:04:49      45940 blog-3-370x270.jpg
2023-06-06 17:59:28      52229 blog-6-370x270.jpg
2023-06-06 17:38:51     229319 blog-image-fullscren-1-1920x700.jpg
2023-06-05 17:48:26          0 linux.txt
2023-06-06 17:38:22      61873 offer-2-370x270.jpg
2023-06-06 18:09:43      43553 offer-4-370x270.jpg
2023-06-06 17:53:30      74693 offer-6-370x270.jpg
2023-06-06 17:53:30     160188 slider-image-2-1920x600.jpg
2023-06-06 17:58:32      26584 team_05.jpg
```
Hope the blog is helpful ! 