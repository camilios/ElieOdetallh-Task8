task-management-platform/
 ├── src/
 │ ├── controllers/
 │ │ ├── authController.js
 │ │ ├── taskController.js
 │ │ ├── userController.js
 │ │ ├── projectController.js
 │ │ └── notificationController.js
 │ ├── models/
 │ │ ├── User.js
 │ │ ├── Task.js
 │ │ ├── Project.js
 │ │ └── Notification.js
 │ ├── routes/
 │ │ ├── auth.js
 │ │ ├── users.js
 │ │ ├── users.js
 │ │ ├── tasks.js
 │ │ └── projects.js 
 │ │
 │ ├── middleware/
 │ │ ├── auth.js
 │ │ ├── validation.js
 │ │ └──  errorHandler.js
 │ ├── utils/
 │ │ ├── cookieService.js
 │ │ ├── passwordService.js
 │ │ └── tokenService.js
 | ├──test/
 │ │  ├──password.js
 │ │  └──tokens.js
 │ └── app.js
 ├──package.json
 ├── .env
 ├── .gitignore
 ├── README.md
 └── package.json

 ## Required Libraries

### Core Dependencies
- **express**: To build the API server and define routes.  
- **mongoose**: To interact with MongoDB using models and schemas.  
- **dotenv**: To load environment variables from the `.env` file.  
- **cookie-parser**: To read and handle cookies for sessions and authentication.  
- **bcryptjs**: To hash passwords before storing them.  
- **jsonwebtoken**: To create and verify JWTs used for authentication.  
- **validator**: To validate emails or other data in schemas or requests.  
- **cors**: To allow frontend applications to access the API.

### Development Dependencies
- **nodemon**: To automatically restart the server on file changes during development. 


## Database Models (Mongoose Schemas)

### **User**
Represents a platform user.

| Field        | Type      | Description                       |
|-------------|----------|-----------------------------------|
| `name`      | String   | User's full name                   |
| `email`     | String   | User's email (unique)             |
| `password`  | String   | Hashed password                    |
| `role`      | String   | Role (enum:'user', 'admin')      |
| `createdAt` | Date     | Account creation date              |
| `updatedAt` | Date     | Last update                        |

---

### **Project**
Represents a project containing tasks and team members.

| Field          | Type        | Description                       |
|----------------|------------|-----------------------------------|
| `name`         | String     | Project title                     |
| `description`  | String     | Optional project description      |
| `owner`        | ObjectId   | Reference to `User` (project owner) |
| `members`      | ObjectId   | Array of `User` references (team members) |
| `createdAt`    | Date       | Creation date                     |
| `updatedAt`    | Date       | Last update                        |

---

### **Task**
Represents a task assigned to a user within a project.

| Field         | Type        | Description                                  |
|---------------|------------|----------------------------------------------|
| `title`       | String     | Task title                                   |
| `description` | String     | Task details                                 |
| `project`     | ObjectId   | Reference to `Project`                       |
| `assignedTo`  | ObjectId   | Reference to `User` (task assignee)         |
| `status`      | String     | Task status (enum: `pending`, `in-progress`, `completed`) |
| `priority`    | String     | Task priority (enum: `low`, `medium`, `high`)     |
| `dueDate`     | Date       | Deadline for the task                        |
| `createdAt`   | Date       | Creation date                                |
| `updatedAt`   | Date       | Last update                                  |

---

### **Notification**
Represents notifications for users about tasks and projects.

| Field       | Type      | Description                           |
|------------|----------|---------------------------------------|
| `user`     | ObjectId | Reference to `User` (recipient)      |
| `message`  | String   | Notification message                  |
| `read`     | Boolean  | Whether the notification has been read |
| `createdAt`| Date     | Notification creation date            |


## POST /api/auth/register
- Method: POST
- Description: Create a new user account
- Authentication: Not required
- Request Body: 
  - name (string, required)
  - email (string, required, must be unique)
  - password (string, required, at least 6 characters)
- Success Response (200): 
  { success: true, message: "User registered successfully", data: { user: {...}, token: "..." } }
- Error Responses:
  - 400: { success: false, error: "Email already exists" }
  - 400: { success: false, error: "Password must be at least 6 characters" }
  - 400: { success: false, error: "All fields are required" }
- Possible User Mistakes:
  - Submitting without filling all required fields
  - Using an email that already exists
  - Entering a weak password

