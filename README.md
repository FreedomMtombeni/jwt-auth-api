# 🔐 JWT Authentication API

A simple authentication system built with Node.js, Express, and JSON Web Tokens (JWT) demonstrating access tokens and refresh tokens.

---

## 🚀 Features

* User login with JWT
* Access token (short-lived)
* Refresh token (long-lived)
* Token refresh endpoint
* Logout (invalidate refresh token)
* Protected routes (middleware ready)

---

## 🛠 Tech Stack

* Node.js
* Express.js
* JSON Web Token (jsonwebtoken)
* dotenv

---

## 📁 Project Structure

```
project/
│
├── server.js
├── .env
├── package.json
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```
git clone https://github.com/YOUR-USERNAME/jwt-auth-api.git
cd jwt-auth-api
```

---

### 2. Install dependencies

```
npm install
```

---

### 3. Create `.env` file

```
ACCESS_TOKEN_SECRET=your_access_secret
REFRESH_TOKEN_SECRET=your_refresh_secret
```

---

### 4. Run the server

```
npm run devStart2
```

Server runs on:

```
http://localhost:4000
```

---

## 📡 API Endpoints

### 🔐 Login

```
POST /login
```

Body:

```json
{
  "username": "Kyle"
}
```

Response:

```json
{
  "accessToken": "...",
  "refreshToken": "..."
}
```

---

### 🔄 Refresh Token

```
POST /token
```

Body:

```json
{
  "token": "refreshToken"
}
```

Response:

```json
{
  "accessToken": "newAccessToken"
}
```

---

### 🚪 Logout

```
DELETE /logout
```

Body:

```json
{
  "token": "refreshToken"
}
```

Response:

```
204 No Content
```

---

## 🧪 Testing

Use Thunder Client or Postman:

1. Login → get tokens
2. Wait for access token to expire
3. Use refresh token to get new access token
4. Logout to invalidate refresh token

---

## 🔐 How It Works

* Access tokens are short-lived (15s)
* Refresh tokens are stored on the server
* When access token expires, refresh token is used to generate a new one
* Logout removes refresh token from storage

---

## ⚠️ Note

This is a learning/demo project:

* Refresh tokens are stored in memory (not database)
* No password authentication implemented

---

## 👨‍💻 Author

Freedom F Mtombeni