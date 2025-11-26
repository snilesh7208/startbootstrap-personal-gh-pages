# Contact Form Verification Walkthrough

## Changes Made
1.  **Backend Setup**:
    -   Created `package.json` and installed `nodemailer`.
    -   Created `netlify.toml` to configure Netlify Functions.
    -   Created `netlify/functions/send-email.js` to handle email sending via SMTP.
2.  **Frontend Setup**:
    -   Modified `contact.html` to remove SB Forms dependency.
    -   Added custom JavaScript to submit the form data to the Netlify Function.

## Verification Steps

### 1. Local Verification (Optional, requires Netlify CLI)
If you have `netlify-cli` installed globally, you can test this locally:
1.  Create a `.env` file in the root directory with your credentials:
    ```env
    SMTP_HOST=smtp.gmail.com
    SMTP_PORT=465
    SMTP_USER=salescanservices@gmail.com
    SMTP_PASS=your_app_password
    TO_EMAIL=salescanservices@gmail.com
    ```
2.  Run `netlify dev`.
3.  Open the local URL (usually `http://localhost:8888`).
4.  Submit the contact form.
5.  Check your email.

### 2. Deployment Verification (Recommended)
1.  Push these changes to your GitHub repository.
2.  Go to your Netlify Dashboard.
3.  Navigate to **Site Settings > Build & deploy > Environment variables**.
4.  Add the following variables:
    -   `SMTP_HOST`: `smtp.gmail.com`
    -   `SMTP_PORT`: `465`
    -   `SMTP_USER`: `salescanservices@gmail.com`
    -   `SMTP_PASS`: [Your Gmail App Password](https://support.google.com/accounts/answer/185833)
    -   `TO_EMAIL`: `salescanservices@gmail.com`
5.  Trigger a new deployment (if it doesn't happen automatically).
6.  Visit your live site and submit the contact form.
7.  Check your email inbox (and spam folder) for the message.

> [!NOTE]
> If you see an error, check the **Function Logs** in the Netlify Dashboard for more details.
