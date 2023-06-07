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




