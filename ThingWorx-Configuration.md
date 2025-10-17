1.	Login to ThingWorx Composer.
2.	Navigate to Thing Templates → MailServer.
3.	Create a New Thing → choose template MailServer.
4.	Open the Thing and set properties:
> * SMTP Server → email.eu-north-1.amazonaws.com/v2/email/outbound-emails
> * SMTP Port → 587 (TLS) or 465 (SSL)
> * Username → SES SMTP username (from Step 2)
> * Password → SES SMTP password (from Step 2)
> * Use TLS → Checked (if port 587)
> * Use SSL → Checked (if port 465)

5.	Save and restart the Thing.

<img width="679" height="669" alt="image" src="https://github.com/user-attachments/assets/454b793c-78d9-42dc-b4d6-9ac2c6dcbb6a" />

# Test Email Sending in ThingWorx
## Open MailServer Thing
1.	In ThingWorx Composer, go to the MailServer Thing you created.
2.	Click on Services tab.
3.	Search for SendMessage service.
## Execute the Service
1.	Click Execute.
2.	Fill input fields:
> •	To → recipient email (must be verified in Sandbox).

> •	From → your verified sender email (from SES).

> •	Subject → e.g., Test Email via AWS SES.

> •	Body → e.g., Hello! This is a test email from ThingWorx using AWS SES SMTP.

3.	Click Execute.
4.	Check the recipient’s inbox → you should see the email.
 
<img width="933" height="608" alt="image" src="https://github.com/user-attachments/assets/bdb121a3-b38a-4b3c-b2cb-c62e546b59ea" />

