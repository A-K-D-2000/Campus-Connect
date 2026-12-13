# Campus Connect

A MERN web app that brings campus process information, announcements and student discussion into one place. It is built for Medi-Caps University students as a final-year learning project.

**Live demo:** https://campus-connect-lilac-alpha.vercel.app/

> The server runs on Render's free tier and sleeps when idle, so the first request may be slow.

## Features

- **FAQ Navigator:** administrative processes with full-text, typo-tolerant search using MongoDB Atlas Search, with image and PDF attachments
- **Announcements:** a categorised feed with image and PDF attachments
- **Discussion Board:** flaired posts with image attachments, upvotes on posts and comments, typo-tolerant search, sorting and single-level replies with @mentions
- **Real-time notifications:** comments, replies and mentions delivered through Socket.io, with persistent notification history, unread counts, mark-as-read and dismissal options
- **Accounts:** sign-up limited to `@medicaps.ac.in` emails, email verification and resend, verified backup email, password recovery, password change and self-service account deletion for non-admin users
- **My Activity:** view your own posts, comments and replies, along with FAQs and announcements for Authority and Admin users
- **Admin page:** list, search and filter users, and manage their roles
- **Content moderation:** server-side profanity filtering for usernames, posts and comments, with content removal by its owner or an Admin
- **Six colour themes:** four light and two dark themes, with a responsive, phone-friendly layout

Anyone can read. Taking part needs a verified account. Posts and comments display usernames rather than real names.

When an account is deleted, its posts and comments remain visible under the label "Deleted user". The same college email cannot be used to register again for 24 hours.

## Roles

| Role | Can do |
| --- | --- |
| Visitor | Read FAQs, announcements and discussions |
| Student | Post, comment, reply, upvote, receive notifications and manage their own account and activity |
| Authority | All Student permissions, plus publish, edit and delete their own FAQs and announcements |
| Admin | All Authority permissions, plus manage all FAQs and announcements, remove any post or comment, and manage user roles |

Role-based access is enforced on the server. User roles are retrieved from the database on protected API requests, so role changes take effect without requiring a new login.

Admin users cannot change their own role or delete their own account through the application.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React, React Router, Axios, Vite |
| Backend | Node.js, Express |
| Database | MongoDB Atlas, Mongoose, Atlas Search |
| Real-time | Socket.io |
| Authentication | JWT, bcryptjs |
| File handling | Multer, Cloudinary |
| Email delivery | Nodemailer (Gmail SMTP), Brevo |
| Content moderation | bad-words |
| Hosting | Vercel (client), Render (server) |

## Project structure

```
Campus-Connect/
├── client/               React frontend
│   └── src/
│       ├── components/
│       ├── context/      Auth and notification state
│       └── pages/
├── server/               Express API and Socket.io
│   ├── config/
│   ├── controllers/
│   ├── middleware/       Auth, roles, uploads
│   ├── models/
│   ├── routes/
│   └── utils/
├── API.md                Full API reference
└── README.md
```

## Running locally

### Prerequisites

- Node.js 20.19+ or 22.12+
- A MongoDB Atlas cluster
- A Cloudinary account
- A Gmail account with an app password, or a Brevo account for email delivery

### 1. Clone and install

```bash
git clone https://github.com/A-K-D-2000/Campus-Connect.git
cd Campus-Connect

cd server
npm install

cd ../client
npm install
```

### 2. Environment variables

Create `server/.env`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
CLIENT_URL=http://localhost:5173

EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional: use Brevo instead of Gmail SMTP
# BREVO_API_KEY=your_brevo_key
```

When `BREVO_API_KEY` is configured, the server uses Brevo's HTTP API for email delivery. Otherwise, it uses Nodemailer with Gmail SMTP.

`EMAIL_PASS` is not required when using Brevo, but `EMAIL_USER` must be a verified sender in Brevo.

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000
```

Configure MongoDB Atlas Network Access to allow connections from the machine running the backend.

Never commit `.env` files or expose API keys, database credentials or JWT secrets.

### 3. Atlas Search indexes

Create two Atlas Search indexes in MongoDB Atlas.

On the `faqs` collection, create an index named `faq_search`:

```json
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": { "type": "string" },
      "description": { "type": "string" }
    }
  }
}
```

On the `posts` collection, create an index named `post_search` using the configuration in `server/atlas-search-index-posts.json`.

Both FAQ and discussion searches use Atlas Search for full-text, typo-tolerant matching, with regex-based search as a fallback when an Atlas Search query fails.

### 4. Start

From the project root, run the backend in one terminal:

```bash
cd server
npm run dev
```

In a second terminal, run the frontend:

```bash
cd client
npm run dev
```

Open http://localhost:5173.

### 5. Create the first admin

Sign up using a valid `@medicaps.ac.in` email address and verify your email.

In MongoDB Atlas, find your user document in the `users` collection and set its `role` field to `admin`.

Other users' roles can then be managed from the Admin page.

## Deployment

| Part | Platform | Root directory | Settings |
| --- | --- | --- | --- |
| Server | Render | `server` | Build command: `npm install`, start command: `npm start`, configure server environment variables |
| Client | Vercel | `client` | Build command: `npm run build`, output directory: `dist`, configure `VITE_API_URL` |

Set `CLIENT_URL` on Render to the deployed Vercel address.

Set `VITE_API_URL` on Vercel to the deployed Render server URL.

Production email uses Brevo because Render's free tier blocks SMTP ports. Configure `BREVO_API_KEY` and ensure `EMAIL_USER` is a verified sender in Brevo.

## API

See [API.md](API.md) for all endpoints, request parameters, access rules, upload requirements and the Socket.io notification event.

Protected API requests require a JWT in the Authorization header:

```http
Authorization: Bearer <token>
```

## Upload limits

| Where | Types | Limit |
| --- | --- | --- |
| Posts | JPG, PNG, WEBP, GIF | 4 files, 5 MB each |
| FAQs and announcements | JPG, PNG, WEBP, GIF, PDF | 5 files, 5 MB each |

Uploaded files are validated on the server using file type and file signature checks before being uploaded to Cloudinary. Only the resulting URLs are stored in MongoDB.

## Known limitations

- Uploaded files are not automatically removed from Cloudinary when their associated content is deleted.
- Attachments cannot be edited after publishing.
- Published discussion posts and comments can be deleted but not edited.
- Replies are limited to a single nesting level, with a maximum of 200 replies per top-level comment.
- Emails sent using a Gmail sender address may land in spam.
- Render's free-tier hosting can introduce cold-start delays after periods of inactivity.

## Author

Amita Kumari

B.Tech Computer Science and Engineering

Medicaps University, Indore
