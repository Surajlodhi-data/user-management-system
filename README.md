# user-management-system

A Streamlit and MySQL demo for creating and managing user accounts. It uses a local database and stores password hashes rather than plain-text passwords.

## Key features
- Sign up and sign in with password validation and bcrypt hashing.
- Update a username or password, delete the current account, and sign out.
- Keep database credentials in a local `.env` file that Git ignores.

## Files
- `app.py`: Streamlit screens and session state
- `auth.py`: account actions and password hashing
- `db.py`: MySQL connection and table setup

## Run locally
1. Create a MySQL database named `user_management`. Use a dedicated local database user with access to that database.
2. Copy `.env.example` to `.env` and add your local MySQL username and password. Do not commit `.env`.
3. In the project folder, run:

   ```bash
   python -m pip install -r requirements.txt
   python -m streamlit run app.py
   ```

The app creates the `users` table on first launch. This is a local learning project, not a production authentication service.
