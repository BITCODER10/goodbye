# Goodbye — Personalized Farewell Message App

A Spring Boot web application for sharing personalized farewell letters protected by unique 8-digit codes (OTPs). Each recipient enters their code to unlock their message, read it in a letter-style layout, and optionally save it as a PDF.

---

## Screenshots

> Live demo: [mrdesai.cloud](https://mrdesai.cloud/) (try code `12345678`)

### 1. 8-Digit Code Entry (`GET /`)
Visitors are greeted with a dark-themed entry screen where they enter their 8-digit code.

![OTP Entry Page](docs/images/otp-entry.png)

### 2. Invalid Code Feedback (`POST /enter`)
If an unrecognized or invalid code is submitted, an error banner is displayed without leaving the page.

![Invalid OTP Error State](docs/images/otp-error.png)

### 3. Unlocked Farewell Letter (`GET /farewell/{otp}`)
Entering a valid code (`12345678`) unlocks the personalized letter with a **Save as PDF** print option.

![Unlocked Farewell Letter](docs/images/farewell-letter.png)

---

## Features

- **8-Digit Code Gate**: Visitors enter an 8-digit numeric code on the landing page to unlock their personal message.
- **Post/Redirect/Get Flow**: Prevents accidental form resubmission when refreshing the farewell page.
- **First-Open Tracking**: Automatically records when a message is opened for the first time (`opened` flag and `openedAt` timestamp in MySQL).
- **Letter-Style Reading View & PDF Export**: Clean serif typography with a built-in **Save as PDF** button powered by `window.print()` and `@media print` styles.
- **Containerized & CI/CD Ready**: Multi-stage `Dockerfile`, `docker-compose.yml` with MySQL 8.0 + healthchecks, and a GitHub Actions workflow for automated GHCR builds and VPS deployment.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Language** | Java 21 |
| **Framework** | Spring Boot 4.2.0 (Web MVC, Data JPA, Thymeleaf, Validation) |
| **Database** | MySQL 8.0 (`mysql-connector-j`) |
| **Frontend** | Thymeleaf HTML templates + Vanilla CSS |
| **Build Tool** | Maven (`./mvnw`) |
| **Containerization** | Docker & Docker Compose |
| **CI/CD** | GitHub Actions → GitHub Container Registry (GHCR) → VPS via SSH |

---

## Application Flow

```mermaid
flowchart TD
    A["Visitor opens / (GET)"] --> B["Render otp.html<br/>8-digit code entry form"]
    B --> C["Submit form to /enter (POST)"]
    C --> D{"Trim & check<br/>8 digits (\\d{8})?"}
    D -- No --> E["Return otp.html with error:<br/>'Please enter a valid 8-digit code.'"]
    D -- Yes --> F["Query MySQL via<br/>FarewellMessageRepository.findByOtp()"]
    F --> G{"Message found?"}
    G -- No --> H["Return otp.html with error:<br/>'Hmm, that code doesn't seem right...'"]
    G -- Yes --> I["Redirect to /farewell/{otp}<br/>(Post/Redirect/Get)"]
    I --> J["GET /farewell/{otp}<br/>Fetch FarewellMessage"]
    J --> K{"Exists in DB?"}
    K -- No --> A
    K -- Yes --> L{"Already opened?"}
    L -- No --> M["Set opened = true<br/>Set openedAt = now()<br/>Save to MySQL"]
    L -- Yes --> N["Render farewell.html<br/>with recipientName & message"]
    M --> N
    N --> O["Optional: Click 'Save as PDF'<br/>triggers window.print()"]
```

### Deployment Flow (CI/CD)

```mermaid
flowchart LR
    P["Push to main branch"] --> GA["GitHub Actions<br/>(.github/workflows/deploy.yml)"]
    GA --> B["Multi-stage Docker Build<br/>(Maven 3.9 + Temurin 21 → JRE 21)"]
    B --> R["Push image to GHCR<br/>ghcr.io/&lt;owner&gt;/goodbye:latest"]
    R --> SSH["SSH into VPS (~/goodbye)"]
    SSH --> DC["docker compose pull app<br/>docker compose up -d --force-recreate app"]
    DC --> APP["Spring Boot App (:8080)<br/>connected to MySQL 8.0 (:3306)"]
```

---

## Project Structure

```text
goodbye/
├── .github/workflows/
│   └── deploy.yml                  # CI/CD: build Docker image, push to GHCR, deploy to VPS
├── docs/images/                    # README screenshots
│   ├── otp-entry.png
│   ├── otp-error.png
│   └── farewell-letter.png
├── src/
│   ├── main/
│   │   ├── java/cloud/mrdesai/goodbye/
│   │   │   ├── GoodbyeApplication.java               # Spring Boot entry point
│   │   │   ├── controller/
│   │   │   │   └── FarewellController.java           # Routes: /, /enter, /farewell/{otp}
│   │   │   ├── model/
│   │   │   │   └── FarewellMessage.java              # JPA entity (farewell_messages table)
│   │   │   └── repository/
│   │   │       └── FarewellMessageRepository.java    # Spring Data JPA (findByOtp)
│   │   └── resources/
│   │       ├── application.properties                # Production/Docker DB config
│   │       ├── application-dev.properties            # Local dev DB config (profile: dev)
│   │       ├── static/css/style.css                  # Styling for OTP, letter & print views
│   │       └── templates/
│   │           ├── otp.html                          # 8-digit code entry page
│   │           ├── farewell.html                     # Personalized letter + Save as PDF
│   │           └── error.html                        # Fallback error page
│   └── test/
│       └── java/cloud/mrdesai/goodbye/
│           └── GoodbyeApplicationTests.java          # Spring context load test
├── Dockerfile                      # Multi-stage Maven build + JRE 21 runtime
├── docker-compose.yml              # MySQL 8.0 + Spring Boot app services
├── GUIDE.md                        # Step-by-step VPS & deployment guide
└── pom.xml                         # Maven dependencies & Java 21 config
```

---

## Database Schema

Hibernate (`spring.jpa.hibernate.ddl-auto=update`) automatically creates and updates the `farewell_messages` table from `FarewellMessage.java`:

| Column | Type | Constraints | Description |
| --- | --- | --- | --- |
| `id` | `BIGINT` | Primary Key, `AUTO_INCREMENT` | Unique row ID |
| `otp` | `VARCHAR(8)` | `NOT NULL`, `UNIQUE` | 8-digit access code |
| `recipient_name` | `VARCHAR(255)` | `NOT NULL` | Recipient's display name |
| `message` | `TEXT` | `NOT NULL` | Personalized farewell message |
| `opened` | `BIT(1)` / `BOOLEAN` | `NOT NULL`, default `false` | Whether the message was opened |
| `opened_at` | `DATETIME(6)` | Nullable | Timestamp of first open |

---

## Getting Started

### Prerequisites

- **Java 21** (or use Docker)
- **MySQL 8.0** (or Docker Compose)

### Option 1: Run Locally (Development Profile)

1. Start a local MySQL instance on port `3306` with database `goodbye_db`, username `root`, and password `devpassword` (matching `src/main/resources/application-dev.properties`).
2. Run the application with the `dev` profile:

   ```bash
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
   ```

3. Open [http://localhost:8080](http://localhost:8080) in your browser.

### Option 2: Run with Docker Compose

1. Create a `.env` file (or export `DB_PASSWORD` in your shell):

   ```env
   DB_PASSWORD=your_secure_password
   ```

2. Start MySQL and the application:

   ```bash
   docker compose up -d
   ```

   - The app will be available at [http://localhost:8080](http://localhost:8080).
   - MySQL is exposed on host port `3307` (mapped to container port `3306`), with persistent storage in the `mysql_data` Docker volume.

---

## Adding Messages

Messages are stored in the `farewell_messages` table. You can insert records directly into MySQL:

```sql
INSERT INTO farewell_messages (otp, recipient_name, message, opened)
VALUES ('12345678', 'Alex', 'Thank you for all the memories and support!', false);
```

---

## Routes

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Displays the 8-digit code entry form (`otp.html`) |
| `POST` | `/enter` | Validates the 8-digit code and redirects to `/farewell/{otp}` |
| `GET` | `/farewell/{otp}` | Marks first open, then renders the personalized letter (`farewell.html`) |

---

## Additional Documentation

For a detailed walkthrough of VPS provisioning, Docker setup, DNS, and HTTPS configuration, see [GUIDE.md](GUIDE.md).
