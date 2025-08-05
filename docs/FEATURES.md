# 🎯 TechEventHub - Features

TechEventHub is a backend platform designed to manage technical events, streamlining the workflow for organizers and improving user engagement.

---

## Core Features

### 🗓️ Event Management
- Organizers can create, update, and delete tech events with metadata such as title, date, category, and duration.
- Support for public/private events and scheduled publishing.

### 👤 Organizer Profile Management
- Organizers can register and build their profiles including name, org, role, and domain expertise.
- Admins review and approve profiles before they can create events.
- Organizer statuses: `Pending`, `Approved`, `Suspended`.

### 👥 User Registration & Validation
- Users can register using email or GitHub login.
- Duplicate registrations prevented using email hash.
- Email confirmation tokens are required to finalize registration.

### ⏳ Waitlist Functionality
- When event capacity is full, users are moved to a waitlist.
- Automatic promotion from waitlist based on cancellation or admin override.
- Users are notified if they move from waitlist to confirmed status.

### 📝 Feedback Collection
- Attendees can submit feedback post-event (rating + comments).
- Admins and organizers can view summarized feedback analytics.

### 📊 Admin Reporting (API-based)
- View metrics like total events, registrations, feedback stats, and event success ratios.
- Export options for dashboards (CSV/JSON).

---

## ✉️ Notification System

### 📧 Email Notifications
- Email alerts on successful registration, reminders, waitlist movement, and feedback collection.

### 📱 WhatsApp Notifications *(Optional Integration)*
- Real-time event updates and reminders via WhatsApp using Twilio or similar services.
- Opt-in functionality for users.

---

## 🧩 Architecture & Modularity

- Built using **Clean Architecture** principles.
- Utilizes **CQRS** pattern and **MediatR** for separation of concerns.
- Designed with testability and modular expansion in mind.

---

## 🔜 Planned/Optional Features

- Speaker profile and session details
- GitHub OAuth integration for attendees
- Event cancellation/rescheduling workflows
