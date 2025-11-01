# Gurukul Frontend - High Level Design Document

**Version:** 1.0.0
**Date:** 2025-10-29
**Status:** Approved
**Document Type:** High-Level Design (HLD)

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Overview](#system-overview)
3. [Architecture Principles](#architecture-principles)
4. [C4 Architecture Model](#c4-architecture-model)
5. [Architectural Patterns](#architectural-patterns)
6. [Data Architecture](#data-architecture)
7. [Integration Architecture](#integration-architecture)
8. [Security Architecture](#security-architecture)
9. [Deployment Architecture](#deployment-architecture)
10. [Scalability & Performance](#scalability--performance)
11. [Technology Decisions](#technology-decisions)
12. [Risk Assessment](#risk-assessment)
13. [Future Considerations](#future-considerations)

---

## 1. Introduction

### 1.1 Purpose

This High-Level Design document describes the architecture of the Gurukul frontend application, a modern web-based platform for connecting students with tutors. The document provides an architectural overview using the C4 model and focuses on system structure, key design decisions, and integration patterns.

### 1.2 Scope

This document covers:
- System architecture and design patterns
- Component interactions and data flows
- Integration with backend services
- Security and deployment architecture
- Scalability considerations

This document does NOT cover:
- Detailed implementation specifics
- Line-by-line code documentation
- Backend system design
- Database schema details

### 1.3 Audience

- Solution Architects
- Technical Leads
- Senior Developers
- System Engineers
- Product Managers
- Stakeholders

### 1.4 System Context

Gurukul is an online tutoring platform that facilitates:
- Student-tutor discovery and matching
- Session booking and scheduling
- Real-time messaging and communication
- Payment processing
- Session management and tracking
- Review and rating system

---

## 2. System Overview

### 2.1 Business Context

The Gurukul frontend serves as the primary user interface for three distinct user types:
- **Students**: Browse tutors, book sessions, communicate, make payments
- **Tutors**: Manage availability, accept bookings, conduct sessions, receive payments
- **Administrators**: Manage platform, handle disputes, monitor activities

### 2.2 Key Requirements

#### Functional Requirements
- User authentication and authorization
- Tutor discovery with advanced search and filtering
- Real-time booking and availability management
- Bidirectional messaging between students and tutors
- Session lifecycle management (schedule → conduct → complete → review)
- Payment integration
- Notification system

#### Non-Functional Requirements
- **Performance**: Page load < 3s, Time to Interactive < 3.5s
- **Scalability**: Support 10,000+ concurrent users
- **Availability**: 99.9% uptime
- **Security**: OWASP Top 10 compliance
- **Accessibility**: WCAG 2.1 AA compliance
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)
- **Mobile**: Responsive design, mobile-first approach

---

## 3. Architecture Principles

### 3.1 Core Principles

1. **Separation of Concerns**
   - Clear boundaries between presentation, business logic, and data
   - Component-based architecture with single responsibility

2. **Modularity & Reusability**
   - Self-contained, reusable components
   - Shared component library
   - Consistent design system

3. **Type Safety**
   - TypeScript for compile-time type checking
   - Strict type definitions across the application
   - Runtime validation with Zod

4. **Performance First**
   - Code splitting and lazy loading
   - Optimized bundle size
   - Efficient state management
   - Caching strategies

5. **Accessibility by Design**
   - WCAG 2.1 AA compliance
   - Semantic HTML and ARIA support
   - Keyboard navigation
   - Screen reader compatibility

6. **Security by Default**
   - JWT-based authentication
   - Secure token management
   - Input validation and sanitization
   - XSS and CSRF protection

7. **Developer Experience**
   - Fast development feedback loop
   - Comprehensive tooling
   - Clear documentation
   - Automated testing

---

## 4. C4 Architecture Model

### 4.1 Level 1: System Context Diagram

```mermaid
C4Context
    title System Context Diagram - Gurukul Platform

    Person(student, "Student", "A student seeking tutoring services")
    Person(tutor, "Tutor", "A qualified tutor offering services")
    Person(admin, "Administrator", "Platform administrator")

    System(gurukulFrontend, "Gurukul Frontend", "React-based web application providing user interface")

    System_Ext(gurukulBackend, "Gurukul Backend API", "Spring Boot REST API handling business logic")
    System_Ext(websocketServer, "WebSocket Server", "Real-time communication server")
    System_Ext(paymentGateway, "Payment Gateway", "Stripe payment processing")
    System_Ext(emailService, "Email Service", "Transactional email delivery")
    System_Ext(cdn, "CDN", "Content Delivery Network for static assets")

    Rel(student, gurukulFrontend, "Uses", "HTTPS")
    Rel(tutor, gurukulFrontend, "Uses", "HTTPS")
    Rel(admin, gurukulFrontend, "Uses", "HTTPS")

    Rel(gurukulFrontend, gurukulBackend, "Makes API calls", "HTTPS/REST")
    Rel(gurukulFrontend, websocketServer, "Establishes connection", "WSS/STOMP")
    Rel(gurukulFrontend, paymentGateway, "Processes payments", "HTTPS")
    Rel(gurukulFrontend, cdn, "Loads static assets", "HTTPS")

    Rel(gurukulBackend, emailService, "Sends emails", "SMTP")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### 4.2 Level 2: Container Diagram

```mermaid
C4Container
    title Container Diagram - Gurukul Frontend Application

    Person(user, "User", "Student, Tutor, or Admin")

    Container_Boundary(frontend, "Gurukul Frontend") {
        Container(spa, "Single Page Application", "React 19, TypeScript", "Provides all functionality to users via web browser")
        Container(router, "Router", "TanStack Router", "File-based routing with code splitting")
        Container(stateManager, "State Manager", "Zustand + React Query", "Manages client and server state")
        Container(uiComponents, "UI Component Library", "React + TailwindCSS", "Reusable accessible components")
    }

    System_Ext(backendApi, "Backend REST API", "Spring Boot")
    System_Ext(wsServer, "WebSocket Server", "STOMP over WebSocket")
    System_Ext(stripe, "Stripe API", "Payment processing")

    Rel(user, spa, "Interacts with", "HTTPS")

    Rel(spa, router, "Routes navigation")
    Rel(spa, stateManager, "Manages state")
    Rel(spa, uiComponents, "Renders UI")

    Rel(stateManager, backendApi, "API calls", "HTTPS/JSON")
    Rel(spa, wsServer, "Real-time updates", "WSS/STOMP")
    Rel(spa, stripe, "Payment flow", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### 4.3 Level 3: Component Diagram - Core Architecture

```mermaid
C4Component
    title Component Diagram - Frontend Core Architecture

    Container_Boundary(presentation, "Presentation Layer") {
        Component(routes, "Route Components", "TanStack Router", "Page-level components and layouts")
        Component(features, "Feature Components", "React", "Business feature components")
        Component(ui, "UI Components", "React + CVA", "Reusable UI primitives")
    }

    Container_Boundary(state, "State Management Layer") {
        Component(clientState, "Client State", "Zustand", "Authentication, UI state, preferences")
        Component(serverState, "Server State", "React Query", "API data caching and synchronization")
        Component(contexts, "Context Providers", "React Context", "Theme, WebSocket connections")
    }

    Container_Boundary(service, "Service Layer") {
        Component(apiClient, "API Client", "Axios", "HTTP client with interceptors")
        Component(wsClient, "WebSocket Client", "STOMP.js", "Real-time messaging")
        Component(authService, "Auth Service", "Custom", "Token management and refresh")
    }

    Container_Boundary(infrastructure, "Infrastructure Layer") {
        Component(hooks, "Custom Hooks", "React", "Reusable business logic")
        Component(utils, "Utilities", "TypeScript", "Helper functions")
        Component(validation, "Validation", "Zod", "Schema validation")
    }

    System_Ext(backend, "Backend API")
    System_Ext(websocket, "WebSocket Server")

    Rel(routes, features, "Composes")
    Rel(features, ui, "Uses")

    Rel(routes, hooks, "Uses")
    Rel(features, hooks, "Uses")

    Rel(hooks, clientState, "Reads/Writes")
    Rel(hooks, serverState, "Reads/Writes")
    Rel(features, contexts, "Consumes")

    Rel(serverState, apiClient, "Fetches data")
    Rel(clientState, authService, "Manages auth")
    Rel(contexts, wsClient, "Establishes connection")

    Rel(apiClient, backend, "HTTP requests", "HTTPS/JSON")
    Rel(wsClient, websocket, "WebSocket", "WSS/STOMP")

    Rel(apiClient, validation, "Validates responses")
    Rel(features, validation, "Validates forms")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
```

### 4.4 Component Diagram - Authentication Flow

```mermaid
C4Component
    title Component Diagram - Authentication Architecture

    Container_Boundary(authComponents, "Authentication Components") {
        Component(loginForm, "Login Form", "React", "User credential input")
        Component(registerForm, "Register Form", "React", "User registration")
        Component(protectedRoute, "Protected Route", "TanStack Router", "Route guards")
    }

    Container_Boundary(authState, "Authentication State") {
        Component(authStore, "Auth Store", "Zustand", "User state, tokens, authentication status")
        Component(authHook, "useAuth Hook", "React Hook", "Authentication operations")
    }

    Container_Boundary(authServices, "Authentication Services") {
        Component(authApi, "Auth API Service", "Axios", "Login, register, logout, refresh")
        Component(tokenManager, "Token Manager", "Custom", "Token storage and retrieval")
        Component(interceptor, "Auth Interceptor", "Axios", "Token injection and refresh")
    }

    System_Ext(authBackend, "Backend Auth API", "/v1/auth/*")

    Rel(loginForm, authHook, "Calls login()")
    Rel(registerForm, authHook, "Calls register()")
    Rel(protectedRoute, authStore, "Checks isAuthenticated")

    Rel(authHook, authStore, "Updates state")
    Rel(authHook, authApi, "Makes requests")

    Rel(authApi, tokenManager, "Stores tokens")
    Rel(interceptor, tokenManager, "Retrieves tokens")
    Rel(interceptor, authApi, "Refreshes tokens")

    Rel(authApi, authBackend, "POST /login, /register", "HTTPS")
    Rel(interceptor, authBackend, "POST /refresh", "HTTPS")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

### 4.5 Component Diagram - Real-Time Communication

```mermaid
C4Component
    title Component Diagram - Real-Time Communication Architecture

    Container_Boundary(rtComponents, "Real-Time UI Components") {
        Component(chatInterface, "Chat Interface", "React", "Message input and display")
        Component(notificationBell, "Notification Bell", "React", "Live notifications")
        Component(sessionStatus, "Live Session Status", "React", "Session updates")
    }

    Container_Boundary(rtState, "Real-Time State") {
        Component(wsContext, "WebSocket Context", "React Context", "Connection state")
        Component(messageCache, "Message Cache", "React Query", "Message history")
    }

    Container_Boundary(rtServices, "Real-Time Services") {
        Component(wsService, "WebSocket Service", "STOMP.js", "Connection management")
        Component(wsSubscriptions, "Subscription Manager", "Custom", "Topic subscriptions")
        Component(wsHeartbeat, "Heartbeat Manager", "Custom", "Connection monitoring")
    }

    System_Ext(stompServer, "STOMP Server", "WebSocket endpoint")

    Rel(chatInterface, wsContext, "Sends messages")
    Rel(notificationBell, wsContext, "Receives notifications")
    Rel(sessionStatus, wsContext, "Receives updates")

    Rel(chatInterface, messageCache, "Reads history")

    Rel(wsContext, wsService, "Manages connection")
    Rel(wsService, wsSubscriptions, "Subscribes to topics")
    Rel(wsService, wsHeartbeat, "Monitors connection")

    Rel(wsService, stompServer, "CONNECT, SUBSCRIBE, SEND", "WSS")
    Rel(stompServer, wsSubscriptions, "MESSAGE events", "WSS")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

---

## 5. Architectural Patterns

### 5.1 Overall Architecture Pattern

**Pattern**: Layered Architecture with Component-Based Design

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[Route Components]
        B[Feature Components]
        C[UI Components]
    end

    subgraph "State Management Layer"
        D[Client State - Zustand]
        E[Server State - React Query]
        F[Context Providers]
    end

    subgraph "Service Layer"
        G[API Client]
        H[WebSocket Client]
        I[Auth Service]
    end

    subgraph "Infrastructure Layer"
        J[Custom Hooks]
        K[Utilities]
        L[Validation]
    end

    A --> B
    B --> C
    A --> J
    B --> J
    J --> D
    J --> E
    B --> F
    E --> G
    F --> H
    D --> I
    G --> L
    B --> L

    style A fill:#e1f5ff
    style B fill:#e1f5ff
    style C fill:#e1f5ff
    style D fill:#fff4e1
    style E fill:#fff4e1
    style F fill:#fff4e1
    style G fill:#f0e1ff
    style H fill:#f0e1ff
    style I fill:#f0e1ff
    style J fill:#e1ffe1
    style K fill:#e1ffe1
    style L fill:#e1ffe1
```

### 5.2 State Management Pattern

**Pattern**: Hybrid State Management (Client State + Server State)

```mermaid
graph LR
    subgraph "Client State - Zustand"
        A[Authentication]
        B[UI State]
        C[User Preferences]
    end

    subgraph "Server State - React Query"
        D[Tutors]
        E[Sessions]
        F[Messages]
        G[Bookings]
    end

    subgraph "Component State"
        H[Form Inputs]
        I[Modal Visibility]
        J[Temporary UI]
    end

    K[Components] --> A
    K --> B
    K --> C
    K --> D
    K --> E
    K --> F
    K --> G
    K --> H
    K --> I
    K --> J

    A -.stored in.-> L[localStorage]
    C -.stored in.-> L

    D -.cached by.-> M[React Query Cache]
    E -.cached by.-> M
    F -.cached by.-> M
    G -.cached by.-> M

    M -.fetches from.-> N[Backend API]

    style A fill:#ffcccb
    style B fill:#ffcccb
    style C fill:#ffcccb
    style D fill:#add8e6
    style E fill:#add8e6
    style F fill:#add8e6
    style G fill:#add8e6
    style H fill:#90ee90
    style I fill:#90ee90
    style J fill:#90ee90
```

**Rationale**:
- **Client State (Zustand)**: Fast, lightweight, perfect for auth and UI state
- **Server State (React Query)**: Automatic caching, refetching, and synchronization
- **Component State**: Local, temporary state that doesn't need sharing

### 5.3 Component Design Pattern

**Pattern**: Compound Components with Composition

```mermaid
graph TD
    A[Card] --> B[CardHeader]
    A --> C[CardContent]
    A --> D[CardFooter]

    E[Modal] --> F[ModalHeader]
    E --> G[ModalBody]
    E --> H[ModalFooter]

    I[Form] --> J[FormField]
    J --> K[Label]
    J --> L[Input]
    J --> M[ErrorMessage]

    N[Example Usage:<br/>Card with Modal and Form]
    N --> A
    A --> E
    E --> I

    style A fill:#e1f5ff
    style E fill:#fff4e1
    style I fill:#f0e1ff
    style N fill:#d0f0c0
```

### 5.4 Routing Pattern

**Pattern**: File-Based Routing with Nested Layouts

```mermaid
graph TD
    A[__root.tsx<br/>Root Layout] --> B[index.tsx<br/>Landing Page]
    A --> C[login.tsx<br/>Login Page]

    A --> D[sessions.tsx<br/>Sessions Layout]
    D --> E[sessions.index.tsx<br/>Session List]
    D --> F[sessions.$sessionId.tsx<br/>Session Details]

    A --> G[tutors.tsx<br/>Tutors Layout]
    G --> H[tutors.index.tsx<br/>Tutor List]
    G --> I[tutor.$id.tsx<br/>Tutor Profile]

    A --> J[messages.tsx<br/>Messages Layout]
    J --> K[messages.index.tsx<br/>Conversation List]
    J --> L[message.$id.tsx<br/>Chat View]

    style A fill:#4a90e2
    style D fill:#7fb3d5
    style G fill:#7fb3d5
    style J fill:#7fb3d5
    style E fill:#b3d9ff
    style F fill:#b3d9ff
    style H fill:#b3d9ff
    style I fill:#b3d9ff
    style K fill:#b3d9ff
    style L fill:#b3d9ff
```

**Benefits**:
- Automatic route generation
- Code splitting per route
- Nested layouts reduce duplication
- Type-safe navigation

### 5.5 API Integration Pattern

**Pattern**: Repository Pattern with React Query

```mermaid
sequenceDiagram
    participant Component
    participant Hook as Custom Hook
    participant ReactQuery as React Query
    participant APIClient as API Client
    participant Interceptor as Axios Interceptor
    participant Backend as Backend API

    Component->>Hook: Call useGetTutors()
    Hook->>ReactQuery: useQuery(['tutors'])

    alt Data in cache
        ReactQuery-->>Hook: Return cached data
        Hook-->>Component: { data, isLoading: false }
    else Cache miss or stale
        ReactQuery->>APIClient: api.get('/tutors')
        APIClient->>Interceptor: Request
        Interceptor->>Interceptor: Add JWT token
        Interceptor->>Backend: GET /api/v1/tutors
        Backend-->>Interceptor: Response

        alt Success
            Interceptor-->>APIClient: Response data
            APIClient-->>ReactQuery: Data
            ReactQuery->>ReactQuery: Cache data
            ReactQuery-->>Hook: { data, isLoading: false }
        else 401 Unauthorized
            Interceptor->>Backend: POST /api/v1/auth/refresh
            Backend-->>Interceptor: New access token
            Interceptor->>Backend: Retry GET /api/v1/tutors
            Backend-->>Interceptor: Response
            Interceptor-->>APIClient: Response data
            APIClient-->>ReactQuery: Data
            ReactQuery-->>Hook: { data, isLoading: false }
        end

        Hook-->>Component: { data, isLoading: false }
    end
```

---

## 6. Data Architecture

### 6.1 Data Flow Architecture

```mermaid
graph TB
    subgraph "User Interaction"
        A[User Action]
    end

    subgraph "Presentation Layer"
        B[React Component]
    end

    subgraph "State Layer"
        C{State Type?}
        D[Client State<br/>Zustand]
        E[Server State<br/>React Query]
    end

    subgraph "Service Layer"
        F[API Client<br/>Axios]
    end

    subgraph "Backend"
        G[REST API]
        H[WebSocket]
    end

    subgraph "Storage"
        I[localStorage]
        J[Memory Cache]
        K[IndexedDB<br/>future]
    end

    A --> B
    B --> C

    C -->|Auth, UI State| D
    C -->|API Data| E

    D --> I
    E --> J
    E --> F

    F --> G
    B --> H

    G -.Response.-> F
    F -.Data.-> E
    E -.Update.-> B
    D -.Update.-> B
    H -.Events.-> B

    style A fill:#ff6b6b
    style B fill:#4ecdc4
    style D fill:#ffe66d
    style E fill:#95e1d3
    style F fill:#a8e6cf
    style G fill:#dda15e
    style H fill:#dda15e
```

### 6.2 State Synchronization Strategy

```mermaid
graph LR
    subgraph "Local State"
        A[Component State]
        B[Zustand Store]
    end

    subgraph "Cache Layer"
        C[React Query Cache]
    end

    subgraph "Backend"
        D[REST API]
        E[WebSocket]
    end

    A -.immediate.-> B
    B -.persist.-> F[localStorage]

    A -->|User Action| G{Mutation}
    G -->|Optimistic Update| C
    G -->|API Call| D
    D -->|Success| C
    C -->|Re-render| A

    E -->|Real-time Event| C
    C -->|Background Refetch| D
    D -->|Fresh Data| C

    style A fill:#ffd93d
    style B fill:#6bcf7f
    style C fill:#4d96ff
    style D fill:#ee6f57
    style E fill:#ee6f57
```

### 6.3 Caching Strategy

```mermaid
graph TD
    A[API Request] --> B{Cache Hit?}

    B -->|Yes + Fresh| C[Return Cached Data]
    B -->|Yes + Stale| D[Return Cached Data<br/>+ Refetch in Background]
    B -->|No| E[Fetch from API]

    D --> F[Background Fetch]
    F --> G[Update Cache]
    G --> H[Update Component]

    E --> I{Success?}
    I -->|Yes| J[Store in Cache]
    I -->|No| K[Return Error]

    J --> L[Return Data]

    M[Cache TTL]
    M -.Tutors: 5min.-> N
    M -.Sessions: 30sec.-> N
    M -.Messages: 10sec.-> N
    M -.User Profile: 15min.-> N

    style B fill:#ffd93d
    style C fill:#6bcf7f
    style D fill:#4d96ff
    style E fill:#ee6f57
```

**Cache Configuration**:
- **Tutors**: 5 minutes (relatively static)
- **Sessions**: 30 seconds (frequently updated)
- **Messages**: 10 seconds (real-time supplemented)
- **User Profile**: 15 minutes (rarely changes)
- **Bookings**: 1 minute (moderate changes)

---

## 7. Integration Architecture

### 7.1 Backend API Integration

```mermaid
graph TB
    subgraph "Frontend Application"
        A[React Components]
        B[Custom Hooks]
        C[React Query]
        D[Axios Client]
    end

    subgraph "API Layer"
        E[Request Interceptor]
        F[Response Interceptor]
    end

    subgraph "Backend Services"
        G[Auth Service<br/>/v1/auth/*]
        H[Tutor Service<br/>/v1/tutor-profiles/*]
        I[Session Service<br/>/v1/sessions/*]
        J[Message Service<br/>/v1/conversations/*]
        K[Booking Service<br/>/v1/bookings/*]
    end

    A --> B
    B --> C
    C --> D
    D --> E

    E -->|Add JWT Token| F
    E -->|Add Request ID| F
    E -->|Add Timestamp| F

    F --> G
    F --> H
    F --> I
    F --> J
    F --> K

    G -.Response.-> F
    H -.Response.-> F
    I -.Response.-> F
    J -.Response.-> F
    K -.Response.-> F

    F -->|Handle 401| L[Token Refresh]
    L -->|New Token| F

    F -->|Handle Errors| M[Error Handler]
    M -->|Toast/Modal| A

    style D fill:#4ecdc4
    style E fill:#ffe66d
    style F fill:#ff6b6b
    style L fill:#95e1d3
```

### 7.2 WebSocket Integration

```mermaid
sequenceDiagram
    participant User
    participant Component
    participant WSContext
    participant WSService
    participant Backend

    User->>Component: Open chat/session
    Component->>WSContext: useWebSocket()

    alt Not connected
        WSContext->>WSService: connect(userId)
        WSService->>Backend: CONNECT (SockJS/STOMP)
        Backend-->>WSService: CONNECTED

        WSService->>Backend: SUBSCRIBE /user/{userId}/notifications
        WSService->>Backend: SUBSCRIBE /user/{userId}/messages
        Backend-->>WSService: SUBSCRIBED
    end

    WSContext-->>Component: { isConnected: true }

    User->>Component: Send message
    Component->>WSContext: sendMessage(content)
    WSContext->>WSService: publish('/app/chat.sendMessage')
    WSService->>Backend: SEND message

    Backend-->>WSService: MESSAGE (to recipient)
    WSService->>WSContext: onMessage event
    WSContext->>Component: Update UI
    Component-->>User: Display message

    Note over WSService,Backend: Heartbeat every 4 seconds
    WSService->>Backend: PING
    Backend-->>WSService: PONG
```

### 7.3 Third-Party Integrations

```mermaid
graph TD
    A[Frontend Application] --> B{Integration Type}

    B -->|Payment| C[Stripe Elements]
    B -->|Analytics| D[Google Analytics]
    B -->|Error Tracking| E[Sentry - Optional]
    B -->|CDN| F[Static Assets]

    C --> G[Stripe API<br/>Payment Processing]
    D --> H[GA4<br/>User Analytics]
    E --> I[Sentry Cloud<br/>Error Logs]
    F --> J[CDN Provider<br/>Fast Asset Delivery]

    G -.Payment Status.-> A
    H -.Analytics Data.-> K[Analytics Dashboard]
    I -.Error Reports.-> L[Dev Team]

    style C fill:#635bff
    style D fill:#e37400
    style E fill:#362d59
    style F fill:#00b4d8
```

---

## 8. Security Architecture

### 8.1 Authentication & Authorization Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant LocalStorage
    participant AuthStore
    participant Backend

    User->>Frontend: Enter credentials
    Frontend->>Backend: POST /v1/auth/login
    Backend->>Backend: Validate credentials
    Backend-->>Frontend: { accessToken, refreshToken, user }

    Frontend->>LocalStorage: Store tokens
    Frontend->>AuthStore: Set user & isAuthenticated
    AuthStore-->>Frontend: State updated

    Frontend->>Frontend: Redirect to dashboard

    Note over Frontend,Backend: Subsequent API Calls

    Frontend->>Frontend: API request
    Frontend->>LocalStorage: Get accessToken
    LocalStorage-->>Frontend: accessToken
    Frontend->>Backend: Request with Authorization header

    alt Token valid
        Backend-->>Frontend: Response data
    else Token expired (401)
        Backend-->>Frontend: 401 Unauthorized
        Frontend->>LocalStorage: Get refreshToken
        Frontend->>Backend: POST /v1/auth/refresh

        alt Refresh successful
            Backend-->>Frontend: { accessToken }
            Frontend->>LocalStorage: Update accessToken
            Frontend->>Backend: Retry original request
            Backend-->>Frontend: Response data
        else Refresh failed
            Backend-->>Frontend: 401 Unauthorized
            Frontend->>LocalStorage: Clear tokens
            Frontend->>AuthStore: Clear user
            Frontend->>Frontend: Redirect to login
        end
    end
```

### 8.2 Security Layers

```mermaid
graph TB
    subgraph "Network Security"
        A[HTTPS Only]
        B[CORS Policy]
        C[CSP Headers]
    end

    subgraph "Authentication Security"
        D[JWT Tokens]
        E[Token Refresh]
        F[Secure Storage]
    end

    subgraph "Input Security"
        G[Input Validation<br/>Zod]
        H[XSS Prevention<br/>React + DOMPurify]
        I[CSRF Protection]
    end

    subgraph "Application Security"
        J[Role-Based Access]
        K[Route Guards]
        L[Error Boundaries]
    end

    subgraph "Data Security"
        M[Sensitive Data Masking]
        N[Secure Transmission]
        O[No Secrets in Code]
    end

    P[Frontend Application]
    P --> A
    P --> D
    P --> G
    P --> J
    P --> M

    style P fill:#ff6b6b
    style A fill:#ffd93d
    style D fill:#ffd93d
    style G fill:#ffd93d
    style J fill:#ffd93d
    style M fill:#ffd93d
```

### 8.3 Role-Based Access Control

```mermaid
graph TD
    A[User Authenticated] --> B{Check Role}

    B -->|STUDENT| C[Student Routes]
    B -->|TUTOR| D[Tutor Routes]
    B -->|ADMIN| E[Admin Routes]

    C --> F[/student-dashboard]
    C --> G[/bookings]
    C --> H[/messages]
    C --> I[/tutors]

    D --> J[/tutor-dashboard]
    D --> K[/availability]
    D --> L[/sessions]
    D --> M[/messages]

    E --> N[/admin/*]
    E --> O[All User Routes]

    P[Protected Component]
    P --> Q{Has Permission?}
    Q -->|Yes| R[Render Component]
    Q -->|No| S[Show Forbidden / Redirect]

    style B fill:#ffd93d
    style Q fill:#ffd93d
```

---

## 9. Deployment Architecture

### 9.1 Deployment Pipeline

```mermaid
graph LR
    A[Developer] -->|git push| B[GitHub Repository]

    B -->|Webhook| C[GitHub Actions]

    C --> D[Build Stage]
    D --> E[Install Dependencies]
    E --> F[Type Check]
    F --> G[Lint]
    G --> H[Unit Tests]
    H --> I[Build Production]

    I --> J{Branch?}

    J -->|develop| K[Deploy to Staging]
    J -->|master| L[Deploy to Production]

    K --> M[Staging Environment<br/>Vercel/Netlify]
    L --> N[Production Environment<br/>Vercel/Netlify]

    M --> O[Staging Tests]
    O --> P[Manual QA]

    N --> Q[Health Check]
    Q --> R[Performance Monitor]
    R --> S[Error Tracking]

    style C fill:#2088ff
    style I fill:#22863a
    style M fill:#ffd93d
    style N fill:#28a745
```

### 9.2 Environment Architecture

```mermaid
graph TB
    subgraph "Development"
        A[Local Dev Server<br/>localhost:3000]
        B[Local Backend<br/>localhost:8080]
        C[Mock Data]
    end

    subgraph "Staging"
        D[Staging Frontend<br/>staging.gurukul.com]
        E[Staging Backend<br/>staging-api.gurukul.com]
        F[Staging Database]
    end

    subgraph "Production"
        G[Production Frontend<br/>gurukul.com]
        H[Production Backend<br/>api.gurukul.com]
        I[Production Database]
    end

    subgraph "CDN & Edge"
        J[Vercel Edge Network]
        K[Static Assets Cache]
    end

    A --> B
    A -.optional.-> C

    D --> E
    E --> F

    G --> H
    H --> I

    G --> J
    J --> K

    L[Developers] --> A
    M[QA Team] --> D
    N[End Users] --> G

    style A fill:#e1f5ff
    style D fill:#fff4e1
    style G fill:#d0f0c0
```

### 9.3 Infrastructure Components

```mermaid
graph TB
    subgraph "Frontend Hosting"
        A[Vercel/Netlify]
        B[Global CDN]
        C[Edge Functions]
    end

    subgraph "Backend Services"
        D[Spring Boot API]
        E[PostgreSQL DB]
        F[Redis Cache]
    end

    subgraph "Monitoring & Logging"
        G[Application Monitoring]
        H[Error Tracking - Sentry]
        I[Analytics - GA4]
    end

    subgraph "External Services"
        J[Stripe Payments]
        K[Email Service]
        L[SMS Service]
    end

    A --> B
    A --> C
    B --> M[End Users]
    C --> D

    D --> E
    D --> F

    D --> J
    D --> K
    D --> L

    A --> G
    A --> H
    A --> I

    style A fill:#4ecdc4
    style D fill:#ff6b6b
    style G fill:#ffe66d
    style J fill:#95e1d3
```

---

## 10. Scalability & Performance

### 10.1 Performance Strategy

```mermaid
graph TD
    A[Performance Strategy] --> B[Code Splitting]
    A --> C[Lazy Loading]
    A --> D[Caching]
    A --> E[Optimization]

    B --> B1[Route-based Splitting]
    B --> B2[Vendor Chunks]
    B --> B3[Dynamic Imports]

    C --> C1[Component Lazy Load]
    C --> C2[Image Lazy Load]
    C --> C3[Virtual Scrolling]

    D --> D1[React Query Cache]
    D --> D2[CDN Cache]
    D --> D3[Browser Cache]

    E --> E1[Memoization]
    E --> E2[Bundle Size Analysis]
    E --> E3[Compression]

    style A fill:#4ecdc4
    style B fill:#ffe66d
    style C fill:#95e1d3
    style D fill:#ff6b6b
    style E fill:#a8e6cf
```

### 10.2 Scalability Architecture

```mermaid
graph LR
    subgraph "Client Side"
        A[Browser]
    end

    subgraph "CDN Layer"
        B[Edge Nodes]
        C[Static Assets Cache]
    end

    subgraph "Application Layer"
        D[Frontend Instance 1]
        E[Frontend Instance 2]
        F[Frontend Instance N]
    end

    subgraph "Load Balancer"
        G[Global Load Balancer]
    end

    subgraph "Backend Layer"
        H[API Server 1]
        I[API Server 2]
        J[API Server N]
    end

    A --> B
    B --> C
    C --> G
    G --> D
    G --> E
    G --> F

    D --> H
    E --> I
    F --> J

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style G fill:#ffe66d
    style D fill:#d0f0c0
```

### 10.3 Load Time Optimization

```mermaid
graph TD
    A[User Request] --> B[DNS Lookup<br/>~20ms]
    B --> C[TLS Handshake<br/>~100ms]
    C --> D[Initial HTML<br/>~200ms]
    D --> E[Parse HTML<br/>~50ms]

    E --> F[Load Critical CSS<br/>~100ms]
    E --> G[Load Critical JS<br/>~300ms]

    F --> H[First Contentful Paint<br/>Target: <1.5s]
    G --> H

    H --> I[Load Additional JS<br/>~500ms]
    I --> J[Hydration<br/>~200ms]
    J --> K[Interactive<br/>Target: <3.5s]

    K --> L[Load Non-Critical Assets<br/>Progressive]
    L --> M[Full Page Load]

    style A fill:#e1f5ff
    style H fill:#ffd93d
    style K fill:#95e1d3
    style M fill:#d0f0c0
```

---

## 11. Technology Decisions

### 11.1 Technology Stack Rationale

| Technology | Decision | Rationale |
|------------|----------|-----------|
| **React 19** | Selected | - Industry standard for SPAs<br/>- Large ecosystem and community<br/>- Concurrent features for performance<br/>- Strong TypeScript support |
| **TypeScript 5.7** | Selected | - Static type checking reduces bugs<br/>- Better IDE support and refactoring<br/>- Self-documenting code<br/>- Strict mode for maximum safety |
| **Vite 7** | Selected over Webpack | - 10-100x faster HMR<br/>- Native ESM support<br/>- Faster builds<br/>- Better DX |
| **TanStack Router** | Selected over React Router | - Type-safe routing<br/>- File-based routing<br/>- Built-in code splitting<br/>- Better performance |
| **Zustand** | Selected over Redux | - Simpler API (less boilerplate)<br/>- Smaller bundle size (1kb)<br/>- Better TypeScript support<br/>- No providers needed |
| **React Query** | Selected over SWR | - More mature ecosystem<br/>- Better devtools<br/>- Advanced caching strategies<br/>- Wider adoption |
| **Tailwind CSS v4** | Selected over CSS-in-JS | - Better performance (no runtime)<br/>- Smaller bundle size<br/>- Faster development<br/>- Design system consistency |
| **Axios** | Selected over Fetch | - Interceptors for auth<br/>- Request/response transformation<br/>- Better error handling<br/>- TypeScript support |
| **Vitest** | Selected over Jest | - Vite-native (faster)<br/>- ESM support<br/>- Compatible with Jest APIs<br/>- Better performance |
| **Playwright** | Selected over Cypress | - Multi-browser support<br/>- Faster execution<br/>- Better API<br/>- Auto-waiting |

### 11.2 Architecture Decision Records (ADR)

#### ADR-001: Adopt Layered Architecture

**Status**: Accepted

**Context**: Need clear separation of concerns for maintainability

**Decision**: Implement layered architecture with Presentation, State, Service, and Infrastructure layers

**Consequences**:
- ✅ Clear boundaries between layers
- ✅ Easier testing and maintenance
- ✅ Better code organization
- ⚠️ Initial setup complexity

---

#### ADR-002: Use Hybrid State Management

**Status**: Accepted

**Context**: Different types of state have different requirements

**Decision**: Use Zustand for client state + React Query for server state

**Consequences**:
- ✅ Optimal solution for each state type
- ✅ Better performance
- ✅ Automatic cache management
- ⚠️ Two state management libraries to learn

---

#### ADR-003: Implement File-Based Routing

**Status**: Accepted

**Context**: Need type-safe routing with automatic code splitting

**Decision**: Use TanStack Router with file-based routing convention

**Consequences**:
- ✅ Automatic route generation
- ✅ Type-safe navigation
- ✅ Built-in code splitting
- ⚠️ File naming conventions must be followed

---

#### ADR-004: Adopt Component-Driven Development

**Status**: Accepted

**Context**: Need reusable, testable UI components

**Decision**: Build component library with CVA for variants

**Consequences**:
- ✅ Highly reusable components
- ✅ Consistent design system
- ✅ Type-safe variants
- ⚠️ Initial investment in component library

---

#### ADR-005: Use TypeScript Strict Mode

**Status**: Accepted

**Context**: Need maximum type safety

**Decision**: Enable TypeScript strict mode across the project

**Consequences**:
- ✅ Catches more bugs at compile time
- ✅ Better code quality
- ✅ Self-documenting code
- ⚠️ Steeper learning curve for developers

---

## 12. Risk Assessment

### 12.1 Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Token Expiration Issues** | Medium | High | Implement robust token refresh with retry logic |
| **WebSocket Connection Drops** | Medium | Medium | Auto-reconnection with exponential backoff |
| **Large Bundle Size** | Low | Medium | Code splitting, tree shaking, bundle analysis |
| **API Rate Limiting** | Low | Medium | Client-side rate limiting, request queuing |
| **Browser Compatibility** | Low | Low | Polyfills, transpilation, testing matrix |
| **State Synchronization** | Medium | High | Optimistic updates, conflict resolution |
| **Memory Leaks** | Low | Medium | Proper cleanup in useEffect, React DevTools profiling |
| **Third-Party Service Outage** | Medium | High | Graceful degradation, fallback mechanisms |

### 12.2 Risk Mitigation Strategies

```mermaid
graph TD
    A[Risk Identified] --> B{Risk Level}

    B -->|High| C[Immediate Action]
    B -->|Medium| D[Monitor & Plan]
    B -->|Low| E[Document & Accept]

    C --> F[Implement Mitigation]
    F --> G[Test Solution]
    G --> H[Deploy]

    D --> I[Add to Backlog]
    I --> J[Prioritize]
    J --> F

    E --> K[Risk Register]
    K --> L[Periodic Review]

    style C fill:#ff6b6b
    style D fill:#ffd93d
    style E fill:#95e1d3
```

---

## 13. Future Considerations

### 13.1 Planned Enhancements

```mermaid
graph TD
    A[Current State] --> B[Phase 1 - Q1 2025]
    B --> C[Phase 2 - Q2 2025]
    C --> D[Phase 3 - Q3 2025]

    B --> B1[MFA Authentication]
    B --> B2[PWA Support]
    B --> B3[Advanced Search]

    C --> C1[Video Calling - WebRTC]
    C --> C2[Payment Integration]
    C --> C3[Analytics Dashboard]

    D --> D1[Internationalization]
    D --> D2[Mobile App - React Native]
    D --> D3[AI Recommendations]

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe66d
    style D fill:#d0f0c0
```

### 13.2 Technical Debt Management

| Area | Current State | Desired State | Effort |
|------|---------------|---------------|--------|
| **Token Storage** | localStorage | httpOnly cookies | Medium |
| **Offline Support** | None | Service Worker + IndexedDB | High |
| **E2E Coverage** | 30% | 80% | High |
| **Bundle Size** | 150KB | <100KB | Medium |
| **Visual Testing** | None | Chromatic/Percy | Low |

### 13.3 Scalability Roadmap

```mermaid
graph LR
    A[Current<br/>100 users] --> B[Phase 1<br/>1,000 users]
    B --> C[Phase 2<br/>10,000 users]
    C --> D[Phase 3<br/>100,000+ users]

    B --> B1[Optimize Caching]
    B --> B2[CDN Implementation]

    C --> C1[Micro-frontends]
    C --> C2[Edge Functions]

    D --> D1[Global CDN]
    D --> D2[Advanced Caching]
    D --> D3[Performance Budget]

    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#ffe66d
    style D fill:#d0f0c0
```

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **C4 Model** | Context, Containers, Components, Code - hierarchical architecture diagrams |
| **SPA** | Single Page Application |
| **JWT** | JSON Web Token - authentication standard |
| **STOMP** | Simple Text Oriented Messaging Protocol |
| **WebSocket** | Full-duplex communication protocol over TCP |
| **SSR** | Server-Side Rendering |
| **CSR** | Client-Side Rendering |
| **CDN** | Content Delivery Network |
| **HMR** | Hot Module Replacement |
| **TTI** | Time To Interactive |
| **FCP** | First Contentful Paint |
| **LCP** | Largest Contentful Paint |

---

## Appendix B: Reference Documents

1. **Technical Design Document** - Detailed implementation specifications
2. **API Documentation** - Backend API reference
3. **Component Storybook** - UI component documentation
4. **Testing Guide** - Testing strategy and examples
5. **Accessibility Guide** - WCAG compliance documentation
6. **Performance Guide** - Optimization techniques
7. **Deployment Guide** - CI/CD and deployment procedures

---

## Appendix C: Architecture Review Checklist

- [ ] All C4 diagrams reviewed and approved
- [ ] Architecture patterns documented and justified
- [ ] Technology decisions recorded in ADRs
- [ ] Security architecture reviewed by security team
- [ ] Performance targets defined and measurable
- [ ] Scalability considerations addressed
- [ ] Integration points clearly defined
- [ ] Risk assessment completed
- [ ] Future roadmap aligned with business goals
- [ ] Technical debt identified and prioritized

---

## Document Approval

| Role | Name | Date | Signature |
|------|------|------|-----------|
| **Solution Architect** | | | |
| **Technical Lead** | | | |
| **Engineering Manager** | | | |
| **Product Manager** | | | |

---

**Document Version**: 1.0.0
**Last Updated**: 2025-10-29
**Next Review Date**: 2025-11-29
**Maintained By**: Gurukul Architecture Team
**License**: Copyright © 2024 Gurukul. All rights reserved.