## POST /api/auth/login
- Method: POST
- Description: Login and retrieve JWT token
- Authentication: Not required
- Request Body: 
  - email (string, required)
  - password (string, required)
- Success Response (200): 
  { success: true, message: "Logged in successfully", data: { user: {...}, token: "..." } }
- Error Responses:
  - 400: { success: false, error: "Email does not exist" }
  - 400: { success: false, error: "Incorrect password" }
  - 400: { success: false, error: "All fields are required" }
- Possible User Mistakes:
  - Entering an unregistered email
  - Entering a wrong password
  - Leaving fields empty

## GET /api/users
- Method: GET
- Description: Get all users
- Authentication: Required
- Success Response (200): 
  { success: true, data: [ { user1 }, { user2 }, ... ] }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting to include the auth token
  - Server issues

## GET /api/users/:id
- Method: GET
- Description: Get a specific user by ID
- Authentication: Required
- Success Response (200): 
  { success: true, data: { user } }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "User not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending an invalid or non-existent ID
  - Forgetting to include the auth token

## PUT /api/users/:id
- Method: PUT
- Description: Update user data
- Authentication: Required
- Request Body: 
  - name (string, optional)
  - email (string, optional)
- Success Response (200): 
  { success: true, message: "User updated successfully", data: { user } }
- Error Responses:
  - 400: { success: false, error: "Email already exists" }
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "User not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Using an email that already exists
  - Sending invalid data
  - Forgetting to include the auth token

## POST /api/projects
- Method: POST
- Description: Create a new project and invite members
- Authentication: Required
- Request Body: 
  - name (string, required)
  - description (string, optional)
  - members ([user IDs], optional)
- Success Response (200): 
  { success: true, message: "Project created successfully", data: { project } }
