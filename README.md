# StuCompla - Campus Second-hand Trading and Communication Platform

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5.7-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue.js](https://img.shields.io/badge/Vue.js-2.x-brightgreen.svg)](https://vuejs.org/)

A comprehensive full-stack web application designed for university campuses, integrating student communication forums, anonymous confession walls, and second-hand item trading marketplace.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

## Overview

StuCompla is a modern campus platform that combines three essential services for university students:

1. **Campus Communication Forum** - A discussion board where students can create posts, comment, and engage with campus topics
2. **Confession Wall** - An anonymous platform for students to share confessions (with admin moderation)
3. **Second-hand Marketplace** - A trading platform for buying and selling used items within the campus community

The system features separate interfaces for regular users and administrators, with comprehensive management capabilities for content moderation, user management, and analytics.

## Features

### Student Features

#### Campus Forum
- Create, edit, and delete posts
- Comment on posts and engage in discussions
- Save favorite posts for later reference
- Browse and search through campus topics

#### Confession Wall
- Submit anonymous confessions
- Browse approved confessions
- Track submission status

#### Second-hand Marketplace
- Search and browse available items
- Purchase items from other students
- List items for sale
- Manage buying and selling orders
- Track transaction history

#### Personal Center
- View and manage all posts
- Track comments and replies
- Access saved/favorited content
- Manage listed products
- View purchase and sales orders

### Administrator Features

#### Dashboard
- Real-time statistics visualization using Echarts
- Monitor products, posts, users, confessions, orders, and comments
- System health and activity metrics

#### User Management
- Manage student accounts
- Manage administrator accounts
- User permissions and roles

#### Content Moderation
- Review and manage posts
- Moderate comments
- Approve or reject confession submissions
- Export data for analysis

#### Marketplace Management
- Oversee product listings
- Manage orders and transactions
- Handle disputes and reports

## Technology Stack

### Backend
- **Framework**: Spring Boot 2.5.7
- **ORM**: MyBatis-Plus 3.4.3.4
- **Security**: Apache Shiro 1.3.2
- **Authentication**: JWT (JSON Web Tokens)
- **Database**: MySQL 5.7+
- **Cache**: Redis
- **API Documentation**: Swagger 3.0
- **Build Tool**: Maven

### Frontend
- **Framework**: Vue.js 2.x
- **UI Library**: Element-UI
- **Charts**: Echarts
- **HTTP Client**: Axios
- **State Management**: Vuex
- **Routing**: Vue Router
- **Build Tool**: Vue CLI / Webpack

## System Architecture

The application follows a modern three-tier architecture:

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│  ┌──────────────────┐      ┌──────────────────┐        │
│  │  User Frontend   │      │  Admin Frontend  │        │
│  │  (Port 8080)     │      │  (Port 9528)     │        │
│  └──────────────────┘      └──────────────────┘        │
└─────────────────────────────────────────────────────────┘
                          │
                    REST API (JWT)
                          │
┌─────────────────────────────────────────────────────────┐
│                  Application Layer                       │
│              Spring Boot Backend                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐             │
│  │Controller│→ │ Service  │→ │   DAO    │             │
│  └──────────┘  └──────────┘  └──────────┘             │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                   Data Layer                             │
│  ┌──────────────────┐      ┌──────────────────┐        │
│  │  MySQL Database  │      │  Redis Cache     │        │
│  └──────────────────┘      └──────────────────┘        │
└─────────────────────────────────────────────────────────┘
```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)**: Version 1.8 or higher
- **Maven**: Version 3.6+ for dependency management
- **MySQL**: Version 5.7 or higher
- **Redis**: Latest stable version
- **Node.js**: Version 10+ (with npm)
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/ZzxShaw/stuSecond-public.git
cd stuSecond-public
```

### 2. Database Setup

Create a MySQL database and import the SQL schema:

```bash
# Create database
mysql -u root -p
CREATE DATABASE stucompla CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Import SQL file (locate the .sql file in the project)
mysql -u root -p stucompla < database.sql
```

### 3. Redis Setup

Ensure Redis is running on your system:

```bash
# Start Redis server
redis-server

# Verify Redis is running
redis-cli ping
# Should return: PONG
```

### 4. Backend Setup

```bash
cd stucompla-rear2-feature-v0.0.1

# Install dependencies
mvn clean install

# The backend will be configured in the next section
```

### 5. Frontend Setup

#### User Frontend
```bash
cd stucompla-front-feature-v0.0.1
npm install
```

#### Admin Frontend
```bash
cd admin/stucompla-front-admin-feature-v0.0.1
npm install
```

## Configuration

### Backend Configuration

Edit `stucompla-rear2-feature-v0.0.1/src/main/resources/application.yml`:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/stucompla?useUnicode=true&characterEncoding=utf-8&useSSL=false&serverTimezone=UTC
    username: your_mysql_username
    password: your_mysql_password
    driver-class-name: com.mysql.cj.jdbc.Driver

  redis:
    host: localhost
    port: 6379
    password: # Leave empty if no password
    database: 0

# File upload configuration
file:
  upload-path: /path/to/upload/directory
```

### Frontend Configuration

The frontend applications use environment-specific configuration files:

- `.env.development` - Development environment
- `.env.staging` - Staging environment
- `.env.production` - Production environment

Update the API base URL if needed in these files.

## Running the Application

### Start Backend Server

```bash
cd stucompla-rear2-feature-v0.0.1

# Using Maven
mvn spring-boot:run

# Or using your IDE
# Import the project as a Maven project and run the main application class
```

The backend API will start on the default Spring Boot port (usually 8081 or as configured).

### Start User Frontend

```bash
cd stucompla-front-feature-v0.0.1
npm run dev
```

Access the user interface at: **http://localhost:8080/**

**Default User Credentials:**
- Username: `test1`
- Password: `123456`

### Start Admin Frontend

```bash
cd admin/stucompla-front-admin-feature-v0.0.1
npm run dev
```

Access the admin interface at: **http://localhost:9528/**

**Default Admin Credentials:**
- Username: `xzj4`
- Password: `123456`

## Project Structure

```
stuSecond-public/
├── README.md                                    # This file
├── .gitignore                                   # Git ignore rules
├── .gitattributes                               # Git attributes
│
├── stucompla-rear2-feature-v0.0.1/             # Backend (Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/                           # Java source code
│   │   │   │   └── com/mrxu/                   # Main package
│   │   │   └── resources/
│   │   │       └── application.yml             # Configuration file
│   │   └── test/                               # Unit tests
│   ├── pom.xml                                  # Maven dependencies
│   └── target/                                  # Build output (ignored)
│
├── admin/stucompla-front-admin-feature-v0.0.1/ # Admin Frontend (Vue.js)
│   ├── src/
│   │   ├── components/                          # Reusable components
│   │   ├── views/                               # Page components
│   │   ├── router/                              # Route configuration
│   │   ├── store/                               # Vuex store
│   │   ├── api/                                 # API services
│   │   └── utils/                               # Utility functions
│   ├── public/                                  # Static assets
│   ├── package.json                             # npm dependencies
│   └── vue.config.js                            # Vue CLI configuration
│
└── stucompla-front-feature-v0.0.1/             # User Frontend (Vue.js)
    ├── src/                                     # Similar structure to admin
    ├── public/
    ├── package.json
    └── vue.config.js
```

## API Documentation

Once the backend is running, access the Swagger API documentation at:

**http://localhost:8081/swagger-ui/index.html**

(Replace 8081 with your configured backend port)

The API documentation provides:
- Complete endpoint listings
- Request/response schemas
- Interactive API testing
- Authentication requirements

## Screenshots

The application includes comprehensive UI for both users and administrators:

![Screenshot 1](./picture/picture1.png)
![Screenshot 2](./picture/picture2.png)
![Screenshot 3](./picture/picture3.png)

For more screenshots, see the [picture](./picture) directory.

## Development

### Building for Production

#### Backend
```bash
cd stucompla-rear2-feature-v0.0.1
mvn clean package
# JAR file will be in target/ directory
```

#### Frontend
```bash
# User Frontend
cd stucompla-front-feature-v0.0.1
npm run build:prod

# Admin Frontend
cd admin/stucompla-front-admin-feature-v0.0.1
npm run build:prod

# Built files will be in dist/ directory
```

### Running Tests

#### Backend
```bash
cd stucompla-rear2-feature-v0.0.1
mvn test
```

#### Frontend
```bash
# User or Admin Frontend
npm run test:unit
```

### Code Quality

#### Frontend Linting
```bash
npm run lint
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is available for educational and personal use. Please contact the repository owner for commercial use inquiries.

## Support

For questions, issues, or support:

- Open an issue on GitHub
- Contact: gzyr.zixiaoz@gmail.com
- GitHub: [@ZzxShaw](https://github.com/ZzxShaw)

## Acknowledgments

- Spring Boot community for the excellent framework
- Vue.js team for the reactive frontend framework
- Element-UI for the comprehensive UI components
- All contributors and users of this platform

---

**Note**: This is an educational project designed to demonstrate full-stack web development with modern technologies. It showcases integration of multiple features including authentication, authorization, real-time updates, and complex data relationships.
