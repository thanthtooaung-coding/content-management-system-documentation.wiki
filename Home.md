### **Design Philosophy: The Unified & Role-Based Portal**

The "best" home page for this system is not a single, static page, but a **role-based portal**. Upon login, the system will identify the user's role (Admin, Staff, Customer, etc.) and render a dashboard specifically designed for their primary tasks and goals, as defined in your user stories.

**Core Principles:**

1.  **Clarity and Focus:** Each role sees only what they need. A "Student" is not cluttered with "Product Management," and a "Customer" does not see "Page Requests."
2.  **Action-Oriented Design:** The dashboard surfaces key metrics and pending tasks, prompting users to act on what's most important. This is directly informed by your sprint plans and API endpoints (e.g., displaying data from `GET /api/admin/page-requests`).
3.  **Seamless Integration:** For high-level roles like "Admin," the dashboard provides a single pane of glass to monitor the health and activity of all three subsystems simultaneously.
4.  **Consistent Branding:** A universal header and design language ensures a consistent user experience no matter which part of the system is being used.

---

### **1. The Universal Header (Consistent for All Users)**

This navigation bar is present on every screen after login, providing consistent access to core functionalities based on user stories like `CMS-M3` (Logout) and `CMS-M9` (Profile Management).

* **Left:** **System Logo** (e.g., "Wifi Platform")
* **Center:** **Global Search Bar** (Searches pages, products, or courses depending on user permissions)
* **Right:**
    * **Notifications Icon (Bell):** A badge will indicate new alerts. This is a `Could-Have` feature (`C3`) that adds significant value.
        * *Admin sees:* "New Order #123," "New Page Request from OwnerX."
        * *Student sees:* "Your assignment has been graded."
    * **User Profile Dropdown:**
        * Welcome, \[User Name]!
        * `Manage Profile` (Links to the page built in `CMS-10-M9-FE`)
        * `My Orders` (For Customers, links to page from `CMS-25-M7-FE`)
        * `My Courses` (For Students/Instructors, links to their course list)
        * `Logout` (Executes functionality from `CMS-7-M3-BE`)

---

### **2. The Home Page Dashboard: Views by User Role**

This is the main content of the home page, which changes dynamically.

#### **A. The Admin / Owner Dashboard**

This is the master command center, integrating data from all three subsystems. It directly addresses user story `S1: View Dashboard & Reports`.

**Layout:** A top metrics bar with dashboard cards below.

**Top Metrics Bar (At-a-Glance Overview):**
* **Total Sales (24h):** Fetched from the Orders table.
* **Pending Orders:** `COUNT(*)` from `Order` where `status` is 'pending'.
* **Pending Page Requests:** `COUNT(*)` from `Page_Request` where `status` is 'pending'. (From `CMS-40-M5-BE`)
* **Active Enrollments:** `COUNT(*)` from the `Enrollment` table.

**Dashboard Cards:**

| Card 1: **Content Management (CMS)** | Card 2: **E-Commerce (ECS)** | Card 3: **Learning Management (LMS)** |
| :--- | :--- | :--- |
| **Recent Page Requests** | **Latest Orders** | **Course Activity Snapshot** |
| • "Request for 'Careers Page'" - *Pending* | • Order #1056 - *Processing* | • **Top Course:** Intro to Marketing |
| • "Request for 'About Us'" - *Approved* | • Order #1055 - *Shipped* | • **New Enrollments (24h):** 12 |
| `[ View All Requests ]` (To `CMS-41` page) | `[ View All Orders ]` | `[ View Full LMS Dashboard ]` |
| **Quick Actions** | **Quick Actions** | **Quick Actions** |
| `+ Create Page` (To `CMS-43` page) | `+ Add Product` (To `CMS-15` page) | `+ Create Course` (To `CMS-28` page) |
| ` Manage Staff` (To `CMS-12` page) | ` Manage Promotions` | ` Manage Instructors` |

---

#### **B. The Staff Dashboard**

A task-oriented view focused on processing items assigned by the Admin.

**Layout:** A simple "To-Do List" format.

* **My Pending Tasks**
    * **Page Requests to Process (2):**
        * "Publish approved 'Careers Page'"
        * "Review draft for 'Contact Us'"
        * `[ Go to Page Management ]`
    * **Orders to Confirm (8):**
        * Order #1056 - Awaiting Confirmation
        * Order #1054 - Awaiting Confirmation
        * `[ Go to Order Processing ]` (Uses endpoint from `CMS-11-M11` logic)

---

#### **C. The Customer Dashboard**

This is the E-commerce storefront, designed to drive sales and engagement.

**Layout:** A classic e-commerce home page.

* **Hero Section:** A large banner with a call-to-action (e.g., "New Arrivals - Shop Now!").
* **Product Listing (`/api/products`):**
    * A grid of products built from the component in `CMS-17-M3-FE`.
    * Features like "Featured Products" or "Best Sellers" can be added.
    * Search and category filters are prominent.
* **Easy Access to:**
    * **Shopping Cart:** A persistent icon in the header (from `CMS-21-M5-FE`).
    * **Order History:** A clear link to their `Order History` page (`CMS-25-M7-FE`).

---
#### **D. The Student Dashboard**

A personalized learning hub designed to keep students engaged and on track.

**Layout:** A two-column dashboard.

| Left Column: **My Learning Path** | Right Column: **Deadlines & Activity** |
| :--- | :--- |
| **My Courses** | **Upcoming Deadlines** |
| • **Intro to Python** - *Progress: 75%* | • **Assignment:** Chapter 3 Quiz - *Due: 30 June* |
| • **Graphic Design** - *Progress: 40%* | • **Exam:** Mid-Term Exam - *Due: 5 July* |
| `[ View All My Courses ]` | `[ View Full Calendar ]` |
| **Course Catalog** | **Recent Grades & Feedback** |
| A link or button to the main course catalog page (`CMS-32-LMS-M5-FE`) | • Submission for "Lab 2": **Graded (A-)** |
| | `[ View All Grades ]` |

---
#### **E. The Instructor Dashboard**

A control panel for managing courses and interacting with students.

**Layout:** A two-column dashboard focused on management and grading.

| Left Column: **Course Management** | Right Column: **Student Interaction** |
| :--- | :--- |
| **My Courses** | **Pending Tasks** |
| • Intro to Python (70 Students) | • **12 Ungraded Submissions** for "Assignment 4" |
| • Advanced Algorithms (54 Students) | • **3 New Posts** in "Python Q&A Forum" |
| `[ Manage My Courses ]` (To `CMS-28` page) | `[ Go to Gradebook ]` |
| **Quick Actions** | **Student Engagement** |
| `+ Create Assignment` | `[ View Progress Reports ]` |
| `+ Upload Material` (to `CMS-30` page) | `[ Open Discussion Forums ]` |