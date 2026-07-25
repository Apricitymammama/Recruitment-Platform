# Recruitment Platform

A full-stack recruitment management system for employers and job seekers, featuring job posting, application tracking, and candidate management.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)

---

## Features

- Job search with advanced filtering
- Application management and tracking
- Interview scheduling
- JWT-based authentication with role-based access
- Analytics dashboard
- Responsive design

 ---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, TypeScript, Ant Design |
| Backend | Spring Boot, Java 17 |
| Database | MySQL 8.0 |
| Auth | JWT, Spring Security |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login and get JWT |
| GET | /api/jobs | List all active jobs |
| POST | /api/jobs | Create job posting |
| POST | /api/applications | Submit application |
| PATCH | /api/applications/:id/status | Update status |

---

## Getting Started

```bash
git clone https://github.com/Apricitymammama/Recruitment-Platform.git
cd Recruitment-Platform

# Backend
cd src/backend
./mvnw spring-boot:run

# Frontend
cd ../frontend
npm install && npm start
```

---

## Future Improvements

- Resume parsing with NLP
- AI-powered candidate matching
- Video interview integration
- Mobile app with React Native

 ---

## License

MIT License
