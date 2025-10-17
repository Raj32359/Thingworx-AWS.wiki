# 1. Introduction
This document explains about AWS Simple Email Service (SES) provides a cost-effective, flexible, and scalable email sending and receiving platform for developers. The SES REST API allows you to interact with any platform services and programmatical services to send emails, manage identities (domains and email addresses), and configure sending options.

# 2. Prerequisites
1.	AWS Account with SES (Simple Email Service) enabled.
2.	Verified identities (sender email/domain and optionally recipient email if in sandbox mode).
3.	IAM user with SES: Send Email and SES: SendRawEmail permissions.
4.	AWS Access Key ID and Secret Access Key.

## 2.1.	Sending Emails:
You can send various types of emails, including raw, formatted, and templated emails, to individual recipients or groups. The API supports different sending methods, such as Send Email for simple emails and Send Raw Email for more complex, custom email formats.

## 2.2.	Identity Management:
To send emails, you must verify ownership of the email addresses or domains you use as the "From" address. The API allows you to initiate verification processes and manage the status of these identities. This helps prevent spam and ensures legitimate email sending.

## 2.3.	Configuration Sets:
These allow you to publish email sending events to other AWS services like Amazon CloudWatch, Amazon Kinesis Firehose, or Amazon SNS. You can track metrics such as bounces, complaints, and deliveries, providing valuable insights into your email campaigns.

## 2.4.	Email Receiving:
While primarily known for sending, SES also offers email receiving capabilities. You can configure rules to process incoming emails, such as delivering them to an S3 bucket or invoking a Lambda function.

## 2.5.	Security:
SES integrates with AWS Identity and Access Management (IAM) for secure access control. You can create policies to define who can send emails and manage SES resources.

