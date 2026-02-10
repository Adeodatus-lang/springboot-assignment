# Spring Boot REST API Assignment

A comprehensive REST API application built with Spring Boot featuring multiple domain endpoints for e-commerce, library, restaurant, student registration, and task management.

## How to Run the Application

1. **Prerequisites**
   - Java 17 or higher
   - Maven 3.6+

2. **Run the application**
   ```bash
   ./mvnw spring-boot:run
   ```
   Or on Windows:
   ```bash
   mvnw.cmd spring-boot:run
   ```

3. **Access the application**
   - API Base URL: `http://localhost:8081`
   - Test Interface: Open `api-test.html` in your browser

## API Endpoints

### Products API

#### Get All Products
- **GET** `/api/products`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999.99,
    "category": "Electronics",
    "inStock": true
  }
]
```

#### Get Product by ID
- **GET** `/api/products/{id}`
- **Response:**
```json
{
  "id": 1,
  "name": "Laptop",
  "price": 999.99,
  "category": "Electronics",
  "inStock": true
}
```

#### Get Products by Category
- **GET** `/api/products/category/{category}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999.99,
    "category": "Electronics",
    "inStock": true
  }
]
```

#### Get In-Stock Products
- **GET** `/api/products/in-stock`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999.99,
    "category": "Electronics",
    "inStock": true
  }
]
```

#### Search Products
- **GET** `/api/products/search?keyword={keyword}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Laptop",
    "price": 999.99,
    "category": "Electronics",
    "inStock": true
  }
]
```

### Books API

#### Get All Books
- **GET** `/api/books`
- **Response:**
```json
[
  {
    "id": 1,
    "title": "Clean Code",
    "author": "Robert Martin",
    "isbn": "978-0132350884",
    "publishedYear": 2008
  }
]
```

#### Get Book by ID
- **GET** `/api/books/{id}`
- **Response:**
```json
{
  "id": 1,
  "title": "Clean Code",
  "author": "Robert Martin",
  "isbn": "978-0132350884",
  "publishedYear": 2008
}
```

#### Search Books by Title
- **GET** `/api/books/search?title={title}`
- **Response:**
```json
[
  {
    "id": 1,
    "title": "Clean Code",
    "author": "Robert Martin",
    "isbn": "978-0132350884",
    "publishedYear": 2008
  }
]
```

### Menu API

#### Get All Menu Items
- **GET** `/api/menu`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Caesar Salad",
    "price": 12.99,
    "category": "Appetizer",
    "available": true
  }
]
```

#### Get Menu Item by ID
- **GET** `/api/menu/{id}`
- **Response:**
```json
{
  "id": 1,
  "name": "Caesar Salad",
  "price": 12.99,
  "category": "Appetizer",
  "available": true
}
```

#### Get Menu Items by Category
- **GET** `/api/menu/category/{category}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Caesar Salad",
    "price": 12.99,
    "category": "Appetizer",
    "available": true
  }
]
```

#### Get Available Menu Items
- **GET** `/api/menu/available?available={true/false}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "Caesar Salad",
    "price": 12.99,
    "category": "Appetizer",
    "available": true
  }
]
```

### Students API

#### Get All Students
- **GET** `/api/students`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "major": "Computer Science",
    "gpa": 3.8
  }
]
```

#### Get Student by ID
- **GET** `/api/students/{id}`
- **Response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "major": "Computer Science",
  "gpa": 3.8
}
```

#### Get Students by Major
- **GET** `/api/students/major/{major}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "major": "Computer Science",
    "gpa": 3.8
  }
]
```

#### Filter Students by GPA
- **GET** `/api/students/filter?gpa={gpa}`
- **Response:**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com",
    "major": "Computer Science",
    "gpa": 3.8
  }
]
```

### Tasks API

#### Get All Tasks
- **GET** `/api/tasks`
- **Response:**
```json
[
  {
    "id": 1,
    "title": "Complete Assignment",
    "description": "Finish the REST API assignment",
    "completed": false,
    "priority": "High"
  }
]
```

#### Get Task by ID
- **GET** `/api/tasks/{id}`
- **Response:**
```json
{
  "id": 1,
  "title": "Complete Assignment",
  "description": "Finish the REST API assignment",
  "completed": false,
  "priority": "High"
}
```

#### Get Tasks by Status
- **GET** `/api/tasks/status/{completed}`
- **Response:**
```json
[
  {
    "id": 1,
    "title": "Complete Assignment",
    "description": "Finish the REST API assignment",
    "completed": false,
    "priority": "High"
  }
]
```

#### Get Tasks by Priority
- **GET** `/api/tasks/priority/{priority}`
- **Response:**
```json
[
  {
    "id": 1,
    "title": "Complete Assignment",
    "description": "Finish the REST API assignment",
    "completed": false,
    "priority": "High"
  }
]
```

#### Create New Task
- **POST** `/api/tasks`
- **Request Body:**
```json
{
  "title": "New Task",
  "description": "Task description",
  "completed": false,
  "priority": "Medium"
}
```
- **Response:**
```json
{
  "id": 2,
  "title": "New Task",
  "description": "Task description",
  "completed": false,
  "priority": "Medium"
}
```

## Testing

Use the included `api-test.html` file to test all endpoints through a web interface, or use tools like Postman or curl to test the API endpoints directly.