# Student CRUD Application

A full-stack Student Management System built with Spring Boot (backend) and React (frontend).

## Project Structure

```
student-crud-backend/     # Spring Boot REST API
student-crud-frontend/    # React frontend application
```

## Features

- ✅ Create new students
- ✅ View all students in a table
- ✅ Edit existing student information
- ✅ Delete students with confirmation
- ✅ Professional responsive UI
- ✅ Error handling and loading states
- ✅ Form validation
- ✅ Success/error messages

## Backend (Spring Boot)

### Requirements
- Java 11 or higher
- MySQL database
- Maven

### Setup
1. Ensure MySQL is running on localhost:3306
2. Create database named `studentdb`
3. Update `application.properties` with your MySQL credentials if needed
4. Run the application: `mvn spring-boot:run`
5. Backend will be available at: `http://localhost:8088`

### API Endpoints
- `GET /api/students` - Get all students
- `POST /api/students` - Create new student
- `GET /api/students/{id}` - Get student by ID
- `PUT /api/students/{id}` - Update student
- `DELETE /api/students/{id}` - Delete student

## Frontend (React)

### Requirements
- Node.js 14 or higher
- npm or yarn

### Setup
1. Navigate to the frontend directory: `cd student-crud-frontend`
2. Install dependencies: `npm install`
3. Start development server: `npm start`
4. Frontend will be available at: `http://localhost:3000`

### Technologies Used
- React 19.1.1
- Axios for HTTP requests
- CSS3 for styling
- Responsive design

## How to Run the Complete Application

1. **Start the Backend:**
   ```bash
   cd student-crud-backend
   mvn spring-boot:run
   ```

2. **Start the Frontend:**
   ```bash
   cd student-crud-frontend
   npm start
   ```

3. **Access the Application:**
   - Open your browser and go to `http://localhost:3000`
   - The React app will automatically connect to the Spring Boot backend on port 8088

## Features Overview

### One-Page Design
The entire application runs on a single page with:
- Form section for adding/editing students
- Table section for displaying all students
- Real-time updates without page refresh

### Error Handling
- Connection error messages if backend is not running
- Form validation
- Confirmation dialogs for delete operations
- Loading states during API calls

### Professional UI
- Modern, clean design
- Responsive layout for mobile and desktop
- Color-coded buttons for different actions
- Hover effects and smooth transitions
- Professional typography and spacing

## Student Data Model

```json
{
  "id": 1,
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com"
}
```

## Troubleshooting

### Backend Issues
- Ensure MySQL is running and accessible
- Check if port 8088 is available
- Verify database credentials in `application.properties`

### Frontend Issues
- Ensure backend is running on port 8088
- Check browser console for error messages
- Verify axios requests are reaching the correct endpoints

### CORS Issues
The backend is configured with `@CrossOrigin("*")` to allow requests from the React development server.

## Development Notes

- The frontend uses axios interceptors for request/response logging
- All API calls are centralized in `services/studentService.js`
- CSS is organized with responsive design principles
- Form validation is handled both client-side and server-side

Enjoy using the Student Management System! 🎓
