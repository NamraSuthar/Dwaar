# Dwaar

Dwaar is a small OAuth 2.0 / OpenID Connect identity-server project built to explore how client registration, user sign-in, authorization codes, and token issuance fit together.

**Stack:** TypeScript, Express, PostgreSQL, Drizzle ORM, bcrypt, and RS256-signed JWTs.

## Request flow

`Express middleware -> controllers -> services (where used) -> Drizzle ORM -> PostgreSQL`

Middleware handles shared request concerns such as rate limiting and admin-key checks. Controllers handle HTTP and authentication flows; some use service helpers, while others query the database through Drizzle directly.

## Endpoints

| Path | Purpose |
| --- | --- |
| `/.well-known/openid-configuration` | OIDC provider metadata |
| `/.well-known/jwks.json` | Public signing key |
| `/o/authenticate` | Sign-in page for a registered client |
| `/o/token` | Exchange an authorization code or refresh token |
| `/o/userinfo` | Return user claims for a bearer token |
| `/clients` | Admin-protected client registration and management |
| `/signup` | Registration page |

## Run locally

Requirements: Node.js and a Neon PostgreSQL database.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env` and set a private `ADMIN_API_KEY`:

   ```powershell
   Copy-Item .env.example .env
   ```

   Set `DATABASE_URL` to your Neon connection string. The application uses Neon's HTTP driver; the included Docker Compose database is not used by the app or seed script.

3. Generate local RSA keys in `cert/`:

   ```bash
   node -e "const c=require('node:crypto'),f=require('node:fs');const k=c.generateKeyPairSync('rsa',{modulusLength:2048,privateKeyEncoding:{type:'pkcs8',format:'pem'},publicKeyEncoding:{type:'spki',format:'pem'}});f.writeFileSync('cert/private-key.pem',k.privateKey);f.writeFileSync('cert/public-key.pub',k.publicKey)"
   ```

4. Apply migrations, seed the example client, and start the server:

   ```bash
   npm run db:migrate
   npm run seed:client
   npm run dev
   ```

The seed script creates client `test-case` with demo secret `top-secret-only` and redirect URI `https://localhost:3000/callback`. It is for local development only.

## Scripts

`npm run build` compiles the project; `npm start` runs the compiled server. Database scripts are `db:generate`, `db:migrate`, and `db:studio`.

This project demonstrates selected OAuth/OIDC flows; it is not a certified or production-ready identity provider.
