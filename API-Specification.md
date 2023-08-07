- [1. Register](#1-register)
- [2. Login](#2-login)
- [3. Get me](#3-get-me)
- [4. Refresh token](#4-refresh-token)
- [5. Logout](#5-logout)
- [6. Confirm email](#6-confirm-email)
- [7. Resend verification token](#7-resend-verification-token)
- [8. Forgot password](#8-forgot-password)
- [9. Reset password](#9-reset-password)
- [10. Oauth login](#10-oauth-login)
- [11. Edit profile](#11-edit-profile)
- [12. Change password](#12-change-password)
- [13. Get all quizzes](#13-get-all-quizzes)
- [14. Discovery](#14-discovery)
- [15. Get information of Quizzes](#15-get-information-of-quizzes)
- [16. Filter category](#16-filter-category)
- [17. Get all question of Quiz](#17-get-all-question-of-quiz)
- [18. Get question](#18-get-question)
- [19. Get quiz to play game](#19-get-quiz-to-play-game)
- [20. Play game](#20-play-game)
- [21. Submit quiz after playing game](#21-submit-quiz-after-playing-game)
- [22. End game after play game](#22-end-game-after-play-game)
- [23. Create a new question](#23-create-a-new-question)
- [24. Update a question](#24-update-a-question)
- [25. Delete a question](#25-delete-a-question)
- [26. Create a quiz](#26-create-a-quiz)
- [27. Update a quiz](#27-update-a-quiz)
- [28. Delete a quiz](#28-delete-a-quiz)
- [29. Lastest history of all quizzes](#29-lastest-history-of-all-quizzes)
- [30. Detail history of a quiz](#30-detail-history-of-a-quiz)


## API Specification <!-- omit in toc -->
[Postman API documentation](https://documenter.getpostman.com/view/19212893/2s93zFYf5W)

### 1. Register

```
POST /api/auth/register
```

Description: Register a new user with email, username, and password and send verification link to email registered.

Request body:

```
{
    "displayName": "Ngo Gia Phong",
    "email": "phong.ngo123@hcmut.edu.vn",
    "password": "12345678",
    "confirmPassword": "12345678"
}
```

Request body constraints:

| Field           | Type   | Constraints                              |
| --------------- | ------ | ---------------------------------------- |
| email           | string | Must be email format                     |
| password        | string | Must be between 8 and 20 characters long |
| confirmPassword | string | Must be between 8 and 20 characters long |
| displayName     | string | Must be between 3 and 20 characters long |

Optional query parameters: None

Response body:

```
{
    "statusCode": 201,
    "message": "Registered successfully, please check verification link in your email",
    "data": null
}
```

Response codes:
| Status Code | Message | Description |
| ------------- | ------------------------------------------------ | ---------------------------------------------- |
| 201 | Registered successfully, please check verification link in your email | Register successfully, sent verification link to registered email |
400 | Validation failed | Validate request body with constraints and throw errors if any |
400 | Password do not match confirm password | Password and confirm password don't match |
400 | User with this email already exists, please confirm your email | User with this email already exists and account is not activated |
400 | User with this email already exists, please login | User with this email already exists and account is activated |

### 2. Login

```
POST /api/auth/login
```

Description: Login with email and password

Request body:

```
{
    "email" : "phong.ngo123@hcmut.edu.vn",
    "password": "12345678"
}
```

Request body constraints:

| Field    | Type   | Constraints                              |
| -------- | ------ | ---------------------------------------- |
| email    | string | Must be email format                     |
| password | string | Must be between 8 and 20 characters long |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "User logged in successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE1MjYsImV4cCI6MTY4ODY1MTUzNn0.CfsH4jyZ84qr39YJoBjAYvjOqOyNxqQUPEn7weQrW80",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE1MjYsImV4cCI6MTY4ODczNzkyNn0.OFZu2r3WQqaH8CTAaR9SZJxpg2yGHz7vzOSyfresoo0",
        "user": {
            "id": "cljqvk08e0000sbl0ihp8i83l",
            "email": "ngogiaphong321@gmail.com",
            "displayName": "Ngo Gia Phong",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                                                  | Description                                                          |
| ----------- | -------------------------------------------------------- | -------------------------------------------------------------------- |
| 200         | User logged in successfully                              | Login successfully, return access token, refresh token and user info |
| 400         | Validation failed                                        | Validate request body with constraints and throw errors if any   |
| 400         | Your account is not activated, please confirm your email | User with this email already exists and account is not activated     |
| 400         | Invalid credentials                                      | Invalid email or password                                            |

### 3. Get me

```
GET /api/auth/me
```

Description: Get user info

Headers : 
```
Authorization: Bearer token
```

Request body: None

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "User retrieved successfully",
    "data": {
        "email": "ngogiaphong321@gmail.com",
        "id": "cljqvk08e0000sbl0ihp8i83l",
        "role": "user",
        "displayName": "Ngo Gia Phong",
        "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
        "status": 1,
        "iat": 1688651526,
        "exp": 1688651536
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | User retrieved successfully | Get user info successfully |
| 401         | Unauthorized                | Access token is expired    |
| 401         | Unauthorized                | Invalid token is sent           |
| 401         | Unauthorized                | No token is sent           |

### 4. Refresh token

```
POST /api/auth/refresh
```

Description: Refresh access token with refresh token

Request body :

```
{
    "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTIwMzMsImV4cCI6MTY4ODczODQzM30.GVJ6zjHboMBeicJUgvX86bbt43fmi15kkVKKsNv8bW8"
}
```

Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| refreshToken | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 201,
    "message": "Tokens refreshed successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE2MzEsImV4cCI6MTY4ODY1MTY0MX0.7_N_AWEAobeoLcu3uG2E2rXZR2la8_TkvmEvYAMBawc",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMzIxQGdtYWlsLmNvbSIsImlkIjoiY2xqcXZrMDhlMDAwMHNibDBpaHA4aTgzbCIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTE2MzEsImV4cCI6MTY4ODczODAzMX0.sgWLjE7sUce5_0dakY7oWs0-SXFMjFv_FPdn8GdsPCM"
    }
}
```

Response codes:

| Status Code | Message                       | Description                                                        |
| ----------- | ----------------------------- | ------------------------------------------------------------------ |
| 201         | Tokens refreshed successfully | Refresh token successfully                                         |
| 400         | Validation failed             | Validate request body with constraints and throw errors if any |
| 400         | Invalid token                 | Refresh token is invalid                                           |

### 5. Logout

```
POST /api/auth/logout
```

Description: User logout

Headers : 
```
Authorization: Bearer token
```
Request body: None

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "User logged out successfully",
    "data": {
        "accessToken": "",
        "refreshToken": ""
    }
}
```

Response codes:

| Status Code | Message                      | Description             |
| ----------- | ---------------------------- | ----------------------- |
| 200         | User logged out successfully | Logout successfully     |
| 400         | Token is expired                 | Access token is expired |
| 401         | Unauthorized                 | No token is sent        |

### 6. Confirm email

```
POST /api/auth/confirm
```

Description: Confirm email with verification token

Request body :

```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJjbGpyN2ExdTQwMDAwc2JudWZmYWtmcHpzIiwiaWF0IjoxNjg4NjUyMDE5LCJleHAiOjE2ODg2NTIwMzl9.1LtJvtcZPbHzsPffDbcGz66pf3cjGz98WCM9IvkLw08"
}
```

Request body constraints:

| Field | Type   | Constraints       |
| ----- | ------ | ----------------- |
| token | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Verify account successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTIwMzMsImV4cCI6MTY4ODY1MjA0M30.fXesrkZc8wTTVG8K0jFNw9USICbib9MZZDxTYoyNYHc",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTIwMzMsImV4cCI6MTY4ODczODQzM30.GVJ6zjHboMBeicJUgvX86bbt43fmi15kkVKKsNv8bW8",
        "user": {
            "id": "cljr7a1u40000sbnuffakfpzs",
            "email": "ngogiaphong123@gmail.com",
            "displayName": "Ngo Gia Phong",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message           | Description                                                        |
| ----------- | ----------------- | ------------------------------------------------------------------ |
| 200         | Verify account    | Verify account successfully                                        |
| 400         | Validation failed | Validate request body with constraints and throw errors if any |
| 400         | Invalid token     | Token is invalid                                                   |
| 400         | Token expired     | Token is expired                                                   |

### 7. Resend verification token

```
POST /api/auth/resend-confirmation
```

Description: Resend verification token to email registered

Request body :

```
{
    "email" : "ngogiaphong13@gmail.com"
}
```

Request body constraints:

| Field | Type   | Constraints       |
| ----- | ------ | ----------------- |
| email | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Verification link sent successfully",
    "data": null
}
```

Response codes:

| Status Code | Message                             | Description                                                        |
| ----------- | ----------------------------------- | ------------------------------------------------------------------ |
| 200         | Verification link sent              | Verification link sent successfully                                |
| 400         | Validation failed                   | Validate request body with constraints and throw errors if any |
| 400         | User with this email does not exist | User with this email not found                                     |
| 400         | Email already confirmed             | User with this email already exists and account is activated       |

### 8. Forgot password

```
POST /api/auth/forgot-password
```

Description: Send reset password link to email registered

Request body :

```
{
    "email": "ngogiaphon23@gmail.com"
}
```

Request body constraints:

| Field | Type   | Constraints       |
| ----- | ------ | ----------------- |
| email | string | Must be not empty |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Reset password link sent successfully",
    "data": null
}
```

Response codes:

| Status Code | Message                                               | Description                                                        |
| ----------- | ----------------------------------------------------- | ------------------------------------------------------------------ |
| 200         | Reset password link sent                              | Reset password link sent successfully                              |
| 400         | Validation failed                                     | Validate request body with constraints and throw errors if any |
| 400         | User with this email does not exist                   | User with this email not found                                     |
| 400         | Your account is not active, please confirm your email | User with this email already exists and account is not activated   |

### 9. Reset password

```
POST /api/auth/reset-password
```

Description: Reset password with reset password token

Request body :

```
{
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWQiOiJjbGpyN2ExdTQwMDAwc2JudWZmYWtmcHpzIiwiaWF0IjoxNjg4NjUyNzA4LCJleHAiOjE2ODg2NTI3Mjh9.hfUnu2aZIQxuje8vSs-QdPd6fZdZjlX0iA3qjRQgQj0",
    "password":"12345789",
    "confirmPassword":"123456789"
}
```

Request body constraints:

| Field           | Type   | Constraints                              |
| --------------- | ------ | ---------------------------------------- |
| token           | string | Must be not empty                        |
| password        | string | Must be between 8 and 20 characters long |
| confirmPassword | string | Must be between 8 and 20 characters long |

Optional query parameters: None

Response body :

```
{
    "statusCode": 200,
    "message": "Password reset successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTI2OTAsImV4cCI6MTY4ODY1MjcwMH0.HzXAg2aMLQKuupwiS8hMkbBaNJtBHjqnqRywRbDkZZw",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6Im5nb2dpYXBob25nMTIzQGdtYWlsLmNvbSIsImlkIjoiY2xqcjdhMXU0MDAwMHNibnVmZmFrZnB6cyIsInJvbGUiOiJ1c2VyIiwiZGlzcGxheU5hbWUiOiJOZ28gR2lhIFBob25nIiwiYXZhdGFyIjoiaHR0cHM6Ly9jZG4uZGlzY29yZGFwcC5jb20vYXR0YWNobWVudHMvMTEyNjMyMTM3NTMzMDY5NzI3OC8xMTI2MzM3ODc3MjQwOTcxMzA0L2tpc3NwbmctbmluamEtY29tcHV0ZXItaWNvbnMtYXZhdGFyLXNhbXVyYWktYW5nbGUtNWI0NzkwZjZjMzk4OTEucG5nIiwic3RhdHVzIjoxLCJpYXQiOjE2ODg2NTI2OTAsImV4cCI6MTY4ODczOTA5MH0.vQjJSS3DJh1s9w8Se7gALSDxe6RiLFl30KUBPerD0dM",
        "user": {
            "id": "cljr7a1u40000sbnuffakfpzs",
            "email": "ngogiaphong123@gmail.com",
            "displayName": "Ngo Gia Phong",
            "avatar": "https://cdn.discordapp.com/attachments/1126321375330697278/1126337877240971304/kisspng-ninja-computer-icons-avatar-samurai-angle-5b4790f6c39891.png",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                                | Description                                                        |
| ----------- | -------------------------------------- | ------------------------------------------------------------------ |
| 200         | Password reset successfully            | Password reset successfully                                        |
| 400         | Validation failed                      | Validate request body with constraints and throw errors if any |
| 400         | Invalid token                          | Token is invalid                                                   |
| 400         | Password do not match confirm password | Password and confirm password don't match                          |
| 400         | Token expired     | Token is expired                                                   |

### 10. Oauth login

```
POST /api/auth/oauth
```

Description: Login with Google, Facebook, Github account

Request body : 
```
{
    "authId": "hYntwulhEWcNvUtPgxqGv4mYyQ53",
    "email": "dok2308@gmail.com",
    "displayName": "Phạm Quốc Cường",
    "avatar": "https://avatars.githubusercontent.com/u/44998768?v=4",
    "loginFrom": "github.com"
}
```

Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| authId       | string | Must be not empty |
| email        | string | Must be not empty |
| displayName  | string | Must be not empty |
| avatar       | string | Must be not empty |
| loginFrom    | string | Must be not empty |

Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "User logged in successfully",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImRvazIzMDhAZ21haWwuY29tIiwiaWQiOiJjbGp1c2k1OHkwMDAwazY5emt3Yndyazl5Iiwicm9sZSI6InVzZXIiLCJkaXNwbGF5TmFtZSI6IlBo4bqhbSBRdeG7kWMgQ8aw4budbmciLCJhdmF0YXIiOiJodHRwczovL2F2YXRhcnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tL3UvNDQ5OTg3Njg_dj00Iiwic3RhdHVzIjoxLCJpYXQiOjE2ODg5MDU5MzQsImV4cCI6MTY4ODkwNTk0NH0.Aq6JtCxAvyRF3BVThdtpdA7CUbCjmY_3yuzJFVpTpHI",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImRvazIzMDhAZ21haWwuY29tIiwiaWQiOiJjbGp1c2k1OHkwMDAwazY5emt3Yndyazl5Iiwicm9sZSI6InVzZXIiLCJkaXNwbGF5TmFtZSI6IlBo4bqhbSBRdeG7kWMgQ8aw4budbmciLCJhdmF0YXIiOiJodHRwczovL2F2YXRhcnMuZ2l0aHVidXNlcmNvbnRlbnQuY29tL3UvNDQ5OTg3Njg_dj00Iiwic3RhdHVzIjoxLCJpYXQiOjE2ODg5MDU5MzQsImV4cCI6MTY4ODk5MjMzNH0.w0Gz9QEGz7VUxNtaGFCmnppN9TGpcGosRWxN0sgAfP8",
        "user": {
            "id": "cljusi58y0000k69zkwbwrk9y",
            "email": "dok2308@gmail.com",
            "displayName": "Phạm Quốc Cường",
            "avatar": "https://avatars.githubusercontent.com/u/44998768?v=4",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | User logged in successfully | Login successfully         |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |

### 11. Edit profile

```
POST /api/users/edit-profile
```

Description: Edit user profile

Request body (Form-data): 
| Key | Value|
| ------------ | ------ |
| displayName       | string |
| avatar        | file |

Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| displayName  | string | Must be not empty |
| avatar       | file | File size must be smaller than 5MB |

Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "Edit profile successfully",
    "data": {
        "user": {
            "id": "cljusi58y0000k69zkwbwrk9y",
            "email": "dok2308@gmail.com",
            "displayName": "Phạm Quốc Cường",
            "avatar": "https://avatars.githubusercontent.com/u/44998768?v=4",
            "role": "user",
            "status": 1
        }
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Edit profile successfully | Edit profile successfully         |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400         | File size too large           | File size must be smaller than 5MB |
| 400         | File type not allowed           | File type must be jpg, jpeg, png |
| 400 | Display name cannot be empty | Display name cannot be empty |

### 12. Change password


```
POST /api/auth/change-password
```

Description: Change password of user

Request body:

```
{
    "oldPassword": "12345678",
    "newPassword":"12345789",
    "confirmPassword":"123456789"
}
```


Request body constraints:

| Field        | Type   | Constraints       |
| ------------ | ------ | ----------------- |
| oldPassword  | string | Must be not empty |
| newPassword  | string | Must be not empty |
| confirmPassword  | string | Must be not empty |

Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "Password changed successfully"
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Password changed successfully | Password changed successfully         |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400         | Old password is incorrect           | Old password is incorrect |
| 400         | New password and confirm password are not the same           | New password and confirm password are not the same |
| 400         | Old password, new password or confirm password cannot be empty           | Old password, new password or confirm password cannot be empty |

### 13. Get all quizzes

```
GET /api/quizzes/all-quizzes
```
Headers : 
```
Authorization: Bearer token
```
Description: Get all quizzes of user

Optional query parameters:
```
{
    "page": number,
    "sortBy": number
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Get Quizzes successfully",
    "data": [
        {
            "user": {
                "displayName": "Ngo Gia Phong"
            },
            "title": "TFT Hero",
            "description": "TFT Hero test",
            "image": "https://img.freepik.com/premium-vector/math-icon-with-formular-tools_1639-26099.jpg",
            "numberQuestions": 5
        },
        {
            "user": {
                "displayName": "Ngo Gia Phong"
            },
            "title": "Flower Recognition",
            "description": "Flower Recognition",
            "image": "https://upload.wikimedia.org/wikipedia/en/f/f7/Spies_in_Disguise_Final_Poster.jpeg",
            "numberQuestions": 2
        },
        {
            "user": {
                "displayName": "Ngo Gia Phong"
            },
            "title": "PPL Control Abstraction",
            "description": "PPL Control Abstraction",
            "image": "https://groupgames101.com/wp-content/uploads/2022/06/Summer-trivia-quesitons.jpg",
            "numberQuestions": 2
        },
        {
            "user": {
                "displayName": "Ngo Gia Phong"
            },
            "title": "ANTLR4 knowledge",
            "description": "ANTLR4 knowledge",
            "image": "https://images-cdn.kahoot.it/f138e705-1ddb-4eec-aa0b-609ce51193f8?auto=webp&width=800",
            "numberQuestions": 2
        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get Quizzes successfully | Get Quizzes successfully         |
| 401         | Unauthorized           | Unauthorized |
| 500         | Internal server error           | Internal server error |


### 14. Discovery


```
GET /api/quizzes/discovery
```

Description: Get all Quizzes of Categories

Request body: None


Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "Get discovery successfully"
    "data": [
        {
            "category": "Math",
            "quizzes": [
                {
                    "user": {
                        "displayName": "Ngo Gia Phong"
                    },
                    "title": "TFT Hero",
                    "description": "TFT Hero test",
                    "image": "https://img.freepik.com/premium-vector/math-icon-with-formular-tools_1639-26099.jpg"
                },
                {
                    "user": {
                        "displayName": "Ha Viet Duc"
                    },
                    "title": "20 super hard Math question",
                    "description": "20 super hard Math question with increasing difficulty",
                    "image": "https://img.freepik.com/premium-vector/math-icon-with-formular-tools_1639-26099.jpg"
                }
            ]
        },
        {
            "category": "Science",
            "quizzes": [
                {
                    "user": {
                        "displayName": "Ha Viet Duc"
                    },
                    "title": "Eye Spy Adventures",
                    "description": "How good is your eye? Play these kahoots to find out how well you can remember your Disney and Pixar characters and scenes. Are you ready for the challenge? ",
                    "image": "https://upload.wikimedia.org/wikipedia/en/f/f7/Spies_in_Disguise_Final_Poster.jpeg"
                }
            ]
        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get discovery successfully | Get discovery successfully successfully         |
| 500         | Internal Server Error     | An unexpected error occurred.|



### 15. Get information of Quizzes


```
GET /api/quizzes/info
```

Description: Get information of Quizzes

Request body: None


Optional query parameters: 
```
{
    quizzesId: clk0rluig0002j37o6cgx20ne
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Get info Quizzes successfully",
    "data": {
        "user": {
            "displayName": "Ha Viet Duc"
        },
        "title": "20 super hard Math questions",
        "description": "20 super hard Math questions with increasing difficulty",
        "image": "https://img.freepik.com/premium-vector/math-icon-with-formular-tools_1639-26099.jpg"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get info Quizzes successfully | Get info Quizzes successfully |
| 404         | Quiz not found              | The requested quiz was not found.|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 16. Filter category


```
GET /api/quizzes/filter
```

Description: Get Quizzes of category

Request body: None


Optional query parameters: 
```
{
    "category": Math,
    "page": number,
    "sortBy": number
}

```

Response body :
```
{
    "statusCode": 200,
    "message": "Filter successfully",
    "data": [
        {
            "user": {
                "displayName": "Ha Duc"
            },
            "id": "clk6mg8s40000j3ngpf4b1qu6",
            "title": "20 super hard Math question",
            "description": "20 super hard Math question with increasing difficulty",
            "image": "https://img.freepik.com/premium-vector/math-icon-with-formular-tools_1639-26099.jpg",
            "difficultyLevel": 1,
            "numberQuestions": 10
        },
        {
            "user": {
                "displayName": "Ha Duc"
            },
            "id": "clk6mnb5x0001j3ngvzgfwtqc",
            "title": "TFT Hero",
            "description": "TFT Hero test",
            "image": "https://play-lh.googleusercontent.com/X_QUs14bmj6gTofDhV0SACzXxD88AOWIAMLTexXiOIEcL3DT1Bk_Wb_q2qnlrCfbmXBO",
            "difficultyLevel": 0,
            "numberQuestions": 10
        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Filter successfully | Filter successfully |
| 404         | Not Found Category             | The requested was not found Category|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 17. Get all question of Quiz


```
GET /api/quizzes/all-questions
```

Description: Get all question of Quiz, this quiz is owned by user

Request body: None


Optional query parameters: 
```
{
    quizId: clk6mg8s40000j3ngpf4b1qu6
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Get all questions successfully",
    "data": [
        {
            "id": "clk6mqnhv0007j3ngmyqglehy",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "categoryId": "clk6mopdw0005j3ngsixir2g2",
            "title": "Question 1",
            "options": {
                optionA: "Answer 1";
                optionB: "Answer 2";
                optionC: "Answer 3";
                optionD: "Answer 4";
            },
            "answers":{
                answerA: true;
                answerB: true;
                answerC: false;
                answerD: false;
            },
            "image": null,
            "type": 0,
            "createdAt": "2023-07-17T08:54:44.851Z",
            "updatedAt": "2023-07-18T08:53:16.054Z"
        },
        {
            "id": "clk6ylcsj0000xaz4jnwla3ur",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "categoryId": "clk6mopdw0005j3ngsixir2g2",
            "title": "1+2=",
            "options": {
                optionA: "Answer 1";
                optionB: "Answer 2";
                optionC: "Answer 3";
                optionD: "Answer 4";
            },
            "answers":{
                answerA: true;
                answerB: true;
                answerC: false;
                answerD: false;
            },
            "image": null,
            "type": 0,
            "createdAt": "2023-07-17T14:26:33.090Z",
            "updatedAt": "2023-07-18T09:05:48.082Z"
        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get all questions successfully | Get all questions successfully |
| 400        | Quizzes is not shared         | Quizzes is not shared|
| 400         | Quiz error    | Quiz error.|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 18. Get question


```
GET /api/question/get
```

Description: Get info of question

Request body: None


Optional query parameters: 
```
{
    questionId: clk6mqnhv0007j3ngmyqglehy
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Get Question successfully",
    "data": {
        "id": "clk6mqnhv0007j3ngmyqglehy",
        "userId": "clk6m84z50000j3osf8z67cwc",
        "categoryId": "clk6mopdw0005j3ngsixir2g2",
        "title": "Question 1",
        "options": {
            optionA: "Answer 1";
            optionB: "Answer 2";
            optionC: "Answer 3";
            optionD: "Answer 4";
        },
        "answers":{
            answerA: true;
            answerB: true;
            answerC: false;
            answerD: false;
        },
        "image": null,
        "type": 0,
        "createdAt": "2023-07-17T08:54:44.851Z",
        "updatedAt": "2023-07-18T08:53:16.054Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get Question successfully | Get Question successfully |
| 400        | Error question        | Error question|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 19. Get quiz to play game


```
GET /api/play-game/quiz
```

Description: Get quiz to play game. Return id of quiz

Request body: None


Optional query parameters: 
```
{
    quizId: clk6mg8s40000j3ngpf4b1qu6
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Get quiz to play game successfully",
    "data": [
        {
            "id": "clk6mqnhv0007j3ngmyqglehy",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "categoryId": "clk6mopdw0005j3ngsixir2g2",
            "title": "Question 1",
            "options": {
                optionA: "Answer 1";
                optionB: "Answer 2";
                optionC: "Answer 3";
                optionD: "Answer 4";
            },
            "answers":{
                answerA: true;
                answerB: true;
                answerC: false;
                answerD: false;
            },
            "image": null,
            "type": 0,
            "createdAt": "2023-07-17T08:54:44.851Z",
            "updatedAt": "2023-07-18T08:53:16.054Z"
        },
        {
            "id": "clk6ylcsj0000xaz4jnwla3ur",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "categoryId": "clk6mopdw0005j3ngsixir2g2",
            "title": "1+2=",
            "options": {
                optionA: "Answer 1";
                optionB: "Answer 2";
                optionC: "Answer 3";
                optionD: "Answer 4";
            },
            "answers":{
                answerA: true;
                answerB: true;
                answerC: false;
                answerD: false;
            },
            "image": null,
            "type": 0,
            "createdAt": "2023-07-17T14:26:33.090Z",
            "updatedAt": "2023-07-18T09:05:48.082Z"
        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get quiz to play game successfully | Get quiz to play game successfully |
| 404        | Not found quiz        | Not found quiz|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 20. Play game


```
POST /api/play-game/play
```

Description: When user presses Play game button, post API and response object have id of participant

Request body: None


Optional query parameters: 
```
{
    quizId: clk6mg8s40000j3ngpf4b1qu6
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Play successfully",
    "data": {
        "id": "clk7xg4ii0001j3ho34cqb0w2",
        "userId": "clk6m84z50000j3osf8z67cwc",
        "quizId": "clk6mg8s40000j3ngpf4b1qu6",
        "questions": 10,
        "correct": 0,
        "totalAttempt": 0,
        "point": 0,
        "startedAt": "2023-07-18T06:42:15.642Z",
        "completedAt": null,
        "createdAt": "2023-07-18T06:42:15.642Z",
        "updatedAt": "2023-07-18T06:42:15.642Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Play successfully | Play game successfully |
| 400        | Can not play game       | Can not play game|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 21. Submit quiz after playing game


```
POST /api/play-game/submit
```

Description: Submit quiz after playing game.Body include participantId and list of answerOfUser.

Request body:
```
{
    "participantId": "clk9tkf970001xag44kxndrdr",
    "answerOfUser":[
        {
            "questionId": "clk6mqnhv0007j3ngmyqglehy",
            "givenAnswers": {
                  answerA: true,
                  answerB: false,
                  answerC: false,
                  answerD: false
             },
            "writenAnswer": ""

        },
        {
            "questionId": "clk6ylcsj0000xaz4jnwla3ur",
            "givenAnswers": {
                  answerA: false,
                  answerB: false,
                  answerC: false,
                  answerD: false
             },
            "writenAnswer": "Day la cross"
        },
        
    ]
}
```


Optional query parameters: None

Response body :
```
{
    "statusCode": 200,
    "message": "Submit successfully",
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Submit successfully | Submit successfully |
| 400        | Can not Submit       | Can not Submit|
| 500         | Internal Server Error     | An unexpected error occurred.|


### 22. End game after play game


```
GET /api/play-game/end-game
```

Description: Get result game after user completed game. Return result of this game


Request body: None


Query parameters: 
```
{
    quizId: clk6mg8s40000j3ngpf4b1qu6
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "End game successfully",
    "data": [
        {
            "id": "clk9tkf970001xag44kxndrdr",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "quizId": "clk6mg8s40000j3ngpf4b1qu6",
            "questions": 10,
            "correct": 2,
            "totalAttempt": 0,
            "point": 10,
            "startedAt": "2023-07-19T14:29:10.065Z",
            "completedAt": "2023-07-19T14:29:35.560Z",
            "isSingleMode": true,
            "createdAt": "2023-07-19T14:29:10.075Z",
            "updatedAt": "2023-07-19T14:29:35.570Z",
            "passed": true
        },
        {
            "id": "clk9rxjdf0001xatcl34j0lwi",
            "userId": "clk6m84z50000j3osf8z67cwc",
            "quizId": "clk6mg8s40000j3ngpf4b1qu6",
            "questions": 10,
            "correct": 3,
            "totalAttempt": 0,
            "point": 15,
            "startedAt": "2023-07-19T13:43:22.691Z",
            "completedAt": "2023-07-19T14:25:46.804Z",
            "isSingleMode": true,
            "createdAt": "2023-07-19T13:43:22.703Z",
            "updatedAt": "2023-07-19T14:25:46.809Z",
            "passed": false

        }
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | End game successfully | Get result game successfully |
| 400        | Not found result game        | Not found result game|
| 500         | Internal Server Error     | An unexpected error occurred.|

### 23. Create a new question


```
POST /api/question/create
```

Description: Create a new question for quiz of user

Form body:
| Key | Value| Description |
| ------------ | ------ | ------ |
| categoryId | string | Id of category |
| title | string | Title of question |
| optionA | string | Option A of question |
| optionB | string | Option B of question |
| optionC | string | Option C of question |
| optionD | string | Option D of question |
| answerA | boolean | Answer A of question |
| answerB | boolean | Answer B of question |
| answerC | boolean | Answer C of question |
| answerD | boolean | Answer D of question |
| written | string | Written answer of question |
| image | string | Image of question |
| type | number | Type of question |
| time | number | Time of question |

Query parameters: 
```
{
    quizId : clkhx3hd00001j2ys5y2t1hbe
}
```

Response body :
```
{
    "statusCode": 201,
    "message": "Create Question successfully",
    "data": {
        "id": "clkkghujh0001j2q008c1z9wt",
        "userId": "clk6xxrqx0000k6kffejm2vfy",
        "categoryId": "clk6mopdw0005j3ngsixir2g2",
        "title": "What is the capital of France?",
        "optionA": "Paris",
        "optionB": "London",
        "optionC": "Berlin",
        "optionD": "Rome",
        "answerA": true,
        "answerB": false,
        "answerC": false,
        "answerD": false,
        "written": "",
        "image": "",
        "type": 0,
        "time": 30,
        "createdAt": "2023-07-27T01:08:42.844Z",
        "updatedAt": "2023-07-27T01:08:42.844Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 201         | Create successfully | Create successfully |
| 400        | Quiz ID not found       | Quiz ID not found |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400         | Quiz not found           | Quiz not found in database |
| 400         | Category not found           | Category not found in database |

### 24. Update a question


```
PUT /api/question/update
```

Description: Update a question for quiz of user

Form body:
| Key | Value| Description |
| ------------ | ------ | ------ |
| categoryId | string | Id of category |
| title | string | Title of question |
| optionA | string | Option A of question |
| optionB | string | Option B of question |
| optionC | string | Option C of question |
| optionD | string | Option D of question |
| answerA | boolean | Answer A of question |
| answerB | boolean | Answer B of question |
| answerC | boolean | Answer C of question |
| answerD | boolean | Answer D of question |
| written | string | Written answer of question |
| image | string | Image of question |
| type | number | Type of question |
| time | number | Time of question |

Query parameters: 
```
{
    questionId : clkhx3hd00001j2ys5y2t1hbe
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Update Question successfully",
    "data": {
        "id": "clkiebm3f0001k6hecgi207oh",
        "userId": "clk6m84z50000j3osf8z67cwc",
        "categoryId": "clk6mopdw0005j3ngsixir2g2",
        "title": "What is the capital of France?",
        "optionA": "Paris",
        "optionB": "London",
        "optionC": "Berlin",
        "optionD": "Rome",
        "answerA": true,
        "answerB": false,
        "answerC": false,
        "answerD": false,
        "written": "",
        "image": "",
        "type": 0,
        "time": 30,
        "createdAt": "2023-07-25T14:32:20.378Z",
        "updatedAt": "2023-07-26T01:40:46.111Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Update successfully | Update successfully |
| 400        | Question ID not found       | Question ID not found |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400         | Question not found           | Question not found in database |
| 400         | Category not found           | Category not found in database |
|400| Not allow to update question of other user| Not allow to update question of other user|

### 25. Delete a question
```
DELETE /api/question/delete
```

Description: Delete a question for quiz of user

Request body: None

Query parameters: 
```
{
    questionId : clkhx3hd00001j2ys5y2t1hbe,
    quizId : clkhx3hd00001j2ys5y2t1hbe
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Delete Question successfully"
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Delete successfully | Delete successfully |
| 400        | Question ID not found       | Question ID not found |
| 400         | Quiz ID not found           | Quiz ID not found |
|400| Not allow to delete question of other user| Not allow to delete question of other user|

### 26. Create a quiz
```
POST /api/quizzes/create
```

Description: Create a quiz for user

Request form: 
| Key | Value| Description |
| ------------ | ------ | ------ |
| title       | string | title of quiz |
| point        | number | point of quiz |
| passingPoint        | number | passing point of quiz |
| description        | string | description of quiz (optional) |
| image        | file | thumbnail of quiz (optional) |
| durationMins        | number | duration of quiz (optional) |
| difficultyLevel        | number | difficulty level of quiz (optional) |
| isPublic        | boolean | is public of quiz (optional) |
| isRandom        | boolean | is random of quiz (optional) |
| isRandomOption        | boolean | is random option of quiz (optional) |
| startDate       | datetime | start date of quiz (optional) |
| endDate        | datetime | end date of quiz (optional) |

Query parameters: None

Response body :
```
{
    "statusCode": 201,
    "message": "Create Quiz successfully",
    "data": {
        "id": "clkkgt1fd0001j2r060y1ebbu",
        "userId": "clk6xxrqx0000k6kffejm2vfy",
        "title": "Sample title",
        "numberQuestions": 0,
        "description": "This is a sample quiz description.",
        "image": "https://w7.pngwing.com/pngs/208/686/png-transparent-trivia-quiz-2018-commonwealth-games-entertainment-make-thumbnail.png",
        "durationMins": 30,
        "isRandom": false,
        "isRandomOption": false,
        "attempts": 3,
        "point": 100,
        "passingPoint": 70,
        "passed": true,
        "difficultyLevel": 2,
        "startDate": "2023-07-27T01:17:24.983Z",
        "endDate": "2023-07-27T01:17:24.983Z",
        "isActivated": false,
        "isShared": false,
        "createdAt": "2023-07-27T01:17:24.985Z",
        "updatedAt": "2023-07-27T01:17:24.985Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 201         | Create successfully | Create successfully |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400 | Image size too large | Image size must be smaller than 5MB |

### 27. Update a quiz
```
PUT /api/quizzes/update
```

Description: Update a quiz for user

Request form: 
| Key | Value| Description |
| ------------ | ------ | ------ |
| title       | string | title of quiz |
| point        | number | point of quiz |
| passingPoint        | number | passing point of quiz |
| description        | string | description of quiz (optional) |
| image        | file | thumbnail of quiz (optional) |
| durationMins        | number | duration of quiz (optional) |
| difficultyLevel        | number | difficulty level of quiz (optional) |
| isPublic        | boolean | is public of quiz (optional) |
| isRandom        | boolean | is random of quiz (optional) |
| isRandomOption        | boolean | is random option of quiz (optional) |
| startDate       | datetime | start date of quiz (optional) |
| endDate        | datetime | end date of quiz (optional) |

Query parameters: 
```
{
    quizId : clkhx3hd00001j2ys5y2t1hbe
}
```

Response body :
```
{
    "statusCode": 201,
    "message": "Update Quiz successfully",
    "data": {
        "id": "clkkgt1fd0001j2r060y1ebbu",
        "userId": "clk6xxrqx0000k6kffejm2vfy",
        "title": "Sample title",
        "numberQuestions": 0,
        "description": "This is a sample quiz description.",
        "image": "https://w7.pngwing.com/pngs/208/686/png-transparent-trivia-quiz-2018-commonwealth-games-entertainment-make-thumbnail.png",
        "durationMins": 30,
        "isRandom": false,
        "isRandomOption": false,
        "attempts": 3,
        "point": 100,
        "passingPoint": 70,
        "passed": true,
        "difficultyLevel": 2,
        "startDate": "2023-07-27T01:17:24.983Z",
        "endDate": "2023-07-27T01:17:24.983Z",
        "isActivated": false,
        "isShared": false,
        "createdAt": "2023-07-27T01:17:24.985Z",
        "updatedAt": "2023-07-27T01:17:24.985Z"
    }
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Update successfully | Update successfully |
| 400         | Validation failed           | Validate request body with constraints and throw errors if any |
| 400 | Image size too large | Image size must be smaller than 5MB |
| 400 | Not allow to update quiz of other user | Not allow to update quiz of other user |
| 400 | Quiz not found | Quiz not found |
| 400 | Quiz ID not found | Quiz ID not found |

### 28. Delete a quiz
```
DELETE /api/quizzes/delete
```

Description: Delete a quiz of user

Request body: None

Query parameters: 
```
{
    quizId : clkhx3hd00001j2ys5y2t1hbe
}
```

Response body :
```
{
    "statusCode": 200,
    "message": "Delete Quiz successfully"
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Delete successfully | Delete successfully |
| 400         | Quiz ID not found           | Quiz ID not found |
| 400        | Quiz not found           | Quiz not found in database |
|400| Not allow to delete question of other user| Not allow to delete question of other user|
### 29. Lastest history of all quizzes

```
GET /api/play-game/all-history
```

Description: Get Lastest history of user 

Headers : 
```
Authorization: Bearer token
```

Request body: None

Request body constraints: None

Optional query parameters: None

Response body:

```
{
    "statusCode": 200,
    "message": "Get history successfully",
    "data": [
        {
            "quiz": {
                "id": "clkt3g88a0001j25wex01fneb",
                "title": "Test GIF Game",
                "passingPoint": 10,
                "difficultyLevel": 0,
                "durationMins": 765,
                "category": {
                    "name": "English"
                },
                "description": "",
                "image": "https://w7.pngwing.com/pngs/208/686/png-transparent-trivia-quiz-2018-commonwealth-games-entertainment-make-thumbnail.png",
                "numberQuestions": 10
            },
            "startedAt": "2023-08-05T06:44:36.359Z",
            "completedAt": null,
            "point": 0,
            "correct": 0
        },
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get user history successfully | Get user history successfully |
| 401         | Unauthorized                | Access token is expired    |
| 401         | Unauthorized                | Invalid token is sent           |
### 30. Detail history of a quiz

```
GET /api/play-game/detail-history
```

Description: Get history of a quiz

Headers : 
```
Authorization: Bearer token
```

Request body: None

Request body constraints: None

Query parameters: 
```
{
    quizId : clkt3g88a0001j25wex01fneb
}
```

Response body:

```
{
    "statusCode": 200,
    "message": "Get detail history successfully",
    "data": [
        {
            "startedAt": "2023-08-05T06:44:36.359Z",
            "completedAt": null,
            "point": 0,
            "correct": 0
        },
        {
            "startedAt": "2023-08-05T06:44:02.542Z",
            "completedAt": null,
            "point": 0,
            "correct": 0
        },
    ]
}
```

Response codes:

| Status Code | Message                     | Description                |
| ----------- | --------------------------- | -------------------------- |
| 200         | Get detail history successfully | Get detail history successfully |
| 401         | Unauthorized                | Access token is expired    |
| 401         | Unauthorized                | Invalid token is sent           |
