# Prisma PostgreSQL Project

This project is built using **Node.js**, **Prisma ORM**, and **PostgreSQL**.  
It provides a simple and scalable backend setup for working with a PostgreSQL database using Prisma.

## Tech Stack

- Node.js
- Prisma ORM
- PostgreSQL
- JavaScript / TypeScript

## Prerequisites

Make sure you have installed:

- Node.js
- PostgreSQL
- npm or yarn

## Installation

Clone the repository:

```bash
git clone https://github.com/hash1000/prisma_nodejs.git
cd prisma_nodejs
Install dependencies:
npm install
Environment Variables

Create a .env file in the root directory and add your PostgreSQL database URL:

DATABASE_URL="postgresql://USERNAME:PASSWORD@localhost:5432/DATABASE_NAME?schema=public"

Example:

DATABASE_URL="postgresql://postgres:1234@localhost:5432/prisma_db?schema=public"
Prisma Setup

Initialize Prisma:

npx prisma init

Run migration:

npx prisma migrate dev --name init

Generate Prisma Client:

npx prisma generate
Useful Prisma Commands

Run migrations:

npx prisma migrate dev

Open Prisma Studio:

npx prisma studio

Generate Prisma Client again:

npx prisma generate

Reset database:

npx prisma migrate reset
Project Structure
prisma_nodejs/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── node_modules/
├── .env
├── package.json
├── package-lock.json
└── README.md
Example Prisma Model
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
}
Running the Project

If you are using Node.js:

npm run dev

or

npm start
Features

PostgreSQL database integration

Prisma ORM setup

Easy migrations

Prisma Studio support

Clean and scalable project structure

Author

Hashir

License

This project is licensed under the MIT License.


If you want, I can make this more professional with:
**API setup, folder structure, scripts, and Prisma commands for interview/project use**.
