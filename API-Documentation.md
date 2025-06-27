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
* **Authorization:** Public

### `[Implied by CMS-5]` User Login
Authenticates a user and returns a JWT.

* **Endpoint:** `POST /api/auth/login`
* **Authorization:** Public

### `[CMS-7-M3-BE]` User Logout
Logs an authenticated user out.

* **Endpoint:** `POST /api/auth/logout`
* **Authorization:** Any authenticated role.

### `[CMS-9-M9-BE]` Manage User Profile
Allows users to view and update their own profile.

* **Endpoint:** `GET /api/users/me`
* **Authorization:** Any authenticated role.

* **Endpoint:** `PUT /api/users/me`
* **Authorization:** Any authenticated role.

### `[CMS-11-M8-BE]` Admin: Manage Staff & User Accounts
Admin endpoints for CRUD operations on user accounts.

* **Endpoint:** `GET /api/admin/users`
* **Description:** Retrieves a paginated list of all users. Can be filtered by role (e.g., `?role=staff`).
* **Authorization:** Admin

* **Endpoint:** `POST /api/admin/users`
* **Description:** Creates a new user account (e.g., a Staff member).
* **Authorization:** Admin

* **Endpoint:** `GET /api/admin/users/{userId}`
* **Description:** Retrieves the details of a specific user.
* **Authorization:** Admin

* **Endpoint:** `PUT /api/admin/users/{userId}`
* **Description:** Updates a specific user's account details.
* **Authorization:** Admin

* **Endpoint:** `DELETE /api/admin/users/{userId}`
* **Description:** Deletes a user account.
* **Authorization:** Admin

---

## Sprint 2: CMS Core Page Management
APIs for managing content pages and page creation requests.

### `[CMS-38-M4-BE]` Owner: Submit Page Request
* **Endpoint:** `POST /api/page-requests`
* **Authorization:** Owner

### `[CMS-40-M5-BE]` Admin: View All Page Requests
* **Endpoint:** `GET /api/admin/page-requests`
* **Authorization:** Admin

### `[CMS-46-S2-BE]` Admin: Update Page Request Status
* **Endpoint:** `PUT /api/admin/page-requests/{requestId}`
* **Authorization:** Admin

### `[CMS-42-M6-BE]` Admin: Manage Pages (CRUD)
* **Endpoint:** `GET /api/pages`
* **Description:** Retrieves a list of all pages.
* **Authorization:** Admin, Staff

* **Endpoint:** `POST /api/admin/pages`
* **Authorization:** Admin

