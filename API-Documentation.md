# API Documentation

Welcome to the API documentation for the Content Management System platform. This document provides a detailed overview of the available API endpoints, their functionalities, and expected request/response formats.

## General Information

### Base URL
All API URLs referenced in this documentation have the following base:
`https://api.yourdomain.com/`

### Authentication
Most endpoints require authentication. The system uses JSON Web Tokens (JWT) for securing endpoints. Authenticated requests must include an `Authorization` header with the JWT token.

**Header Format:** `Authorization: Bearer <YOUR_JWT_TOKEN>`

Tokens are obtained via the `/api/auth/login` endpoint.

### User Roles
The API enforces role-based access control (RBAC). The required role for each endpoint is specified in its documentation. The primary roles are:
* **Admin:** Full control over the system.
* **Owner:** Manages their own specific pages or business entities (products, courses).
* **Staff:** Assists Admins with delegated tasks.
* **Customer/Student:** End-users of the e-commerce or learning platforms.
* **Public:** No authentication required.

### Common HTTP Status Codes
| Code | Description |
| :--- | :--- |
| `200 OK` | The request was successful. |
| `201 Created` | The resource was successfully created. |
| `204 No Content`| The request was successful, but there is no content to return. |
| `400 Bad Request` | The server could not understand the request due to invalid syntax. |
| `401 Unauthorized` | Authentication is required and has failed or has not yet been provided. |
| `403 Forbidden` | The authenticated user does not have the necessary permissions for the resource. |
| `404 Not Found` | The server cannot find the requested resource. |
| `500 Internal Server Error` | The server encountered an unexpected condition that prevented it from fulfilling the request. |

---

## Sprint 1: Foundation & Core User Management
This sprint covers the fundamental APIs for user authentication and management.

### `[CMS-2-M1-BE]` User Registration
Registers a new user (typically a "Customer" or "Owner").

* **Endpoint:** `POST /api/auth/register`
* **Description:** Creates a new user account in the system.
* **Authorization:** Public
* **Request Body:**

    ```json
    {
      "username": "newuser",
      "password": "strong_password_123",
      "email": "user@example.com",
      "name": "John Doe",
      "address": "123 Main St, Anytown",
      "phone_number": "555-123-4567"
    }
    ```
* **Success Response (201 Created):**

    ```json
    {
      "id": 101,
      "username": "newuser",
      "email": "user@example.com",
      "name": "John Doe",
      "role_id": 2, // Default role assigned on registration
      "created_at": "2025-07-01T10:00:00Z"
    }
    ```

### `[Implied by CMS-5]` User Login
Authenticates a user and returns a JWT.

* **Endpoint:** `POST /api/auth/login`
* **Description:** Logs a user in by verifying credentials.
* **Authorization:** Public
* **Request Body:**

    ```json
    {
      "username": "newuser",
      "password": "strong_password_123"
    }
    ```
* **Success Response (200 OK):**

    ```json
    {
      "message": "Login successful",
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
    }
    ```

### `[CMS-7-M3-BE]` User Logout
Logs an authenticated user out.

* **Endpoint:** `POST /api/auth/logout`
* **Description:** Invalidates the user's current session/token.
* **Authorization:** Any authenticated role.
* **Success Response (200 OK):**

    ```json
    {
      "message": "Successfully logged out"
    }
    ```

### `[CMS-9-M9-BE]` Manage User Profile
Allows users to view and update their own profile.

* **Endpoint 1:** `GET /api/users/me`
    * **Description:** Retrieves the profile of the currently authenticated user.
    * **Authorization:** Any authenticated role.
    * **Success Response (200 OK):**
        ```json
        {
          "id": 101,
          "username": "newuser",
          "email": "user@example.com",
          "name": "John Doe",
          "address": "123 Main St, Anytown",
          "phone_number": "555-123-4567",
          "role_id": 2
        }
        ```

* **Endpoint 2:** `PUT /api/users/me`
    * **Description:** Updates the profile of the currently authenticated user.
    * **Authorization:** Any authenticated role.
    * **Request Body:** (Include only fields to be updated)
        ```json
        {
          "name": "Johnathan Doe",
          "address": "456 New Ave, Anytown",
          "phone_number": "555-789-0123"
        }
        ```
    * **Success Response (200 OK):** Returns the updated user object.

### `[CMS-11-M8-BE]` Admin: Manage Staff Accounts
Admin endpoints for CRUD operations on staff accounts.

* **Endpoint:** `GET /api/admin/staff`
    * **Description:** Retrieves a list of all users with the "Staff" role.
    * **Authorization:** Admin

* **Endpoint:** `POST /api/admin/staff`
    * **Description:** Creates a new staff account.
    * **Authorization:** Admin
    * **Request Body:** Similar to user registration, but with `role_id` for "Staff".

