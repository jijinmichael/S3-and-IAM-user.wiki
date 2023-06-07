Amazon S3 provides a feature called "Static Website Hosting" that allows you to host static websites directly from your S3 bucket. 

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/615fa24a-1151-4a11-8ef8-2249c3ea0c93"></p>

Here's how you can set up an S3 bucket to host a website:
---

1. **Create an S3 bucket:** Go to the Amazon S3 console and click on the "Create bucket" button. Provide a unique name for your bucket, select the appropriate region, and configure any additional settings as needed. Make sure to choose a name that reflects your website domain or purpose.

2. **Enable static website hosting:** Once the bucket is created, select the bucket from the list and navigate to the "Properties" tab. Under the "Static website hosting" section, click on the "Edit" button and choose the "Enable" option.

3. **Specify index and error documents:** In the static website hosting configuration, you need to specify the "Index document" and optionally the "Error document" filenames. The index document is the main HTML file that will be served when visitors access your website, and the error document is displayed when there is an error or a page is not found.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/af999aca-7c03-4754-b2ae-bb5832661b73"></p>

4. **Set permissions:** By default, the bucket and its contents are private. To allow public access to your website, you need to configure the bucket's permissions. In the bucket's "Permissions" tab, click on the Block public access (bucket settings) and uncheck the Block all public access.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/6c53acf4-c52e-44a2-b30e-909d7da25f63"></p>

And add a bucket policy that allows public read access to the objects. Here's an example policy:

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/19509ff1-edf3-4138-a5bd-a99e4dba1ebf"></p>

5. **Upload website files:** Upload your static website files, including HTML, CSS, JavaScript, and any other assets, to the S3 bucket. You can use the AWS Management Console, the AWS CLI, or SDKs to upload the files.

6. **Access the website:** After the files are uploaded and the bucket policy is set, you can access your website using the S3 bucket's website endpoint. The endpoint will be in the format: http://your-bucket-name.s3-website-region.amazonaws.com. Replace "your-bucket-name" with your bucket name and "region" with the AWS region where your bucket is located.

7. **Configure DNS and custom domain (optional):** If you want to use a custom domain for your website, you need to configure DNS settings to point your domain to the S3 website endpoint. This involves creating a DNS record (usually a CNAME or an Alias record) that maps your domain to the S3 endpoint.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/192919a5-5e07-4c0d-917c-fd2946d73855"></p>

we need to map the bucket name to the Route53. Go to Route53 >> DNS management >> Hosted zone >> Select the domain >> Create a record.

<p align="center">
<img src="https://github.com/jijinmichael/S3-and-IAM-user/assets/134680540/f4e347a0-4505-4d8c-8b7a-8ba24df21c41></p>

Now you can access the site via URL http://your site name.