- Error Responses:
  - 400: { success: false, error: "Required fields are incomplete" }
  - 401: { success: false, error: "Authentication required" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting to include the project name
  - Sending invalid member IDs
  - Forgetting to include the auth token

## GET /api/projects
- Method: GET
- Description: Get all projects the user is part of
- Authentication: Required
- Success Response (200): 
  { success: true, data: [ { project1 }, { project2 }, ... ] }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting to include the auth token

## GET /api/projects/:id
- Method: GET
- Description: Get a specific project by ID
- Authentication: Required
- Success Response (200): 
  { success: true, data: { project } }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Project not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending an invalid or non-existent ID
  - Forgetting to include the auth token

## PUT /api/projects/:id
- Method: PUT
- Description: Update project details (name, description, add members)
- Authentication: Required
- Request Body: 
  - name (string, optional)
  - description (string, optional)
  - members ([user IDs], optional)
- Success Response (200): 
  { success: true, message: "Project updated successfully", data: { project } }
- Error Responses:
  - 400: { success: false, error: "Required fields are incomplete" }
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Project not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending invalid data
  - Forgetting to include the auth token

## GET /api/tasks
- Method: GET
- Description: Get all tasks for the logged-in user
- Authentication: Required
- Query Parameters:
  - status (string: 'pending', 'in-progress', 'completed')
  - project (string: project ID)
  - search (string: search in task title)
- Success Response (200): 
  { success: true, data: [ { task1 }, { task2 }, ... ] }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting to include auth token
  - Using invalid status filter
  - Sending empty search query

## POST /api/tasks
- Method: POST
- Description: Create a new task within a project
- Authentication: Required
- Request Body: 
  - title (string, required)
  - description (string, optional)
  - project (string, project ID, required)
  - assignedTo (string, user ID, optional)
  - status (string, enum: 'pending', 'in-progress', 'completed', default: 'pending')
  - priority (string, enum: 'low', 'medium', 'high', default: 'medium')
  - dueDate (date, optional)
- Success Response (200): 
  { success: true, message: "Task created successfully", data: { ...task } }
- Error Responses:
  - 400: { success: false, error: "Required fields are incomplete or invalid" }
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Project or assigned user not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting to include title or project ID
  - Using invalid status or priority value
  - Assigning task to non-existent user
  - Forgetting auth token

## PUT /api/tasks/:id
- Method: PUT
- Description: Update a task's details
- Authentication: Required
- Request Body: 
  - title (string, optional)
  - description (string, optional)
  - assignedTo (string, user ID, optional)
  - status (string, enum: 'pending', 'in-progress', 'completed', optional)
  - priority (string, enum: 'low', 'medium', 'high', optional)
  - dueDate (date, optional)
- Success Response (200): 
  { success: true, message: "Task updated successfully", data: { task } }
- Error Responses:
  - 400: { success: false, error: "Invalid data provided" }
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Task not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending invalid status or priority
  - Assigning task to non-existent user
  - Forgetting auth token

## DELETE /api/tasks/:id
- Method: DELETE
- Description: Delete a task
- Authentication: Required
- Success Response (200): 
  { success: true, message: "Task deleted successfully" }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Task not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending invalid task ID
  - Forgetting auth token

## GET /api/notifications
- Method: GET
- Description: Get all notifications for the logged-in user
- Authentication: Required
- Success Response (200): 
  { success: true, data: [ { notification1 }, { notification2 }, ... ] }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Forgetting auth token

## PUT /api/notifications/:id/read
- Method: PUT
- Description: Mark a notification as read
- Authentication: Required
- Success Response (200): 
  { success: true, message: "Notification marked as read", data: { notification } }
- Error Responses:
  - 401: { success: false, error: "Authentication required" }
  - 404: { success: false, error: "Notification not found" }
  - 500: { success: false, error: "Server error" }
- Possible User Mistakes:
  - Sending invalid notification ID
  - Forgetting auth token


# Middleware

## auth.js
- **Purpose:** Ensure the user is authenticated before accessing any protected route
- **Description:** 
  - Checks for a JWT token in the request header (`Authorization`)
  - Verifies and decodes the token
  - Attaches user data (`req.user`) to the request for further use in routes
- **Possible Errors:**
  - 401: { success: false, error: "Authentication required" } if no token is sent or token is invalid

## validation.js
- **Purpose:** Validate incoming request data
- **Description:**
  - Ensures all required fields are present
  - Validates data types and formats (e.g., email, password)
  - Can be used for creating or updating users, tasks, projects
- **Possible Errors:**
  - 400: { success: false, error: "All fields are required" } when a required field is missing
  - 400: { success: false, error: "Invalid data format" } when data type or format is invalid

## errorHandler.js
- **Purpose:** Handle all general errors in the application
- **Description:**
  - Catches any exceptions or errors in routes
  - Sends an appropriate response to the user with proper status code
  - Prevents server crash due to unhandled errors
- **Possible Errors:**
  - 500: { success: false, error:


# Authentication

## JWT Authentication Strategy
- **Purpose:** Secure API routes and identify users
- **Description:**
  - Uses JSON Web Tokens (JWT) for stateless authentication
  - Tokens are issued upon successful login or registration
  - Token is sent in the `Authorization` header as `Bearer <token>`
  - Middleware (`auth.js`) verifies the token and attaches the user to `req.user`
- **Protected Routes:** All routes that require a logged-in user use this middleware
  - Examples:
    - GET /api/users
    - GET /api/users/:id
    - PUT /api/users/:id
    - POST /api/projects
    - PUT /api/projects/:id
    - GET /api/tasks
    - POST /api/tasks
    - PUT /api/tasks/:id
    - DELETE /api/tasks/:id
    - GET /api/notifications
    - PUT /api/notifications/:id/read
- **Possible Errors:**
  - 401: { success: false, error: "Authentication required" } if the token is missing or invalid
  - 403: { success: false, error: "Access denied" } if the user does not have permission for the route


# Error Handling

## errorHandler.js
- **Purpose:** Handle all general errors in the application and prevent server crashes
- **Description:**
  - Catches any exceptions or errors occurring in routes
  - Determines the error type and sends an appropriate response with the correct HTTP status code
  - Ensures sensitive details are not exposed to the end user
  - Logs errors internally to facilitate debugging
- **Examples of Error Scenarios and Handling:**
  1. **Validation Error:**
     - Example: Missing required field or invalid data type
     - Handling: Return 400 with a clear message to the user
     - Expected Response: { success: false, error: "All fields are required" }
  2. **Authentication Error:**
     - Example: Missing or invalid JWT token
     - Handling: Return 401 with message "Authentication required"
     - Expected Response: { success: false, error: "Authentication required" }
  3. **Not Found Error:**
     - Example: Trying to fetch a user, project, or task that does not exist
     - Handling: Return 404 with an appropriate message
     - Expected Response: { success: false, error: "Resource not found" }
  4. **Server Error:**
     - Example: Unexpected server-side error
     - Handling: Return 500 with a general message
     - Expected Response: { success: false, error: "Server error" }

- **Important Notes:**
  - All errors go through this middleware for consistent handling
  - Errors are logged internally for easier tracking and debugging



