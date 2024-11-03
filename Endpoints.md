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
                "image": ""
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

- **Update Item **
  **PATCH** `/rentItOut/items/:id`
  - **Request**:
    ```json
   {
  "name": "laptob",
  "description": "Updated description of the item",
  "price_per_day": 15,
  "availability_status": "Unavailable",
  "category_id": 5,
  "owner_id": 1,
  "image": "http://example.com/updated_image.jpg"
}

    ```
  - **Response**:
    ```json
    {
    "status": "success",
    "data": {
        "data": {
            "item_id": "37",
            "name": "laptob",
            "description": "Updated description of the item",
            "price_per_day": 15,
            "availability_status": "Unavailable",
            "category_id": 5,
            "owner_id": 1,
            "image": "http://example.com/updated_image.jpg"
        }
    }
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
        "ownerId": "1"
      }....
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
      "user_id": "1",
      "item_id": "6"
    }
    ```
- **Response**:
    ```json
    {
      "status": "success",
      "wishlistId": "6"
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
    - Request: `GET /rentItOut/wishlist/1`
- **Response**:
    ```json
    {
      "status": "success",
      "data": [
        {
          "wishlist_id": "6",
          "user_id": "1",
          "item_id": "6",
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
# Rental Section

## Overview
The Renatl section of the RentItOut API provides endpoints to manage the renting process between both, owner and renter. In addition of specific APIs for Admin to keep tracking with rentals updates.

---
## Note
The id for the registered user is taken by decoding the token provided, then used to get needed data, and relate the request to the registered user.

## Endpoints

### Search on rentals by specific criteria 
- **Description**: Retrieves all rentals related to this user and match the criteria he entered.
If the user is an owner, all rentals that he is the owner on them and match the criteria retrieved and as this for all situations.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/rentals/`
- **Example** : ` GET /rentItOut/rentals/?item_id=1`
- **Response**:
    ```json
    "message": "Rentals retrieved successfully",
    "rentals": [
        {
            "rental_id": 17,
            "item_id": 1,
            "renter_id": 1,
            "owner_id": 101,
            "start_date": "2024-12-31",
            "end_date": "2025-01-04",
            "late_fee": "0.00",
            "status": "pending",
            "total_price": "44.77",
            "created_at": "2024-11-02T22:36:43.000Z"
        },
        {
            "rental_id": 18,
            "item_id": 1,
            "renter_id": 1,
            "owner_id": 101,
            "start_date": "2024-12-31",
            "end_date": "2025-01-04",
            "late_fee": "0.00",
            "status": "pending",
            "total_price": "44.77",
            "created_at": "2024-11-02T22:37:58.000Z"
        }
    ]
        }
    ```
---

### Get all rentals on the system by the admin
- **Description**: Retrieves all rentals on the system, after check that the role of current user is admin.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/AllRentals/`
- **Response**:
    ```json
    "message": "Rentals retrieved successfully",
    "rentals": [
        {
            "rental_id": 7,
            "item_id": 1,
            "renter_id": 2,
            "owner_id": 101,
            "start_date": "2024-10-31",
            "end_date": "2024-11-04",
            "late_fee": "0.00",
            "status": "pending",
            "total_price": "63.96",
            "created_at": "2024-10-28T12:36:51.000Z"
        },
        {
            "rental_id": 8,
            "item_id": 2,
            "renter_id": 2,
            "owner_id": 3,
            "start_date": "2024-11-08",
            "end_date": "2024-11-17",
            "late_fee": "45.00",
            "status": "ongoing",
            "total_price": "18.00",
            "created_at": "2024-10-28T14:36:34.000Z"
        }
    ```


---
### Send request to rent specific item.
- **Description**: Creates a new rental with pending status.
- **Method**: `POST`
- **Endpoint**: `/rentItOut/rentals/`
- **Request**:
    ```json
    {
  "item_id": 3,
  "start_date": "2025-1-1",
  "end_date": "2025-1-5",
  "code":"c30"
    }

    ```
- **Response**:
    ```json
    {
    "message": "Your request to rent this item sent successfully to its owner, please wait for his approve",
    "rentalId": 18
    }
    ```
- Followed by sending a notification to the owner that he has a new pending request.
---
### Accept Or Deny renting request (Owner)
- **Description**: The owner accept or deny renting request sent by a renter for specific item the current owner has.
- **Method**: `POST`
- **Endpoint**: `/rentItOut/rentals/decision`
- **Request**:
    ```json
{
  "rental_id": 20, 
  "action": "accept"
}
    ```
- **Response**:
    ```json
    {
    "message": "Rental accepted successfully.",
    "rental_id": 20,
    "newStatus": "ongoing"
    }
    ```
- Followed by sending a notification to the renter that his request approved.
---
### Get Owner Late Rentals (Their renting time ends but doesn't retrieved yet). 
- **Description**: The owner gets all the rentals that their time passed and the items doesn't retrieved yet, to add fees.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/rentals/LateRentals`
- **Response**:
    ```json
    "message": "Late rentals retrieved successfully for the owner",
    "rentals": [
        {
            "rental_id": 8,
            "item_id": 2,
            "renter_id": 2,
            "owner_id": 3,
            "start_date": "2024-10-08",
            "end_date": "2024-10-17",
            "late_fee": "00.00",
            "status": "ongoing",
            "total_price": "18.00",
            "created_at": "2024-11-02"
        }
    ]
        }
    ```
---
### Add fees for late rentals
- **Description**: The owner add fees on late rentals, specify daily fee, and the new day to return the item.
- **Method**: `PUT`
- **Endpoint**: `/rentItOut/rentals/Fees`
- **Request**:
    ```json
  {
  "rental_id": 20,
  "returnDate": "2025-1-7",
  "lateFeePerDay": 5
  }
    ```
- **Response**:
    ```json
    {
    "message": "Late fees updated successfully",
    "rental_id": 20,
    "lateFees": {
        "lateDays": 48,
        "totalLateFee": 240
    },
    "updatedRental": {
        "end_date": "2025-1-7",
        "late_fee": 240,
        "owner_id": 3
    }
    }
    ```
---
### Update a Rental by ID
- **Description**: Updates an existing rental's details.
- **Method**: `PUT`
- **Endpoint**: `/rentItOut/rentals/:id`
- **Path Parameter**:
  - `id`: The unique identifier of the rental.
- **Example**: `/rentItOut/rentals/11`
- **Request**:
It accepts one or more fields to update
    ```json
  {
    "status":"ongoing"
  }
    ```
- **Response**:
    ```json
    {
    "message": "Rental updated successfully",
    "updatedRental": {
        "rental_id": 11,
        "item_id": 2,
        "renter_id": 2,
        "owner_id": 3,
        "start_date": "2024-10-19",
        "end_date": "2024-11-07",
        "late_fee": "45.00",
        "status": "ongoing",
        "total_price": "20.00",
        "created_at": "2024-11-02T23:02:10.000Z"
    }
    }
    ```
---
### Delete a Rental by ID
- **Description**: Deletes a specific rental from the system.
- **Method**: `DELETE`
- **Endpoint**: `/rentItOut/rentals/:id`
- **Path Parameter**:
  - `id`: The unique identifier of the rental.
- **Response**:
    ```json
    {
    "message": "Rental deleted successfully"
    }
    ```
---
# Notifications Section

## Overview
The notifications section of the RentItOut API provides endpoints to make the renting process between renter and receiver easier and more user friendly, but notify each part for new requests and responses.

---
## Note
The id for the registered user is taken by decoding the token provided, then used to get needed data, and relate the request to the registered user.

## Endpoints

### Create a custom notification
By default, the notifications sent automatically based on new events, but the admin can create custom notifications sent to renters and owners as needed.
- **Description**: Create a custom notification with a custom message.
- **Method**: `POST`
- **Endpoint**: `/rentItOut/notifications/`
- **Request**:
    ```json
  {
    "user_id":2,
    "message":"You are doing so well",
    "status": "unread"
  }
    ```
- **Response**:
    ```json
   {
    "message": "Notification registered successfully",
    "notificationlId": 17
   }
    
    ```
---
### Show user's notifications
- **Description**: Get all notifications for the registered user.
- **Method**: `GET`
- **Endpoint**: `/rentItOut/notifications/`
- **Response**:
    ```json
   {
    "message": "Notifications retrieved successfully",
    "Notification": [
        {
            "notification_id": 14,
            "message": "admin qadi  requested to rent the item \"roller\" from 2025-1-1 to 2025-1-5",
            "status": "unread",
        },
        {
            "notification_id": 16,
            "message": "Your request to rent item 5 has been accepted",
            "status": "unread",
        }
        ]
    }
    
    ```
---
### Mark a notification as read
- **Description**: To let the user know what notification read, he can change the notification status from unread to read
- **Method**: `PUT`
- **Endpoint**: `/rentItOut/notifications/markAsRead/:id`
- **Example**: `PUT .../rentItOut/notifications/markAsRead/14`
- **Response**:
    ```json
   {
    "message": "Notification status updated successfully",
    "updatedNotification": {
        "notification_id": 14,
        "user_id": 1,
        "message": "admin qadi  requested to rent the item \"roller\" from 2025-1-1 to 2025-1-5",
        "status": "read",
    }
   }
    ```
---
### Delete notification by ID
- **Description**: Having a lot of notifications may leads to confusion, so the user can delete from his notifications.
- **Method**: `DELETE`
- **Endpoint**: `/rentItOut/notifications/:id`
- **Example**: `PUT .../rentItOut/notifications/markAsRead/14`
- **Response**:
    ```json
   {
    "message": "Notification deleted successfully"
   }
    ```
---


## Review Endpoints

### 1. Add User Review
- **Endpoint:** `POST /review/newUserReview`
- **Description:** Adds a review for a user .
- **Request Body:**
    ```json
    {
        "reviewer_id": 1,
        "reviewer_user_id": 2,
        "rating": 4.5,
        "comment": "this person is reliable "
    }
    ```
- **Responses:**
    - **201 Created**
        ```json
        {
            "message": "Review added successfully",
            "reviewId": "11"
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "errors": [
                {
                    "msg": "Error message"
                }
            ]
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "You cannot review this rental because you are not the renter or have not rented from this owner"
        }
        ```


### 2. Add Rental Review
- **Endpoint:** `POST /review/newRentalReview`
- **Description:** Adds a review for a rental.
- **Request Body:**
    ```json
    {
        "rental_id": 12,
        "reviewer_id":1,
        "rating": 3.4,
        "comment": "its very nice "
    }
    ```
- **Responses:**
    - **201 Created**
        ```json
        {
            "message": "Rental review added successfully",
            "reviewId": 12
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "error": "Missing required fields"
        }
        ```
    - **403 Forbidden**
        ```json
        {
            "error": "You cannot review this rental because you have not rented it."
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```


### 3. View Rental Reviews
- **Endpoint:** `GET /reviews/RentalReview/:rental_id`
- **Description:** Retrieves all reviews for a specific rental.
- **URL Parameters:** `rental_id`: ID of the rental.
- **Responses:**
    - **200 OK**
        ```json
        [
            {
                
        "review_id": 6,
        "rental_id": 11,
        "reviewer_id": 3,
        "reviewer_user_id": 3,
        "rating": "4.5",
        "comment": "this rental quality is very good ",
        "created_at": "2024-10-12T17:58:54.000Z"
            }
        ]
        ```
    - **404 Not Found**
        ```json
        {
            "error": "No reviews found for this rental"
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```


### 4. View User Reviews
- **Endpoint:** `GET /review/UserReviews/:userid`
- **Description:** Retrieves all reviews written by a specific user.
- **URL Parameters:** `userid`: ID of the user.
- **Responses:**
    - **200 OK**
        ```json
        [
            {
              review_id": 9,
        "rental_id": null,
        "reviewer_id": 1,
        "reviewer_user_id": 2,
        "rating": "4.5",
        "comment": "this person is reliable ",
        "created_at": "2024-11-01T12:29:50.000Z"
            }
        ]
        ```
    - **404 Not Found**
        ```json
        {
            "error": "No reviews found for the specified user"
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```

### 5. Edit Review
- **Endpoint:** `PUT /review/Info/:review_id/:reviewer_id`
- **Description:** Edits an existing review.
- **URL Parameters:**
    - `review_id`: ID of the review to edit.
    - `reviewer_id`: ID of the reviewer.
- **Request Body:**
    ```json
    {
       "rating": 4,
  "comment": "Updated 2 comment."
    }
    ```
- **Responses:**
    - **200 OK**
        ```json
        {
            "message": "Review updated successfully"
        }
        ```
    - **403 Forbidden**
        ```json
        {
            "error": "You are not authorized to edit this review."
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "error": "Error message"
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```
### 6. Delete Review
- **Endpoint:** `DELETE /review/Review/:review_id`
- **Description:** Deletes a review.
- **URL Parameters:**
    - `review_id`: ID of the review to delete.
- **Request Body:**
    ```json
    {
         "reviewer_id":3
    }
    ```
- **Responses:**
    - **200 OK**
        ```json
        {
            "message": "Review deleted successfully"
        }
        ```
    - **403 Forbidden**
        ```json
        {
            "error": "You are not authorized to delete this review."
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "error": "Review not found"
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```

### 7. Search Review by Name
- **Endpoint:** `GET /review/data/:name`
- **Description:** Searches for reviews by the name provided in the URL parameter.
- **URL Parameters:**
    - `name`: The name to search for in reviews.
- **Responses:**
    - **200 OK**
        ```json
        [
            {
                "review_id": 2,
        "rental_id": null,
        "reviewer_id": 3,
        "reviewer_user_id": null,
        "rating": "4.0",
        "comment": "Updated 2 comment.",
        "created_at": "2024-11-01T14:49:10.000Z",
        "first_name": "Naser",
        "last_name": "Shakhshir"
            }
        ]
        ```
    - **404 Not Found**
        ```json
        {
            "message": "No reviews found for the given name"
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "error": "Name parameter is required"
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```

### 8. Send Coupon
- **Endpoint:** `GET /review/send-coupon/:user_id`
- **Description:** Checks the user's ratings and sends a coupon if they meet the criteria.
- **URL Parameters:**
    - `user_id`: The ID of the user to whom the coupon will be sent.
- **Responses:**
    - **200 OK**
        ```json
        {
            "message": "Coupon sent successfully!",
            "coupon": "SUMMER2024"
        }
        ```
    - **400 Bad Request**
        ```json
        {
            "message": "Conditions not met for sending a coupon."
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```

### 9. Update User Ratings
- **Endpoint:** `PUT /review/update-user-ratings`
- **Description:** Updates the average ratings for all users.
- **Request Body:** *(no body required)*
- **Responses:**
    - **200 OK**
        ```json
        {
            "message": "User ratings updated successfully."
        }
        ```
    - **500 Internal Server Error**
        ```json
        {
            "error": "Internal Server Error"
        }
        ```

# RentItOut Chat API Endpoints

## Overview
This document lists the API endpoints for the chat system within the RentItOut platform, including methods for sending messages, retrieving user details, and managing message deletions.

## Endpoints
### 1. View User of Item
- **Endpoint:** `POST message/UserOFItem/:id`
- **Description:** Retrieves user details associated with a specific rental item.
- **Parameters:**
  - `id`: The rental ID of the item.
- **Request Body:** None
- **Response:**
  - **200 OK**
    ```json
    {
        "first_name": "taha",
        "last_name": "Shakhshir",
        "email": "taha@gmail.com",
        "phone_number": "0599516693",
        "address": "zawata",
        "rating": "4.5",
        "start_date": "2024-09-30T21:00:00.000Z",
        "end_date": "2024-10-06T21:00:00.000Z",
        "late_fee": "15.50",
        "status_rental": "ongoing",
        "total_price": "100.00"
    }
    ```
  - **404 Not Found**
    ```json
    {
      "message": "No user data found for the given rental ID"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Server error"
    }
    ```

### 2. Send New Message
- **Endpoint:** `POST message/newMessage`
- **Description:** Sends a new message between two users.
- **Request Body:**
    ```json
    {
  "sender_id": 3,
  "receiver_id":1,
  "rental_id": 11,
  "messageType": "text",
  "content": "Hello"
    }
    ```
- **Response:**
  - **200 OK**
    ```json
    {
      "message": "Message sent successfully"
    }
    ```
  - **404 Not Found**
    ```json
    {
      "message": "Message sending failed"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

### 3. View All Users
- **Endpoint:** `GET message/AllUser`
- **Description:** Retrieves a list of all users.
- **Request Body:** None
- **Response:**
  - **200 OK**
    ```json
    [
      {
        "user_id": 1,
        "first_name": "Marah",
        "last_name": "Shakhshir",
        "email": "marah@example.com"
      },
      {
        "user_id": 2,
        "first_name": "taha",
        "last_name": "Shakhshir",
        "email": "taha@example.com"
      }
    ]
    ```
  - **404 Not Found**
    ```json
    {
      "error": "No users found"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Server error"
    }
    ```

### 4. Get User Details for Chat
- **Endpoint:** `GET message/userDetailsChat/:userId`
- **Description:** Retrieves details of a specific user.
- **Parameters:**
  - `userId`: ID of the user to retrieve.
- **Request Body:** None
- **Response:**
  - **200 OK**
    ```json
    {
      "user_id": 1,
      "first_name": "Naser",
      "last_name": "Shakhshir",
      "email": "Naser@example.com",
      "password": "123456",
      "phone_number": "0599516693",
      "address": "zawata",
      "rating": "4.5",
      "role": "renter",
      "create_at": "2024-10-07T22:09:12.000Z"
    }
    ```
  - **404 Not Found**
    ```json
    {
      "error": "User not found"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

### 5. Fetch Messages
- **Endpoint:** `GET message/messages/:senderId/:recepientId`
- **Description:** Fetches all messages exchanged between two users.
- **Parameters:**
  - `senderId`: ID of the sender.
  - `recepientId`: ID of the recipient.
- **Request Body:** None
- **Response:**
  - **200 OK**
    ```json
    [
      {
        "message_id": 123456,
        "sender_id": 1,
        "receiver_id": 2,
        "content": "Hello!",
        "created_at": "2024-01-01T12:00:00Z"
      },
      {
        "message_id": 123457,
        "sender_id": 2,
        "receiver_id": 1,
        "content": "Hi there!",
        "created_at": "2024-01-01T12:01:00Z"
      }
    ]
    ```
  - **404 Not Found**
    ```json
    {
      "error": "No messages found"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Internal Server Error"
    }
    ```

### 6. Delete Message
- **Endpoint:** `DELETE message/Messages`
- **Description:** Deletes a specific message by its ID.
- **Request Body:**
  - `message_id`: ID of the message to delete.
   ```json
      {
        "message_id": 995289
      }
  ```
- **Response:**
  - **200 OK**
    ```json
    {
      "message": "Message deleted successfully",
      "affectedRows": 1
    }
    ```
  - **404 Not Found**
    ```json
    {
      "message": "Message not found"
    }
    ```
  - **500 Internal Server Error**
    ```json
    {
      "error": "Internal Server Error"
    }
    ```
