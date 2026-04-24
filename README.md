# E-Commerce REST API System

Backend e-commerce application built with **Laravel** and **MySQL** that provides RESTful APIs for authentication, product management, shopping cart, and order processing.

## Features

* User registration and login
* Token-based authentication using Laravel Sanctum
* Product CRUD (Create, Read, Update, Delete)
* Category management
* Shopping cart system
* Checkout and order management
* Input validation and error handling
* JSON API responses
* Postman API testing collection

## Tech Stack

* Laravel
* PHP
* MySQL
* Laravel Sanctum
* Postman
* Git & GitHub

## API Endpoints

### Authentication

```http
POST /api/register
POST /api/login
POST /api/logout
```

### Products

```http
GET /api/products
GET /api/products/{id}
POST /api/products
PUT /api/products/{id}
DELETE /api/products/{id}
```

### Cart & Orders

```http
GET /api/cart
POST /api/cart
POST /api/checkout
GET /api/orders
```

## Installation

```bash
git clone <repo-url>
cd ecommerce-project
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

## Project Purpose

This project was developed as a portfolio project to demonstrate backend development skills, including REST API design, authentication, database management, and Laravel best practices.

## Author

Dimas Ramadhan

