**1.	New Request:** Open Postman and create a new HTTP request.

**2.	Method:** Set the method to POST.

**3.	URL:** Enter the SES Endpoint for your region, e.g., https://email.us-east-1.amazonaws.com/.

**4.	Authorization Tab (Crucial Step - AWS Signature V4):**

> 	Go to the "Authorization" tab.

> 	Select "AWS Signature" from the "Type" dropdown.

> 	**AccessKey:** Enter your AWS Access Key ID.

> 	**SecretKey:** Enter your AWS Secret Access Key.

> 	**AWS Region:** Enter your AWS region (e.g., us-east-1).

> 	**Service Name:** Enter ses.

> 	**Important:** Postman's AWS Signature helper will dynamically generate the correct Authorization header for you, handling the complex Signature Version 4 signing process.

**5.	Headers Tab:**

> 	You generally don't need to manually add Content-Type for x-www-form-urlencoded if you're using the "x-www-form-urlencoded" body type. Postman handles it.

**6.	Body Tab:**

> 	Select x-www-form-urlencoded.

> 	Add the following key-value pairs. Remember to replace placeholders with your actual verified email/domain and recipient.

<img width="1131" height="594" alt="image" src="https://github.com/user-attachments/assets/f9bf2adf-09bf-460e-b5a0-08c70546473f" />

<img width="1131" height="596" alt="image" src="https://github.com/user-attachments/assets/343ab002-6afa-4646-9878-4bf4d6b1bb2f" />

<img width="1131" height="207" alt="image" src="https://github.com/user-attachments/assets/edfd2593-d4d0-42a3-bd5c-b5517dd66ef4" />

