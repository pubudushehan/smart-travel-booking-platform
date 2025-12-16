# Smart Travel Booking Platform

## Overview
A distributed travel booking backend platform built using Spring Boot 3+ microservices architecture with inter-service communication using REST API, Feign Client, and WebClient.

## Architecture

### Microservices (6)

```
┌─────────────────────────────────────────────────────────────────────┐
│                      SMART TRAVEL PLATFORM                           │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐         ┌──────────────────────────────────┐
│ User Service │◄────────┤   Booking Service (Orchestrator) │
│   (8081)     │ WebClient       (8086)                     │
└──────────────┘         │                                    │
                         │  • Feign Client to Flight & Hotel│
┌──────────────┐         │  • WebClient to User & Notify    │
│Flight Service│◄────────┤                                    │
│   (8082)     │ Feign   │                                    │
└──────────────┘         │                                    │
                         │                                    │
┌──────────────┐         │                                    │
│Hotel Service │◄────────┤                                    │
│   (8083)     │ Feign   │                                    │
└──────────────┘         │                                    │
                         │                                    │
┌──────────────┐         │                                    │
│Notification  │◄────────┤                                    │
│Service(8084) │ WebClient                                   │
└──────────────┘         └──────────────────────────────────┘
                                        ▲
                                        │ WebClient
                                        │
                         ┌──────────────┴───────┐
                         │  Payment Service     │
                         │     (8085)           │
                         └──────────────────────┘
```

### Service Details

| Service | Port | Technology | Description |
|---------|------|------------|-------------|
| **User Service** | 8081 | REST API | Manages user accounts and validation |
| **Flight Service** | 8082 | REST API | Manages flight inventory and reservations |
| **Hotel Service** | 8083 | REST API | Manages hotel inventory and bookings |
| **Notification Service** | 8084 | REST API | Sends notifications (Email/Push) |
| **Payment Service** | 8085 | REST + WebClient | Processes payments and updates booking status |
| **Booking Service** | 8086 | REST + Feign + WebClient | Main orchestrator for travel bookings |

## Communication Patterns

### Feign Client (Declarative REST Client)
- **Booking → Flight Service**: Check availability, reserve seats
- **Booking → Hotel Service**: Check availability, reserve rooms

### WebClient (Reactive REST Client)
- **Booking → User Service**: Validate user, fetch user details
- **Booking → Notification Service**: Send booking notifications
- **Payment → Booking Service**: Update booking status after payment

## Technology Stack

- **Java**: 17+
- **Spring Boot**: 3.2.0
- **Spring Cloud OpenFeign**: For declarative REST clients
- **Spring WebFlux**: For reactive WebClient
- **Spring Data JPA**: For database operations
- **H2 Database**: In-memory database for each service
- **Lombok**: Reduce boilerplate code
- **SpringDoc OpenAPI**: API documentation (Swagger)
- **Maven**: Dependency management

## Prerequisites

- Java 17 or higher
- Maven 3.6+
- Postman (for API testing)

## Project Structure

```
smart-travel-platform/
├── user-service/
│   ├── src/main/java/com/travel/user/
│   │   ├── controller/
│   │   ├── service/
│   │   ├── repository/
│   │   ├── entity/
│   │   ├── dto/
│   │   └── exception/
│   └── pom.xml
├── flight-service/
│   └── [similar structure]
├── hotel-service/
│   └── [similar structure]
├── notification-service/
│   └── [similar structure]
├── payment-service/
│   ├── config/WebClientConfig.java
│   └── [similar structure]
├── booking-service/
│   ├── config/WebClientConfig.java
│   ├── client/FlightServiceClient.java (Feign)
│   ├── client/HotelServiceClient.java (Feign)
│   └── [similar structure]
└── README.md
```

## Setup and Installation

### 1. Clone the Repository
```bash
cd "Assignment 2 - micro"
```

### 2. Build All Services
Each service needs to be built independently:

```bash
# User Service
cd user-service
mvn clean install
cd ..

# Flight Service
cd flight-service
mvn clean install
cd ..

# Hotel Service
cd hotel-service
mvn clean install
cd ..

# Notification Service
cd notification-service
mvn clean install
cd ..

# Payment Service
cd payment-service
mvn clean install
cd ..

# Booking Service
cd booking-service
mvn clean install
cd ..
```

### 3. Start Services in Order

**Important**: Start services in this specific order to ensure dependencies are available:

