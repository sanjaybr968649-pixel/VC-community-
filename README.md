# VC Community

Private friends messaging app starter.

## Backend features included in source
- Account requests with username and password
- Passwords hashed using bcrypt
- New accounts wait for administrator approval before login
- Admin can approve pending accounts inside the app UI
- Approved users can send direct one-to-one messages to another approved username
- SQLite storage for accounts and messages

## Important setup
GitHub Pages cannot run the Node backend. This app is not live or ready for real users until the backend is deployed to a trusted Node hosting service with HTTPS and persistent database storage. The current messaging backend stores message text on its server and does not provide end-to-end encryption. Do not use it for sensitive conversations until reviewed and upgraded.

To run locally: install Node.js 20+, run npm install, set ADMIN_USERNAME and a strong ADMIN_PASSWORD environment variable, then run npm start and open http://localhost:3000.

Never commit admin credentials, database files, or secrets. App name: VC Community.
