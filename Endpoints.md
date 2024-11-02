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


# Items Section

## Overview
The Items section of the RentItOut API provides endpoints for managing item listings, including actions like creating, retrieving, updating, and deleting items. These endpoints facilitate user interactions with items, including search, recommendations, and retrieving items by owner.

---

## Endpoints

### Items Management

- **Get All Items**
  **GET** `/rentItOut/items/`
  - **Response**:
    ```json
    [
      {
        "id": "1",
        "name": "item1",
        "description": "description for item1"
      },
      {
        "id": "2",
        "name": "item2",
        "description": "description for item2"
      }
    ]
    ```

- **Create New Item **
  **POST** `/rentItOut/items/`
  - **Request**:
    ```json
    {
     "name": "Item Name",
     "description": "Description of the item",
     "price_per_day": 10.0,
     "availability_status": "Available",
     "category_id": 5,
     "owner_id": 1,
     "image": "http://example.com/image.jpg"
}
    ```
  - **Response**:
    ```json
    {
      "message": "Item created successfully.",
      "item": {
        "id": "3",
        "name": "newitem",
        "description": "description for new item"
      }
    }
    ```

- **Search Items**
  **GET** `/rentItOut/items/search`
  - **Query Parameters**: `query`
  - **Example**:
    ```json
    GET /rentItOut/items/search?query=itemname
    ```
  - **Response**:
    ```json
    [
      {
        "id": "1",
        "name": "item1",
        "description": "description for item1"
      }
    ]
    ```

- **Get Recommended Items**
  **GET** `/rentItOut/items/recommendations/:userId`
  - **Response**:
    ```json
    [
      "status": "success",
    "data": {
        "recommendedItems": [
            {
                "item_id": 20,
                "name": "Google Pixel Tablet",
                "description": "A versatile tablet by Google.",
                "category_id": 6,
                "owner_id": 1,
                "price_per_day": "15.00",
                "availability_status": "available",
                "created_at": "2024-10-27T14:29:26.000Z",
                "updated_at": "2024-10-27T14:29:26.000Z",
                "image": null
            },
            {
                "item_id": 32,
                "name": "Itmkme",
                "description": "Descriptiomn of the item",
                "category_id": 6,
                "owner_id": 1,
          ....
    ]
    ```

- **Get Item By ID**
  **GET** `/rentItOut/items/:id`
  - **Response**:
    ```json
    {
      "id": "1",
      "name": "item1",
      "description": "description for item1"
    }
    ```

- **Update Item (With Image Upload)**
  **PATCH** `/rentItOut/items/:id`
  - **Request**:
    ```json
    {
      "name": "updateditem",
      "description": "updated description"
    }
    ```
  - **Response**:
    ```json
    {
      "message": "Item updated successfully."
    }
    ```

- **Delete Item**
  **DELETE** `/rentItOut/items/:id`
  - **Response**:
    ```json
    {
      "message": "Item deleted successfully."
    }
    ```

- **Get Items By Owner**
  **GET** `/rentItOut/items/owner/:ownerId`
  - **Response**:
    ```json
    [
      {
        "id": "1",
        "name": "item1",
        "description": "description for item1",
        "ownerId": "owner123"
      }
    ]
    ```

# Wishlist Section

## Overview
The Wishlist section of the RentItOut API provides endpoints to allow users to manage their wishlist items. Users can add items to their wishlist, view all items in their wishlist, and remove items from their wishlist when they are no longer interested. This functionality helps users keep track of items they may want to rent in the future, enhancing engagement and personalizing the user experience.

---

## Endpoints

### Add Item to Wishlist
- **Description**: Adds an item to the user's wishlist.
- **Method**: `POST`
- **Endpoint**: `/rentItOut/wishlist/`
- **Request**:
    ```json
    {
      "user_id": "user123",
      "item_id": "item456"
    }
    ```
- **Response**:
    ```json
    {
      "status": "success",
      "wishlistId": "789"
    }
    ```

---

### Get All Items in Wishlist
- **Description**: Retrieves all items in a user's wishlist.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/wishlist/:user_id`
- **Path Parameter**:
  - `user_id`: The unique identifier of the user whose wishlist items are to be retrieved.
- **Example**:
    - Request: `GET /rentItOut/wishlist/user123`
- **Response**:
    ```json
    {
      "status": "success",
      "data": [
        {
          "wishlist_id": "789",
          "user_id": "user123",
          "item_id": "item456",
          "item_name": "Sample Item",
          "item_description": "Description of the sample item"
        }
      ]
    }
    ```

---

### Remove Item from Wishlist
- **Description**: Removes an item from the user's wishlist.
- **Method**: `DELETE`
- **Endpoint**: `/rentItOut/wishlist/:wishlist_id`
- **Path Parameter**:
  - `wishlist_id`: The unique identifier of the wishlist item to be removed.
- **Response**:
    ```json
    {
      "status": "success",
      "result": "Item removed successfully."
    }
    ```

---
# Coupon Section

## Overview
The Coupon section of the RentItOut API provides endpoints to manage promotional coupons that users can apply to their rentals. This functionality allows users to benefit from discounts and encourages more transactions through special offers.

---

## Endpoints

### Create a Coupon
- **Description**: Creates a new promotional coupon.
- **Method**: `POST`
- **Endpoint**: `/rentItOut/coupons/`
- **Request**:
    ```json
    {
      "code": "SUMMER2024",
      "discount": 15,
      "expirationDate": "2024-09-30"
    }
    ```
- **Response**:
    ```json
    {
      "status": "success",
      "message": "Coupon created successfully."
    }
    ```

---

### Get All Coupons
- **Description**: Retrieves all available coupons.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/coupons/`
- **Response**:
    ```json
    {
      "status": "success",
      "data": [
        {
          "id": "1",
          "code": "SUMMER2024",
          "discount": 15,
          "expirationDate": "2024-09-30"
        },
        {
          "id": "2",
          "code": "FALL2024",
          "discount": 10,
          "expirationDate": "2024-12-31"
        }
      ]
    }
    ```

---

### Get a Specific Coupon by ID
- **Description**: Retrieves details of a specific coupon.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/coupons/:id`
- **Path Parameter**:
  - `id`: The unique identifier of the coupon.
- **Example**:
    - Request: `GET /rentItOut/coupons/1`
- **Response**:
    ```json
    {
      "status": "success",
      "data": {
        "id": "1",
        "code": "SUMMER2024",
        "discount": 15,
        "expirationDate": "2024-09-30"
      }
    }
    ```

---

### Update a Coupon by ID
- **Description**: Updates an existing coupon's details.
- **Method**: `PATCH`
- **Endpoint**: `/rentItOut/coupons/:id`
- **Path Parameter**:
  - `id`: The unique identifier of the coupon.
- **Request**:
    ```json
    {
      "discount": 20
    }
    ```
- **Response**:
    ```json
    {
      "status": "success",
      "message": "Coupon updated successfully."
    }
    ```

---

### Delete a Coupon by ID
- **Description**: Deletes a specific coupon from the system.
- **Method**: `DELETE`
- **Endpoint**: `/rentItOut/coupons/:id`
- **Path Parameter**:
  - `id`: The unique identifier of the coupon.
- **Response**:
    ```json
    {
      "status": "success",
      "message": "Coupon deleted successfully."
    }
    ```

---

