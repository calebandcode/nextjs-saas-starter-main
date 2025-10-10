````markdown
# Next.js SaaS Starter Kit

## Tech Stack

This starter kit is designed to help you kickstart your SaaS application. Here's a breakdown of the tools and libraries used:

### **Turborepo**
Turborepo is a monorepo tool that simplifies managing dependencies and scripts across multiple packages. By using a monorepo structure, this setup makes it easier to organize features, share code between different packages, and add new apps (like mobile or alternate frontends) in the future.

### **Next.js**
Next.js is one of the most popular React frameworks, and it's used here for the frontend. It also serves as the backend for your API using route handlers.

### **Prisma**
Prisma is an ORM that offers type-safe database access. It enables you to define your database schema and generate TypeScript types, ensuring type safety when writing queries and managing migrations.

### **Hono**
Hono is a lightweight web server framework that helps you build the API. It runs in various environments, including serverless functions, and allows you to define routes and manage requests in a scalable way.

### **oRPC**
oRPC allows you to call backend functions from the frontend in a type-safe manner. It's based on the OpenAPI standard, offering advanced capabilities while maintaining a simple interface.

### **Tanstack Query**
This library manages server-side data fetching and state in React. It simplifies handling API requests, caching, and synchronizing server state with your UI.

### **better-auth**
Better-auth is an authentication library that gives you full control over the authentication process. It's customizable and integrates seamlessly with various providers, so you aren’t locked into a single solution.

### **Tailwind CSS**
Tailwind CSS is a utility-first CSS framework that helps you build custom designs without writing traditional CSS. It makes the styling of the frontend flexible and consistent.

### **Radix UI**
Radix UI offers a collection of accessible UI components that make it easier to create complex and composable user interfaces. It’s also compatible with shadcn/ui, allowing you to generate pre-designed components with a single command.

### **Content Collections**
Content Collections is a markdown-based CMS used for managing structured content in your codebase. It allows easy management of content like blog posts, documentation, and legal pages using MDX.

## Setup

This guide will walk you through setting up the project, including how to clone it, install dependencies, configure your database, and run the local development server.

### Prerequisites

Before setting up the project, ensure you have the following installed:

- **Node.js** (v20 or higher)
- **Git**
- **pnpm**
- **VSCode** (recommended, or any other code editor)

### Project Setup

1. **Create a Database**
   This project uses Prisma as the ORM, so it supports multiple databases like PostgreSQL, MySQL, and MongoDB. Make sure to create a new database and have the connection string ready.

   Example connection string for PostgreSQL:
   ```text
   postgresql://user:password@host:port/database
````

Recommended database providers: Supabase, PlanetScale, or Neon.

2. **Initialize the Project**
   Run the following command to initialize the project (replace `my-awesome-project` with your project name):

   ```bash
   npx create-next-saas my-awesome-project
   ```

   This will clone the starter kit, install dependencies, and configure the database.

### Manual Setup

If you encounter any issues with the setup, follow these steps:

1. **Clone the Repository**

   ```bash
   git clone https://github.com/calebandcode/nextjs-saas-starter.git
   ```

2. **Install Dependencies**
   Make sure you have `pnpm` installed:

   ```bash
   pnpm install
   ```

3. **Set up Environment Variables**
   Copy `.env.local.example` to `.env.local` and set up your `DATABASE_URL` and other variables:

   ```env
   DATABASE_URL="YOUR_DATABASE_CONNECTION_STRING"
   ```

4. **Configure the Database**
   Modify the database provider in `packages/database/prisma/schema.prisma`:

   ```js
   datasource db {
     provider = "mysql" // or "mongodb"
   }
   ```

5. **Configure Authentication**
   Adjust the authentication settings in `packages/auth/auth.ts` if needed.

6. **Set up the Mail Provider**
   Choose and configure your email provider for transactional emails (like login magic links) in `packages/mail/src/providers/index.ts`.

7. **Set up the Payment Provider**
   Configure the payment provider you intend to use, such as Stripe or LemonSqueezy, in `packages/payments/provider/index.ts`.

8. **Push and Generate Database Schema**
   Push the database schema to your database:

   ```bash
   pnpm --filter database push
   pnpm --filter database generate
   ```

9. **Set up Git Remotes**
   Set the repository’s upstream for future updates:

   ```bash
   rm -rf .git
   git init
   git remote add upstream https://github.com/calebandcode/nextjs-saas-starter.git
   git add .
   git commit -m "Initial commit"
   ```

10. **Set up Storage Provider (Optional)**
    If you plan to allow file uploads (such as images), configure a compatible storage provider (e.g., AWS S3, DigitalOcean Spaces, Supabase Storage).

### Local Development

Once the setup is complete, you can start the development server:

```bash
pnpm dev
```

Visit `http://localhost:3000` to see your app running locally.

### Create Admin User

To create an admin user, run the following CLI script:

```bash
pnpm --filter scripts create:user
```

Provide the email, name, and select "Admin" as the role. You’ll be given an automatically generated password for login.
