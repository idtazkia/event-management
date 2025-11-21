# Event Management System - Architecture Design Document

## Table of Contents
1. [System Overview](#system-overview)
2. [Technology Stack](#technology-stack)
3. [System Architecture](#system-architecture)
4. [Database Schema](#database-schema)
5. [Security Architecture](#security-architecture)
6. [API Design](#api-design)
7. [File Storage Strategy](#file-storage-strategy)
8. [Integration Points](#integration-points)
9. [Performance Considerations](#performance-considerations)
10. [Deployment Architecture](#deployment-architecture)

---

## System Overview

The Event Management System is a comprehensive platform designed to handle end-to-end event lifecycle management, from invitation creation to attendance tracking. The system supports multiple event types including weddings, corporate events, conferences, parties, and ceremonies.

### Core Capabilities
- **Event Management**: Create and manage events with customizable templates
- **Guest Management**: Individual and bulk guest operations with categorization
- **Invitation System**: Personalized public invitation pages with SEO optimization
- **QR Code System**: Auto-generated QR codes for contactless check-in
- **Attendance Tracking**: Real-time attendance monitoring and analytics
- **Role-Based Access Control**: Multi-user support with granular permissions

---

## Technology Stack

### Backend Technologies

#### Core Framework
- **Java 25 LTS**: Latest long-term support release with enhanced performance and language features
- **Spring Boot 4.0**: Recently GA release with modern features and improvements
- **Spring Framework 6.x**: Core dependency injection and application framework

#### Spring Ecosystem
```xml
<!-- Core Spring Boot Starters -->
spring-boot-starter-web          (REST APIs & Web MVC)
spring-boot-starter-data-jpa     (Data persistence)
spring-boot-starter-security     (Authentication & Authorization)
spring-boot-starter-validation   (Bean validation)
spring-boot-starter-thymeleaf    (Server-side templating)
spring-boot-starter-mail         (Email functionality)
```

#### Database & Persistence
- **PostgreSQL 17**: Primary database with advanced features (UUID, JSONB, full-text search)
- **Spring Data JPA**: Data access abstraction with repository pattern
- **Hibernate 6.x**: JPA implementation with advanced caching
- **Flyway**: Database version control and migration management
- **HikariCP**: High-performance JDBC connection pooling

#### Frontend & Templating
- **Thymeleaf 3.x**: Modern server-side Java template engine
- **Thymeleaf Layout Dialect (ultraq)**: Layout management for Thymeleaf templates
- **Bootstrap 5**: Responsive CSS framework
- **DataTables**: Advanced table plugin with sorting, filtering, pagination
- **SweetAlert2**: Beautiful modal dialogs and alerts

#### File Processing & Media
- **Apache POI 5.x**: Excel file processing (.xlsx, .xls)
  - `poi`: Core library
  - `poi-ooxml`: Office Open XML support
- **ZXing (Zebra Crossing)**: QR code generation and scanning
- **Thumbnailator**: Image resizing and compression
- **Jakarta Validation**: Bean validation API

#### Development & Documentation
- **Lombok**: Reduce boilerplate code (@Data, @Builder, @Slf4j)
- **MapStruct**: Type-safe bean mapping for DTOs
- **Springdoc OpenAPI**: API documentation generation (Swagger UI)
- **Spring Boot DevTools**: Hot reload and development utilities

#### Testing
- **JUnit 5**: Unit testing framework
- **Mockito**: Mocking framework for unit tests
- **Spring Test**: Integration testing support
- **TestContainers**: Database integration tests with containerized PostgreSQL
- **REST Assured**: API testing library

#### Build & Dependencies
- **Maven 3.9+** or **Gradle 8.x**: Build automation
- **Maven Wrapper** / **Gradle Wrapper**: Version consistency

### Infrastructure

#### Application Server
- **Embedded Tomcat 10.x**: Default servlet container in Spring Boot 4.0
- Alternatives: Jetty, Undertow

#### Monitoring & Observability
- **Spring Boot Actuator**: Production-ready endpoints for monitoring
- **Micrometer**: Application metrics collection
- **SLF4J + Logback**: Logging framework

#### Caching (Optional for Scale)
- **Caffeine**: In-memory caching
- **Redis**: Distributed caching for multi-instance deployments

---

## System Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Admin Users<br/>Web Browser]
        B[Event Guests<br/>Mobile/Desktop Browser]
        C[QR Scanner<br/>Mobile Device]
    end

    subgraph "Application Layer"
        D[Spring Boot Application]
        E[Spring Security<br/>Authentication & Authorization]
        F[REST Controllers]
        G[Thymeleaf Views]
        H[Service Layer]
        I[Repository Layer]
    end

    subgraph "Data Layer"
        J[(PostgreSQL 17<br/>Primary Database)]
        K[File Storage<br/>Local/Cloud]
    end

    subgraph "External Services"
        L[Google Maps API]
        M[SMTP Server<br/>Email Service]
        N[WhatsApp API]
    end

    A --> E
    B --> G
    C --> F
    E --> F
    E --> G
    F --> H
    G --> H
    H --> I
    I --> J
    H --> K
    H --> L
    H --> M
    H --> N

    style D fill:#4A90E2
    style J fill:#336791
    style E fill:#68A063
```

### Layered Architecture Pattern

```mermaid
graph LR
    subgraph "Presentation Layer"
        A[REST Controllers]
        B[Thymeleaf Controllers]
        C[DTO/View Models]
    end

    subgraph "Business Layer"
        D[Service Interfaces]
        E[Service Implementations]
        F[Business Logic]
        G[Validation]
    end

    subgraph "Persistence Layer"
        H[JPA Repositories]
        I[Entity Models]
        J[Query Methods]
    end

    subgraph "Infrastructure Layer"
        K[Security Config]
        L[File Storage]
        M[Email Service]
        N[External APIs]
    end

    A --> D
    B --> D
    D --> E
    E --> F
    E --> G
    E --> H
    E --> L
    E --> M
    E --> N
    H --> I

    style A fill:#FFD700
    style E fill:#4A90E2
    style H fill:#68A063
    style K fill:#E74C3C
```

### Component Diagram

```mermaid
graph TB
    subgraph "Core Modules"
        A[Authentication Module]
        B[Event Management Module]
        C[Guest Management Module]
        D[Invitation Module]
        E[Attendance Module]
        F[User Management Module]
    end

    subgraph "Shared Modules"
        G[Security Module]
        H[File Upload Module]
        I[Email Module]
        J[QR Code Module]
        K[Excel Processing Module]
    end

    subgraph "Utilities"
        L[Phone Normalizer]
        M[Code Generator]
        N[Slug Generator]
        O[Image Processor]
    end

    B --> G
    C --> G
    C --> J
    C --> K
    D --> J
    E --> J
    F --> G
    C --> L
    C --> M
    B --> N
    D --> I
    B --> H
    C --> H
    D --> O

    style G fill:#E74C3C
    style J fill:#9B59B6
    style K fill:#3498DB
```

---

## Database Schema

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : assigned_to
    ROLE ||--o{ ROLE_PERMISSION : has
    PERMISSION ||--o{ ROLE_PERMISSION : granted_to

    EVENT ||--o{ GUEST : contains
    EVENT ||--o{ EVENT_SCHEDULE : has
    EVENT ||--o{ GUEST_CATEGORY : categorizes

    GUEST_CATEGORY ||--o{ GUEST : groups
    GUEST ||--o| ATTENDANCE : tracks
    GUEST ||--o| CONFIRMATION : receives

    WEB_SETTING ||--o{ MEDIA : uses
    EVENT ||--o{ MEDIA : includes

    USER {
        uuid id PK
        varchar name
        varchar email UK
        varchar password
        varchar phone
        text information
        varchar profile_photo
        boolean email_verified
        timestamp email_verified_at
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    ROLE {
        uuid id PK
        varchar name UK
        text description
        timestamp created_at
        timestamp updated_at
    }

    PERMISSION {
        uuid id PK
        varchar name UK
        varchar module
        varchar action
        text description
        timestamp created_at
    }

    USER_ROLE {
        uuid user_id FK
        uuid role_id FK
        timestamp assigned_at
    }

    ROLE_PERMISSION {
        uuid role_id FK
        uuid permission_id FK
        timestamp granted_at
    }

    EVENT {
        uuid id PK
        varchar title
        varchar slug UK
        text description
        varchar event_type
        timestamp event_datetime
        varchar address
        text maps_embed
        varchar maps_link
        text invitation_text_head
        text invitation_text_body
        text invitation_text_footer
        text terms
        text footer_content
        varchar icon
        varchar header_icon
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    GUEST_CATEGORY {
        uuid id PK
        uuid event_id FK
        varchar name
        text description
        int display_order
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    GUEST {
        uuid id PK
        uuid event_id FK
        uuid category_id FK
        varchar guest_type
        varchar code UK
        varchar slug
        varchar name
        varchar email
        varchar phone
        text information
        varchar organization
        varchar title
        jsonb additional_info
        boolean invitation_status
        timestamp last_view
        boolean presence
        varchar qr_code
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    CONFIRMATION {
        uuid id PK
        uuid guest_id FK
        varchar name
        varchar email
        varchar phone
        int plus_count
        text notes
        varchar confirmation_status
        timestamp confirmed_at
        timestamp created_at
    }

    ATTENDANCE {
        uuid id PK
        uuid guest_id FK
        timestamp checked_in_at
        varchar check_in_method
        varchar checked_in_by
        text notes
    }

    EVENT_SCHEDULE {
        uuid id PK
        uuid event_id FK
        varchar title
        text description
        timestamp start_time
        timestamp end_time
        int display_order
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    WEB_SETTING {
        uuid id PK
        jsonb social_media_links
        varchar banner_image
        varchar welcome_image
        varchar content_image
        varchar background_music
        timestamp created_at
        timestamp updated_at
    }

    MEDIA {
        uuid id PK
        varchar entity_type
        uuid entity_id
        varchar file_name
        varchar file_path
        varchar file_type
        bigint file_size
        varchar mime_type
        varchar collection_name
        timestamp created_at
    }
```

### Database Schema Details

#### Core Tables

##### **users**
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(50),
    information TEXT,
    profile_photo VARCHAR(500),
    email_verified BOOLEAN DEFAULT FALSE,
    email_verified_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_deleted_at ON users(deleted_at);
```

##### **roles**
```sql
CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

##### **permissions**
```sql
CREATE TABLE permissions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    module VARCHAR(50) NOT NULL,
    action VARCHAR(50) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_permissions_module_action ON permissions(module, action);
```

##### **user_roles**
```sql
CREATE TABLE user_roles (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, role_id)
);
```

##### **role_permissions**
```sql
CREATE TABLE role_permissions (
    role_id UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    granted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (role_id, permission_id)
);
```

##### **events**
```sql
CREATE TABLE events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    description TEXT,
    event_type VARCHAR(50) NOT NULL,
    event_datetime TIMESTAMP NOT NULL,
    address TEXT,
    maps_embed TEXT,
    maps_link VARCHAR(500),
    invitation_text_head TEXT,
    invitation_text_body TEXT,
    invitation_text_footer TEXT,
    terms TEXT,
    footer_content TEXT,
    icon VARCHAR(500),
    header_icon VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_events_slug ON events(slug);
CREATE INDEX idx_events_event_type ON events(event_type);
CREATE INDEX idx_events_deleted_at ON events(deleted_at);
```

##### **guest_categories**
```sql
CREATE TABLE guest_categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    display_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_guest_categories_event_id ON guest_categories(event_id);
CREATE INDEX idx_guest_categories_deleted_at ON guest_categories(deleted_at);
```

##### **guests**
```sql
CREATE TABLE guests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    category_id UUID REFERENCES guest_categories(id) ON DELETE SET NULL,
    guest_type VARCHAR(50) DEFAULT 'individual',
    code VARCHAR(100) UNIQUE NOT NULL,
    slug VARCHAR(255),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(50),
    information TEXT,
    organization VARCHAR(255),
    title VARCHAR(100),
    additional_info JSONB,
    invitation_status BOOLEAN DEFAULT TRUE,
    last_view TIMESTAMP,
    presence BOOLEAN DEFAULT FALSE,
    qr_code TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_guests_event_id ON guests(event_id);
CREATE INDEX idx_guests_category_id ON guests(category_id);
CREATE INDEX idx_guests_code ON guests(code);
CREATE INDEX idx_guests_email ON guests(email);
CREATE INDEX idx_guests_phone ON guests(phone);
CREATE INDEX idx_guests_invitation_status ON guests(invitation_status);
CREATE INDEX idx_guests_presence ON guests(presence);
CREATE INDEX idx_guests_deleted_at ON guests(deleted_at);
CREATE INDEX idx_guests_additional_info ON guests USING GIN(additional_info);
```

##### **confirmations**
```sql
CREATE TABLE confirmations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    guest_id UUID NOT NULL REFERENCES guests(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255),
    phone VARCHAR(50),
    plus_count INT DEFAULT 0,
    notes TEXT,
    confirmation_status VARCHAR(50) DEFAULT 'confirmed',
    confirmed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_confirmations_guest_id ON confirmations(guest_id);
CREATE INDEX idx_confirmations_confirmed_at ON confirmations(confirmed_at);
```

##### **attendances**
```sql
CREATE TABLE attendances (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    guest_id UUID UNIQUE NOT NULL REFERENCES guests(id) ON DELETE CASCADE,
    checked_in_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    check_in_method VARCHAR(50) DEFAULT 'qr_code',
    checked_in_by VARCHAR(255),
    notes TEXT
);

CREATE INDEX idx_attendances_guest_id ON attendances(guest_id);
CREATE INDEX idx_attendances_checked_in_at ON attendances(checked_in_at);
```

##### **event_schedules**
```sql
CREATE TABLE event_schedules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP,
    display_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP
);

CREATE INDEX idx_event_schedules_event_id ON event_schedules(event_id);
CREATE INDEX idx_event_schedules_start_time ON event_schedules(start_time);
CREATE INDEX idx_event_schedules_deleted_at ON event_schedules(deleted_at);
```

##### **web_settings**
```sql
CREATE TABLE web_settings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    social_media_links JSONB,
    banner_image VARCHAR(500),
    welcome_image VARCHAR(500),
    content_image VARCHAR(500),
    background_music VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

##### **media**
```sql
CREATE TABLE media (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(100) NOT NULL,
    entity_id UUID NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    file_path VARCHAR(500) NOT NULL,
    file_type VARCHAR(50) NOT NULL,
    file_size BIGINT,
    mime_type VARCHAR(100),
    collection_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_media_entity ON media(entity_type, entity_id);
CREATE INDEX idx_media_collection ON media(collection_name);
```

### PostgreSQL 17 Specific Features

#### UUID Generation
```sql
-- Use built-in gen_random_uuid() function (no extension required in PG 17)
ALTER TABLE users ALTER COLUMN id SET DEFAULT gen_random_uuid();
```

#### JSONB Indexing
```sql
-- GIN index for JSONB queries
CREATE INDEX idx_guests_additional_info ON guests USING GIN(additional_info);
CREATE INDEX idx_web_settings_social_media ON web_settings USING GIN(social_media_links);
```

#### Full-Text Search
```sql
-- Add full-text search capabilities
ALTER TABLE guests ADD COLUMN search_vector tsvector;

CREATE INDEX idx_guests_search ON guests USING GIN(search_vector);

-- Update trigger for search vector
CREATE OR REPLACE FUNCTION guests_search_trigger() RETURNS trigger AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', COALESCE(NEW.name, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.email, '')), 'B') ||
        setweight(to_tsvector('english', COALESCE(NEW.organization, '')), 'C');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER guests_search_update
    BEFORE INSERT OR UPDATE ON guests
    FOR EACH ROW
    EXECUTE FUNCTION guests_search_trigger();
```

---

## Security Architecture

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Controller
    participant S as SecurityFilter
    participant A as AuthService
    participant DB as Database

    U->>C: POST /login (email, password)
    C->>S: Authentication Request
    S->>A: Authenticate User
    A->>DB: Find User by Email
    DB-->>A: User Entity
    A->>A: Verify Password (BCrypt)
    alt Authentication Success
        A->>A: Generate Session/JWT
        A-->>S: Authentication Success
        S-->>C: Security Context
        C-->>U: Redirect to Dashboard
    else Authentication Failure
        A-->>S: Authentication Failed
        S-->>C: 401 Unauthorized
        C-->>U: Error Message
    end
```

### Authorization Model

```mermaid
graph LR
    A[User] --> B[User_Role]
    B --> C[Role]
    C --> D[Role_Permission]
    D --> E[Permission]

    E --> F{Permission Format}
    F --> G[module-action]

    G --> H[Examples]
    H --> I[event-create]
    H --> J[guest-update]
    H --> K[user-delete]

    style A fill:#3498DB
    style C fill:#E74C3C
    style E fill:#2ECC71
```

### Permission Structure

**Format**: `{module}-{action}`

**Modules**:
- `user` - User management
- `role` - Role management
- `permission` - Permission management
- `event` - Event management
- `guest` - Guest management
- `category` - Category management
- `schedule` - Schedule management
- `attendance` - Attendance tracking
- `settings` - System settings

**Actions**:
- `index` - List/view all
- `create` - Create new
- `read` - View single
- `update` - Edit existing
- `delete` - Remove

**Examples**:
```
event-create
guest-update
user-delete
attendance-index
settings-update
```

### Security Configuration

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/invitation/**", "/checkin/**").permitAll()
                .requestMatchers("/admin/**").authenticated()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/admin/dashboard")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutUrl("/logout")
                .logoutSuccessUrl("/")
                .permitAll()
            )
            .csrf(csrf -> csrf.csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse()))
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
                .maximumSessions(1)
            );

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(12);
    }
}
```

---

## API Design

### RESTful API Structure

```mermaid
graph TD
    A[API Endpoints] --> B[Public APIs]
    A --> C[Admin APIs]

    B --> D[/invitation/{slug}]
    B --> E[/invitation/{eventId}/confirm]
    B --> F[/checkin/{guestId}]

    C --> G[/admin/events]
    C --> H[/admin/guests]
    C --> I[/admin/attendance]
    C --> J[/admin/users]
    C --> K[/admin/roles]
    C --> L[/admin/settings]

    G --> M[CRUD Operations]
    H --> N[CRUD + Import/Export]
    I --> O[Tracking Operations]
    J --> P[User Management]
    K --> Q[RBAC Operations]
    L --> R[Configuration]

    style B fill:#2ECC71
    style C fill:#E74C3C
```

### API Endpoint Categories

#### **Public Endpoints**
```
GET  /                                  - Landing page
GET  /invitation/{slug}?to={code}      - Personalized invitation page
POST /invitation/{eventId}/confirm     - Guest confirmation form
GET  /checkin/{guestId}                - QR code check-in
```

#### **Authentication Endpoints**
```
GET  /login                            - Login page
POST /login                            - Authenticate user
GET  /logout                           - Logout user
POST /password/reset                   - Password reset request
POST /password/reset/confirm           - Confirm password reset
```

#### **Admin Endpoints** (Prefix: `/admin`)

**Dashboard**
```
GET  /admin/dashboard                  - Main dashboard with metrics
```

**Events**
```
GET    /admin/events                   - List all events
GET    /admin/events/create            - Create event form
POST   /admin/events                   - Store new event
GET    /admin/events/{id}              - View event details
GET    /admin/events/{id}/edit         - Edit event form
PUT    /admin/events/{id}              - Update event
DELETE /admin/events/{id}              - Delete event (soft)
```

**Guests**
```
GET    /admin/events/{id}/guests                    - List guests for event
GET    /admin/events/{id}/guests/create             - Create guest form
POST   /admin/events/{id}/guests                    - Store new guest
GET    /admin/events/{id}/guests/{guestId}          - View guest details
GET    /admin/events/{id}/guests/{guestId}/edit     - Edit guest form
PUT    /admin/events/{id}/guests/{guestId}          - Update guest
DELETE /admin/events/{id}/guests/{guestId}          - Delete guest (soft)
POST   /admin/events/{id}/guests/import             - Import from Excel
GET    /admin/events/{id}/guests/export             - Export to Excel
PUT    /admin/events/{id}/guests/{guestId}/toggle-invitation - Toggle status
POST   /admin/events/{id}/guests/{guestId}/reset-qr - Reset QR code
```

**Guest Categories**
```
GET    /admin/events/{id}/categories                - List categories
POST   /admin/events/{id}/categories                - Create category
PUT    /admin/events/{id}/categories/{categoryId}   - Update category
DELETE /admin/events/{id}/categories/{categoryId}   - Delete category
```

**Event Schedules**
```
GET    /admin/events/{id}/schedules                 - List schedules
POST   /admin/events/{id}/schedules                 - Create schedule item
PUT    /admin/events/{id}/schedules/{itemId}        - Update schedule item
DELETE /admin/events/{id}/schedules/{itemId}        - Delete schedule item
POST   /admin/events/{id}/schedules/reorder         - Reorder items
```

**Attendance**
```
GET    /admin/events/{id}/attendance                - Attendance dashboard
POST   /admin/events/{id}/attendance/{guestId}      - Manual check-in
DELETE /admin/events/{id}/attendance/{guestId}      - Reset attendance
GET    /admin/events/{id}/attendance/export         - Export attendance report
```

**Users**
```
GET    /admin/users                   - List users
POST   /admin/users                   - Create user
GET    /admin/users/{id}              - View user
PUT    /admin/users/{id}              - Update user
DELETE /admin/users/{id}              - Delete user
GET    /admin/profile                 - View own profile
PUT    /admin/profile                 - Update own profile
PUT    /admin/profile/password        - Change password
```

**Roles & Permissions**
```
GET    /admin/roles                   - List roles
POST   /admin/roles                   - Create role
GET    /admin/roles/{id}              - View role
PUT    /admin/roles/{id}              - Update role
DELETE /admin/roles/{id}              - Delete role
PUT    /admin/roles/{id}/permissions  - Assign permissions
GET    /admin/permissions             - List all permissions
```

**Settings**
```
GET    /admin/settings                - View settings
PUT    /admin/settings                - Update settings
POST   /admin/settings/media          - Upload media
```

### Response Format

**Success Response**
```json
{
  "success": true,
  "message": "Operation completed successfully",
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "John Doe",
    "email": "john@example.com"
  },
  "timestamp": "2025-11-21T10:30:00Z"
}
```

**Error Response**
```json
{
  "success": false,
  "message": "Validation failed",
  "errors": {
    "email": "Email is required",
    "name": "Name must be at least 3 characters"
  },
  "timestamp": "2025-11-21T10:30:00Z"
}
```

---

## File Storage Strategy

### Storage Architecture

```mermaid
graph TB
    A[File Upload Request] --> B{Environment}

    B -->|Development| C[Local File System]
    B -->|Production| D[Cloud Storage]

    C --> E[/uploads/images]
    C --> F[/uploads/documents]
    C --> G[/uploads/audio]

    D --> H[Amazon S3]
    D --> I[Google Cloud Storage]
    D --> J[Azure Blob Storage]

    H --> K[Bucket: events-images]
    H --> L[Bucket: events-documents]
    H --> M[Bucket: events-media]

    style C fill:#3498DB
    style D fill:#E74C3C
```

### Directory Structure

```
uploads/
├── events/
│   ├── icons/
│   │   └── {event-uuid}/
│   │       └── {filename}.{ext}
│   ├── headers/
│   │   └── {event-uuid}/
│   │       └── {filename}.{ext}
│   └── schedules/
│       └── {event-uuid}/
│           └── {filename}.{ext}
├── guests/
│   ├── qrcodes/
│   │   └── {guest-uuid}.png
│   └── imports/
│       └── {timestamp}_{filename}.xlsx
├── users/
│   └── profiles/
│       └── {user-uuid}/
│           └── {filename}.{ext}
├── settings/
│   ├── banners/
│   │   └── {filename}.{ext}
│   ├── welcome/
│   │   └── {filename}.{ext}
│   └── music/
│       └── {filename}.mp3
└── temp/
    └── {uuid}_{filename}
```

### File Validation Rules

**Images**
- Allowed formats: JPEG, PNG, GIF, WebP
- Max size: 5MB
- Min dimensions: 100x100
- Max dimensions: 4096x4096
- Auto-resize to standard sizes:
  - Thumbnails: 300x300
  - Medium: 959x625
  - Large: 1920x1080

**Audio**
- Allowed formats: MP3
- Max size: 10MB
- Max duration: 10 minutes

**Documents**
- Allowed formats: XLSX, XLS
- Max size: 10MB
- Validation: Column headers, row count

---

## Integration Points

### Google Maps Integration

```mermaid
sequenceDiagram
    participant A as Admin
    participant S as System
    participant G as Google Maps API

    A->>S: Enter event address
    S->>G: Geocoding API Request
    G-->>S: Coordinates + Formatted Address
    S->>S: Generate Maps Embed URL
    S->>S: Generate Maps Link URL
    S-->>A: Preview Map

    Note over S,G: Invitation Page

    participant U as Guest
    U->>S: View Invitation
    S-->>U: Render Embedded Map
    U->>S: Click "Directions"
    S->>G: Redirect to Google Maps
    G-->>U: Navigation in Maps App
```

**Implementation**:
```java
@Service
public class MapsService {

    private static final String MAPS_EMBED_URL =
        "https://www.google.com/maps/embed/v1/place?key={apiKey}&q={address}";

    private static final String MAPS_LINK_URL =
        "https://www.google.com/maps/search/?api=1&query={coordinates}";

    public String generateEmbedUrl(String address) {
        return MAPS_EMBED_URL
            .replace("{apiKey}", mapsApiKey)
            .replace("{address}", URLEncoder.encode(address, UTF_8));
    }

    public String generateDirectionsLink(String latitude, String longitude) {
        return MAPS_LINK_URL
            .replace("{coordinates}", latitude + "," + longitude);
    }
}
```

### WhatsApp Integration

**Direct messaging link format**:
```
https://api.whatsapp.com/send?phone={phone}&text={message}
```

**Example usage**:
```java
@Service
public class WhatsAppService {

    public String generateInvitationLink(Guest guest, Event event, String invitationUrl) {
        String message = String.format(
            "Halo %s! Anda diundang ke %s pada %s. Lihat undangan: %s",
            guest.getName(),
            event.getTitle(),
            formatDateTime(event.getEventDatetime()),
            invitationUrl
        );

        String phone = normalizePhone(guest.getPhone());
        return String.format(
            "https://api.whatsapp.com/send?phone=%s&text=%s",
            phone,
            URLEncoder.encode(message, UTF_8)
        );
    }
}
```

### Email Integration (SMTP)

```yaml
# application.yml
spring:
  mail:
    host: smtp.gmail.com
    port: 587
    username: ${MAIL_USERNAME}
    password: ${MAIL_PASSWORD}
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
```

**Use cases**:
- Password reset emails
- Email verification
- Optional: Invitation emails with personalized links

---

## Performance Considerations

### Database Optimization

```mermaid
graph LR
    A[Performance Strategy] --> B[Indexing]
    A --> C[Connection Pooling]
    A --> D[Query Optimization]
    A --> E[Caching]

    B --> F[UUID Primary Keys]
    B --> G[Foreign Key Indexes]
    B --> H[Search Indexes]

    C --> I[HikariCP]
    C --> J[Min: 5 connections]
    C --> K[Max: 20 connections]

    D --> L[JPA Query Methods]
    D --> M[Pagination]
    D --> N[Lazy Loading]

    E --> O[Caffeine In-Memory]
    E --> P[Redis Distributed]
    E --> Q[Spring Cache]

    style A fill:#3498DB
    style B fill:#2ECC71
    style C fill:#E74C3C
    style D fill:#F39C12
    style E fill:#9B59B6
```

### Caching Strategy

**Cache Layers**:

1. **Application Cache** (Caffeine)
   ```java
   @Cacheable(value = "events", key = "#slug")
   public Event findBySlug(String slug) {
       return eventRepository.findBySlug(slug);
   }

   @Cacheable(value = "guests", key = "#eventId + '-' + #code")
   public Guest findByEventAndCode(UUID eventId, String code) {
       return guestRepository.findByEventIdAndCode(eventId, code);
   }
   ```

2. **Static Resources**
   - Browser caching headers
   - CDN for images and static assets
   - Gzip compression

3. **Database Query Cache**
   - Hibernate second-level cache
   - Query result caching

### Performance Targets

| Metric | Target | Strategy |
|--------|--------|----------|
| Page Load Time | < 2 seconds | CDN, image optimization, lazy loading |
| API Response Time | < 500ms | Indexing, caching, query optimization |
| Concurrent Users | 1,000+ | Connection pooling, horizontal scaling |
| Guests per Event | 10,000+ | Pagination, efficient queries, indexing |
| Database Connections | 5-20 | HikariCP connection pool |
| Cache Hit Ratio | > 80% | Strategic cache invalidation |
| QR Code Generation | < 100ms | In-memory generation, caching |
| Excel Import (1000 rows) | < 10 seconds | Batch processing, async processing |

### Pagination Strategy

```java
@GetMapping("/admin/events/{id}/guests")
public Page<GuestDTO> listGuests(
    @PathVariable UUID id,
    @RequestParam(defaultValue = "0") int page,
    @RequestParam(defaultValue = "50") int size,
    @RequestParam(required = false) String search,
    @RequestParam(required = false) String category,
    @RequestParam(required = false) Boolean invitationStatus
) {
    Pageable pageable = PageRequest.of(page, size, Sort.by("name").ascending());
    return guestService.findByEventWithFilters(id, search, category, invitationStatus, pageable);
}
```

---

## Deployment Architecture

### Deployment Diagram

```mermaid
graph TB
    subgraph "Load Balancer"
        A[Nginx / AWS ALB]
    end

    subgraph "Application Tier"
        B[Spring Boot Instance 1]
        C[Spring Boot Instance 2]
        D[Spring Boot Instance N]
    end

    subgraph "Data Tier"
        E[(PostgreSQL 17<br/>Primary)]
        F[(PostgreSQL 17<br/>Replica)]
    end

    subgraph "Cache Tier"
        G[Redis Cluster]
    end

    subgraph "Storage Tier"
        H[S3 / Cloud Storage]
    end

    subgraph "Monitoring"
        I[Prometheus]
        J[Grafana]
        K[ELK Stack]
    end

    A --> B
    A --> C
    A --> D

    B --> E
    C --> E
    D --> E

    B --> F
    C --> F
    D --> F

    B --> G
    C --> G
    D --> G

    B --> H
    C --> H
    D --> H

    B --> I
    C --> I
    D --> I

    I --> J
    B --> K
    C --> K
    D --> K

    style A fill:#3498DB
    style E fill:#336791
    style G fill:#DC382D
    style H fill:#FF9900
```

### Environment Configuration

#### Development
```yaml
spring:
  profiles:
    active: dev
  datasource:
    url: jdbc:postgresql://localhost:5432/eventmgmt_dev
    username: dev_user
    password: dev_password
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
  devtools:
    restart:
      enabled: true
```

#### Production
```yaml
spring:
  profiles:
    active: prod
  datasource:
    url: ${DATABASE_URL}
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
  jpa:
    show-sql: false
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
    validate-on-migrate: true
```

### System Requirements

#### Minimum (Development)
- CPU: 2 cores
- RAM: 2GB
- Disk: 10GB SSD
- Java 25 LTS
- PostgreSQL 17

#### Recommended (Production)
- CPU: 4+ cores
- RAM: 8GB+
- Disk: 50GB+ SSD
- Java 25 LTS
- PostgreSQL 17 with replication
- Redis 7.x for caching
- CDN for static assets

### Docker Deployment

```dockerfile
# Dockerfile
FROM eclipse-temurin:25-jdk-alpine AS build
WORKDIR /app
COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .
COPY src src
RUN ./mvnw clean package -DskipTests

FROM eclipse-temurin:25-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```yaml
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: eventmgmt
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      DATABASE_URL: jdbc:postgresql://postgres:5432/eventmgmt
      DATABASE_USERNAME: postgres
      DATABASE_PASSWORD: postgres
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on:
      - postgres
      - redis

volumes:
  postgres_data:
```

### Monitoring & Observability

```yaml
# application.yml - Actuator Configuration
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
  health:
    db:
      enabled: true
    diskspace:
      enabled: true
```

**Key Metrics to Monitor**:
- JVM metrics (heap, threads, garbage collection)
- Database connection pool metrics
- HTTP request metrics (latency, error rate)
- Custom business metrics (guests created, check-ins per hour)
- System metrics (CPU, memory, disk I/O)

---

## Migration from Laravel

### Component Mapping

| Laravel | Spring Boot 4.0 |
|---------|-----------------|
| Eloquent ORM | Spring Data JPA + Hibernate |
| Blade Templates | Thymeleaf + Layout Dialect |
| Routes (web.php) | @Controller / @RestController |
| Middleware | Filter / HandlerInterceptor |
| Validation | @Valid + Jakarta Validation |
| Spatie Permission | Spring Security + Custom RBAC |
| Maatwebsite Excel | Apache POI |
| Laravel Mix | Maven/Gradle + Frontend build tools |
| Artisan Commands | Spring Boot CLI / Custom Commands |
| Migrations | Flyway Migrations |
| Queues | Spring @Async / Spring Batch |
| Broadcasting | WebSocket / Server-Sent Events |
| Cache | Spring Cache + Caffeine/Redis |
| Storage | Spring Resource + Cloud Storage |

---

## Conclusion

This architecture design provides a comprehensive blueprint for building a scalable, secure, and maintainable Event Management System using modern Spring Boot 4.0 and Java 25 LTS technologies. The system leverages PostgreSQL 17's advanced features, follows RESTful API best practices, and implements robust security with role-based access control.

### Key Architectural Decisions

1. **Spring Boot 4.0**: Latest GA release with modern features
2. **Java 25 LTS**: Long-term support with enhanced performance
3. **PostgreSQL 17**: Advanced JSONB, UUID, and full-text search capabilities
4. **Flyway**: Database version control and migration management
5. **UUID Primary Keys**: Distributed system compatibility
6. **Soft Deletes**: Data retention and audit trail
7. **JSONB for Flexibility**: Dynamic fields without schema changes
8. **QR Code System**: Contactless attendance tracking
9. **Layered Architecture**: Clear separation of concerns
10. **RESTful APIs**: Standard HTTP methods and status codes

### Next Steps

1. **Implementation Phase**: Set up Spring Boot project with dependencies
2. **Database Setup**: Create PostgreSQL database and run Flyway migrations
3. **Core Module Development**: Implement authentication, events, guests modules
4. **Testing**: Unit tests, integration tests, performance tests
5. **Frontend Development**: Thymeleaf templates with Bootstrap 5
6. **Deployment**: Docker containers, CI/CD pipeline
7. **Monitoring**: Set up Prometheus + Grafana
8. **Documentation**: API docs with Springdoc OpenAPI

---

**Document Version**: 1.0
**Last Updated**: 2025-11-21
**Technology Stack**: Spring Boot 4.0, Java 25 LTS, PostgreSQL 17
