# Food Tracker App (AI-Powered Nutrition & Meal Analyzer)

An AI-powered nutrition tracking web application built with **Next.js (App Router)**, **React**, and **TypeScript** that analyzes food images to estimate total calories, macronutrients (Protein, Carbs, Fat), and item-level nutritional breakdowns.

- **Live Demo:** [food-tracker-app-ten.vercel.app](https://food-tracker-app-ten.vercel.app)
- **Repository:** [github.com/Rakin-afk/food-tracker-app](https://github.com/Rakin-afk/food-tracker-app)

---

## System Architecture

```text
[User / Browser UI]
   │  (Upload / Scan Food Image, View Progress & Item Breakdown)
   ▼
[Next.js App Router & React UI]  ──(Tailwind CSS & TypeScript)
   │
   ▼
[Next.js API Routes (Server-Side)]
   ├──▶ [Round-Robin / Routing Logic & Key/Endpoint Management]
   ├──▶ [Redis (State / Caching / Progress Tracking)]
   └──▶ [Gemini API (Multimodal Food & Nutrition Estimation)]
Key Features
Meal Image Analysis: Upload or capture a food photo to identify dishes/components and generate a meal summary.

Calorie & Macro Tracking: Displays total calories against a daily target with a visual progress bar alongside Protein, Carbs, and Fat totals.

Detected Item Breakdown: Lists individual food items detected in the meal with estimated weight/portion details, descriptions, macros, and calories.

Server-Side API Handling & Caching: Uses Next.js server routes, key/endpoint rotation/balancing logic, and Redis for smoother state/performance.

Responsive UI: Styled with Tailwind CSS and TypeScript for mobile and desktop viewports.

Tech Stack
Framework & UI: Next.js (App Router), React, TypeScript, Tailwind CSS

AI / Vision: Gemini API (food recognition & nutritional estimation)

Backend & State: Next.js API Routes, Redis

Infrastructure & Tooling: Vercel, Git & GitHub (plus Cloudflare Tunnel / load-balancing setup where applicable)

Project Structure
Plaintext
food-tracker-app/
├── app/                  # Next.js App Router pages, layouts, and API routes
├── public/               # Static assets
├── AGENTS.md             # AI/agent guidance notes
├── CLAUDE.md             # Claude/assistant project context
├── next.config.ts        # Next.js configuration
├── tsconfig.json         # TypeScript compiler configuration
├── package.json          # Project scripts and dependencies
└── README.md             # Project documentation
Getting Started (Local Setup)
1. Clone the repository
Bash
git clone [https://github.com/Rakin-afk/food-tracker-app.git](https://github.com/Rakin-afk/food-tracker-app.git)
cd food-tracker-app
2. Install dependencies
Bash
npm install
3. Configure environment variables
Create a .env.local file in the project root (do not commit secrets to Git):

Code snippet
GEMINI_API_KEY=your_gemini_api_key_here
# Add any Redis, load-balancer, or tunnel environment variables used by your app
4. Run the development server
Bash
npm run dev
Open http://localhost:3000 in your browser to view the application.

Notes & Limitations
Nutritional values, portion weights, and food item identifications generated from images are AI estimates and may vary depending on lighting, occlusion, ingredients, and cooking methods.

Review your environment variable names in .env.local to match the exact keys referenced inside app/ and next.config.ts.
