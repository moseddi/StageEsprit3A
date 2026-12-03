#### Prerequisites
- **Java 17+**
- **Node.js 18+ & npm**
- **PostgreSQL** running locally on port `5432`
### 1. Database Setup
Create a PostgreSQL database named `Evaluation`:
```sql
CREATE DATABASE "Evaluation";
```
Update `src/main/resources/application.properties` with your local PostgreSQL and SMTP settings (or inject them via environment variables).
### 2. Run the Backend
From the `SujetStage3A` root directory:
```bash
# Windows
.\mvnw.cmd spring-boot:run
# macOS / Linux
./mvnw spring-boot:run
```
The backend API will start on **`http://localhost:8081`**. You can verify database connectivity at `http://localhost:8081/api/db-test/status`.
### 3. Run the Frontend
```bash
cd stage3a-frontend/my-app
npm install
npm start
```
The React app will start on **`http://localhost:3000`** with routes:
- `/` — Landing page
- `/users` — Management & analytics dashboard
- `/evaluation/:token` — Token-gated evaluation form
---
## Security & Production Hardening Notes
Before deploying to production or publishing publicly:
1. **Externalize Secrets:** Replace hardcoded database and Gmail SMTP credentials in `src/main/resources/application.properties` with environment variables or a `.env`/profile-specific config excluded from Git.
2. **Enable Spring Security & Password Hashing:** Remove `SecurityAutoConfiguration` from `spring.autoconfigure.exclude`, hash passwords with `BCryptPasswordEncoder`, and replace demo password recovery responses with token-based email reset links.
3. **Wire Form Submission:** Connect `EvaluationForm.js` `onFinish` handler to `POST /api/reponses-question` / `POST /api/reponses-formulaire`.
