# AI Website Builder

An AI-powered web application that enables users to generate websites through AI. The platform combines modern frontend technologies with a scalable backend to provide an efficient website creation experience.

## Live Application

- **Live Website:** https://ai-website-builder-zeta-snowy.vercel.app
- **Backend API:** https://ai-website-builder-pv3q.onrender.com

## Overview

AI Website Builder is a full-stack web application designed to simplify website development using artificial intelligence. Users can generate website projects, preview their work, and manage their projects through an interactive interface.

The application integrates AI capabilities with a modern web development stack, authentication, database management, and payment processing.

## Key Features

- **AI Website Generation:** Generate website code using AI integration.
- **User Authentication:** Secure authentication using Better Auth.
- **Project Management:** Create and manage website projects.
- **Live Preview:** Preview generated website projects.
- **Project Publishing:** Publish projects for public access.
- **Payment Integration:** Stripe integration for payment processing.
- **Database Management:** PostgreSQL database with Prisma ORM.
- **API Integration:** Backend APIs for frontend communication.

## Technology Stack

### Frontend
- React.js
- TypeScript
- Tailwind CSS
- Vite

### Backend
- Node.js
- Express.js
- TypeScript
- Prisma ORM

### Database
- PostgreSQL
- Neon Database

### Authentication & Payments
- Better Auth
- Stripe

### AI Integration
- OpenRouter API
- Particle-1 (Free Model)

### Deployment
- Vercel (Frontend)
- Render (Backend)
- Neon (Database)

## Project Structure

```text
AI-Website-Builder/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── prisma/
│   ├── server.ts
│   └── package.json
│
├── README.md
└── .gitignore
```

## Getting Started

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/amanmavi707-arch/AI-Website-Builder.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Website-Builder
```

### 3. Install Dependencies

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `server` directory.

```env
TRUSTED_ORIGIN=http://localhost:5173
DATABASE_URL=your_neon_database_url
BETTER_AUTH_SECRET=your_auth_secret
BETTER_AUTH_URL=http://localhost:3000
NODE_ENV=development
AI_API_KEY=your_openrouter_api_key
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
```

Create a `.env` file inside the `client` directory.

```env
VITE_BASEURL=http://localhost:3000
```

**Important:** Replace placeholder values with your actual credentials. Never upload `.env` files or expose API keys in a public repository.

### 5. Run the Application

Start the backend server:

```bash
cd server
npm run server
```

Start the frontend in a separate terminal:

```bash
cd client
npm run dev
```

The application will be available at:

`http://localhost:5173`

## Deployment

The application is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Database | Neon PostgreSQL |

## Future Improvements

- Enhanced AI-generated website customization.
- Additional website templates.
- Improved code generation capabilities.
- More deployment and publishing options.

## Author

**Aman Kumar**

- GitHub: https://github.com/amanmavi707-arch
- LinkedIn: https://www.linkedin.com/in/aman-kumar-2ab41838b/

---

If you find this project interesting, feel free to explore the repository.

**Contributions and suggestions are welcome.**