1. Create Python virtual environment

   ```
   python -m venv .venv
   ```

2. Activate Environment

   ```
   source .venv/bin/activate
   ```

3. Install poetry

   ```
   pip install poetry
   ```

4. Restore the environment from the lock file

   ```
   poetry install
   ```

5. Create `.env` file to store the secrets safely

   ```
   # Django Secret Key
   SECRET_KEY = ''
   # Replace with your SendGrid username
   EMAIL_HOST_USER = ''
   # Replace with your SendGrid API key
   EMAIL_HOST_PASSWORD = ''
   # Replace with your email address
   DEFAULT_FROM_EMAIL = ''
   ```

6. Run tests

   ```
   python ...
   ```