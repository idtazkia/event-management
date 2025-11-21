# Event Management System

## Overview

Universal event invitation and guest management system for weddings, corporate events, conferences, parties, and ceremonies. A comprehensive platform that manages invitations, confirmations, QR code-based attendance tracking, and real-time event monitoring.

## Key Features

### 🎯 Multi-Purpose Event Management
- Support for various event types: Weddings, Conferences, Graduations, Parties, Corporate Events
- Customizable invitation templates with personalized content
- Event scheduling and agenda management
- Google Maps integration for venue location

### 👥 Advanced Guest Management
- Individual and bulk guest management
- Guest categorization (VIP, Family, Friends, Colleagues, etc.)
- Excel import/export functionality
- Flexible custom fields via JSON storage
- Unique code generation per guest

### 📱 QR Code System
- Auto-generated unique QR codes per guest
- Scannable check-in for attendance tracking
- Real-time attendance monitoring
- Duplicate check-in prevention

### ✉️ Personalized Invitations
- Public invitation pages with custom URLs
- Responsive mobile-first design
- Background music integration
- Social media integration
- SEO optimized with meta tags

### 📊 Real-Time Dashboard
- Attendance tracking metrics
- Confirmation status monitoring
- Guest list filtering and sorting
- Progress visualization

### 🔐 Security & Access Control
- Role-based access control (RBAC)
- Multi-user support with customizable roles
- Session-based or JWT authentication
- Email verification and password reset

## Tech Stack

- **Backend Framework:** Spring Boot 4.0 (Java 25 LTS)
- **Database:** PostgreSQL 17
- **Security:** Spring Security
- **Frontend:** Thymeleaf + Thymeleaf Layout Dialect (ultraq) + Bootstrap 5
- **File Processing:** Apache POI (Excel), ZXing (QR Codes), Thumbnailator (Images)
- **Email:** Spring Mail (SMTP)
- **Database Migrations:** Flyway
- **API Documentation:** Springdoc OpenAPI

## Quick Start

```bash
# Clone the repository
git clone https://github.com/idtazkia/event-management.git
cd event-management

# Configure database in application.properties
# Build and run
./mvnw spring-boot:run
```

## Default Admin Credentials

- **Email:** super@admin.com
- **Password:** superadmin

⚠️ **Important:** Change default credentials after first login!

## Documentation

- [Architecture Design](./ARCHITECTURE.md) - System architecture and database schema
- [API Documentation](./API.md) - REST API endpoints and specifications
- [Developer Guide](./DEVELOPMENT.md) - Setup and development instructions

## Performance

- Support for 10,000+ guests per event
- 1,000+ concurrent users
- Page load time < 2 seconds
- API response time < 500ms

## License

Licensed under the MIT License. See [LICENSE](./LICENSE) file for details.

## Support

For issues and feature requests, please open an issue on GitHub.

---

**Built with Spring Boot for scalable event management**
