# Linux Deployment Guide

Recommended distribution: `Ubuntu latest LTS`

## Requirements

1. Python 3
2. Docker
3. PostgreSQL
4. Nginx *For port forwarding*

## Installation Scripts

1. Install Python 3

    ```bash
    sudo apt-get update
    sudo apt-get install python3
    ```

2. Install python3 venv and create a virtual environment

    ```bash
    sudo apt-get install python3-venv
    python3 -m venv venv
    source venv/bin/activate
    ```

3. Install dependencies

    ```bash
    pip install -r requirements.txt
    ```

4. Install Docker

    ```bash
    # Proximamente como instalar Docker
    ```

5. Install PostgreSQL

    ```bash
    sudo apt-get install postgresql
    ```

6. Setup PostgreSQL

    :bangbang: **Warning:** :bangbang: The following commands will create a new database and user with full access to the database. This may be a security risk. :exclamation: Remember to change the password and username to something safer. :exclamation:

    ```sql
    CREATE DATABASE cyberprepa;
    \c cyberprepa
    CREATE USER cyberprepadbuser WITH PASSWORD 'cyberprepadbuserpassword';
    GRANT ALL PRIVILEGES ON DATABASE cyberprepa TO cyberprepadbuser;
    GRANT ALL PRIVILEGES ON SCHEMA public TO cyberprepadbuser;
    ```

    You might as well configure postgresql to accept connections from the docker subnet in the `pg_hba.conf` file:

    ```bash
    sudo nano /etc/postgresql/16/main/pg_hba.conf
    ```

    Add the following line:

    ```bash
    host    all             all             172.17.0.0/16          md5
    ```

    :heavy_exclamation_mark: You may change the `16` directory to your available postgresql version installed. :heavy_exclamation_mark:

    Change the configuration on `postgresql.conf`

    ```bash
    sudo nano /etc/postgresql/16/main/postgresql.conf
    ```

    Uncomment the line and change its value.

    ```bash
    listen_addresses = '*'
    ```

    Then restart the service

    ```bash
    sudo systemctl restart postgresql
    ```

    :heavy_exclamation_mark: You may change the `16` directory to your available postgresql version installed. :heavy_exclamation_mark:

7. Run the Django migrations and create a superuser

    ```bash
    python3 manage.py migrate
    python3 manage.py checksuperuserexists
    ```

8. Install Nginx

    ```bash
    sudo apt-get install nginx
    ```

9. Setup Nginx

    ```bash
    # Proximamente como configurar Nginx
    ```

10. Run the docker container in detached mode

    ```bash
    docker-compose up -d
    ```

11. Verify health status via an external request

    **Linux Bash**

    ```bash
    curl http://your-server-ip/health-check/
    ```

    **Windows PowerShell**

    ```powershell
    Invoke-WebRequest -Uri http://your-server-ip/health-check/
    ```
