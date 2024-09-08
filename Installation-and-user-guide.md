Welcome to the Interactive-storytelling wiki!
# Installation Instructions
Clone the repository:

# Install dependencies:
`composer install`
`npm install`

# Set up the environment:
Copy .env.example to .env:
`cp .env.example .env`

# Generate the application key:
`php artisan key:generate`

# Database setup:

Set up your database in the .env file.

Run migrations and seed the database:

`php artisan migrate --seed`

Seeder includes:
Author: author@example.com, password: 123456
User: user@example.com, password: password (Or Register)

# Build front-end assets:
`npm run build`

# Serve the application:
`php artisan serve`
