**`UniHub`**

---

# **UniHub — University Event Management Platform**

*A microservice-based system for managing university events, user authentication, RSVPs, feedback collection, and notifications.*

---

## Overview

**UniHub** is a full-stack web application built using a **microservice architecture**, designed to streamline event management within a university environment.
It provides:

* Event creation & browsing
* User authentication
* RSVP functionality
* Event feedback collection
* Automated notifications

The system is built collaboratively by a development team using modern web technologies and cloud-based infrastructure.

---

## **Architecture**

UniHub consists of **four backend microservices** and a **frontend client**, each living in its own repository.
All services communicate via HTTP and are independently deployable.

```
                      ┌─────────────────────────┐
                      │       Frontend          │
                      │   (HTML, CSS, JS)       │
                      └───────────┬────────────┘
                                  │
          ┌───────────────────────┼────────────────────────┐
          │                       │                        │
 ┌────────▼─────────┐   ┌────────▼─────────┐     ┌────────▼─────────┐
 │   Auth Service   │   │  Event Service   │     │ Feedback Service │
 │   (PHP + JWT)    │   │ (Node.js + DB)   │     │ (Node.js + SQL)  │
 └────────┬─────────┘   └────────┬─────────┘     └────────┬─────────┘
          │                       │                        │
          └──────────────┬────────┴──────────────┬─────────┘
                         │                       │
                 ┌───────▼────────┐    ┌────────▼────────┐
                 │ Notification    │    │   Databases     │
                 │ Service (.NET)  │    │ MongoDB / MySQL │
                 └─────────────────┘    └─────────────────┘
```

---

# **Repositories**

### **Auth Service**

Handles login, registration, JWT tokens, and storing user RSVPs.
[https://github.com/UniHub-os/UniHub-auth-service](https://github.com/UniHub-os/UniHub-auth-service)

---

### **Event Service**

Provides CRUD operations for events + search + pagination.
 [https://github.com/UniHub-os/UniHub-event-service](https://github.com/UniHub-os/UniHub-event-service)

---

### **Feedback Service**

Collects anonymous event feedback using.
 [https://github.com/UniHub-os/UniHub-feedback-service](https://github.com/UniHub-os/UniHub-feedback-service)

---

### **Notification Service**

Sends automated email reminders and daily job-scheduled notifications.
 [https://github.com/UniHub-os/UniHub-notification-service](https://github.com/UniHub-os/UniHub-notification-service)

---

###  **Frontend (Web App)**

Simple and clean UI for browsing events, RSVPing, and viewing details.

---

## **Tech Stack**

### **Frontend**

* HTML, CSS, JavaScript
* Responsive UI
* Communicates with all backend services via REST API

### **Backend Microservices**

* **PHP + Firebase JWT** (Auth Service)
* **Node.js + MongoDB Atlas + MySQL** (Event & Feedback Services)
* **.NET (C#) + SQLite** (Notification Service)

### **Infrastructure**

* MongoDB Atlas
* MySQL
* Cloud-based configuration
* GitHub for version control

---

## **Team Collaboration**

UniHub was developed collaboratively as a multi-repo microservice project.
Highlights:

✔ Shared GitHub organization
✔ Independent service development
✔ Team-based API design
✔ Real project structure used in modern companies
✔ Demonstrates understanding of full-stack development + teamwork

---

## **Running the Project Locally**

Each microservice includes its own README with setup steps.
General overview:

```bash
# Clone each service.
git clone https://github.com/UniHub-os/UniHub-auth-service
git clone https://github.com/UniHub-os/UniHub-event-service
git clone https://github.com/UniHub-os/UniHub-feedback-service
git clone https://github.com/UniHub-os/UniHub-notification-service
```

Then run each service individually following its own instructions.

---

## **Features**

*  User authentication (login/register)
*  Event creation & browsing
*  Search, filter, and pagination
*  RSVP system
*  Anonymous event feedback
*  Automatic email notifications
*  Secure token-based authentication
*  Fully decoupled microservices

---

✅ Turn this into a GitHub Pages project site

Just tell me!
