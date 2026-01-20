# Basic Login System API

## Overview

This project is a basic authentication API built with Node.js, Express, and MongoDB. It provides core functionality for user registration and login using hashed passwords and JSON Web Tokens (JWT).

## Features

- User registration with password hashing
- Secure login with credential validation
- JWT generation for authenticated users
- MongoDB persistence using Mongoose

## Technologies Used

- Node.js
- Express
- MongoDB & Mongoose
- bcrypt
- jsonwebtoken
- dotenv

## Setup Instructions

1. Clone the repository
2. Install dependencies:

## Npm install

1. Create a `.env` file with:

PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key

1. Start the server:

Node server.js

## API Endpoints

### Register User

`POST /api/users/register`

### Login User

`POST /api/users/login`

## Resources Used

- Express Documentation
- Mongoose Documentation
- MongoDB Atlas Docs
- bcrypt npm documentation
- JSON Web Token (JWT) documentation
