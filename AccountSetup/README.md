# Setting up your AWS Free Tier Account

A short guide to create your AWS account for hands-on labs and workshops.

The AWS Free Tier lets you explore AWS with no charge within limits. Many services are free for 12 months (from the date you sign up). Some services are always free (e.g., Lambda, DynamoDB) with usage limits.

Note: A valid credit/debit card is required for account verification. Small temporary authorizations may appear and then drop.

## Before you start

- Stable internet connection
- Valid email ID
- Credit/debit card for verification
- Mobile number for OTP

## Create your AWS account (Free Tier)

1. Go to the AWS Free Tier page:
   ```
   https://aws.amazon.com/free
   ```
   ![Step 1 Screenshot – AWS Free Tier Page](images/step1.png)
2. Click "Create a Free Account".
   ![Step 2 Screenshot – Create a Free Account](images/step2.png)

3. Enter your email, choose a strong password, and set your AWS account name.

   - Keep the name simple (e.g., YourName-Lab).
     ![Step 3 Screenshot – Email and Password](images/step3.png)

4. Verify your email.

   - Check your inbox for the verification code and enter it.
     ![Step 4 Screenshot – Email Verification](images/step4.png)

5. Choose "Personal Account" (for individual users).
   ![Step 5 Screenshot – Personal Account](images/step5.png)

6. Enter contact and billing details.

   - Use accurate address and phone number.
     ![Step 6 Screenshot – Contact Details](images/step6.png)

7. Add a payment method and verify.

   - Use a credit/debit card. Small authorization may appear.
     ![Step 7 Screenshot – Payment Method](images/step7.png)

8. Complete mobile verification using OTP.

   - Select your country code, enter your number, and verify the code.
     ![Step 8 Screenshot – Mobile OTP](images/step8.png)

9. Choose the Free Tier (Basic Support) plan.

   - Select "Basic support – Free".
     ![Step 9 Screenshot – Support Plan](images/step9.png)

10. Sign in to the AWS Management Console:
    ```
    https://aws.amazon.com/console
    ```
    ![Step 10 Screenshot – AWS Console Sign-in](images/step10.png)

Checkpoint: You should now see the AWS Management Console home page.

![AWS Console Home](images/console-home.png)

## Verify your account

- Sign in at:
  ```
  https://aws.amazon.com/console
  ```
- Open a service (e.g., Amazon S3) from the search bar.
- If a service is not available yet, wait a few minutes. New accounts may take time to fully activate.

Checkpoint: You should now be able to open core services like S3 and IAM.

![Service Access Screenshot](images/verify-services.png)

## Next Steps

- Enable MFA on the root user for security (IAM → Security credentials → MFA).
- Set a Billing Alarm to avoid unexpected charges (Billing Console → Budgets).
- Bookmark the AWS Free Tier Dashboard to track usage.
  ```
  https://aws.amazon.com/free
  ```

## Helpful Info

- 💡 Tip: Use the "Billing Dashboard" to monitor usage and costs.
- ⚠️ Note: Free Tier applies up to service-specific limits. Usage beyond limits is billed.

## FAQ

- Will I be charged automatically?
  - You are not charged if you stay within Free Tier limits. Some small authorization holds may appear. Usage beyond limits is billed.
- Can I use this for workshops and learning?
  - Yes. The Free Tier is great for labs and training.
- What happens after 12 months?
  - The 12-month offers end. Always Free offers remain (within limits). Any usage beyond Free limits is billed at standard rates.

---

Need help? Ask in the workshop chat or check AWS Support docs.
