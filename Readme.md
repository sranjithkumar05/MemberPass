# MemberPass — AI-Powered Membership Management

MemberPass is a full-stack membership management platform for wellness centres that streamlines membership payments, digital QR check-ins, attendance limits, membership pauses, and AI-assisted member support.

**Live link:** https://member-pass-psi.vercel.app/

**Backend API:** https://memberpass-gdur.onrender.com  
**GitHub repository:** https://github.com/sranjithkumar05/MemberPass

## Recordings

- **Final project demo:** https://drive.google.com/file/d/1-WVR4VglwpQonQJDF3HGC86lxNxquUZt/view?usp=sharing
- **Project overview:** https://drive.google.com/file/d/1kD_DCgDPR4J2bNUgRUM0zv5mxd_lEv0/view?usp=sharing
- **AI Assistant demo:** https://drive.google.com/file/d/1jRWnra7mDqcQVUyQKUA1XvM04d2AKuk5/view?usp=sharing

## Test logins

These are demonstration accounts. All listed accounts use the password `MemberPass@123`.

| Role / Account | Email | Password |
|---|---|---|
| Member — Basic | `arun1@example.com` | `MemberPass@123` |
| Member — Standard | `priya2@example.com` | `MemberPass@123` |
| Member — Premium | `karthik3@example.com` | `MemberPass@123` |
| Member — Paused | `janani20@example.com` | `MemberPass@123` |
| Staff | `m2.staff@example.com` | `MemberPass@123` |

## What it does

1. **Membership plans and payments:** Members can select a plan and complete checkout using Razorpay test-mode payment integration with backend verification.
2. **Digital QR passes and check-in:** Members use digital QR passes, which staff can scan or validate using pass-code lookup.
3. **Attendance and class-limit enforcement:** Membership class limits are enforced, with duplicate same-day attendance prevention and safeguards for concurrent check-ins.
4. **Membership pause and lifecycle management:** Members can pause a membership for eligible periods, with expiry extension and lifecycle handling.
5. **AI-assisted member support:** The assistant provides contextual membership information, while staff can use AI-generated absentee follow-up drafts for review.

## The AI feature

- **What it does:** MemberPass's AI assistant provides contextual membership assistance, such as membership status, remaining classes, plan information, renewal-related guidance, and studio-policy answers. Staff can also generate absentee follow-up drafts for review.
- **Which free model it uses:** The project includes a custom `MemberPassGPT` model architecture using a GRU with a hidden dimension of 256. The exact externally hosted model/service and its production availability have not been independently confirmed, so this README does not claim a specific third-party free model is deployed.
- **What happens if the AI service is not available:** The backend uses a deterministic contextual fallback to provide supported information using application data and rules, rather than relying on the external AI service. Staff follow-up drafts are not automatically sent.

## My stack

| Part | Technology | Why |
|---|---|---|
| Frontend | React, Vite | Component-based UI and fast development/build workflow. |
| Styling | CSS | Custom responsive interface and styling. |
| Backend | Node.js, Express | REST API and application/business logic. |
| Database | MongoDB, Mongoose | Persistent membership, user, payment, and attendance data. |
| Authentication | JWT, bcrypt | Token-based authentication and password hashing. |
| Payments | Razorpay | Test-mode checkout and payment verification flow. |
| QR check-in | QR generation/scanning libraries | Digital passes and browser-based staff scanning. |
| Email | Nodemailer / SMTP | Email notifications and reminders. |
| AI | Custom `MemberPassGPT` GRU architecture (256 hidden dimension), plus contextual deterministic fallback | AI architecture experimentation and resilient contextual assistance. |
| Hosting | Vercel, Render | Frontend and backend deployment. |
| Development AI tools | Google Antigravity and AI coding assistance | Development support, debugging, review and implementation assistance. |

## Main design choices

- **Payment verification:** Payment verification is handled server-side, including Razorpay signature validation and webhook event handling. Duplicate webhook events are handled to avoid repeated processing.
- **Attendance safety:** Check-in handling includes duplicate same-day prevention, class-limit enforcement and safeguards against concurrent updates.
- **Membership pause rules:** Pause duration is limited to the supported range and annual eligibility rules, with expiry-date extension.
- **AI fallback:** The application has a contextual fallback path so membership-related responses can still be provided when the external AI endpoint is unavailable.
- **Security:** Authentication, role-based access controls, password hashing, request protections and rate limiting are implemented in the backend.
- **Data model:** The application uses MongoDB/Mongoose models for users, plans, memberships, payments, attendance, and related records.

