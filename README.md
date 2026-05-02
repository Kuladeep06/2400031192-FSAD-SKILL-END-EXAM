# Transport API - Spring Boot Project

This is a Spring Boot REST API application for managing Transport entities with JPA and MySQL database integration.

## Project Structure

```
transport-api/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/klef/fsad/exam/
│   │   │       ├── TransportApiApplication.java (Main class)
│   │   │       ├── entity/
│   │   │       │   └── Transport.java
│   │   │       ├── repository/
│   │   │       │   └── TransportRepository.java
│   │   │       ├── service/
│   │   │       │   └── TransportService.java
│   │   │       └── controller/
│   │   │           └── TransportController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
└── pom.xml
```

## Prerequisites

- Java 11 or higher
- Maven 3.6+
- MySQL Server 5.7+
- Postman (for API testing)

## Setup Instructions

### 1. Database Setup

Create the MySQL database:
```sql
CREATE DATABASE rsadendexam;
```

### 2. Update Database Credentials

Edit `src/main/resources/application.properties`:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/rsadendexam
spring.datasource.username=root
spring.datasource.password=root
```

### 3. Build the Project

```bash
mvn clean install
```

### 4. Run the Application

```bash
mvn spring-boot:run
```

Or:
```bash
java -jar target/transport-api-1.0.0.jar
```

The application will start on `http://localhost:8080`

## API Endpoints

### 1. Add Transport (POST)
```
POST /api/transport/add
Content-Type: application/json

{
    "transportId": 1,
    "name": "Bus A",
    "date": "2026-05-02",
    "status": "Active",
    "description": "City bus",
    "capacity": 50,
    "driverName": "John Doe"
}
```

### 2. Get All Transports (GET)
```
GET /api/transport/all
```

### 3. Get Transport by ID (GET)
```
GET /api/transport/{id}
```

### 4. Update Transport (PUT)
```
PUT /api/transport/{id}
Content-Type: application/json

{
    "name": "Bus B",
    "status": "Inactive"
}
```

### 5. Delete Transport (DELETE)
```
DELETE /api/transport/{id}
```

### 6. Find by Status (GET)
```
GET /api/transport/status/{status}
```

### 7. Find by Driver Name (GET)
```
GET /api/transport/driver/{driverName}
```

## Testing with Postman

1. **POST Request** - Add a transport:
   - Method: POST
   - URL: `http://localhost:8080/api/transport/add`
   - Body (JSON):
   ```json
   {
       "transportId": 1,
       "name": "Bus A",
       "date": "2026-05-02",
       "status": "Active",
       "capacity": 50,
       "driverName": "John Doe"
   }
   ```

2. **DELETE Request** - Delete transport:
   - Method: DELETE
   - URL: `http://localhost:8080/api/transport/1`

## Key Features

✅ POST operation for adding transport (Transport ID must be provided manually)  
✅ DELETE operation for removing transport  
✅ MySQL database integration with JPA  
✅ Package structure: com.klef.fsad.exam  
✅ Database: rsadendexam  
✅ Proper error handling and HTTP status codes  
✅ Repository pattern implementation  
✅ Service layer for business logic  
✅ REST Controller with multiple endpoints  

## Notes

- Transport ID must be provided manually when adding transport data
- Database tables will be auto-created on first run (ddl-auto=update)
- All required fields must be populated before saving
- The application uses Hibernate as the JPA implementation
