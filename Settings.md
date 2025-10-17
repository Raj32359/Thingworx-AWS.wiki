# 1. Steps to Configure
Configuring AWS Simple Email Service (SES) primarily revolves around establishing the legitimacy of your email sending, setting up secure programmatic access, and then integrating the service into your applications. The initial and most crucial step is identity verification, where you prove to AWS that you own the email addresses or domains you intend to send from, a safeguard against spam and misuse. Following this, for production-level sending to unverified recipients, you typically need to request to exit the SES sandbox, escalating your sending privileges. Concurrently, to allow your applications to interact with SES securely, you'll create an IAM user with specific permissions, generating the necessary credentials for API calls.

**•	Sign Up for AWS and Access SES**

**•	Verify an Email Address or Domain (Identity Management)**

**•	Create IAM User and Policies (for API Access)**

**•	Send Emails using Postman**

## 1.1.	Sign Up for AWS and Access SES
•	If you don't have one, create an AWS account.

•	Navigate to the SES console in the AWS Management Console.

## 1.2.	Verify an Email Address or Domain (Identity Management)
**•	Purpose:** AWS requires you to prove ownership of the email address or domain you want to send emails to. This helps prevent spam and ensures legitimate use.

**•	Steps:**

>  * 	In the SES console, go to "Verified identities."
>  * 	Choose "Create identity."
>  * 	Select "Email address" or "Domain."
>  * 	For Email Address: Enter the email address. AWS will send a verification email to that address. You'll need to click a link in that email to complete verification.
>  * 	For Domain: Enter your domain name. AWS will provide DNS records (TXT and CNAME) that you need to add to your domain's DNS configuration. Once the DNS propagates, the domain will be verified.

**•	Note:** Until an identity is verified, you cannot use it as the "From" address for sending emails.
<img width="1131" height="334" alt="image" src="https://github.com/user-attachments/assets/31c60712-58c0-4c8c-ad9d-4c84800805f9" />

<img width="1131" height="314" alt="image" src="https://github.com/user-attachments/assets/fa210aa4-525f-423e-b0cd-bb457cf32338" />

<img width="1131" height="362" alt="image" src="https://github.com/user-attachments/assets/2a9f751a-371f-432c-8806-7674201f1f6c" />


## 1.3.	Create IAM User and Policies
**•	Purpose:** You'll need an IAM user with appropriate permissions to make API calls to SES. It's best practice not to use your root AWS account credentials.

**•	Steps:**

> 	Go to the IAM console.

> 	Create a new IAM user.

> 	Attach a policy to this user. For sending emails, a policy like AmazonSESFullAccess or AmazonSESSendingAccess (more restrictive and often preferred for just sending) can be used. You can also create a custom policy.

> 	Generate access keys (Access Key ID and Secret Access Key) for this user. Store these securely! You'll use them to authenticate your API requests.

<img width="1131" height="392" alt="image" src="https://github.com/user-attachments/assets/dfab11e3-6464-49d0-9a2e-8fde79e5c625" />
<img width="1131" height="260" alt="image" src="https://github.com/user-attachments/assets/c34f3dd1-06d1-4612-936d-4a7fa44fd23e" />


## 1.4.	Send Emails using Postman
Testing the AWS SES REST API with Postman is a great way to understand how the API works and to debug your requests outside of code. The main challenge with AWS APIs in tools like Postman is handling authentication, as AWS uses a signature-based authentication process (Signature Version 4).

**Here's a breakdown of the information you'll need and the steps to take:**

### 1.4.1. Key Information Needed:
**1.	AWS Access Key ID and Secret Access Key:**

> These are the credentials for your IAM user that has ses:SendEmail or ses:SendRawEmail permissions.

> Crucially, never hardcode these into production code or share them publicly. For Postman, you'll enter them into the authentication helper.

**2.	AWS Region:**

	> The AWS region where your SES identity (verified email/domain) is located. E.g., us-east-1, eu-west-1.

**3.	SES Endpoint:**

> 	The base URL for the SES API in your chosen region. It follows the pattern: `https://email.<your-aws-region>.amazonaws.com/`

> 	For example: `https://email.us-east-1.amazonaws.com/`

**4.	API Action/Operation:**

> 	For sending emails, you'll typically use SendEmail or SendRawEmail. These are specified in the request body, not directly in the URL for the REST API.

**5.	Request Body (for SendEmail/SendRawEmail):**

> 	This is where you define the email's content, sender, and recipients. The format is x-www-form-urlencoded.

**Common Parameters for SendEmail:**

> 	Action: SendEmail

> 	Source: Your verified "From" email address.

> 	Destination.ToAddresses.member.1: Recipient's email address. (You can add member.2, member.3, etc., for multiple recipients).

> 	Message.Subject.Data: The email subject.

> 	Message.Body.Text.Data (optional): Plain text body of the email.

> 	Message.Body.Html.Data (optional): HTML body of the email.

> 	AWSAccessKeyId: Your Access Key ID (though Postman's auth helper often handles this).

