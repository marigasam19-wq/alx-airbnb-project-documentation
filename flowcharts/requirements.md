# Backend Requirement Specifications

This document outlines the technical and functional requirements for the backend features of the **Airbnb Clone** project. The goal is to define how core functionalities (User Authentication, Property Management, and Booking System) will work, including endpoints, data validation, and performance expectations.

---

## 1. User Authentication

### Functional Requirements
- Users must be able to register with name, email, and password.
- Users must be able to log in using valid credentials.
- Authentication tokens (JWT) will be used for session management.

### API Endpoints
- **POST /api/auth/register**  
  - Input: `{ "name": "John Doe", "email": "john@example.com", "password": "123456" }`  
  - Output: `{ "message": "User registered successfully", "token": "<jwt_token>" }`

- **POST /api/auth/login**  
  - Input: `{ "email": "john@example.com", "password": "123456" }`  
  - Output: `{ "message": "Login successful", "token": "<jwt_token>" }`

### Validation Rules
- Email must be unique and valid format.
- Password must be at least 6 characters.
- All required fields must be provided.

### Performance Criteria
- Authentication requests should respond within **500ms** under normal load.
- JWT tokens must expire after a configurable time (e.g., 24 hours).

---

## 2. Property Management

### Functional Requirements
- Hosts can create, update, and delete property listings.
- Properties must include title, description, location, price, and availability.
- Admins may approve or remove listings.

### API Endpoints
- **POST /api/properties** (Host only)  
  - Input: `{ "title": "Beach House", "location": "Mombasa", "price": 150, "availability": true }`  
  - Output: `{ "message": "Property created successfully", "propertyId": "<id>" }`

- **PUT /api/properties/:id** (Host only)  
  - Input: `{ "price": 200, "availability": false }`  
  - Output: `{ "message": "Property updated successfully" }`

- **DELETE /api/properties/:id** (Host only / Admin)  
  - Output: `{ "message": "Property deleted successfully" }`

- **GET /api/properties** (All users)  
  - Output: `[{ "id": 1, "title": "Beach House", "price": 150, "location": "Mombasa" }]`

### Validation Rules
- Title, location, and price are mandatory fields.
- Price must be a positive integer.
- Only the host who created the property can update or delete it.

### Performance Criteria
- Property search queries must return results in under **1 second**.
- Support filtering by location, price, and availability.

---

## 3. Booking System

### Functional Requirements
- Users can book available properties for specific dates.
- System must prevent double booking.
- Users can cancel bookings.
- Payments will be linked to booking confirmations.

### API Endpoints
- **POST /api/bookings**  
  - Input: `{ "propertyId": "123", "userId": "456", "startDate": "2025-09-01", "endDate": "2025-09-05" }`  
  - Output: `{ "message": "Booking confirmed", "bookingId": "<id>" }`

- **GET /api/bookings/:id**  
  - Output: `{ "id": "789", "propertyId": "123", "userId": "456", "status": "confirmed" }`

- **DELETE /api/bookings/:id**  
  - Output: `{ "message": "Booking cancelled" }`

### Validation Rules
- Booking dates must be valid and non-overlapping.
- Start date must be before end date.
- Property must be available during requested period.

### Performance Criteria
- Booking creation must lock the property for the requested dates within **200ms** to avoid race conditions.
- Handle up to **100 concurrent booking requests** without data conflicts.

---

## Summary
These requirements define the expected behavior of **User Authentication, Property Management, and Booking System**. Together, they provide the foundation for a secure, scalable, and user-friendly Airbnb-like backend system.
