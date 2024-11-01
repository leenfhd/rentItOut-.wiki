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

# Insurance Section

## Overview
The Insurance section of the RentItOut API provides endpoints to manage insurance records, including creating new insurance policies, searching for policies, updating existing policies, and removing them. These endpoints ensure proper handling and organization of insurance-related data, with security measures to restrict access to authorized users.

---

## Middleware

- **Login Confirmation**
  - Before accessing any of the Insurance endpoints, the user must be logged in. The `authController.loginConfirmation` middleware ensures the user is authenticated.

- **Authorization Check**
  - Access to the Insurance endpoints is restricted to users with the role of "owner." The `authController.allow` middleware enforces this by validating the user’s role.

---

## Endpoints

### Insurance Management

- **Add New Insurance**

  **POST** `http://localhost:8080/rentItOut/insurance/`
  - **Description**: Inserts a new insurance policy. Only accessible by logged-in owners.
  - **Request**:
    ```json
    {
       "rental_id": 1,
       "user_id": 9,
       "description":"partial insurance by x company for y item",
       "status":"pending"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Insurance policy added successfully."
   
    }
    ```

- **Search Insurance Policies**

  **GET** `http://localhost:8080/rentItOut/insurance/search`
  - **Description**: Searches for insurance policies based on specific criteria. Accessible only to logged-in owners.

  - **Example**:
    ```
    GET http://localhost:8080/rentItOut/insurance/search?status="pending"
    ```
  - **Response**:
    ```json
    [
      {
       "rental_id": 1,
      "user_id": 9,
      "description":"partial insurance by x company for y item",
      "status":"pending"
      }
    ]
    ```

- **Update Insurance Policy**

  **PATCH** `http://localhost:8080/rentItOut/insurance/:id`
  - **Description**: Updates an existing insurance policy. Only accessible by logged-in owners.
  - **Request**:
    ```json
    {
      "rental_id": 12000,
      "status": "rejected"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Insurance policy updated successfully."
    }
    ```

- **Delete Insurance Policy**

  **DELETE** `http://localhost:8080/rentItOut/insurance/:id`
  - **Description**: Deletes an insurance policy by ID. Only accessible by logged-in owners.
  - **Response**:
    ```json
    {
      "message": "Insurance policy deleted successfully."
    }
    ```

---

This documentation covers the functionality of the Insurance endpoints within the RentItOut API, ensuring proper authentication and authorization checks for secure data management.


### Delivery Management

- **Add New Delivery**

  **POST** `http://localhost:8080/rentItOut/delivery/`
  - **Request**:
    ```json
    {
     
    "rental_id": 1,
    "user_id": 3,
    "delivery_type": "Delivery",
    "pickup_address": "Nablus, West Bank, PS",
    "delivery_address": "Nablus, West Bank, PS",
    "status": "Pending"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Delivery added successfully.",
    }
    ```

- **Search Deliveries**

  **GET** `http://localhost:8080/rentItOut/delivery/search`
  
  - **Example**:
    ```
    GET http://localhost:8080/rentItOut/delivery/search?status=Pending
    ```
  - **Response**:
    ```json
    [
     { 
    "rental_id": 1,
    "user_id": 3,
    "delivery_type": "Delivery",
    "pickup_address": "Nablus, West Bank, PS",
    "delivery_address": "Nablus, West Bank, PS",
    "status": "Pending"

      }
    ]
    ```

- **Update Delivery**

  **PATCH** `http://localhost:8080/rentItOut/delivery/:id`
  - **Request**:
    ```json
    {
      "status": "Delivered"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Delivery status updated successfully."
    }
    ```

- **Delete Delivery**

  **DELETE** `http://localhost:8080/rentItOut/delivery/:id`
  - **Response**:
    ```json
    {
      "message": "Delivery deleted successfully."
    }
    ```