## How to run it on your computer

### Prerequisites

- Node.js and npm
- MongoDB (local instance or MongoDB Atlas)
- Git

### Commands

```bash
git clone https://github.com/sranjithkumar05/MemberPass.git
cd MemberPass

# Backend
cd backend
npm install
npm run dev

# In a separate terminal, from the repository root:
cd frontend
npm install
npm run dev
```
env

PORT=5000
MONGO_URI=mongodb+srv://santhisidhu2303_db_user:1234@cluster0.brnu1qg.mongodb.net/
JWT_SECRET=replace_with_a_long_random_secret
NODE_ENV=development

RAZORPAY_KEY_ID=rzp_test_TzHrcNgrnxRfSr
RAZORPAY_KEY_SECRET=0b21dzvqnAp76UqOXxbWwsai
FRONTEND_URL=https://member-pass-psi.vercel.app/

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=sranjithkumar1416@gmail.com
SMTP_PASS=ktdk rohq juoi apho
EMAIL_FROM=MemberPass Test <sranjithkumar1416@gmail.com>
REMINDER_TEST_EMAIL=sranjithkumar1416@gmail.com

RAZORPAY_WEBHOOK_SECRET=MemberPass_Webhook_Test_2026_Secure_9xK7pL2mQ8vR

### Settings needed

Configure the required environment variables in the backend `.env` file and frontend environment file. Do not commit credentials or secrets.

**Backend settings:**
- `PORT`
- `MONGO_URI`
- `JWT_SECRET`
- `NODE_ENV`
- `FRONTEND_URL`
- `RAZORPAY_KEY_ID`
- `RAZORPAY_KEY_SECRET`
- `RAZORPAY_WEBHOOK_SECRET`
- SMTP configuration variables
- `AI_SERVICE_URL` (optional)

**Frontend setting:**
- `VITE_API_URL`

## How to run the tests

From the project root, run:

```bash
node backend/scripts/test-razorpay-suite.js
node backend/scripts/test-qr-classlimit-suite.js
```

The reported project verification also includes an audit test suite (19 checks). The previously reported test totals were **74 checks passing** across the payment/webhook, QR/class-limit, and audit suites.

To verify the frontend production build:

```bash
cd frontend
npm run build
```

## Made-up data

The demo accounts and sample membership information are demonstration data. The listed `example.com` accounts are fictional test identities, not real customer accounts. No real customer payment details are included in the demo credentials.

## What works

- **Fully working:**
  - Responsive frontend experience.
  - Member and staff authentication with role-based access.
  - Digital membership passes and QR check-in flow.
  - Staff QR scanner and pass-code lookup.
  - Class-limit enforcement and same-day duplicate attendance prevention.
  - Razorpay test checkout and backend payment verification.
  - Webhook verification and duplicate-event safeguards.
  - Membership pause rules and expiry extension.
  - Membership lifecycle handling and reminder workflow implementation.
  - AI-assisted contextual response with deterministic fallback.
  - Staff absentee follow-up drafts for review.
  - Reported automated verification: 74 checks passed.
  - User testing: 10 real testers reported positive feedback.
  - Lighthouse mobile results: Performance 88, Accessibility 97, Best Practices 100, SEO 100.

- **Partly done:**
  - The external AI service's deployment/production status has not been independently confirmed; the fallback is available.
  - End-to-end reminder delivery in the actual reminder window has not been fully verified.

- **Skipped:**
  - SMS gateway integration.
  - Physical turnstile/RFID hardware integration.

## What I would do differently with more time

- Deploy and verify the external AI service end-to-end, and document its exact model and hosting details.
- Complete end-to-end testing of scheduled email reminders.
- Add more analytics and reporting for staff.
- Improve automated tests and add broader end-to-end testing across deployed environments.
- Explore integrations such as mobile wallet passes and hardware check-in systems.
