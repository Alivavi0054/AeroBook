# AeroBook — Full-Stack Flight Booking Platform

![Flight Booking System](docs/banner.png)

A full-stack **Airline Flight Booking & Management System** built with **Spring Boot 3.3 (Java 21)** and a multi-page web frontend. Supports browsing flights, managing aircraft, booking tickets, processing payments, and role-based Customer & Admin portals.

---

## What it does

| Module | Capabilities |
| :--- | :--- |
| **Authentication** | User registration and login secured with Spring Security and JWT tokens (`login.html`, `register.html`). |
| **Flights & Planes** | Create, search, and manage flights and aircraft via `FlightController` and `PlaneController`. |
| **Bookings & Payments** | End-to-end reservation workflow with booking statuses (`BookingStatus`) and payment handling (`payment.html`). |
| **Role Portals** | Dedicated views for customers (`main.html`, `customerProfile.html`) and administrators (`admin.html`). |
| **API Docs** | Interactive Swagger UI via SpringDoc OpenAPI, plus Spring HATEOAS links and centralized exception handling. |

---

## Tech stack

- **Backend:** Java 21, Spring Boot 3.3.2, Spring Data JPA, Spring Security, JWT (`jjwt`), Bean Validation, Spring HATEOAS, SpringDoc OpenAPI
- **Frontend:** HTML5, CSS3, JavaScript (`Frontend/`)

---

## Getting started

### Backend

```sh
cd flight-booking-name
./mvnw spring-boot:run
```

Once running, explore the REST API via Swagger UI at `http://localhost:8080/swagger-ui.html`.

### Frontend

Open `Frontend/main.html` in your browser or serve the `Frontend/` folder with a local static server.

---

## License

This project is licensed under the [MIT License](LICENSE).
