# ✅ WingTek Notions Full Stack Development Checklist

This checklist covers the major tasks needed to get the WingTek Notions project running across backend (.NET API), frontend (Angular), and mobile (React Native for iOS).

---

## 🧱 Backend (.NET API)

### 🧶 Knitting Inventory Entities
- [ ] Design and implement entities:
  - [ ] Needles
  - [ ] Yarn Stash
  - [ ] Patterns
  - [ ] Pattern Categories
  - [ ] Pattern Attributes (gauge, size, skill level, etc.)
- [ ] Create DbContext and migrations (DatabaseFirst or CodeFirst)
- [ ] Implement Repository/Service layers for each entity
- [ ] Add validation and error handling (FluentValidation or custom filters)

### ✉️ Messaging
- [ ] Define `Message` entity (senderId, receiverId, content, timestamp)
- [ ] Add optional support for attachments (image, file URL)
- [ ] Implement conversation/thread structure
- [ ] Secure endpoints with authentication/authorization
- [ ] Add real-time support (SignalR or polling)

### 🔐 Authentication & Security
- [ ] Secure API with JWT or Okta
- [ ] Add role-based authorization (Admin, User)
- [ ] Enable CORS for local dev, mobile app, and Angular admin UI

---

## 🧾 Angular Admin (Web App)

### 📋 CRUD Screens
- [ ] Pattern management UI
- [ ] Needle inventory
- [ ] Yarn stash
- [ ] Categories and attributes
- [ ] Basic filters, sorting, and pagination
- [ ] Connect to API using Angular `HttpClient`

### 📬 Messaging
- [ ] Admin UI to send and receive messages
- [ ] Display conversation history
- [ ] Add notifications or unread badges (optional)

### 🧪 Testing
- [ ] Unit test components and services (Jest or Karma)
- [ ] Add end-to-end tests (Cypress or Playwright)

---

## 📱 Mobile App (React Native iOS)

### 🧵 Core Screens
- [ ] Home / Dashboard
- [ ] Needle Inventory (view/edit)
- [ ] Patterns list & detail
- [ ] Messaging UI (chat-style)
- [ ] Profile / Settings

### 🔗 API Integration
- [ ] Fetch needles and patterns from API
- [ ] Token-based authentication with secure storage (AsyncStorage)
- [ ] Offline mode support (optional)
- [ ] Push updates back to the API

### 💬 Messaging
- [ ] Display conversations and message history
- [ ] Send new messages
- [ ] Handle real-time updates (polling or websockets)

---

## 🛠 Cross-Cutting Tasks

### 📁 Repository Setup
- [ ] GitHub or Azure DevOps repo
- [ ] Shared README and setup instructions
- [ ] CI/CD pipelines for:
  - [ ] API
  - [ ] Angular
- [ ] Branch structure: `main`, `dev`, `mobile`

### 🧰 DevOps & Tooling
- [ ] Postman Collection for API endpoints
- [ ] Environment configurations (local, dev, prod)
- [ ] Seed demo/test data in DB
- [ ] Logging and monitoring (Serilog, App Insights, etc.)

---

## 💡 Optional / Future Features

- [ ] Ravelry API integration (read-only)
- [ ] Export pattern PDFs or links
- [ ] In-app user feedback or bug reporting
- [ ] Public Trello/Notion board for roadmap

---

**Tip:** Use `[x]` instead of `[ ]` to mark completed tasks.

