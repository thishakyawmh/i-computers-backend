# I Computers — Backend

Backend service for the I Computers web application. The repository is structured as a Node.js application using Express and MongoDB.

## Tech stack
- Node.js
- Express
- MongoDB with Mongoose
- JSON Web Tokens
- bcrypt
- dotenv
- Nodemailer
- Axios

## Getting started
1. Install a supported Node.js LTS release.
2. Clone the repository and install dependencies:

```bash
npm install
```

3. Create a local `.env` file using the variable names expected by the application source. Add valid database, authentication and email configuration locally.
4. Start the development server:

```bash
npm start
```

## Security
- Do not commit `.env` files, database credentials, JWT secrets or email credentials.
- Use strong, unique secrets outside development.
- Validate and authorise requests on the server; never rely on frontend checks alone.

## Notes
The package manifest defines `index.js` as the application entry point. API routes, endpoint details, required environment variables and deployment instructions should be documented from the current source code as the backend evolves.
