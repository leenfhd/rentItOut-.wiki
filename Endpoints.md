# User Section

## Overview
The User section of the RentItOut API offers endpoints for user account management, including actions like account creation, login, profile updates, password recovery, and user searches. These endpoints are designed to streamline user interactions and allow admins enhanced control over user data.

---

## Endpoints

### User Authentication & Account Management

- **Signup**

  **POST** `http://localhost:8080/rentItOut/users/signup`
  - **Request**:
    ```json
    {
      "username": "newuser",
      "email": "newuser@example.com",
      "password": "securepassword"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "User created successfully.",
      "user": {
        "userId": "123456",
        "username": "newuser",
        "email": "newuser@example.com"
      }
    }
    ```

- **Login**

  **POST** `http://localhost:8080/rentItOut/users/login`
  - **Request**:
    ```json
    {
      "email": "user@example.com",
      "password": "securepassword"
    }
    ```
  - **Response**:
    ```json
    {
      "token": "JWT_TOKEN_HERE",
      "message": "Login successful."
    }
    ```

- **Forgot Password**

  **POST** `http://localhost:8080/rentItOut/users/forgotpassword`
  - **Request**:
    ```json
    {
      "email": "user@example.com"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Password reset link sent to your email."
    }
    ```

- **Reset Password**

  **POST** `http://localhost:8080/rentItOut/users/resetpassword/:token`
  - **Request**:
    ```json
    {
      "token": "RESET_TOKEN_HERE",
      "newPassword": "newsecurepassword"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Password has been reset successfully."
    }
    ```

### User Profile

- **Retrieve Current User Profile**

  **GET** `http://localhost:8080/rentItOut/users/profile`
  - **Response**:
    ```json
    {
      "userId": "123456",
      "username": "existinguser",
      "email": "existinguser@example.com",

    }
    ```

- **Update User Profile**
  **PATCH** `http://localhost:8080/rentItOut/users/`
  - **Request**:
    ```json
    {
      "username": "updateduser"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "User profile updated successfully."
    }
    ```

- **Delete My Account**

  **DELETE** `http://localhost:8080/rentItOut/users/profile`
  - **Request**: 
    - No request body is needed. Ensure the user is authenticated (JWT token required).
  - **Response**:
    ```json
    {
      "message": "Your account has been deleted successfully."
    }
    ```


### Search Users

- **Search Users by Criteria**

  **GET** `http://localhost:8080/rentItOut/users/search`
  - **Query Parameters**:
    - `first_name`: Filter by user’s first name.
    - `user_id`: Filter by a specific user ID.
  - **Example**:
   `GET http://localhost:8080/rentItOut/users/search?first_name=leen&user_id=7`
- **Response**:
  ```json
  [
    {
      "userId": "7",
      "username": "leen",
      "email": "leen@example.com"
    }
  ]
  ```

### Admin User Management

- **Get All Users**

  **GET** `http://localhost:8080/rentItOut/users/`
  - **Query Parameters**:
    - `?limit=number`: Limit the number of users returned.
    - `?sort=+/-field`: Sort by specified field (e.g., `+username` for ascending).
    - `?field=value`: Filter users by a specified field.
  - **Example**:
    ```
    GET http://localhost:8080/rentItOut/users/?limit=10&sort=+username
    ```
  - **Response**:
    ```json
    [
      {
        "userId": "1",
        "username": "userone",
        "email": "userone@example.com"
      },
      {
        "userId": "2",
        "username": "usertwo",
        "email": "usertwo@example.com"
      }
    ]
    ```


- **Update User (Admin)**

 **PATCH** `http://localhost:8080/rentItOut/users/{userId}`
 - **Request**:
  ```json
  {
    "username": "adminupdateduser"
  }
  ```
 - **Response**:
  ```json
  {
    "message": "User updated successfully."
  }
  ```

- **Delete User (Admin)**

 **DELETE** `http://localhost:8080/rentItOut/users/{userId}`
 - **Response**:
  ```json
  {
    "message": "User deleted successfully."
  }
  ```

---

This comprehensive set of endpoints provides full control over user management within RentItOut, ensuring a secure and flexible user experience.

