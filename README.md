# Private Chat — Real-Time Messaging Prototype

A web application prototype for creating two-person chat rooms, with a React client and an Express/WebSocket server. The repository also contains Firebase-related configuration and rules, QR scanning dependencies, and Web Push support.

## Stack

- React 19, TypeScript, Vite
- Express and `ws` WebSocket server
- Firebase client SDK and Firestore rules
- Web Push and QR scanning packages

## Run locally

```bash
npm install
```

Copy `.env.example` to `.env` and fill in the values for the integrations you intend to use. Keep private keys and service credentials out of Git. Then run:

```bash
npm run dev
```

Build the client and server with `npm run build`; start the bundled server with `npm start`. Run the TypeScript check using `npm run lint`.

## Important implementation notes

Review `server.ts`, `firestore.rules`, and the deployment configuration before exposing the app publicly. The current server keeps room/session data in process memory, so state is not durable across restarts or multiple server instances. The repository dependencies alone do not establish end-to-end encryption; do not use the app for sensitive communication without implementing and independently reviewing a suitable encryption and security model.

## Main directories

- `src/` — client application
- `public/` and `assets/` — static assets
- `server.ts` — API and WebSocket server
- `firestore.rules` — Firestore access rules
