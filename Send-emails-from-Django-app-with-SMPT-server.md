# Password Reset Functionality

Our application provides a password reset feature that allows users to reset their passwords using their registered email address. Upon initiating the password reset process, users will receive an email containing a unique reset link. We utilize the [SendGrid](https://sendgrid.com/) SMTP Server to send these emails reliably.

# Configuration

To configure Django to use SendGrid as the SMTP server, you need to follow these steps:

1. Sign up for a SendGrid account at https://sendgrid.com/ if you haven't already.

2. Install the `sendgrid` package for Python using pip:

   ```
   pip install sendgrid
   ```

3. Add the following SendGrid-specific configuration settings to `settings.py`:

   ```
   EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
   EMAIL_HOST = 'smtp.sendgrid.net'
   EMAIL_PORT = 587
   EMAIL_USE_TLS = True
   EMAIL_HOST_USER = str(os.getenv('EMAIL_HOST_USER'))
   EMAIL_HOST_PASSWORD = str(os.getenv('EMAIL_HOST_PASSWORD'))
   DEFAULT_FROM_EMAIL = str(os.getenv('DEFAULT_FROM_EMAIL'))
   ```

4. Put secrets into `.env`:

   ```
   # Replace with your SendGrid username
   EMAIL_HOST_USER = 'your-sendgrid-username'
   # Replace with your SendGrid API key
   EMAIL_HOST_PASSWORD = 'your-sendgrid-password'
   # Replace with your email address
   DEFAULT_FROM_EMAIL = 'your-email@example.com'
   ```

   Replace `'your-sendgrid-username'` and `'your-sendgrid-password'` with your SendGrid API key.
   
   You can obtain your API key from the SendGrid dashboard.
   
   Note that SendGrid also allows using your SendGrid username and password as authentication credentials instead of the API key.

   Set `'your-email@example.com'` to the email address you want to use as the default sender address.

5. Save the changes to the `settings.py` file.

With these settings, Django will use the SendGrid SMTP server to send emails.

Remember to test the email functionality to ensure that emails are being sent correctly. You can use Django's email sending functions, such as `send_mail()`, to test the SendGrid configuration.