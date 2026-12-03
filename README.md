# Academic Evaluation & Form Management System (`SujetStage3A`)

A full-stack academic evaluation platform built with **Spring Boot 3 (Java 17)**, **PostgreSQL**, and **React + Ant Design**. It enables administrators and instructors to manage users, classes, and students, design weighted evaluation forms, distribute time-limited assessment links (with QR codes), collect evaluator responses with ownership enforcement, and analyze performance through interactive dashboards.

---

## Table of Contents

- [Project Overview & Evolution](#project-overview--evolution)
- [System Architecture](#system-architecture)
- [End-to-End Workflows](#end-to-end-workflows)
- [Domain & Database Model](#domain--database-model)
- [Key Implementation Mechanics](#key-implementation-mechanics)
- [Frontend Architecture](#frontend-architecture)
- [Backend Layer Breakdown](#backend-layer-breakdown)
- [REST API Reference](#rest-api-reference)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Security & Refactoring Roadmap](#security--refactoring-roadmap)

---

## Project Overview & Evolution

This system solves a common academic workflow problem: organizing structured student/class evaluations across multiple evaluators without losing track of who submitted what or allowing expired links to remain active.

- **Prototype Phase (`Stage`):** Established the core relational concepts (`Form`, `Question` with `orderIndex`, `Evaluation` with unique `token`, `FormStatistics` via `@MapsId`, and `HttpSession`-based role checks).
- **Production-Oriented Evolution (`SujetStage3A`):** Expanded the prototype into a layered 8-domain backend (`controller → service → repository → dto → model`), introduced constructor dependency injection, DTO support (`ModelMapper`), PostgreSQL case-sensitivity configuration, expiring evaluation links (`LocalDateTime`), evaluator ownership checks, and an Ant Design + Charts React frontend.

---

## System Architecture

The application uses a **decoupled client-server architecture**:
- **Frontend (`http://localhost:3000`):** A React 18 Single-Page Application (SPA) built with Ant Design (`antd`), `@ant-design/charts`, and `react-router-dom`, plus browser **IndexedDB** (`EvaluationSystemDB`) for client-side link association metadata.
- **Backend (`http://localhost:8081`):** A Spring Boot `3.5.3` REST API following a strict 4-tier architecture (`Controller → Service → Repository → PostgreSQL`), with CORS enabled for `http://localhost:3000`.

```mermaid
flowchart TB
    subgraph Browser["Client Browser (http://localhost:3000)"]
        Router["React Router v6\n(/, /users, /evaluation/:token)"]
        AdminPanel["UserManagement / AdminPanel\n• Users, Classes, Students\n• Forms & Question Builder\n• Links & QR Codes\n• Analytics (Pie, Column, KPIs)"]
        EvalForm["EvaluationForm\n• Token Validation\n• Dynamic Question Renderer"]
        IDB[("IndexedDB\nEvaluationSystemDB\n(linkAssociations)")]

        Router --> AdminPanel
        Router --> EvalForm
        AdminPanel <--> IDB
    end

    subgraph Backend["Spring Boot 3.5.3 REST API (http://localhost:8081)"]
        Controllers["REST Controllers (9)\n• UserController, ClasseController, EtudiantController\n• FormulaireController, QuestionController\n• LienEvaluationController, ReponseFormulaireController\n• ReponseQuestionController, TestController"]
        Services["Service Layer (@Service / @Transactional)\n• Business rules & uniqueness checks\n• Token expiration validation\n• Evaluator ownership verification\n• Pipe-delimited response parsing"]
        DTOs["DTOs & ModelMapper / Jackson\n• Bidirectional JSON cycle protection"]
        Repos["Spring Data JPA Repositories\n• Custom JPQL / Derived Queries"]
        Mail["Spring Mail (SMTP)\n• spring-boot-starter-mail"]

        Controllers --> Services
        Services --> DTOs
        Services --> Repos
        Services -.-> Mail
    end

    DB[("PostgreSQL\nDatabase: Evaluation\n(PhysicalNamingStrategyStandardImpl)")]

    AdminPanel -- "REST / JSON\nHeaders: X-User-ID, X-Evaluator-ID, X-Link-ID" --> Controllers
    EvalForm -- "REST / JSON" --> Controllers
    Repos -- "Hibernate / JDBC" --> DB
```

---

## End-to-End Workflows

### 1. Evaluation Lifecycle (Creation → Sharing → Submission → Analytics)

```mermaid
sequenceDiagram
    actor Admin as Admin / Instructor
    actor Eval as Evaluator
    participant UI as React Frontend (:3000)
    participant API as Spring Boot API (:8081)
    participant DB as PostgreSQL (Evaluation)

    Note over Admin,DB: Phase 1 — Form & Link Setup
    Admin->>UI: Create Class, Students & Form (with Questions)
    UI->>API: POST /api/formulaires (Header: X-User-ID)
    API->>DB: Save Formulaire & Questions
    Admin->>UI: Generate Evaluation Link + Expiration
    UI->>API: POST /api/liens-evaluation
    API->>DB: Save LienEvaluation (token, expiration)
    UI->>UI: Save evaluator/class/student metadata in IndexedDB
    UI-->>Admin: Display shareable URL & QR Code

    Note over Eval,DB: Phase 2 — Token Validation & Submission
    Eval->>UI: Open /evaluation/{token}
    UI->>API: GET /api/liens-evaluation/validate/{token}
    API->>DB: Check token exists & expiration > now
    API-->>UI: true / false
    UI->>API: GET /api/liens-evaluation/token/{token} & /api/questions/formulaire/{id}
    API-->>UI: Form metadata + Questions
    Eval->>UI: Submit answers
    UI->>API: POST /api/reponses-question (X-Evaluator-ID, X-Link-ID)
    API->>DB: Save valeur = "answer|EVAL_ID:{id}|LINK_ID:{token}"

    Note over Eval,DB: Phase 3 — Ownership-Protected Edit & Analytics
    Eval->>UI: Edit or delete own answer
    UI->>API: PUT/DELETE /api/reponses-question/{id} (X-Evaluator-ID)
    API->>API: extractEvaluatorId() == X-Evaluator-ID?
    API->>DB: Update / Delete if owner matches
    Admin->>UI: Open Statistics Tab
    UI->>API: GET /api/reponses-question/by-form/{formId}
    API-->>UI: Aggregated responses + bareme/choices -> Pie & Column Charts
```

---

## Domain & Database Model

The PostgreSQL database (`Evaluation`) is modeled around **8 JPA entities**:

```mermaid
erDiagram
    USER ||--o{ FORMULAIRE : "creates (id_createur)"
    USER ||--o{ REPONSE_FORMULAIRE : "submits (id_utilisateur)"
    CLASSE ||--o{ ETUDIANT : "contains (id_classe)"
    CLASSE ||--o{ FORMULAIRE : "targets (id_classe)"
    FORMULAIRE ||--o{ QUESTION : "has (id_formulaire)"
    FORMULAIRE ||--o{ LIEN_EVALUATION : "generates (id_formulaire)"
    FORMULAIRE ||--o{ REPONSE_FORMULAIRE : "receives (id_formulaire)"
    QUESTION ||--o{ REPONSE_QUESTION : "answered by (id_question)"

    USER {
        int id PK
        string nom "NOT NULL, max 100"
        string email "UNIQUE, NOT NULL, max 150"
        string password "NOT NULL"
        string role "NOT NULL, max 50"
    }
    CLASSE {
        int id PK
        string nom "NOT NULL, max 50"
    }
    ETUDIANT {
        int id PK
        string nom
        string email "Unique check in service"
    }
    FORMULAIRE {
        int id PK
        string titre "NOT NULL, max 150"
        text description
        boolean statut "Default true"
        string niveau "max 50"
    }
    QUESTION {
        int id PK
        text libelle "Text or JSON (questionText, choices)"
        int bareme "Max score"
        float ponderation "Weight"
        boolean statut "Default true"
    }
    LIEN_EVALUATION {
        int id PK
        string token "NOT NULL, max 255"
        timestamp expiration "TIMESTAMP WITHOUT TIMEZONE"
    }
    REPONSE_FORMULAIRE {
        long id PK
        text commentaire
        float note_global
    }
    REPONSE_QUESTION {
        int id PK
        text valeur "answer|EVAL_ID:x|LINK_ID:y"
    }
```

### Entity & Serialization Notes

- **Cycle Prevention:** `Formulaire` annotates `questions` and `liensEvaluation` with `@JsonIgnore`, and `Question` uses `@JsonIgnoreProperties({"questions", "liensEvaluation", "reponses"})` on its `Formulaire` reference to prevent infinite recursion during Jackson serialization.
- **Lazy Proxy Handling:** `ReponseQuestion.question` uses `FetchType.LAZY` paired with `@JsonIgnoreProperties({"hibernateLazyInitializer", "handler"})` so Hibernate proxies serialize cleanly when fetched with `findByIdWithQuestion`.
- **PostgreSQL Naming Strategy:** `application.properties` sets `PhysicalNamingStrategyStandardImpl` and `globally_quoted_identifiers=true` so mixed-case or reserved table names (such as `user`) map reliably in PostgreSQL.

---

## Key Implementation Mechanics

### 1. Tokenized Evaluation Links & Expiration
- `LienEvaluationService.isTokenValid(String token)` looks up the link by token and verifies `lien.getExpiration() == null || lien.getExpiration().isAfter(LocalDateTime.now())`.
- `LienEvaluationController.generateShareableLink(token)` produces the frontend route (`http://localhost:3000/evaluation/{token}`), and the UI renders an Ant Design `<QRCode>` modal alongside one-click clipboard copy.

### 2. Metadata-Encoded Responses & Evaluator Ownership
- In `ReponseQuestionService.createResponse(requestData, evaluatorId, linkToken)`, answers are stored in `reponse_question.valeur` using a pipe-delimited format:
  ```text
  <rawAnswer>|EVAL_ID:<evaluatorId>|LINK_ID:<linkToken>
  ```
- **Why this matters:**
  - `getResponsesForLink()` and `getResponsesForEvaluatorAndLink()` filter answers per evaluation session/evaluator without extra schema joins, then `parseResponse()` strips the metadata suffix before returning `valeur` to the UI.
  - `updateResponse()` and `deleteResponse()` call `extractEvaluatorId()` and compare it against the `X-Evaluator-ID` request header, rejecting edits or deletions from other evaluators.

### 3. Flexible Question Storage (`TEXT` & `MULTIPLE_CHOICE`)
- `Question.libelle` stores either plain text (for open-ended `TEXT` questions) or a JSON string containing `{ questionText, choices }` / a JSON array (for `MULTIPLE_CHOICE` questions).
- On the frontend, `parseQuestion()` in `UserManagement.js` safely attempts `JSON.parse(question.libelle)` and falls back to plain-text rendering if parsing fails. On the backend, `ReponseQuestionService.getResponsesByFormId()` inspects `libelle.startsWith("[")` using Jackson's `ObjectMapper` to attach parsed `choices` to analytics payloads.

### 4. Client-Side IndexedDB Persistence (`EvaluationSystemDB`)
- `UserManagement.js` manages an `IndexedDB` object store (`linkAssociations`, keyed by `linkId`) to persist local associations between generated evaluation links and target evaluators, classes, and students across browser reloads.

---

## Frontend Architecture

Located in `stage3a-frontend/my-app/src/`:

- **Routing & Layout (`App.js`):**
  - `/` — Landing page inside an Ant Design `Layout` (`Header`, `Content`, `Footer`).
  - `/users` — Main application workspace (`UserManagement.js` / `AdminPanel`).
  - `/evaluation/:token` — Public/shared evaluation form (`EvaluationForm.js`).
- **Workspace Tabs in `UserManagement.js`:**
  - **Authentication:** `login` and `register` tabs.
  - **Management Modules:** `Users`, `Classes`, `Students` (`etudiants`), `Evaluation Forms` (`forms`), `Evaluation Links` (`links`), and `Statistics` (`stats`).
  - **Analytics Sub-Views:** `By Class` and `Individual Performance` tabs powered by Ant Design `<Statistic>`, `<Pie>`, and `<Column>` charts.
- **Modular User Components:** `UserForm.js` (Ant Design modal form with validation), `UserList.js` (password-stripped user table with `Popconfirm` delete), and `services/userService.js` (Axios client).

---

## Backend Layer Breakdown

Located under `src/main/java/org/example/sujetstage3a/`:

| Package | Purpose | Key Classes |
| :--- | :--- | :--- |
| `controller/` | HTTP endpoints, CORS (`http://localhost:3000`), request validation (`@Valid`), header extraction (`X-User-ID`, `X-Evaluator-ID`, `X-Link-ID`, `Authorization`), `ResponseEntity` status mapping | `UserController`, `ClasseController`, `EtudiantController`, `FormulaireController`, `QuestionController`, `LienEvaluationController`, `ReponseFormulaireController`, `ReponseQuestionController`, `TestController` |
| `service/` | Business logic, `@Transactional` updates, domain invariant checks (unique student email, mandatory form creator), token expiration, response parsing | `UserService`, `ClasseService`, `EtudiantService`, `FormulaireService`, `QuestionService`, `LienEvaluationService`, `ReponseFormulaireService`, `ReponseQuestionService` |
| `repository/` | Spring Data JPA interfaces with derived and custom queries (e.g., `findByFormIdWithQuestions`, `findByEvaluatorAndLink`) | `UserRepository`, `ClasseRepository`, `EtudiantRepository`, `FormulaireRepository`, `QuestionRepository`, `LienEvaluationRepository`, `ReponseFormulaireRepository`, `ReponseQuestionRepository` |
| `model/` | JPA `@Entity` mappings for PostgreSQL tables | `User`, `Classe`, `Etudiant`, `Formulaire`, `Question`, `LienEvaluation`, `ReponseFormulaire`, `ReponseQuestion` |
| `dto/` | Data Transfer Objects decoupling API payloads from persistence models | `UserDTO`, `ClasseDTO`, `EtudiantDTO`, `FormulaireDTO`, `QuestionDTO`, `LienEvaluationDTO`, `ReponseFormulaireDTO`, `ReponseQuestionDTO` |

---

## REST API Reference

Base URL: `http://localhost:8081`

| Resource | Base Path | Endpoints & Notes |
| :--- | :--- | :--- |
| **Users** | `/api/users` | `POST /login`, `POST /forgot-password`, `GET /`, `GET /{id}`, `POST /` (`@Valid`), `PUT /{id}` (`@Valid`), `PUT /me` (`Authorization: Basic ...`), `DELETE /{id}` |
| **Classes** | `/api/classes` | `GET /`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| **Students** | `/api/etudiants` | `GET /`, `GET /{id}`, `GET /by-classe/{classeId}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| **Forms** | `/api/formulaires` | `GET /`, `GET /my` (`X-User-ID`), `GET /{id}`, `POST /` (`X-User-ID`), `PUT /{id}`, `DELETE /{id}` |
| **Questions** | `/api/questions` | `GET /`, `GET /formulaire/{formulaireId}`, `GET /{id}`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| **Evaluation Links** | `/api/liens-evaluation` | `POST /`, `GET /`, `GET /{id}`, `GET /token/{token}`, `GET /formulaire/{formulaireId}`, `GET /validate/{token}`, `GET /generate-link/{token}`, `PUT /{id}`, `DELETE /{id}` |
| **Form Responses** | `/api/reponses-formulaire` | `GET /`, `POST /` |
| **Question Responses** | `/api/reponses-question` | `POST /` (`X-Evaluator-ID`, `X-Link-ID`), `GET /`, `GET /{id}`, `GET /by-form/{formId}`, `GET /by-link/{formId}/{linkToken}`, `GET /by-evaluator-link/{evaluatorId}/{linkToken}`, `PUT /{id}` (`X-Evaluator-ID`), `DELETE /{id}` (`X-Evaluator-ID`) |
| **DB Diagnostics** | `/api/db-test` | `GET /connection`, `GET /version`, `GET /status` |

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot `3.5.3`, Spring Web, Spring Data JPA / Hibernate, Spring Data REST, Spring WebFlux, Spring Security (excluded in dev config), `spring-security-crypto`, Jakarta Validation, ModelMapper `3.1.1`, Jackson `2.15.2`, Lombok, Spring Mail |
| **Database** | PostgreSQL |
| **Frontend** | React `18.2.0`, TypeScript `4.9.5`, React Router `v6.22.3`, Ant Design (`antd ^5.26.4`, `@ant-design/icons ^6.0.0`), `@ant-design/charts ^2.6.1`, `@ant-design/plots ^2.6.3`, `chart.js ^4.5.0`, `react-chartjs-2 ^5.3.0`, Axios `^1.10.0`, `moment ^2.30.1` |
| **Build Tools** | Maven Wrapper (`mvnw` / `mvnw.cmd`), `react-scripts 5.0.1` |

---

## Project Structure

```text
SujetStage3A/
├── pom.xml                                  # Maven dependencies & Java 17 / Spring Boot 3.5.3 parent
├── mvnw / mvnw.cmd                          # Maven Wrapper
├── README.md                                # Project & architecture documentation
├── src/
│   ├── main/
│   │   ├── java/org/example/sujetstage3a/
│   │   │   ├── SujetStage3AApplication.java # Application entry point
│   │   │   ├── controller/                  # 9 REST controllers
│   │   │   ├── dto/                         # 8 DTO classes
│   │   │   ├── model/                       # 8 JPA entities
│   │   │   ├── repository/                  # 8 Spring Data JPA repositories
│   │   │   └── service/                     # 8 service classes
│   │   └── resources/
│   │       └── application.properties       # Port 8081, PostgreSQL, Hibernate & SMTP config
│   └── test/                                # Spring Boot test context
└── stage3a-frontend/
    └── my-app/
        ├── package.json                     # React 18, Ant Design & Charting libraries
        └── src/
            ├── App.js                       # Layout, navigation & React Router routes
            ├── components/
            │   ├── UserManagement.js        # AdminPanel: Auth, CRUD, Links/QR, Statistics
            │   ├── EvaluationForm.js        # Public token-validated evaluation form
            │   ├── UserForm.js              # User create/edit modal
            │   └── UserList.js              # User table with safe field projection
            └── services/
                └── userService.js           # Axios client for /api/users
```

---

## Getting Started

### Prerequisites

- **Java 17+**
- **Node.js 18+ & npm**
- **PostgreSQL** running on `localhost:5432`

### 1. Create the Database

```sql
CREATE DATABASE "Evaluation";
```

Configure database and SMTP credentials in `src/main/resources/application.properties` (or override them via environment variables).

### 2. Start the Backend (`:8081`)

```bash
# Windows
.\mvnw.cmd spring-boot:run

# macOS / Linux
./mvnw spring-boot:run
```

Verify the database connection at: `http://localhost:8081/api/db-test/status`

### 3. Start the Frontend (`:3000`)

```bash
cd stage3a-frontend/my-app
npm install
npm start
```

Open `http://localhost:3000` in your browser.

---

## Security & Refactoring Roadmap

Before deploying to production or publishing publicly:
1. **Externalize Secrets:** Move PostgreSQL and Gmail SMTP credentials out of `src/main/resources/application.properties` into environment variables (e.g., `${DB_PASSWORD}`, `${MAIL_PASSWORD}`).
2. **Enable Spring Security & Password Hashing:** Remove `SecurityAutoConfiguration` from `spring.autoconfigure.exclude`, hash passwords with `BCryptPasswordEncoder`, issue JWT/session tokens instead of trusting client-supplied `X-User-ID` / `X-Evaluator-ID` headers, and replace demo password recovery in `UserService.forgotPassword` with a secure reset-token email.
3. **Complete Public Submission Wiring:** Connect `EvaluationForm.js` (`onFinish`) directly to `POST /api/reponses-question` / `POST /api/reponses-formulaire`.
4. **Frontend Modularization:** Split `UserManagement.js` into dedicated feature modules (`auth/`, `classes/`, `students/`, `forms/`, `links/`, `analytics/`) and normalize `ReponseQuestion.valeur` metadata into proper relational columns (`id_evaluateur`, `id_lien`).
