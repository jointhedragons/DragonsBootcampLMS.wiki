

## Overview

The Learning System is designed to provide an adaptive learning environment, leveraging artificial intelligence for data collection and analysis. The platform facilitates seamless integration with streaming services for delivering lectures and third-party book services for resource accessibility. ALS supports both web and mobile platforms, ensuring a versatile and accessible learning experience.

---

## Features

- **AI Integration**: Utilize AI for data collection, analysis, and personalized learning experiences.
- **Streaming Services**: Integrate with third-party streaming services to deliver lectures and other video content.
- **Resource Integration**: Integrate with external book services to provide easy access to learning resources.
- **User Roles**: Support for multiple user roles including students and instructors.
- **Course Management**: Create, read, update, and delete courses with associated lectures and tasks.
- **Lecture Management**: Add, update, and delete lectures within a course.
- **Task Management**: Add, update, and delete tasks within a lecture.
- **Content Management**: Add, update, and delete additional content within lectures.
- **Authentication**: Secure user authentication with JWT tokens.
- **Data Persistence**: Use PostgreSQL for reliable and scalable data storage.
- **Role-Based Access Control**: Middleware to ensure access control based on user roles.

---

## Technology Stack

- **Backend**: Node.js
- **Database**: PostgreSQL
- **ORM**: Sequelize
- **Authentication**: JWT
- **Web Framework**: Express.js
- **AI Integration**: Custom AI models and APIs
- **Streaming Services**: Third-party integration (Webex)
- **Book Services**: Third-party integration (Example 'Google Books API' )

---

## Project Structure

```plaintext
/config
    /config.js
    /database.js
/Controllers
    /authController.js
    /userController.js
    /userPreferencesController.js
/middlewares
    /globalErrorHandler.js
    /validatorMiddleware.js
/Models
    /ai_insight.js
    /book_resource.js
    /chat_message.js
    /content.js
    /course.js
    /discussion_post.js
    /discussion_thread.js
    /index.js
    /lecture.js
    /notification.js
    /streaming_content.js
    /task.js
    /user.js
    /user_activity.js
    /user_preference.js
    /user_profile.js
/Routes
    /authRoutes.js
    /index.js
    /userRoutes.js
/seeders
    /20240721154806-demo-user.js
/Services
    /Mailer.js
/utils
    /ApiError.js
    /GenerateOTP.js
    /validators
    /verifyRole.js
/server.js
/.env
/.gitignore
/.sequelizerc
/package-lock.json
/package.json
```

### Explanation:

- **/config**: Configuration files for the application.
  - `config.js`: General configuration settings.
  - `database.js`: Database configuration.

- **/Controllers**: Controllers handle the business logic for different parts of the application.
  - `authController.js`: Handles authentication-related logic.
  - `userController.js`: Manages user-related operations.
  - `userPreferencesController.js`: Manages user preferences.

- **/middlewares**: Middleware functions for handling requests and errors.
  - `globalErrorHandler.js`: Global error handling middleware.
  - `validatorMiddleware.js`: Middleware for validating requests.

- **/Models**: Sequelize models representing different entities in the database.
  - Various model files (e.g., `user.js`, `course.js`, `lecture.js`) define the schema and relationships of the entities.

- **/Routes**: Route definitions for the application.
  - `authRoutes.js`: Authentication-related routes.
  - `index.js`: Base routes.
  - `userRoutes.js`: User-related routes.

- **/seeders**: Seed data for populating the database during development.
  - `20240721154806-demo-user.js`: Seeder for demo user data.

- **/Services**: Service files providing additional functionality.
  - `Mailer.js`: Service for sending emails.

- **/utils**: Utility functions and helpers.
  - `ApiError.js`: Custom error handling.
  - `GenerateOTP.js`: Utility for generating OTPs.
  - `validators`: Custom validators.
  - `verifyRole.js`: Middleware to verify user roles.

- **server.js**: Entry point of the application.
- **.env**: Environment variables.
- **.gitignore**: Files and directories to be ignored by Git.
- **.sequelizerc**: Sequelize configuration.
- **package-lock.json**: Lock file for npm dependencies.
- **package.json**: npm package configuration file.

---

## API Endpoints

### Authentication

- **POST** `/auth/signup`
  - Description: Register a new user and send OTP.
  - Request Body: `{ "username": "string", "email": "string", "password": "string", "role": "string" }`
  - Response: `{ "message": "User registered successfully", "userId": "integer" }`

- **POST** `/auth/verifyOtp`
  - Description: Verify OTP.
  - Request Body: `{ "email": "string", "otp": "string" }`
  - Response: `{ "message": "OTP verified successfully" }`

