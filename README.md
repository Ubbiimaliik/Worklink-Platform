🔗 WorkLink: India's Socially Grounded Labour Marketplace
✨ Project Summary
WorkLink is a digital labor marketplace designed to address the challenges of trust, transparency, and social security for unorganized sector workers and consumers in India.
Our platform achieves two key objectives:
Consumer Trust: Provides consumers with access to verified, skilled workers with transparent job history and ratings.
Worker Dignity: Provides workers with a stable platform offering fair wages, digital identification, and a pathway to formalized employment.
🎯 The Problem Solved


Problem Solved

Consumers Problem
Lack of trust, inconsistent pricing, and difficulty verifying worker identity or skill quality.
WorkLink Solution
3-Step Verified Order Flow with transparent pricing and mandatory government ID verification.
Workers Problem
Exploitation, wage disputes, lack of job continuity, and exclusion from social security benefits (like ESI/PF).
WorkLink Solution
Digital Professional Profile linked to formal verification steps (Aadhaar/PAN) and performance history.

🚀 Core Features & Prototype Flow
This application is a multi-page, fully responsive front-end prototype demonstrating the core user journeys using the Blue/Gold (Deep Blue/Amber) theme for visual contrast and trust.
Key Features Demonstrated:
Multilingual Support (English, हिन्दी, ਪੰਜਾਬੀ): Ensures accessibility and inclusivity for users across multiple regions.
Verified Onboarding: Separate, simplified registration flows for Workers (focusing on ID verification/skill survey) and Consumers.
Consumer Dashboard (7ConsumerDashboard.html):
3-Step Project Order Modal: A guided process for consumers to post a job, including location (Pincode) and detailed description.
Confirmation & Acknowledgement: Implements a critical confirmation step before final submission.
Real-Time Status: Displays recent order history with simulated status updates.
Worker Dashboard (8WorkerDashboard.html):
Action-Oriented Menu: A clean, icon-driven interface for managing profile, current tasks, and viewing quick stats (Rating, Earnings).
Interactive Menu: Each icon displays relevant information upon clicking (no need for a live backend to demonstrate information flow).
Prototype Page Structure
The application flows sequentially through the following files:
File Name
Description
File Name: 11Loading.html
Initial loading screen with smooth fade-out effect.
File Name: 22Gateway.html
Role selection (Worker vs. Consumer).
File Name: 33ConsumerSign.html
Simplified consumer registration (Name, Phone, Email).
File Name: 44Worker.html
Worker Sign in via a multi step process.
File Name: 55Consumer.html
Consumer Home Portal (Post Order, View History)
Placeholder for the universal Sign In/Login page (needed to complete loop).
File Name: 66Dashboard.html
Worker Home Portal (View Stats, Manage Tasks).

🔧 Technical Stack

Component: Front-End
Technology Used: HTML5, CSS3, Vanilla JavaScript
Why We Used It: Fast prototyping and broad browser compatibility.
Component: Styling/UI
Technology Used: Tailwind CSS (via CDN), Font Awesome/Lucide Icons
Why We Used It: Rapid, consistent, and highly responsive modern design.
Component: Theming
Technology Used: Custom CSS Variables
Why We Used It: Enforced Blue/Gold high-contrast branding across all pages.
Component: Database
Technology Used: Google Firebase/Firestore (Mocked Setup)
Why We Used It: Chosen for quick setup and real-time data persistence (simulated in JS for the hackathon).

▶️ Setup and Running Locally
To run this prototype on your local machine:
Clone the repository:
git clone: (https://github.com/Ubbiimaliik/Worklink-Platform.git)


Open the project folder.
Right-click the 1Loading.html file and select "Open in Browser." (Or use the Live Server extension in VS Code).
The application will automatically start the loading sequence and navigate to the Gateway Page.
