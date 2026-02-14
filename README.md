📌 Bookmark App – Next.js + Supabase
🚀 Project Overview

This is a full-stack Bookmark Management application built using Next.js and Supabase.
The application allows users to securely store, manage, and organize bookmarks in a structured way.

The project demonstrates authentication, database integration, environment configuration, and deployment using modern web technologies.

🛠 Tech Stack

Frontend: Next.js (App Router)

Backend / Database: Supabase

Authentication: Supabase Auth

Deployment: Vercel

Language: TypeScript / JavaScript

✨ Features

User authentication (Sign Up / Login)

Secure bookmark storage

Dashboard page

Supabase database integration

Environment variable configuration

Production deployment ready

⚙️ Environment Variables

The following environment variables are required:

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=


These values can be found in:

Supabase Dashboard → Settings → API

🚀 Installation & Setup

Clone the repository

git clone <your-repo-url>


Install dependencies

npm install


Add environment variables in .env.local

NEXT_PUBLIC_SUPABASE_URL=your_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key


Run locally

npm run dev

🚀 Deployment

The project is deployed on Vercel.

Environment variables were configured inside:

Vercel → Project Settings → Environment Variables

🧠 Challenges Faced & Solutions
1️⃣ Supabase URL Error During Build

Problem:
While deploying, the build failed with:

Error: supabaseUrl is required


Cause:
The required environment variables were not properly configured in Vercel.

Solution:

Added:

NEXT_PUBLIC_SUPABASE_URL

NEXT_PUBLIC_SUPABASE_ANON_KEY

Ensured variable names exactly matched the code

Redeployed the application

2️⃣ Environment Variable Mismatch

Problem:
Deployment failed even after adding variables.

Cause:
Variable names did not match those used inside createClient().

Solution:
Updated environment variable names to match:

process.env.NEXT_PUBLIC_SUPABASE_URL
process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY

📚 What I Learned

Proper environment variable management in production

Debugging Next.js build errors

Integrating Supabase with Next.js

Deployment best practices

Handling runtime configuration issues

📌 Future Improvements

Add bookmark categories

Add search functionality

Improve UI design

Add user-specific bookmark filtering

👨‍💻 Author

Rohith Itikyala
