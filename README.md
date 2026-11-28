# STARLIGHT – Microservices-Based Room Booking Management System

A web-based monitoring dashboard designed to present the architecture and activity of a microservices-based hospitality and room booking management system.

## Project Overview

STARLIGHT provides a centralized view of the application's microservices architecture, including service discovery, API gateway, user management, property management, reservations, payments, notifications, and database connectivity.

The dashboard also includes an interactive activity tracker that records simulated application activities and maintains them during the current browser tab session using **Session Storage**.

## Architecture

The application follows a microservices-oriented architecture built around Spring Boot and Spring Cloud components.

```text
                 Client / Web Application
                           |
                           v
                      API Gateway
                       Port 8090
                           |
                           v
                 Eureka Discovery Server
                       Port 8761
                           |
          +----------------+----------------+
          |        |        |       |       |
          v        v        v       v       v
        User    Property Reservation Payment Notification
       Service   Service    Service   Service   Service
       :8083     :8082      :8084     :8085     :8086
          |        |        |       |       |
          +--------+--------+-------+-------+
                           |
                           v
                      MySQL Database
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Java / Spring Boot | Backend microservices |
| Spring Cloud Gateway | API request routing |
| Netflix Eureka | Service discovery |
| MySQL | Database layer |
| HTML5 | Dashboard structure |
| CSS3 | Dashboard styling and responsive layout |
| JavaScript | Activity tracking and UI interactions |
| Session Storage | Temporary browser-session data persistence |

## Microservices and Ports

| Service | Port | Endpoint |
|---|---:|---|
| Eureka Discovery Server | 8761 | `http://localhost:8761` |
| API Gateway | 8090 | `http://localhost:8090` |
| User Service | 8083 | `/api/users` |
| Property Service | 8082 | `/api/properties` |
| Reservation Service | 8084 | `/api/reservations` |
| Payment Service | 8085 | `http://localhost:8085` |
| Notification Service | 8086 | `http://localhost:8086` |

## Dashboard Features

- Centralized microservices architecture overview.
- Service endpoint navigation.
- Display of service ports and system components.
- Interactive application activity tracker.
- Request activity counter.
- Last activity display.
- Timestamped activity logs.
- Processing animation and progress indicator.
- Toast notifications.
- Clear Activities functionality.
- Responsive layout for desktop and mobile screens.

## Session Storage Implementation

The dashboard uses the browser's `sessionStorage` API to maintain activity information within the current browser tab session.

### Stored Information

- Total activity count.
- Activity log entries.
- Last recorded activity.

### How It Works

1. When the dashboard loads, it checks Session Storage for previously saved activity information.
2. Existing activity records are restored when available.
3. Whenever a new activity is recorded, the dashboard updates its counter and activity log.
4. Updated information is saved in Session Storage.
5. Refreshing the page in the same tab restores the saved activity information.
6. Selecting **Clear Activities** removes the stored activity data.

**Important:** Session Storage is browser-side temporary storage. It does not provide database synchronization or permanent cloud storage. Data is generally cleared when the tab or browser session ends.

## How to Run

### Option 1: Run the Dashboard Directly

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code.
3. Locate the HTML dashboard file.
4. Open the file in a web browser.

Alternatively, install the **Live Server** extension in VS Code and select **Open with Live Server**.

### Option 2: Connect to the Backend

If the Spring Boot microservices are running locally:

1. Start the Eureka Discovery Server.
2. Start the API Gateway.
3. Start the individual microservices.
4. Ensure the configured MySQL database is available.
5. Open the dashboard in your browser.
6. Use the service links to navigate to the corresponding local endpoints.

## Project Structure

```text
STARLIGHT/
│
├── index.html
│
└── README.md
```

The dashboard can be kept as a standalone HTML application.

## Deployment Demonstration

The dashboard can be hosted as a static website using platforms such as:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

Hosting this dashboard does not automatically deploy the Spring Boot backend or MySQL database.

## Important Notes

- The dashboard's activity tracker demonstrates browser-side activity logging.
- Activity records are not actual backend transaction records.
- Service links require the respective backend services to be running locally.
- The dashboard itself does not verify whether individual microservices are online.
- Cloud hosting of the dashboard should not be represented as a full cloud deployment of the microservices.

## Project

**STARLIGHT – Microservices-Based Room Booking Management System**

Developed as a demonstration of microservices architecture, service discovery, API gateway integration, and application activity monitoring.
