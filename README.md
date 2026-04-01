# LeaveFlow — Leave Scheduler System
**KT_LS_015** | Spring Boot · Spring MVC · MySQL · ReactJS

---

## 📋 Project Overview

LeaveFlow is a full-stack intranet Leave Management System that automates the entire leave workflow — from employee applications to manager approvals, email notifications, leave balance tracking, and reporting.

---

## 🏗️ Tech Stack

| Layer       | Technology                              |
|-------------|----------------------------------------|
| Backend     | Spring Boot 3.2, Spring MVC, Spring Security |
| ORM         | Spring Data JPA / Hibernate            |
| Database    | MySQL 8.x                              |
| Auth        | JWT (JSON Web Tokens)                  |
| Frontend    | ReactJS 18, React Router v6            |
| HTTP Client | Axios                                  |
| Email       | Spring Mail (JavaMailSender)           |

---

## 📁 Project Structure

```
leave-scheduler/
├── backend/                    ← Spring Boot application
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/kt/leave/
│       │   ├── controller/     ← REST API endpoints
│       │   ├── service/        ← Business logic
│       │   ├── repository/     ← JPA repositories
│       │   ├── model/          ← JPA entities
│       │   ├── dto/            ← Request/Response DTOs
│       │   ├── security/       ← JWT filter & utility
│       │   └── config/         ← Security configuration
│       └── resources/
│           └── application.properties
├── frontend/                   ← ReactJS application
│   ├── package.json
│   └── src/
│       ├── pages/              ← Page components
│       ├── components/         ← Shared components (Sidebar)
│       ├── services/           ← API service (Axios)
│       └── context/            ← Auth context
└── database/
    └── init.sql                ← Seed data & holidays
```

---

## ⚙️ Setup & Configuration

### Prerequisites
- Java 17+
- Node.js 18+
- MySQL 8.x
- Maven 3.8+

---

### 1. Database Setup

```sql
CREATE DATABASE leave_scheduler;
```

Then run the seed script:
```bash
mysql -u root -p leave_scheduler < database/init.sql
```

---

### 2. Backend Configuration

Edit `backend/src/main/resources/application.properties`:

```properties
# Database
spring.datasource.url=jdbc:mysql://localhost:3306/leave_scheduler?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

# Email (use Gmail App Password)
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password

# JWT (change this secret in production!)
app.jwt.secret=leaveSchedulerSecretKey2024VeryLongAndSecureSecretKeyForJWT
app.jwt.expiration=86400000   # 24 hours in ms
```

#### Run the backend:
```bash
cd backend
mvn spring-boot:run
```

Backend starts at: **http://localhost:8080**

---

### 3. Frontend Setup

```bash
cd frontend
npm install
npm start
```

Frontend starts at: **http://localhost:3000**

---

## 🔑 Default Credentials

| Username       | Password   | Role    |
|----------------|------------|---------|
| `admin`        | `admin123` | ADMIN   |
| `john.manager` | `manager123` | MANAGER |
| `jane.doe`     | `emp123`   | EMPLOYEE |

> ⚠️ Change all default passwords immediately after first login.

---

## 🚀 Features

### 👤 Employee
- Login & registration with JWT authentication
- Change password after first login
- View leave balance (Annual / Sick / Casual)
- Apply for leave (specify dates, reason, address, superior email)
- View leave history with status tracking
- Withdraw pending or approved leaves
- View public holiday calendar

### 👔 Manager / Business Manager / Managing Director
- All employee features +
- View pending approval requests from team
- Approve or reject with remarks
- View full team leave history with filters
- Leave reports & summary

### 🔧 Admin
- All manager features +
- Create / edit / delete users
- Assign roles and managers
- Add / remove public holidays
- Manage leave balances

### ⚙️ Automated Features
- **Auto-approval**: Pending leaves older than 3 days are auto-approved (runs daily via `@Scheduled`)
- **Annual credit**: Leave balances auto-reset every January 1st
- **Email alerts**: Notifications sent on application, approval, rejection, withdrawal, and credit

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login` | Login & get JWT token |
| POST | `/api/auth/change-password` | Change password |

### Leaves (Employee)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/leaves/apply` | Apply for leave |
| GET | `/api/leaves/my` | My leave history |
| GET | `/api/leaves/balance` | My leave balance |
| PUT | `/api/leaves/{id}/withdraw` | Withdraw application |

### Manager
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/manager/pending` | Pending approvals |
| GET | `/api/manager/team-leaves` | All team leaves |
| PUT | `/api/manager/leaves/{id}/action` | Approve/Reject |

### Reports
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/reports/leave-summary` | Full leave report |

### Holidays
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/holidays` | Get all holidays |
| POST | `/api/holidays` | Add holiday (Admin) |
| DELETE | `/api/holidays/{id}` | Delete holiday (Admin) |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/users` | List all users |
| POST | `/api/admin/users` | Create user |
| PUT | `/api/admin/users/{id}` | Update user |
| DELETE | `/api/admin/users/{id}` | Delete user |

---

## 🔐 Role Hierarchy

```
ADMIN
  └── MANAGING_DIRECTOR
        └── BUSINESS_MANAGER
              └── MANAGER
                    └── EMPLOYEE
```

---

## 📧 Gmail Setup for Email Alerts

1. Enable 2-Factor Authentication on your Gmail account
2. Go to **Google Account → Security → App Passwords**
3. Generate an App Password for "Mail"
4. Use that 16-character password in `application.properties`

---

## 🛠️ Production Notes

- Set `spring.jpa.hibernate.ddl-auto=validate` (not `update`) in production
- Use a strong random JWT secret (64+ characters)
- Configure CORS `allowed-origins` to match your actual frontend domain
- Use HTTPS in production
- Set up proper database backups

---

## 📝 Leave Policy Defaults

| Leave Type | Default Days/Year |
|------------|-------------------|
| Annual     | 21 days           |
| Sick       | 10 days           |
| Casual     | 7 days            |

These can be changed in `application.properties`:
```properties
app.leave.annual-days=21
app.leave.sick-days=10
app.leave.casual-days=7
```

---

*Built with Spring Boot 3.2 + ReactJS 18 · KT_LS_015*