```bash
# Terminal 1 - User Service
cd user-service
mvn spring-boot:run

# Terminal 2 - Flight Service
cd flight-service
mvn spring-boot:run

# Terminal 3 - Hotel Service
cd hotel-service
mvn spring-boot:run

# Terminal 4 - Notification Service
cd notification-service
mvn spring-boot:run

# Terminal 5 - Payment Service
cd payment-service
mvn spring-boot:run

# Terminal 6 - Booking Service (Start this last)
cd booking-service
mvn spring-boot:run
```

### 4. Verify Services are Running

Check each service at:
- User Service: http://localhost:8081/swagger-ui.html
- Flight Service: http://localhost:8082/swagger-ui.html
- Hotel Service: http://localhost:8083/swagger-ui.html
- Notification Service: http://localhost:8084/swagger-ui.html
- Payment Service: http://localhost:8085/swagger-ui.html
- Booking Service: http://localhost:8086/swagger-ui.html

## Complete Booking Flow

### Step-by-Step Booking Process

```
1. User sends booking request to Booking Service
   POST http://localhost:8086/api/bookings
   {
     "userId": 1,
     "flightId": 1,
     "hotelId": 1,
     "travelDate": "2026-04-08"
   }

2. Booking Service validates user via WebClient
   → GET http://localhost:8081/api/users/1/validate

3. Booking Service checks flight availability via Feign Client
   → GET http://localhost:8082/api/flights/1/check-availability
   → GET http://localhost:8082/api/flights/1

4. Booking Service checks hotel availability via Feign Client
   → GET http://localhost:8083/api/hotels/1/check-availability
   → GET http://localhost:8083/api/hotels/1

5. Booking Service calculates total cost
   Flight (UA782 - New York to Tokyo): $1,250.00
   Hotel (Grand Plaza Tokyo - 1 night): $320.00
   Total: $1,570.00

6. Booking Service creates booking with status "PENDING"

7. Booking Service reserves flight seat via Feign Client
   → POST http://localhost:8082/api/flights/1/reserve

8. Booking Service reserves hotel room via Feign Client
   → POST http://localhost:8083/api/hotels/1/reserve

9. Booking Service sends notification via WebClient
   → POST http://localhost:8084/api/notifications/send
   {
     "userId": 1,
     "bookingId": 1,
     "recipient": "pubudu@example.com",
     "subject": "Your Trip is Confirmed!",
     "message": "Thank you for booking with us. Your journey to Tokyo awaits!",
     "type": "EMAIL"
   }

10. Client processes payment
    POST http://localhost:8085/api/payments/process
    {
      "bookingId": 1,
      "userId": 1,
      "amount": 1570.0,
      "paymentMethod": "CREDIT_CARD"
    }

11. Payment Service updates booking status to "CONFIRMED" via WebClient
    → PUT http://localhost:8086/api/bookings/1/status

12. Final notification sent to user
```

## API Testing with Postman

### Import Postman Collection
1. Open Postman
2. Click **Import**
3. Select `Smart_Travel_Platform.postman_collection.json`
4. Collection will be loaded with all endpoints

### Testing Sequence with Mock Data

**Step 1: Create User**
```http
POST http://localhost:8081/api/users
Content-Type: application/json

{
  "name": "Pubudu Lbopud",
  "email": "pubudu@example.com",
  "phone": "+94726510952",
  "address": "No 89, nVreWn Road, VQipp"
}
```

![Create User Screenshot](Postman%20Screenshots/Create%20User.png)

**Step 2: Create Flight**
```http
POST http://localhost:8082/api/flights
Content-Type: application/json

{
  "flightNumber": "UA782",
  "airline": "United Airlines",
  "origin": "New York",
  "destination": "Tokyo",
  "departureTime": "2026-03-22T09:30:00.000000",
  "arrivalTime": "2026-03-23T13:45:00.000000",
  "price": 1250.0,
  "availableSeats": 35,
  "totalSeats": 180
}
```

![Create Flight Screenshot](Postman%20Screenshots/Create%20flight.png)

**Step 3: Create Hotel**
```http
POST http://localhost:8083/api/hotels
Content-Type: application/json

{
  "name": "Grand Plaza Tokyo",
  "location": "Tokyo",
  "address": "456 Shibuya Boulevard, Minato",
  "starRating": 4,
  "pricePerNight": 320.0,
  "availableRooms": 15,
  "totalRooms": 85,
  "amenities": "WiFi, Pool, Spa, Gym, Restaurant"
}
```

![Create Hotel Screenshot](Postman%20Screenshots/Create%20Hotel.png)

**Step 4: Create Booking (Orchestrated Flow)**
```http
POST http://localhost:8086/api/bookings
Content-Type: application/json

{
  "userId": 1,
  "flightId": 1,
  "hotelId": 1,
  "travelDate": "2026-04-08"
}
```

![Create Booking Screenshot](Postman%20Screenshots/Create%20booking.png)

