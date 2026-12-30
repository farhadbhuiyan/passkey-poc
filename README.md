Passkey POC 🔐

A Proof of Concept (POC) demonstrating passwordless authentication using Passkeys (FIDO2/WebAuthn) with Node.js, Express.js, and PostgreSQL.

This project explores how modern authentication works using public-key cryptography, allowing users to register and authenticate using device-based authenticators instead of traditional passwords.
🚀 Features

    Passkey-based passwordless authentication.
    FIDO2/WebAuthn integration.
    Public-key credential registration.
    Secure challenge-response authentication.
    Express.js-based backend.
    PostgreSQL database integration.
    Sequelize ORM for database management.
    Passport.js authentication integration.
    EJS-based server-side rendering.
    Docker-based development environment.

🛠️ Tech Stack
Technology	Purpose
Node.js 19	JavaScript runtime
Express.js 5	Backend web framework
EJS	Server-side templating
PostgreSQL	Relational database
Sequelize 6	ORM
Passport.js	Authentication middleware
passport-fido2-webauthn	FIDO2/WebAuthn integration
express-session	Session management
connect-session-sequelize	PostgreSQL-backed session storage
Docker	Application containerization
Docker Compose	Container orchestration
Nodemon	Development server
📁 Project Structure
text

passkey-poc/
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env
├── package.json
├── package-lock.json
├── index.js
├── config/
├── models/
├── routes/
├── views/
└── ...

Note: The directory structure above is illustrative and should be adjusted to match the actual project.
🔐 How Passkey Authentication Works

This project uses the WebAuthn standard to implement passkey authentication.
Passkey Registration

    The user initiates passkey registration.
    The server generates a registration challenge.
    The browser invokes the WebAuthn API.
    The user's device creates a public-private key pair.
    The browser sends the registration response to the server.
    The server verifies the registration response.
    The public-key credential is stored in the database.

Passkey Authentication

    The user initiates authentication.
    The server generates an authentication challenge.
    The browser invokes the WebAuthn API.
    The user verifies their identity using their device.
    The authenticator signs the challenge using the private key.
    The browser sends the authentication response to the server.
    The server verifies the signature and authenticates the user.

🐳 Docker Setup

The project uses Docker Compose to run the Node.js application and PostgreSQL database.
Prerequisites

    Docker
    Docker Compose

Environment Configuration

Create a .env file in the project root.
env

# Application
PORT=3000

# PostgreSQL
PGUSER=postgres
PGPASSWORD=your_password
PGDATABASE=passkey_db
PGHOST=db

Important: The database hostname is db, which corresponds to the PostgreSQL service name in Docker Compose.
Build and Run

Build the Docker image and start the application:
bash

docker compose up --build

Run in detached mode:
bash

docker compose up --build -d

Access the Application

Once the containers are running:

Application:
text

http://localhost:3000

PostgreSQL:
Configuration	Value
Host	localhost
Port	5442
Database	passkey_db
Username	postgres
Password	Configured in .env
Docker Services

The Docker Compose configuration consists of two services:
Service	Description	Port
web	Node.js application	3000
db	PostgreSQL database	5442:5432
Useful Docker Commands
Command	Description
docker compose up --build	Build and start containers
docker compose up -d	Start containers in background
docker compose down	Stop and remove containers
docker compose ps	View running containers
docker compose logs -f	View container logs
docker compose logs -f web	View application logs
docker compose logs -f db	View database logs
docker compose restart web	Restart application
docker compose down -v	Remove containers and volumes
📦 Dependencies
Production Dependencies

    express - Web application framework.
    ejs - Server-side templating engine.
    passport - Authentication middleware.
    passport-fido2-webauthn - FIDO2/WebAuthn authentication integration.
    sequelize - Database ORM.
    pg - PostgreSQL database driver.
    express-session - Session management.
    connect-session-sequelize - Sequelize-based session storage.
    cookie-parser - Cookie parsing middleware.
    base64url - Base64URL encoding and decoding.
    uuid - UUID generation.
    multer - Multipart form-data handling.
    express-ejs-layouts - EJS layout support.

Development Dependencies

    nodemon - Automatic application restart during development.
    sequelize-cli - Sequelize command-line interface.

🔒 Security Considerations

    Never store users' private keys on the application server.
    Always validate WebAuthn challenges.
    Verify the relying party ID and origin.
    Validate authenticator signatures on the server.
    Use HTTPS in production.
    Implement challenge expiration and replay protection.
    Secure session cookies using appropriate security attributes.
    Store credential public keys securely.

📚 References

    Web Authentication API
    W3C WebAuthn Specification
    FIDO Alliance
    Passkeys Developer Resources
    Passport.js
    Sequelize Documentation

🎯 Project Goal

The primary goal of this project is to understand and experiment with passwordless authentication using passkeys and the FIDO2/WebAuthn standard.

This is a Proof of Concept intended for learning, experimentation, and evaluating passkey-based authentication.
📄 License

ISC License.