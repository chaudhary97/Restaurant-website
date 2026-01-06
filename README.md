# Restaurant-website
A modern, reactive restaurant management system built with React, Convex, and Tailwind CSS.

Ankit's Food Center - Management System
A modern, full-stack restaurant management application designed for "Global Indian" dining. This platform handles real-time reservations, customer data, and administrative controls using a reactive architecture.

🚀 Tech Stack
Frontend: React 19 with TypeScript.

Styling: Tailwind CSS with Shadcn UI components.

Backend & Database: Convex (Reactive Document-Relational Database).

Icons & UI: Lucide React and Sonner for toast notifications.

✨ Key Features
Real-time Reservation Manager: An admin dashboard to view, confirm, or cancel bookings instantly without page refreshes.

Live Data Sync: Powered by Convex, ensuring the kitchen and front-of-house always see the same data.

Responsive Design: Fully optimized for mobile, tablet, and desktop viewing.

Type Safety: End-to-end TypeScript integration for reliable data handling.

🛠️ Getting Started
1. Prerequisites
Ensure you have Node.js installed.

2. Installation
Clone the repository and install dependencies:

Bash

npm install
3. Environment Setup
Create a .env.local file in the root directory and add your Convex deployment details:

Code snippet

CONVEX_DEPLOY_KEY=your_deploy_key_here
VITE_CONVEX_URL=your_convex_url_here
(Note: These are already configured in your local environment.)

4. Running the Project
Launch both the frontend development server and the Convex backend sync simultaneously:

Bash

npm run dev
Frontend: http://localhost:5173

Backend Console: https://dashboard.convex.dev

📁 Project Structure
/src/components: Reusable UI elements like buttons and inputs.

/src/components/admin: Contains the ReservationManager for staff.
