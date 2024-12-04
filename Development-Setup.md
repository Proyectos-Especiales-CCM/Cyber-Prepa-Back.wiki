# Index

1. [Requirements](#requirements)
2. [After cloning the repository](#after-cloning-the-repository)
   - [Linux and MacOS](#linux-and-macos)
   - [Windows](#windows)

# Requirements

- Python 3
  - django
  - python-dotenv
  - djangorestframework
  - djangorestframework-simplejwt
  - django-cors-headers
  - drf-spectacular
  - Pillow
  - channels
  - daphne
  - supabase
  - pylint-django

By default if the project is run with the `DEBUG` environment variable set to `True` the project will use an SQLite database, the in-memory cache, and a mocked Supabase client. **Otherwise**, the project will use a PostgreSQL database, the Redis cache, and the real Supabase client.

# After cloning the repository

## Linux and MacOS

### 1. **Optional** Create a virtual environment to isolate the project dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install the project dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate the `.env` file variables

**Sample minimalistic .env file**:

Copy the following content to a `.env` file in the root of the project in case you want to quickly setup the project.

```dotenv
DEBUG=True
CORS_ALLOWED_ORIGINS=http://localhost,http://localhost:5173,http://127.0.0.1
ALLOWED_HOSTS=localhost,127.0.0.1
FRONTEND_URL=http://localhost:5173
SUPABASE_URL=https://projecturl.supabase.co
SUPABASE_KEY=supabaseserviceapikey
```

**Advanced configuration**:

A secret key is required to hash the data, in case you don't generate one, the project will use an insecure key by default. But it is not recommended to use it in production.

```bash
# This generates a secret key and prints it to the console
python3 -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())'
```

Then add the generated key to the environment (.env file) variables as `SECRET_KEY`
Example:
SECRET_KEY=2hb40lab4)zqt0zwt=m_q^q&m11ku)9*ky0)-6hkh3@4*uuwzm

```bash
# To automatically create the .env file and add the generated key to it
echo "SECRET_KEY=$(python3 -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())')" > .env
```

:bangbang: **Important** :bangbang: When developing, it is recommended to set the `DEBUG` environment variable to `True` to use the SQLite database, the in-memory cache, and the mocked Supabase client.

```dotenv
DEBUG=True
```

**Finally**, copy any required environment variables from the `.env.sample` file to the `.env` file.

The variables that you may need to set are:

```dotenv
CORS_ALLOWED_ORIGINS=http://localhost,http://localhost:5173,http://127.0.0.1
ALLOWED_HOSTS=localhost,127.0.0.1
FRONTEND_URL=http://localhost:5173
SUPABASE_URL=https://projecturl.supabase.co
SUPABASE_KEY=supabaseserviceapikey
```

### 4. Run migrations and create a superuser

Create the database schema by running the migrations:

```bash
python3 manage.py migrate
python3 manage.py checksuperuserexists
```

The checksuperuserexists command will check if a superuser exists, if not, it will create one with the following credentials: `admin@example.com` and `admin`.

### 5. Run the project

```bash
python3 manage.py runserver
```

## Windows

### 1. **Optional** Create a virtual environment to isolate the project dependencies with PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\activate
```

### 2. Install the project dependencies at the python environment

```powershell
pip install -r requirements.txt
```

### 3. Generate the `.env` file variables to run the project

**Sample minimalistic .env file**:

Copy the following content to a `.env` file in the root of the project in case you want to quickly setup the project.

```dotenv
DEBUG=True
CORS_ALLOWED_ORIGINS=http://localhost,http://localhost:5173,http://127.0.0.1
ALLOWED_HOSTS=localhost,
FRONTEND_URL=http://localhost:5173
SUPABASE_URL=https://projecturl.supabase.co
SUPABASE_KEY=supabaseserviceapikey
```

**Advanced configuration**:

A secret key is required to hash the data, in case you don't generate one, the project will use an insecure key by default. But it is not recommended to use it in production.

```powershell
# This generates a secret key and prints it to the console
py -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Then add the generated key to the environment (.env file) variables as `SECRET_KEY`
Example:
SECRET_KEY=2hb40lab4)zqt0zwt=m_q^q&m11ku)9*ky0)-6hkh3@4*uuwzm

```powershell
# To automatically create the .env file and add the generated key to it
"SECRET_KEY=$(py -c 'from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())')" | Out-File -FilePath .env -Append
```

:bangbang: **Important** :bangbang: When developing, it is recommended to set the `DEBUG` environment variable to `True` to use the SQLite database, the in-memory cache, and the mocked Supabase client.

```dotenv
DEBUG=True
```

**Finally**, copy any required environment variables from the `.env.sample` file to the `.env` file.

The variables that you may need to set are:

```dotenv
CORS_ALLOWED_ORIGINS=http://localhost,http://localhost:5173,http://127.0.0.1
ALLOWED_HOSTS=localhost,
FRONTEND_URL=http://localhost:5173
SUPABASE_URL=https://projecturl.supabase.co
SUPABASE_KEY=supabaseserviceapikey
```

### 4. Create database and superuser

Create the database schema by running the migrations:

```powershell
py manage.py migrate
py manage.py checksuperuserexists
```

The checksuperuserexists command will check if a superuser exists, if not, it will create one with the following credentials: `admin@example.com` and `admin`.

### 5. Run the development server

```powershell
py manage.py runserver
```
