# GigConnect – Backend API

The backend for **GigConnect**, a smart micro-task marketplace connecting clients and freelancers. It provides REST APIs for authentication, task management, applications, work submissions, payments, messaging, notifications, AI-assisted features, user profiles and administration.

## Project links

- **Backend repository:** https://github.com/raaahul2003/Gig-connect_Backend
- **Frontend repository:** https://github.com/raaahul2003/Gig-Connect

> The project owner reports that the frontend and backend are deployed, AI-assisted features are working, and Razorpay is configured in test mode. Live deployment URLs are intentionally not guessed; add the verified URLs below.

- **Frontend URL:** `ADD_VERIFIED_FRONTEND_URL`
- **Backend URL:** `ADD_VERIFIED_BACKEND_URL`

## Key features

- JWT-based authentication and role-based authorization.
- Email/password registration and login.
- Google authentication and Google registration completion.
- Email verification and password reset flows.
- Client task creation and management.
- Freelancer applications, proposals and application status.
- Active-work tracking.
- Work submission with file uploads and client review.
- Razorpay order creation and payment verification (test mode).
- User profiles, notification preferences and password changes.
- Messaging and notifications.
- AI-assisted proposal generation for freelancers.
- AI-assisted task-description generation for clients.
- Admin dashboards, user management and task moderation.
- Dispute and platform-settings management.

## Technology stack

| Area | Technology |
|---|---|
| Runtime | Node.js (package specifies Node.js 24.x) |
| Framework | Express 5 |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Token |
| Password hashing | bcryptjs |
| Google authentication | google-auth-library |
| AI integration | Google GenAI SDK |
| Payment integration | Razorpay |
| Media storage | Cloudinary |
| File uploads | Multer, multer-storage-cloudinary |
| Email integrations | Brevo, Resend |
| Configuration | dotenv |
| Cross-origin requests | cors |

## Architecture

```text
React frontend
    |
    | HTTPS / JSON requests
    | Authorization: Bearer <JWT> for protected routes
    v
Express API (src/server.js)
    |
    +-- Routes
    +-- Authentication middleware
    +-- Role authorization middleware
    +-- Controllers
    +-- Services and integrations
    +-- Mongoose models
    |
    v
MongoDB

External services:
  Google OAuth | Google GenAI | Razorpay
  Cloudinary   | Brevo / Resend
```

## Project structure

```text
server/
├── src/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── server.js
├── package.json
└── .gitignore
```

## Requirements

- Node.js 24.x (as specified in `package.json`).
- npm.
- A MongoDB database.
- Credentials for the external services used by the features you enable.

## Installation and local development