**Step 5: Process Payment**
```http
POST http://localhost:8085/api/payments/process
Content-Type: application/json

{
  "bookingId": 1,
  "userId": 1,
  "amount": 1570.0,
  "paymentMethod": "CREDIT_CARD"
}
```

![Create Payment Screenshot](Postman%20Screenshots/Create%20Payment.png)

**Step 6: Verify Booking Status**
```http
GET http://localhost:8086/api/bookings/1
```

**Step 7: Check Notifications**
```http
GET http://localhost:8084/api/notifications/user/1
```

![Notification Screenshot](Postman%20Screenshots/Notification.png)

## API Endpoints Summary

### User Service (Port 8081)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/users` | Create new user |
| GET | `/api/users/{id}` | Get user by ID |
| GET | `/api/users` | Get all users |
| GET | `/api/users/{id}/validate` | Validate user exists |

### Flight Service (Port 8082)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/flights` | Create new flight |
| GET | `/api/flights/{id}` | Get flight by ID |
| GET | `/api/flights` | Get all flights |
| GET | `/api/flights/{id}/check-availability` | Check seat availability |
| POST | `/api/flights/{id}/reserve` | Reserve a seat |

### Hotel Service (Port 8083)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/hotels` | Create new hotel |
| GET | `/api/hotels/{id}` | Get hotel by ID |
| GET | `/api/hotels` | Get all hotels |
| GET | `/api/hotels/{id}/check-availability` | Check room availability |
| POST | `/api/hotels/{id}/reserve` | Reserve a room |

### Notification Service (Port 8084)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/notifications/send` | Send notification |
| GET | `/api/notifications` | Get all notifications |
| GET | `/api/notifications/user/{userId}` | Get user notifications |

### Payment Service (Port 8085)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/payments/process` | Process payment |
| GET | `/api/payments/{id}` | Get payment by ID |
| GET | `/api/payments` | Get all payments |
| GET | `/api/payments/booking/{bookingId}` | Get payment by booking |

### Booking Service (Port 8086) - Orchestrator
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/bookings` | Create booking (full flow) |
| GET | `/api/bookings/{id}` | Get booking by ID |
| GET | `/api/bookings` | Get all bookings |
| GET | `/api/bookings/user/{userId}` | Get user bookings |
| PUT | `/api/bookings/{id}/status` | Update booking status |
| DELETE | `/api/bookings/{id}` | Cancel booking |

## Database Access

Each service uses H2 in-memory database. Access H2 console:

- User Service: http://localhost:8081/h2-console
- Flight Service: http://localhost:8082/h2-console
- Hotel Service: http://localhost:8083/h2-console
- Notification Service: http://localhost:8084/h2-console
- Payment Service: http://localhost:8085/h2-console
- Booking Service: http://localhost:8086/h2-console

**Connection Details:**
- JDBC URL: `jdbc:h2:mem:{servicename}db`
- Username: `sa`
- Password: (leave empty)

## Key Features

### ✅ Microservices Architecture
- 6 independent services
- Each service on separate port
- H2 in-memory database per service

### ✅ Inter-Service Communication
- **Feign Client**: Flight & Hotel service calls
- **WebClient**: User, Notification, and Payment calls
- No deprecated RestTemplate used



### ✅ API Documentation
- Swagger UI available for all services
- Interactive API testing

### ✅ Transaction Management
- @Transactional annotations
- Proper rollback handling

### ✅ Validation
- Jakarta Bean Validation
- Custom exceptions

## Error Handling

All services implement comprehensive error handling:

- **ResourceNotFoundException** (404)
- **Validation Errors** (400)
- **Business Logic Errors** (400/409)
- **Service Communication Errors** (503)
- **Generic Exceptions** (500)

## Logging

All services use SLF4J with Logback:
- Request/Response logging
- Service communication logs
- Error tracking



## Communication Flow Summary

```
Booking Service (Main Orchestrator):
├── WebClient → User Service (Validate & Get Details)
├── Feign Client → Flight Service (Check & Reserve)
├── Feign Client → Hotel Service (Check & Reserve)
└── WebClient → Notification Service (Send Notifications)

Payment Service:
└── WebClient → Booking Service (Update Status)
```

## Troubleshooting

### Service Won't Start
- Ensure port is not already in use
- Check Java version: `java -version`
- Verify Maven: `mvn -version`

### Feign Client Errors
- Ensure target service is running
- Check URL in application.yml
- Verify network connectivity

### WebClient Timeout
- Increase timeout in configuration
- Check target service health
- Verify service URLs


## Contributors

Assignment 02 - Microservices Architecture

## License

This project is created for educational purposes.

---



