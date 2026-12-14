# T€chno-Bank

**Full-stack online banking platform** built as my final-year project (TFE) for the Bachelor's degree in Business Computing at EAFC Uccle (Brussels), 2025–2026. The project was defended in June 2026.

T€chno-Bank turns everyday banking into a web app. **Clients** manage their accounts, transfers, card, savings and investments, and can talk to an AI assistant. **Administrators** run the bank from a back-office: they open and suspend accounts, issue and block cards, bill fees, pay interest and handle sensitive requests.

![Login](docs/login.png)

![Register](docs/register.png)

## Features

### Client area
- Registration and secure login
- Personal dashboard: current and savings accounts with real-time balances
- Bank transfers, including Belgian structured communication (OGM)
- Operation history with period filters, totals (in / out / net) and **PDF statement download**
- Virtual bank card (front and back) with daily and monthly limits
- Savings account: annual rate, accrued and accumulated interest, next capitalisation date
- **Investments in 22 funds** (security, balanced, green energy, technology, crypto…), each with its own annual yield:
  - normal closing at maturity: capital + full expected gain, no fees
  - early exit: capital + accrued interest (pro rata) − **decreasing exit fees** (2% at the start, down to 0.25% near maturity)
- Branch services: book an appointment for a cash deposit or withdrawal in a Brussels branch, then get a queue ticket
- Notifications (appointment confirmations, advisor replies)
- **AI chatbot assistant** (see below)

### Admin area ("Control Center")
- Dashboard with key figures: clients, managed accounts, linked cards, system status
- Account management: activate, suspend or reactivate an account, download its PDF statement
- Card management: issue, block or unblock a card, change limits, handle card requests
- Client and employee lists
- Branch service: counter deposits and withdrawals with ticket, desk and advisor
- Investment and fund management
- Management fees: add and bill fees per account
- Savings: interest history and "capitalise now" button (monthly and automatic in production)
- Chatbot supervision: queue of sensitive requests, refreshed every 15 seconds

### AI chatbot
- Runs **locally** with Ollama and Llama 3.2, so no client data is sent to an external AI service
- Quick-action buttons: account problem, block my card, transfer problem, technical help
- Intent detection:
  - **simple questions** are answered directly by the model
  - **sensitive requests** (block a card, lost or stolen card, fraud, suspend an account…) skip the model and go to a human advisor's queue. The advisor's reply then appears in the client's notifications.

### Security
- Stateless authentication with signed **JWT** tokens
- Passwords hashed with **BCrypt**
- Role-based access (CLIENT / ADMIN), checked on both sides:
  - backend: Spring Security with `@PreAuthorize`
  - frontend: Angular route guards and an HTTP interceptor
- Validation on both sides: Angular reactive forms and Jakarta Bean Validation
- Every sensitive operation is traced in a persistent history

### Scheduled jobs (`@Scheduled`)
- Daily billing of account management fees
- Monthly account statements
- Cleanup of expired sessions
- Savings interest capitalisation in one atomic transaction, triggered by the admin

## Screenshots

### Client dashboard
![Client dashboard](docs/client-dashboard.png)

### Savings, transfers and investments
![Savings and interest](docs/client-savings.png)

### Savings and interest flow
![Savings](docs/client-savings-detail.png)

### Bank transfer with structured communication
![Transfer](docs/transfer.png)

### Operation history and PDF statement
![Operation history](docs/client-history.png)

### Invest in a fund
![Invest in a fund](docs/invest-fund.png)

### Investments: decreasing exit fees calculated in real time
![Investments](docs/investments.png)

![Investment rules](docs/investment-rules.png)

### AI chatbot and advisor replies
![Chatbot](docs/chatbot.png)

### Branch ticket for a deposit or withdrawal
![Branch ticket](docs/client-ticket.png)

### Virtual bank card
![Bank card](docs/card-front.png)

### Admin dashboard
![Admin dashboard](docs/admin-dashboard.png)

### Account management (admin)
![Account management](docs/admin-account.png)

### Card management (admin)
![Card management](docs/admin-card.png)

### Client accounts and investments (admin view)
![Client accounts and investments](docs/client-accounts.png)

### Branch service: counter operations (admin)
![Branch service](docs/branch-service.png)

### Savings and interest capitalisation (admin)
![Savings admin](docs/admin-savings.png)

### Management fees (admin)
![Management fees](docs/admin-fees.png)

### Chatbot supervision: an advisor answers a sensitive request
![Chatbot supervision](docs/admin-chatbot.png)

> All data shown in the screenshots (names, account and card numbers) is fictional test data.

## Analysis and design

### Use case diagram
Three actors: visitor, client and administrator.

![Use case diagram](docs/use-case-diagram.png)

### Class diagram
People (clients and staff, using inheritance), bank and savings accounts, cards and card requests, operations, monthly statements, fees, interest, investments and funds (association class), and chatbot conversations.

![UML class diagram](docs/uml-class-diagram.png)

## Tech stack

| Layer     | Technologies |
|-----------|--------------|
| Frontend  | Angular 19 (standalone components), TypeScript, RxJS |
| Backend   | Java 17, Spring Boot, Spring Security, Spring Data JPA, Hibernate, Lombok, Maven |
| Security  | JWT (jjwt), BCrypt |
| Database  | MySQL (13 tables) |
| AI        | Ollama + Llama 3.2 (local) |
| Tools     | IntelliJ IDEA, VS Code, phpMyAdmin, PlantUML |

## Architecture

```
Angular 19 (SPA)  ──HTTP + JWT──▶  Spring Boot REST API  ──JPA──▶  MySQL
                                   (controller / service /
                                    repository / entity)
                                          │
                                          ▼
                                 Ollama / Llama 3.2 (chatbot)
```

## Getting started

### Prerequisites
- Java 17+ and Maven
- Node.js 20+ and Angular CLI
- MySQL, with an empty database called `banking_system`
- Ollama, with the model pulled: `ollama pull llama3.2`

### Backend
```bash
cd banking-system
# Check the database settings in src/main/resources/application.properties
# spring.datasource.url=jdbc:mysql://localhost:3306/banking_system
./mvnw spring-boot:run
```
The tables are created automatically by Hibernate (`ddl-auto=update`). The API starts on `http://localhost:8080`.

### Frontend
```bash
cd banking-frontend
npm install
ng serve
```
The app opens on `http://localhost:4200`.

## Project structure

```
banking-app/
├── banking-system/     # Spring Boot REST API (Maven)
├── banking-frontend/   # Angular 19 application
└── docs/               # UML diagrams, screenshots
```

## What I learned

- Designing a layered Spring Boot API (controller / service / repository / entity)
- Securing a full-stack app end to end: JWT, BCrypt, Spring Security, Angular guards and interceptors
- Modelling a relational database from UML (inheritance, enums, association classes)
- Chaining asynchronous calls with RxJS operators
- Integrating a local LLM, with intent detection and protection against prompt injection
- Debugging methodically: CORS, HTTP interceptors, error handling with `catchError`

## Next steps

- Unit and integration tests
- Two-factor authentication
- Docker and Docker Compose deployment
- Internationalisation (FR / NL / EN)
- Centralised logging and monitoring

## Author

**Abdelbaki Bendahou**: Full-stack developer (Java / Spring Boot / Angular), Brussels
- LinkedIn: [[your-linkedin-url](https://www.linkedin.com/)](https://www.linkedin.com/in/abdelbaki-bendahou-30b954254/)
- GitHub: [Abdel2222](https://github.com/Abdel2222)
