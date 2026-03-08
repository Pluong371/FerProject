Auth export (Login + Register)

Files in this folder:
- Login.js  => login component (uses fetch to GET accounts and sets localStorage "accounts")
- Register.js => register component (validates, stores new account to localStorage and tries POST to backend)
- style.css => minimal styles used by the two components

Required libraries (install in your target project):
- react, react-dom
- react-router-dom (for Link, useNavigate, and routing)
- react-bootstrap and bootstrap (components like Form, Row, Col are used)

Optional (used in original project but not required for basic auth):
- react-toastify (for toasts)
- @mui/material and @mui/icons-material (icons)
- @fortawesome/react-fontawesome and @fortawesome/free-solid-svg-icons (icons)

Backend / localStorage notes:
- Components expect an API at http://localhost:9999/accounts (GET, POST, PUT). If you don't have a backend, the components will still store accounts in localStorage.
- On successful login, Login.js stores the logged-in account into localStorage under the key "accounts" as an array with one object: localStorage.setItem("accounts", JSON.stringify([accountData]))
- The code deliberately avoids storing the password in localStorage when logging in (Login.js strips the password before saving). Register still stores password when creating accounts (this mirrors the original simple app approach).

Quick setup (PowerShell):
# 1) Install required packages (example with npm)
npm install react-router-dom react-bootstrap bootstrap

# 2) If you want a quick backend using json-server:
# create a file db.json with { "accounts": [] }
# then run:
npx json-server --watch db.json --port 9999

# 3) In your project entry (e.g., index.js) import bootstrap CSS:
# import 'bootstrap/dist/css/bootstrap.min.css';

Customization:
- Update endpoints in Login.js / Register.js if your API base URL is different.
- If you prefer not to use react-bootstrap, replace Form/Row/Col usage with plain HTML and CSS.

Security note:
- This example stores passwords in plaintext for demonstration (same as the source project). For production, NEVER store plaintext passwords on client or a mock JSON server. Use a proper backend with hashing and secure auth flow (JWT/session).