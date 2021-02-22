## Requirements

- PHP >= 7.4
- MySQL >= 8, MariaDB >= 10 or PostgreSQL >= 11

## Steps to activate this project

1. Clone this repository.
1. Run `composer install` to install all dependencies (add `--no-dev` if you're using this in production).
1. Run `cp .env.example .env` to create an .env file based on the distributed `.env.example` file.
1. Update the `.env` file with a new `APP_KEY` and the connection details for the database.
1. Run `php artisan migrate` to create the database schema.