* **Endpoint:** `PUT /api/admin/staff/{userId}`
    * **Description:** Updates a specific staff user's account details.
    * **Authorization:** Admin

* **Endpoint:** `DELETE /api/admin/staff/{userId}`
    * **Description:** Deletes a staff account.
    * **Authorization:** Admin
    * **Success Response:** `204 No Content`

---

## Sprint 2: CMS Core Page Management
APIs for managing content pages and page creation requests.

### `[CMS-38-M4-BE]` Owner: Submit Page Request
Allows an "Owner" to request the creation of a new page.

* **Endpoint:** `POST /api/owners/page-requests`
* **Description:** Submits a request for a new page to be reviewed by an Admin.
* **Authorization:** Owner
* **Request Body:**
    ```json
    {
      "request_type": "New Page Creation",
      "request_details": "Please create a corporate landing page for 'My Awesome Company'."
    }
    ```
* **Success Response (201 Created):** Returns the created `Page_Request` object with a `pending` status.

### `[CMS-40-M5-BE]` Admin: View All Page Requests
Retrieves all page requests for administrative review.

* **Endpoint:** `GET /api/admin/page-requests`
* **Description:** Fetches a list of all page requests from owners.
* **Authorization:** Admin
* **Success Response (200 OK):**
    ```json
    [
      {
        "id": 1,
        "owner_id": 5,
        "request_details": "Please create a corporate landing page...",
        "status": "pending",
        "created_at": "2025-07-08T11:00:00Z"
      }
    ]
    ```

### `[CMS-46-S2-BE]` Admin: Update Page Request Status
Allows an admin to approve or reject a page request.

* **Endpoint:** `PUT /api/admin/page-requests/{requestId}`
* **Description:** Updates the status of a specific page request.
* **Authorization:** Admin
* **Request Body:**
    ```json
    {
      "status": "approved"
    }
    ```
* **Success Response (200 OK):** Returns the updated `Page_Request` object.

### `[CMS-42-M6-BE]` Admin: Manage Pages
Admin endpoints for full CRUD operations on all content pages.

* **Endpoint:** `POST /api/admin/pages`
* **Description:** Creates a new page.
* **Authorization:** Admin
* **Request Body:**
    ```json
    {
      "title": "New Page Title",
      "content": "<p>This is the page content.</p>",
      "owner_id": 5,
      "status": "published"
    }
    ```
* **Endpoint:** `PUT /api/admin/pages/{pageId}`
    * **Description:** Updates any page in the system.
    * **Authorization:** Admin

* **Endpoint:** `DELETE /api/admin/pages/{pageId}`
    * **Description:** Deletes any page in the system.
    * **Authorization:** Admin

### `[CMS-44-M7-BE]` Owner: Update Own Page
Allows an owner to update the content of their assigned page.

* **Endpoint:** `PUT /api/owners/pages/{pageId}`
* **Description:** Updates the content of a page owned by the authenticated user. The API must verify that `pages.owner_id` matches the user's ID.
* **Authorization:** Owner
* **Request Body:**
    ```json
    {
      "title": "Updated Page Title",
      "content": "<h1>New Content Here</h1>"
    }
    ```
* **Success Response (200 OK):** Returns the updated `Page` object.

---

## Sprint 3: E-Commerce Core Functionality
APIs for managing products, inventory, and the customer purchasing flow.

### `[CMS-14-M8-BE]` Admin: Manage Products
Endpoints for admins/owners to manage the product catalog.

* **Endpoint:** `POST /api/admin/products`
    * **Description:** Adds a new product to the store.
    * **Authorization:** Admin, Owner
    * **Request Body:**
        ```json
        {
          "name": "Wireless Mouse",
          "description": "A high-precision wireless mouse.",
          "price": 25.99,
          "retail_quantity": 150,
          "image_url": "/images/mouse.jpg",
          "category_id": 4
        }
        ```
* **Endpoint:** `PUT /api/admin/products/{productId}`
    * **Description:** Updates an existing product's details.
    * **Authorization:** Admin, Owner

* **Endpoint:** `DELETE /api/admin/products/{productId}`
    * **Description:** Removes a product from the store.
    * **Authorization:** Admin, Owner

### `[CMS-16-M3-BE]` Public: List/Search Products
Publicly accessible endpoint to browse the product catalog.

* **Endpoint:** `GET /api/products`
* **Description:** Retrieves a list of all available products, with filtering and pagination.
* **Authorization:** Public
* **Query Parameters:**
    * `search` (string): Filter products by name or description.
    * `category` (integer): Filter by `category_id`.
    * `sortBy` (string): e.g., `price_asc`, `price_desc`.
    * `page` (integer): For pagination.
* **Success Response (200 OK):** Returns a paginated list of product objects.

### `[CMS-18-M4-BE]` Public: Get Single Product
Fetches detailed information for a single product.

