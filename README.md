# Shaghlny (شغلني)

**A platform where university students find freelance work and complete their field training, from the first application to the approved training days.**

Graduation project, B.Sc. in Computer Engineering, 2026. I was the **Team Lead and Backend Lead**.

> [!NOTE]
> The source code is private. This repository holds documentation only, so you can see how the system is designed. I am happy to walk you through the code in an interview: [adham.samaan12@gmail.com](mailto:adham.samaan12@gmail.com)

## Contents

- [The problem](#the-problem)
- [What the platform does](#what-the-platform-does)
- [My role](#my-role)
- [Architecture](#architecture)
- [Real-time flow](#real-time-flow)
- [Training record workflow](#training-record-workflow)
- [API modules](#api-modules)
- [Engineering decisions](#engineering-decisions)
- [Tech stack](#tech-stack)
- [Testing](#testing)

## The problem

Engineering students must complete field training before they graduate. Finding a company, proving the training happened and getting it approved can mean paper forms, scattered messages and repeated visits to an office. Three groups are involved, and none of them can see the whole picture:

- **Students** do not know which opportunities they qualify for, or where their paperwork stands.
- **Companies** receive applications in many places and have no simple way to compare applicants.
- **The college's training unit** checks documents by hand and has to work out each student's credited days.

Shaghlny puts all three on one system, and lists freelance work for students alongside the training.

## What the platform does

| For students | For companies | For the training unit |
|---|---|---|
| Browse opportunities and see right away whether they qualify | Publish training and freelance opportunities | Approve companies before they can publish |
| Apply, save opportunities and follow each application | Review and rank applicants, then accept or reject them | Review training documents one by one |
| Upload training documents and see the reason for any rejection | Track progress and confirm finished work | Manage academic records and requirements |
| Chat with companies and get live alerts | Chat with applicants, one to one or in groups | Follow dashboards and statistics |

Students use a **Flutter** mobile app. Companies and the training unit use a **React** website. Both talk to the same backend.

## My role

**Team Lead**

- Coordinated the backend, React and Flutter work around one shared API.
- Agreed on endpoints and response shapes with the client developers, and documented them in Swagger.

**Backend Lead**

- Designed the solution structure with Onion Architecture.
- Built the REST API and its data model with EF Core and SQL Server.
- Built real-time chat, presence and notifications with SignalR.
- Set up authentication, roles and integration tests.

## Architecture

The backend follows **Onion Architecture**. Dependencies point inward, so the business rules know nothing about HTTP, SignalR or the database.

```mermaid
flowchart TB
    subgraph clients [Clients]
        direction LR
        flutter["Flutter app<br/>Students"]
        react["React website<br/>Companies and training unit"]
    end

    subgraph web [Web layer]
        direction LR
        pipeline["JWT authentication<br/>Roles and account checks"]
        controllers["REST controllers"]
        hub["SignalR hub"]
        worker["Background worker<br/>Phone notifications"]
    end

    subgraph core [Core]
        direction LR
        services["Application services<br/>Business rules"]
        contracts["Abstractions<br/>Service and repository contracts"]
        domain["Domain<br/>Entities and enums"]
    end

    subgraph infra [Infrastructure]
        direction LR
        persistence["EF Core persistence<br/>Repositories and Unit of Work"]
        sql[("SQL Server")]
    end

    push["Firebase Cloud Messaging"]

    flutter -->|"REST and WebSocket"| pipeline
    react -->|"REST and WebSocket"| pipeline
    pipeline --> controllers
    pipeline --> hub
    controllers --> services
    services --> contracts
    contracts --> domain
    persistence -.->|implements| contracts
    persistence --> sql
    hub -.->|"live events"| clients
    worker --> push
    push -.-> flutter
```

| Layer | Responsibility |
|---|---|
| **Domain** | Entities and enums. Depends on nothing |
| **Abstractions** | Contracts for services and repositories |
| **Services** | Business rules: eligibility, applications, training credit, chat |
| **Persistence** | EF Core context, entity configurations, migrations, repositories, Unit of Work |
| **Shared** | DTOs, options and validation used across layers |
| **Web** | Controllers, SignalR hub, middleware, background workers |

## Real-time flow

A message is **saved first and delivered second**. If a live delivery fails, the message is already stored and the request still succeeds.

```mermaid
sequenceDiagram
    autonumber
    actor S as Sender
    participant API as Chat API
    participant SVC as Chat service
    participant DB as SQL Server
    participant HUB as SignalR hub
    actor R as Receiver
    participant Q as Push queue
    participant W as Background worker

    S->>API: Send message (JWT)
    API->>SVC: Validated request
    SVC->>SVC: Check receiver and attachment
    SVC->>DB: Save message through the Unit of Work
    DB-->>SVC: Saved
    SVC->>Q: Queue a phone notification
    SVC->>HUB: Deliver to the receiver
    HUB-->>R: Live message on every open device
    SVC-->>API: Saved message
    API-->>S: 200 OK
    Note over Q,W: Runs separately, so the request never waits
    Q->>W: Next notification
    W-->>R: Push through Firebase, if the receiver allows it
```

The same hub also provides:

- **Notifications** for application decisions, document reviews and announcements.
- **Presence**, tracked per connection. A user with a phone and two browser tabs goes offline only when the last one closes.

## Training record workflow

Every decision is stored with its reason, so a student always knows what to fix, and the training unit can see how a record reached its current state.

```mermaid
flowchart LR
    publish["Company<br/>publishes"] --> apply["Student<br/>applies"]
    apply --> eligible{"Meets the<br/>conditions?"}
    eligible -->|No| reason["Sees the reason"]
    eligible -->|Yes| accept["Company<br/>accepts"]
    accept --> train["Student<br/>trains"]
    train --> upload["Uploads<br/>documents"]
    upload --> review{"Training unit<br/>reviews each one"}
    review -->|"Rejected, with a reason"| upload
    review -->|"All approved"| credit["Days credited"]
```

## API modules

More than 20 controllers and about 170 endpoints, grouped by what they do.

| Module | What it covers |
|---|---|
| **Accounts and access** | Registration, sign-in, Google sign-in, refresh tokens, password reset, roles |
| **Profiles** | Student and company profiles, skills, education, experience, search |
| **Opportunities** | Publishing, filtering, eligibility, saved opportunities |
| **Applications** | Applying, withdrawing, ranking, accepting and rejecting |
| **Work execution** | Work steps, progress and completion |
| **Field training** | Training documents, reviews, credited days, training outside the platform |
| **Academic records** | Study regulations, GPA records and requirements |
| **Chat** | Direct and group conversations, attachments, voice messages |
| **Notifications** | Live alerts, phone push and user preferences |
| **Certificates and reviews** | Certificates that can be verified, and ratings in both directions |
| **Payment records** | Payments that companies record and students confirm |
| **Administration** | Company approval, account management, announcements, dashboards |

## Engineering decisions

| Decision | Why |
|---|---|
| **One backend for web and mobile** | Both clients share the same rules and data, so a student and a company never see different answers |
| **Save first, then notify** | SignalR delivers messages but does not store them. The database stays the source of truth |
| **Queue for phone notifications** | An outside service can be slow. A background worker talks to it, so users never wait for it |
| **Business rules in their own classes** | Eligibility and training credit are easy to read, test and change when the college updates its rules |
| **Account checks on every request** | Suspending an account takes effect at once, not when its token expires |
| **Unit of Work** | Changes that belong together are saved together, or not at all |

## Tech stack

| Area | Technology |
|---|---|
| **Backend** | C#, ASP.NET Core (.NET 10), Onion Architecture |
| **Data** | SQL Server, EF Core, Repository and Unit of Work |
| **Real time** | SignalR, WebSockets, Firebase Cloud Messaging |
| **Security** | JWT with refresh tokens, role-based access control, BCrypt, rate limiting on sign-in |
| **Testing** | xUnit, WebApplicationFactory |
| **Tooling** | Docker, Swagger |
| **Clients** | React, Flutter |

## Testing

More than 90 integration tests start the real API against a temporary SQL Server database and remove it afterwards. Email, push notifications and Google sign-in are replaced with fakes, so a test run never contacts an outside service. They cover accounts, access rules, applications, the training workflow, academic records, chat and payments.

## Contact

**Adham Mohamed Samaan**, .NET Backend Developer, Alexandria, Egypt

[GitHub](https://github.com/TopKing74) | [LinkedIn](https://www.linkedin.com/in/adham-samaan-b5052b21b) | [adham.samaan12@gmail.com](mailto:adham.samaan12@gmail.com)
