Custom IAM user policies allow you to define fine-grained permissions for individual users in AWS (Amazon Web Services). By creating custom policies, you can specify exactly what actions a user is allowed or denied to perform on AWS resources. 

In this blog, we are discussing custom IAM user policies and demonstration of an IAM user to a particular S3 bucket.

To create the IAM user with programmatic access, please follow the steps below.

[Creating IAM user with programmatic access ](https://github.com/jijinmichael/S3-and-IAM-user/wiki/How-to-create-a-S3-bucket-and-IAM-user-with-programmatic-access#to-create-an-iam-user-with-programmatic-access-in-aws-you-can-follow-these-steps)

Once the profile is configured, let's us check if it is working or not. Here I'm taking the users named Alex for example. By default, all buckets are private buckets. Please see the below snippet.
```
#aws s3 ls --profile=alex
An error occurred (AccessDenied) when calling the ListBuckets operation: Access Denied
```
Let us see that how we can grant access to the user named alex to the bucket named alex.jijin.online.

Hope the blog is helpful ! 

Here's an overview of how you can create custom IAM user policies:
---
1. Sign in to the AWS Management Console and open the IAM console.

2. In the navigation pane, click on "Users" and select the user for whom you want to create a custom policy.

3. On the user's summary page, scroll down to the "Permissions" section and click on "Add inline policy."

4. In the "Create policy" wizard, you have two options:

   - Use the visual editor.
   - Use the JSON editor.

Here I'm using JSON editor. This option allows you to write the policy in JSON format manually. You define the policy document with the necessary attributes such as "Version," "Statement," "Effect" (allow/deny), "Action," "Resource," and optionally "Condition."

5. Once you have defined the policy using either the visual editor or JSON editor, review and validate the policy.

6. Give your policy a name and description to help identify its purpose.

7. Click on "Create policy" to save the custom policy.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/0972dd2d-51ff-43a4-b27a-e6c917806a2a"></p>

#### Granting permissions to the bucket named alex.jijin.online for the user Alex

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/dd0296f7-aa52-41db-8d5b-7b532a6b7087"></p>

Now you can access the bucket mentioned in the above policy.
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
Now let us see how we can grant access to list all buckets to the user Alex.

Edit the created policy and add the following to the existing JSON code.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/0b6c9baa-bdcd-4a2f-910a-61894fd3d819"></p>

```
#aws s3 ls --profile=alex
2023-06-06 18:08:33 alex.jijin.online
2023-06-06 17:34:26 images.blog.jijin.online
2023-06-06 18:07:16 kevin.jijin.online
2023-06-05 18:19:49 mysite.jijinmichael.online
2023-06-06 20:35:25 test.jijin.online
```
Now the alex can list all buckets and can only access the bucket which is granted to him. The rest of the bucket's can't.