* **Endpoint:** `GET /api/products/{productId}`
* **Description:** Retrieves the full details of a specific product.
* **Authorization:** Public
* **Success Response (200 OK):** Returns the complete `Product` object.

### `[CMS-20-M5-BE]` Customer: Manage Shopping Cart
Endpoints for authenticated customers to manage their shopping cart.

* **Endpoint:** `GET /api/cart`
    * **Description:** Retrieves the content of the customer's current shopping cart.
    * **Authorization:** Customer

* **Endpoint:** `POST /api/cart/items`
    * **Description:** Adds a product to the shopping cart.
    * **Authorization:** Customer
    * **Request Body:**
        ```json
        {
          "product_id": 12,
          "quantity": 2
        }
        ```
* **Endpoint:** `PUT /api/cart/items/{cartItemId}`
    * **Description:** Updates the quantity of an item in the cart.
    * **Authorization:** Customer
    * **Request Body:** `{"quantity": 3}`

* **Endpoint:** `DELETE /api/cart/items/{cartItemId}`
    * **Description:** Removes an item from the cart.
    * **Authorization:** Customer

### `[CMS-23-M6-BE]` Customer: Checkout
Processes the customer's cart into a final order.

* **Endpoint:** `POST /api/checkout`
* **Description:** Creates an order from the user's current cart and processes the payment.
* **Authorization:** Customer
* **Request Body:**
    ```json
    {
      "payment_method": "Credit Card",
      "transaction_id": "ch_1Jael...",
      "shipping_address": "123 Customer Ln, Shipsville"
    }
    ```
* **Success Response (201 Created):**
    ```json
    {
      "order_id": 54321,
      "status": "confirmed",
      "total_amount": 77.97,
      "message": "Order placed successfully."
    }
    ```

---

## Sprint 4: Learning Management Core Functionality
APIs for managing courses, enrollments, and learning materials.

### `[CMS-27-M2-BE]` Admin: Manage Courses
Admin endpoints for full CRUD operations on courses.

* **Endpoint:** `POST /api/admin/courses`
    * **Description:** Creates a new course.
    * **Authorization:** Admin, Owner
    * **Request Body:**
        ```json
        {
          "title": "Introduction to Python",
          "description": "Learn the fundamentals of Python programming.",
          "instructor_id": 7,
          "category_id": 1
        }
        ```
* **Endpoint:** `PUT /api/admin/courses/{courseId}`
    * **Description:** Updates course details.
    * **Authorization:** Admin, Owner

### `[CMS-29-M4-BE]` Instructor: Manage Course Materials
Allows instructors to add/manage materials for courses they teach.

* **Endpoint:** `POST /api/instructors/courses/{courseId}/materials`
* **Description:** Uploads a new course material (e.g., PDF, video link). This might be a `multipart/form-data` request if uploading files.
* **Authorization:** Instructor (must be assigned to the course)
* **Request Body (`multipart/form-data`):**
    * `title`: "Chapter 1 Slides"
    * `material_type`: "PDF"
    * `file`: (the actual file data)
* **Success Response (201 Created):** Returns the created `Course_Material` object.

### `[CMS-31-LMS-M5-BE]` Public: List All Courses
Publicly accessible endpoint to see the course catalog.

* **Endpoint:** `GET /api/courses`
* **Description:** Retrieves a list of all available courses.
* **Authorization:** Public
* **Success Response (200 OK):** Returns a list of `Course` objects.

### `[CMS-33-LMS-M6-BE]` Student: Enroll in Course
Allows an authenticated student to enroll in a course.

* **Endpoint:** `POST /api/students/enrollments`
* **Description:** Enrolls the current student in a specified course.
* **Authorization:** Student
* **Request Body:**
    ```json
    {
      "course_id": 301
    }
    ```
* **Success Response (201 Created):**
    ```json
    {
      "enrollment_id": 901,
      "student_id": 150,
      "course_id": 301,
      "status": "enrolled",
      "enrollment_date": "2025-07-22T14:00:00Z"
    }
    ```

### `[CMS-35-LMS-M7-BE]` Student: Get Enrolled Course Materials
Fetches materials for a course the student is enrolled in.

* **Endpoint:** `GET /api/students/courses/{courseId}/materials`
* **Description:** Retrieves all learning materials for a given course. The API must verify that the student is enrolled in the course.
* **Authorization:** Student
* **Success Response (200 OK):**
    ```json
    [
      {
        "id": 1,
        "title": "Chapter 1 Slides",
        "material_type": "PDF",
        "url": "/uploads/materials/chapter1.pdf"
      },
      {
        "id": 2,
        "title": "Introductory Video",
        "material_type": "Video",
        "url": "[https://youtube.com/watch?v=](https://youtube.com/watch?v=)..."
      }
    ]
    ```