- **POST** `/auth/forgotpassword`
  - Description: Forgot password.
  - Request Body: `{ "email": "string" }`
  - Response: `{ "message": "OTP sent to email" }`

- **POST** `/auth/resetpassword`
  - Description: Reset password.
  - Request Body: `{ "email": "string", "otp": "string", "newPassword": "string" }`
  - Response: `{ "message": "Password reset successfully" }`

- **POST** `/auth/login`
  - Description: Login a user.
  - Request Body: `{ "email": "string", "password": "string" }`
  - Response: `{ "token": "JWT token" }`

### Users

- **GET** `/user`
  - Description: Get all users.
  - Response: `[ { "id": "integer", "username": "string", "email": "string", "role": "string" }, ... ]`

- **GET** `/user/preferences`
  - Description: Get user preferences.
  - Headers: `{ "Authorization": "Bearer JWT token" }`
  - Response: `{ "preferences": { ... } }`

- **PUT** `/user/preferences`
  - Description: Update user preferences.
  - Headers: `{ "Authorization": "Bearer JWT token" }`
  - Request Body: `{ "preferences": { ... } }`
  - Response: `{ "message": "Preferences updated successfully" }`

### Courses

- **POST** `/courses`
  - Description: Create a new course with lectures and tasks.
  - Request Body: `{ "name": "string", "description": "string", "educatorId": "integer", "lectures": [...] }`
  - Response: `{ "message": "Course created successfully", "course": { ... } }`

- **GET** `/courses`
  - Description: Get all courses.
  - Response: `[ { "id": "integer", "name": "string", "description": "string", "educatorId": "integer", "lecturesCount": "integer" }, ... ]`

- **PUT** `/courses/:id`
  - Description: Update a course.
  - Request Body: `{ "name": "string", "description": "string", "educatorId": "integer" }`
  - Response: `{ "message": "Course updated successfully", "course": { ... } }`

- **DELETE** `/courses/:id`
  - Description: Delete a course.
  - Response: `{ "message": "Course deleted successfully" }`

### Lectures

- **POST** `/courses/:courseId/lectures`
  - Description: Add a lecture to a course.
  - Request Body: `{ "timeFrom": "datetime", "timeTo": "datetime", "type": "string", "text": "string", "recordedLink": "string", "order": "integer" }`
  - Response: `{ "message": "Lecture added successfully", "lecture": { ... } }`

- **GET** `/courses/:courseId/lectures`
  - Description: Get all lectures for a course.
  - Response: `[ { "id": "integer", "timeFrom": "datetime", "timeTo": "datetime", "type": "string", "text": "string", "recordedLink": "string", "order": "integer" }, ... ]`

- **PUT** `/lectures/:id`
  - Description: Update a lecture.
  - Request Body: `{ "timeFrom": "datetime", "timeTo": "datetime", "type": "string", "text": "string", "recordedLink": "string", "order": "integer" }`
  - Response: `{ "message": "Lecture updated successfully", "lecture": { ... } }`

- **DELETE** `/lectures/:id`
  - Description: Delete a lecture.
  - Response: `{ "message": "Lecture deleted successfully" }`

### Tasks

- **POST** `/lectures/:lectureId/tasks`
  - Description: Add a task to a lecture.
 

 - Request Body: `{ "type": "string", "description": "string", "text": "string", "testcases": "json", "options": "json", "answer": "string", "timeFrom": "datetime", "timeTo": "datetime" }`
  - Response: `{ "message": "Task added successfully", "task": { ... } }`

- **GET** `/lectures/:lectureId/tasks`
  - Description: Get all tasks for a lecture.
  - Response: `[ { "id": "integer", "type": "string", "description": "string", "text": "string", "testcases": "json", "options": "json", "answer": "string", "timeFrom": "datetime", "timeTo": "datetime" }, ... ]`

- **PUT** `/tasks/:id`
  - Description: Update a task.
  - Request Body: `{ "type": "string", "description": "string", "text": "string", "testcases": "json", "options": "json", "answer": "string", "timeFrom": "datetime", "timeTo": "datetime" }`
  - Response: `{ "message": "Task updated successfully", "task": { ... } }`

- **DELETE** `/tasks/:id`
  - Description: Delete a task.
  - Response: `{ "message": "Task deleted successfully" }`

---

## New Features to Come

- **Calendar System**: Integration of a calendar system for scheduling meetings and events.
- **Mobile Application**: Development of a mobile application for both iOS and Android platforms.
- **Advanced Analytics**: Enhanced analytics dashboard for educators and administrators.
- **Gamification**: Adding gamification elements to improve user engagement and motivation.

---