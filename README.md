# LoopFreight — Smart Logistics & Fleet Management Platform

LoopFreight is a smart logistics and transportation platform designed to support logistics operations through digital technology, application-based management, and integrated fleet-tracking capabilities.

The platform combines a Laravel-powered backend application with a dedicated GPS tracking infrastructure built using Node.js and TypeScript.

🌐 **Live Website:** https://useloopfreight.com/

---

## Project Overview

LoopFreight is designed to support logistics operations through a connected software ecosystem.

The project consists of two major engineering components:

1. **Main Logistics Platform:** A Laravel-based application responsible for backend services, APIs, business logic, and application management.
2. **GPS Fleet Tracking System:** A dedicated tracking infrastructure that communicates with GPS tracking devices and integrates tracking information with the main platform.

---

## Key Features & Engineering Components

### 1. Main Logistics Platform

- Laravel 12 backend development.
- RESTful API development.
- Application business logic and backend services.
- Database management and application integration.
- Logistics management workflows.
- Dashboard and application functionality.

### 2. GPS Fleet Tracking System

Developed a separate GPS tracking infrastructure to support vehicle monitoring and tracking-device communication.

Key components include:

- GT06 GPS tracker integration.
- TCP server implementation for GPS device communication.
- Node.js and TypeScript connector.
- Express.js monitoring and metrics endpoint.
- Laravel backend integration.
- GPS tracking data processing and communication.
- PM2 process management.

### 3. GPS Device Communication

The tracking infrastructure communicates with GT06-compatible GPS tracking devices over TCP.

This provides the foundation for receiving device information and integrating tracking data into the wider logistics platform.

### 4. Backend Integration

The main Laravel application communicates with the dedicated Node.js tracking connector through an internal service integration.

This architecture separates the main application responsibilities from GPS device communication.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Laravel 12 | Main backend framework |
| PHP | Server-side development |
| MySQL | Database management |
| REST APIs | Application communication |
| Node.js | GPS tracking connector |
| TypeScript | Connector development |
| Express.js | Monitoring endpoint |
| TCP/IP | GPS device communication |
| GT06 Protocol | GPS tracker integration |
| PM2 | Node.js process management |
| Git | Version control |

---

## System Architecture

The project uses a separated architecture for its main application and GPS tracking infrastructure.

```text
             LOOPFREIGHT ECOSYSTEM
                      |
          +-----------+-----------+
          |                       |
          v                       v
   MAIN APPLICATION         GPS TRACKING SYSTEM
          |                       |
          v                       v
    Laravel 12 API          Node.js Connector
          |                       |
          v                       v
       MySQL DB              TCP Server
                                  |
                                  v
                           GT06 GPS Devices
                                  |
                                  v
                         Tracking Data Processing
                                  |
                                  v
                         Laravel Integration
```

The separation allows the main application and GPS tracking connector to operate as distinct services.

---

## Screenshots

Screenshots of the LoopFreight application and fleet-tracking interfaces are included in the repository.

### Main Platform

![LoopFreight Homepage](screenshots/homepage.png)

![LoopFreight Dashboard](screenshots/dashboard.png)

### Logistics Management

![Logistics Management](screenshots/logistics-management.png)

### GPS Fleet Tracking

![Fleet Tracking Dashboard](screenshots/fleet-dashboard.png)

![Live Vehicle Tracking](screenshots/live-tracking.png)

![Vehicle Details](screenshots/vehicle-details.png)

---

## Development Highlights

This project demonstrates practical experience in:

- Full-stack application development.
- Laravel backend architecture.
- REST API development and integration.
- Database design and management.
- Google Map.
- Backend service integration.
- Process management and deployment with PM2.
- Separation of application and device communication services.

---

## Project Links

**Main Website:** https://useloopfreight.com/


---

## Repository Information

This repository serves as a public portfolio presentation of the LoopFreight project.

Production application source code, internal service configurations, credentials, and sensitive infrastructure details are maintained separately in private repositories.

---

## Author

**White King**

Full-Stack Web Developer | Laravel | PHP | Node.js | API Development | GPS Integration

GitHub: https://github.com/white-king1

---

*LoopFreight — Connecting logistics operations with smart technology.*
