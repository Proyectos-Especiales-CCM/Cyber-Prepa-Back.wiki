# Database Changes and Migrations Guide

Modifying the database schema after the initial creation is a task that may be required when developing new features or fixing bugs. This guide will help you understand how to make changes to the database schema and how to apply those changes to the database maintaining the data integrity.

:bangbang: **Important**: Before making any changes to the database schema, make sure to create a backup of the database to avoid data loss. :bangbang:

## 1. What are migrations?

Migrations are a way to make changes to the database schema without losing the data that is already stored in the database. Migrations are a set of files that describe the changes that need to be made to the database schema. These files are written in a way that allows the database management system to apply the changes in a safe and consistent way.

Migrations are managed by Django itself, and they are stored in the `migrations` directory of each app, this files as mentioned before are written in Python and are used to describe the changes made to the database schema. By **default**, Django creates a migration file for each app when the app is created, this file is called `0001_initial.py` and it contains the initial schema.

## 2. How to create a migration after modifying the models?

After modifying the models of an app, you need to create a migration file that describes the changes that need to be made to the database schema. To create a migration file, you need to run the following command:

```bash
python manage.py makemigrations
```

This will create a migration file in the `migrations` directory of the app that contains the changes made to the models. The migration file will have a name that follows the pattern `000X_name.py`, where `X` is a number that is incremented for each migration file and `name` is a descriptive name of the changes made to the models.

## 3. How to apply the migrations to the database?

After creating the migration file, you need to apply the changes to the database. To apply the migrations, you need to run the following command:

```bash
python manage.py migrate
```

This will apply the changes described in the migration files to the database. Django will keep track of the migrations that have been applied to the database, so you don't need to worry about applying the same migration twice. In such case you will be prompted with a message that the migration is already applied.