* **Endpoint:** `GET /api/pages/{pageId}`
* **Description:** Retrieves a single page.
* **Authorization:** Admin, Staff, Owner (if it's their page)

* **Endpoint:** `PUT /api/admin/pages/{pageId}`
* **Authorization:** Admin

* **Endpoint:** `DELETE /api/admin/pages/{pageId}`
* **Authorization:** Admin

### `[CMS-44-M7-BE]` Owner: Update Own Page
* **Endpoint:** `PUT /api/pages/{pageId}`
* **Description:** Allows an owner or assigned staff to update a page. The API must verify ownership or assignment.
* **Authorization:** Owner, Staff

---

## Sprint 3: E-Commerce Core Functionality
APIs for managing products, inventory, and the customer purchasing flow.

### `[CMS-14-M8-BE]` Admin: Manage Products (CRUD)
* **Endpoint:** `POST /api/admin/products`
* **Authorization:** Admin, Owner

* **Endpoint:** `PUT /api/admin/products/{productId}`
* **Authorization:** Admin, Owner

* **Endpoint:** `DELETE /api/admin/products/{productId}`
* **Authorization:** Admin, Owner

### `[Implied by S8]` Admin: Manage Categories (CRUD)
* **Endpoint:** `GET /api/categories`
* **Authorization:** Public
* **Endpoint:** `POST /api/admin/categories`
* **Authorization:** Admin, Owner
* **Endpoint:** `PUT /api/admin/categories/{categoryId}`
* **Authorization:** Admin, Owner
* **Endpoint:** `DELETE /api/admin/categories/{categoryId}`
* **Authorization:** Admin, Owner

### `[CMS-16-M3-BE]` Public: List/Search Products
* **Endpoint:** `GET /api/products`
* **Authorization:** Public

### `[CMS-18-M4-BE]` Public: Get Single Product
* **Endpoint:** `GET /api/products/{productId}`
* **Authorization:** Public

### `[CMS-20-M5-BE]` Customer: Manage Shopping Cart
* **Endpoint:** `GET /api/cart`
* **Authorization:** Customer

* **Endpoint:** `POST /api/cart/items`
* **Authorization:** Customer

* **Endpoint:** `PUT /api/cart/items/{cartItemId}`
* **Authorization:** Customer

* **Endpoint:** `DELETE /api/cart/items/{cartItemId}`
* **Authorization:** Customer

### `[CMS-23-M6-BE]` Customer: Checkout
* **Endpoint:** `POST /api/checkout`
* **Authorization:** Customer

### `[Implied by M7]` Customer: View Order History
* **Endpoint:** `GET /api/orders`
* **Description:** Gets a list of the authenticated customer's orders.
* **Authorization:** Customer

* **Endpoint:** `GET /api/orders/{orderId}`
* **Description:** Gets the details of a specific order. The API must verify the customer owns the order.
* **Authorization:** Customer

### `[Implied by M10, M11]` Admin/Staff: Manage Orders
* **Endpoint:** `GET /api/admin/orders`
* **Description:** Gets a list of all orders for management.
* **Authorization:** Admin, Owner, Staff

* **Endpoint:** `PUT /api/admin/orders/{orderId}/status`
* **Description:** Updates the status of an order (e.g., 'confirmed', 'shipped', 'delivered').
* **Authorization:** Admin, Owner, Staff

---

## Sprint 4: Learning Management Core Functionality
APIs for managing courses, enrollments, and learning materials.

### `[CMS-27-M2-BE]` Admin: Manage Courses (CRUD)
* **Endpoint:** `POST /api/admin/courses`
* **Authorization:** Admin, Owner

* **Endpoint:** `PUT /api/admin/courses/{courseId}`
* **Authorization:** Admin, Owner, Instructor (if assigned)

* **Endpoint:** `DELETE /api/admin/courses/{courseId}`
* **Authorization:** Admin, Owner

### `[Implied by S9]` Admin: Manage Course Categories (CRUD)
* **Endpoint:** `GET /api/course-categories`
* **Authorization:** Public
* **Endpoint:** `POST /api/admin/course-categories`
* **Authorization:** Admin, Owner
* **Endpoint:** `PUT /api/admin/course-categories/{categoryId}`
* **Authorization:** Admin, Owner
* **Endpoint:** `DELETE /api/admin/course-categories/{categoryId}`
* **Authorization:** Admin, Owner

### `[CMS-29-M4-BE]` Instructor: Manage Course Materials (CRUD)
* **Endpoint:** `POST /api/courses/{courseId}/materials`
* **Authorization:** Instructor (must be assigned to the course)

* **Endpoint:** `PUT /api/courses/{courseId}/materials/{materialId}`
* **Authorization:** Instructor (must be assigned)

* **Endpoint:** `DELETE /api/courses/{courseId}/materials/{materialId}`
* **Authorization:** Instructor (must be assigned)


### `[CMS-31-LMS-M5-BE]` Public: List All Courses
* **Endpoint:** `GET /api/courses`
* **Authorization:** Public

* **Endpoint:** `GET /api/courses/{courseId}`
* **Description:** Gets public details for a single course.
* **Authorization:** Public


### `[CMS-33-LMS-M6-BE]` Student: Enroll in Course
* **Endpoint:** `POST /api/enrollments`
* **Authorization:** Student

### `[CMS-35-LMS-M7-BE]` Student: Get Enrolled Course Content
* **Endpoint:** `GET /api/courses/{courseId}/materials`
* **Description:** Retrieves all learning materials for a student's enrolled course.
* **Authorization:** Student

---
## Sprint 5: Should-Have & Could-Have Features
APIs for secondary but important features like reviews, promotions, assignments, exams, etc.

### E-Commerce System (ECS) Additions

#### `[Implied by S1, S2]` Product Reviews
* **Endpoint:** `POST /api/products/{productId}/reviews`
* **Description:** Allows a customer to post a review for a product they purchased.
* **Authorization:** Customer
* **Endpoint:** `GET /api/products/{productId}/reviews`
* **Description:** Gets all approved reviews for a product.
* **Authorization:** Public
* **Endpoint:** `DELETE /api/admin/reviews/{reviewId}`
* **Description:** Allows an admin to delete an inappropriate review.
* **Authorization:** Admin, Owner

#### `[Implied by S3]` Promotions
* **Endpoint:** `POST /api/admin/promotions`
* **Description:** Creates a new promotion or discount code.
* **Authorization:** Admin, Owner
* **Endpoint:** `GET /api/admin/promotions`
* **Description:** Lists all current and past promotions.
* **Authorization:** Admin, Owner

#### `[Implied by S5, S6]` Returns & Refunds
* **Endpoint:** `POST /api/orders/{orderId}/return-requests`
* **Description:** Allows a customer to request a return for an order.
* **Authorization:** Customer
* **Endpoint:** `GET /api/admin/return-requests`
* **Description:** Lists all return requests for administrative processing.
* **Authorization:** Admin, Owner
* **Endpoint:** `POST /api/admin/return-requests/{requestId}/process`
* **Description:** Processes a return request (approve/deny) and triggers a refund if necessary.
* **Authorization:** Admin, Owner

### Learning Management System (LMS) Additions

#### `[Implied by S1, S6]` Assignments
* **Endpoint:** `POST /api/courses/{courseId}/assignments`
* **Description:** An instructor creates a new assignment for a course.
* **Authorization:** Instructor
* **Endpoint:** `GET /api/courses/{courseId}/assignments`
* **Description:** A student retrieves all assignments for an enrolled course.
* **Authorization:** Student
* **Endpoint:** `GET /api/assignments/{assignmentId}/submissions`
* **Description:** An instructor retrieves all student submissions for an assignment.
* **Authorization:** Instructor

#### `[Implied by S2, S6]` Submissions
* **Endpoint:** `POST /api/assignments/{assignmentId}/submissions`
* **Description:** A student submits their work for an assignment.
* **Authorization:** Student
* **Endpoint:** `POST /api/submissions/{submissionId}/grade`
* **Description:** An instructor grades a student's submission.
* **Authorization:** Instructor

#### `[Implied by S3]` Exams
* **Endpoint:** `POST /api/courses/{courseId}/exams`
* **Description:** An instructor creates a new exam for a course.
* **Authorization:** Instructor
* **Endpoint:** `GET /api/courses/{courseId}/exams`
* **Description:** Retrieves exam information for an enrolled course.
* **Authorization:** Student

#### `[Implied by S4]` Exam Attempts
* **Endpoint:** `POST /api/exams/{examId}/attempts`
* **Description:** A student starts or submits an exam attempt.
* **Authorization:** Student
* **Endpoint:** `GET /api/exams/{examId}/attempts/{attemptId}`
* **Description:** Retrieves the result of a student's completed exam attempt.
* **Authorization:** Student, Instructor

#### `[Implied by S8]` Discussion Forums
* **Endpoint:** `POST /api/courses/{courseId}/forums`
* **Description:** Create a new discussion forum within a course.
* **Authorization:** Instructor
* **Endpoint:** `GET /api/forums/{forumId}/posts`
* **Description:** Retrieve all posts within a specific forum.
* **Authorization:** Student, Instructor
* **Endpoint:** `POST /api/forums/{forumId}/posts`
* **Description:** Create a new post or reply to an existing post.
* **Authorization:** Student, Instructor

#### `[Implied by S11]` Certificates
* **Endpoint:** `POST /api/enrollments/{enrollmentId}/generate-certificate`
* **Description:** Generates a certificate if the student has completed the course.
* **Authorization:** Admin, Instructor
* **Endpoint:** `GET /api/certificates/{certificateId}`
* **Description:** A student or admin can retrieve a specific certificate by its URL/ID.
* **Authorization:** Student, Admin