1. Clone the backend repository:

   ```bash
   git clone https://github.com/raaahul2003/Gig-connect_Backend.git
   cd Gig-connect_Backend
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the backend root. Add the variables required by the integrations you intend to run:

   ```env
   PORT=5001
   CLIENT_URL=http://localhost:5173
   SERVER_URL=http://localhost:5001

   MONGO_URI=your_mongodb_connection_string

   JWT_SECRET=replace_with_a_long_random_secret
   JWT_EXPIRES_IN=your_token_expiry

   GOOGLE_CLIENT_ID=your_google_oauth_client_id

   RAZORPAY_KEY_ID=your_razorpay_test_key_id
   RAZORPAY_KEY_SECRET=your_razorpay_test_key_secret

   GEMINI_API_KEY=your_google_genai_api_key
   OPENROUTER_API_KEY=your_openrouter_api_key

   CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret

   BREVO_API_KEY=your_brevo_api_key
   EMAIL_FROM=your_verified_sender_address
   ```

   `CLIENT_URL` is used for the CORS origin. The source configuration also reads `PORT`, `MONGO_URI` and the integration variables shown above. Confirm any optional variable requirements in the relevant service/controller before running a feature. Do not commit real values.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. The API listens on the configured port (default `5001`). Check the health endpoint:

   ```text
   GET http://localhost:5001/api/health
   ```

   A successful response indicates that the API server has started. Database connection success is handled during startup.

## Available scripts

| Command | Description |
|---|---|
| `npm start` | Start the API with Node.js |
| `npm run dev` | Start the API with nodemon |
| `npm test` | No test suite is configured in the supplied package script yet |

## Environment variables

| Variable | Purpose |
|---|---|
| `PORT` | Express server port |
| `CLIENT_URL` | Allowed frontend origin for CORS |
| `SERVER_URL` | Public/base server URL used by backend features |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | Secret used to sign/verify JWTs |
| `JWT_EXPIRES_IN` | JWT expiration configuration |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `RAZORPAY_KEY_ID` | Razorpay key ID; use test credentials for sandbox testing |
| `RAZORPAY_KEY_SECRET` | Razorpay secret; keep private |
| `GEMINI_API_KEY` | Google GenAI API key |
| `OPENROUTER_API_KEY` | OpenRouter API key |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret; keep private |
| `BREVO_API_KEY` | Brevo email API key |
| `EMAIL_FROM` | Verified sender address for email delivery |

The backend `.env` in the uploaded archive also contained these variable names. This example intentionally excludes their values. Check the source before removing variables from your deployment configuration.

## API overview

All routes are mounted under `/api`.

| Method | Endpoint | Purpose / access |
|---|---|---|
| GET | `/api/health` | API health check |
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/google` | Google login |
| POST | `/api/auth/google/complete-registration` | Complete Google registration |
| GET | `/api/auth/verify-email` | Verify email |
| POST | `/api/auth/forgot-password` | Request password reset |
| POST | `/api/auth/reset-password/:token` | Reset password |
| POST | `/api/tasks` | Create task; client role |
| GET | `/api/tasks` | Browse tasks |
| GET | `/api/tasks/my` | Client's tasks; client role |
| GET | `/api/tasks/:taskId` | Get task details |
| DELETE | `/api/tasks/:taskId` | Delete task; client role |
| POST | `/api/applications/:taskId` | Apply to task; freelancer role |
| GET | `/api/applications/my` | Freelancer's applications |
| GET | `/api/applications/client` | Applications received by client |
| PATCH | `/api/applications/:applicationId/status` | Client updates application status |
| GET | `/api/applications/active/my` | Freelancer's active work |
| GET | `/api/applications/active/client` | Client's assigned work |
| POST | `/api/submissions/:taskId` | Submit work; freelancer role |
| GET | `/api/submissions/my` | Freelancer's submissions |
| GET | `/api/submissions/client` | Client views submissions |
| PATCH | `/api/submissions/:submissionId/review` | Client reviews submission |
| GET | `/api/payments/client` | Client payment history |
| GET | `/api/payments/earnings` | Freelancer earnings |
| POST | `/api/payments/create-order` | Create Razorpay order; client role |
| POST | `/api/payments/verify` | Verify Razorpay payment; client role |
| GET | `/api/notifications` | Current user's notifications |
| GET | `/api/notifications/unread-count` | Unread notification count |
| PATCH | `/api/notifications/read-all` | Mark all notifications read |
| PATCH | `/api/notifications/:id/read` | Mark one notification read |
| GET | `/api/messages` | Current user's conversations |
| GET | `/api/messages/:applicationId` | Messages for an application |
| POST | `/api/messages/:applicationId` | Send a message |
| POST | `/api/ai/generate-proposal` | Generate proposal; freelancer role |
| POST | `/api/ai/generate-task-description` | Generate task description; client role |
| GET | `/api/users/profile` | Current user's profile |
| PUT | `/api/users/profile` | Update current user's profile |
| PUT | `/api/users/settings/notifications` | Update notification preferences |
| PUT | `/api/users/change-password` | Change password |
| GET | `/api/users/:userId/profile` | Public user profile |
| GET | `/api/users/:userId/work-history` | Freelancer work history |
| POST | `/api/users/profile/photo` | Upload profile photo |
| GET | `/api/admin/dashboard` | Admin dashboard |
| GET | `/api/admin/payments` | Admin payment listing |
| GET | `/api/admin/users` | Admin user listing |
| PATCH | `/api/admin/users/:userId/suspend` | Suspend user |
| PATCH | `/api/admin/users/:userId/reactivate` | Reactivate user |
| GET | `/api/admin/tasks` | Admin task listing |
| PATCH | `/api/admin/tasks/:taskId/hide` | Hide task |
| PATCH | `/api/admin/tasks/:taskId/restore` | Restore task |
| GET | `/api/admin/disputes` | Admin dispute listing |
| PATCH | `/api/admin/disputes/:disputeId` | Update dispute |
| GET | `/api/admin/settings` | Get platform settings |
| PUT | `/api/admin/settings` | Update platform settings |
| POST | `/api/disputes` | Create dispute |
| GET | `/api/disputes/my` | Current user's disputes |

This is an endpoint overview, not a complete API contract. Refer to the route and controller source for request body fields, response formats, validation rules and all access-control details. Some routes have additional endpoints not expanded in this summary.

## Database models

The source includes models for the main marketplace entities, including:

- User
- Task
- Application
- Submission
- Payment
- Message
- Notification
- Dispute
- Platform settings

Refer to `src/models/` for the authoritative schema definitions and relationships.

## Integrations

- **Google OAuth:** Google sign-in and registration flow.
- **Google GenAI:** AI-assisted proposal and task-description generation.
- **Razorpay:** Order creation and payment verification. The project owner reports testing in Razorpay test mode; this is not evidence of live payment processing.
- **Cloudinary:** Media/file storage integration.
- **Brevo / Resend:** Email-related dependencies. Confirm which provider is active in the deployed configuration.

## Deployment

The project owner reports that both frontend and backend are deployed. Add the verified deployment URLs at the top of this README.

For a production deployment, configure:
- MongoDB connection string.
- Strong JWT secret.
- Frontend origin in `CLIENT_URL`.
- Correct public backend URL.
- OAuth credentials and allowed origins.
- Cloudinary and email service credentials.
- Razorpay live credentials only after completing the required live-mode checks.

Do not publish credentials in source control or documentation.

## Testing

The supplied `package.json` does not currently define an automated backend test suite. Before treating the API as production-ready, add tests for:

- Registration, login and authorization.
- Client task creation and ownership.
- Duplicate freelancer applications.
- Application acceptance/rejection.
- Work submission and review.
- File-upload validation and access control.
- Payment order creation and signature verification.
- Admin-only operations.
- AI rate limiting and provider errors.

## Future improvements

- Add automated unit, integration and API tests.
- Add OpenAPI/Swagger documentation.
- Add structured logging and monitoring.
- Add rate limiting and security hardening.
- Review payment webhook/reconciliation requirements.
- Improve pagination and query performance.
- Add CI checks for linting, tests and builds.

## Security

- Never commit `.env` files, API keys, JWT secrets or database credentials.
- Rotate any credentials that have been included in shared archives or Git history.
- Use least-privilege database and cloud credentials.
- Validate uploads and restrict file access.
- Enforce authorization on the server; frontend route guards are not a security boundary.
- Use HTTPS in deployed environments.

## License

No open-source license is specified in the supplied project files. Add a license before permitting reuse or redistribution.
