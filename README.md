# 🌱 ഭoomify – We reward your sustainable choices

A gamified campus sustainability platform that rewards students for eco-friendly waste management through a points-based credit system.


Overview
ഭoomify is a single-page web application designed for college campuses. It incentivizes students to participate in waste collection and recycling activities by earning Green Credit Points, which can be redeemed for rewards in an in-app shop. Faculty members manage the platform — registering waste, assigning points, and overseeing students — while students track their contributions, climb the leaderboard, and redeem rewards.

Features
For Students

Dashboard – View green credit points, waste submitted, and rank on the leaderboard.
Leaderboard – Campus-wide and department-wise rankings to foster healthy competition.
Rewards Shop – Redeem earned points for vouchers, merchandise, and other campus rewards.
Activity History – Track past waste submissions and point transactions.
Profile – View personal stats including total waste submitted and credits earned.

For Faculty / Admin

Student Management – Add, edit, search, and remove student records.
Waste Assignment – Log waste submissions and assign green credit points to students.
Shop Management – Add and remove reward items from the campus shop.
Department Report – View waste contribution breakdown by department.
Data Reset – Reset all student data back to default values.

General

Dual Login System – Separate login flows for students and faculty.
Landing Page – Public-facing page with platform overview and how-it-works section.
Toast Notifications – Real-time feedback for all user actions.
Persistent Storage – Student data is saved using localStorage across sessions.


Tech Stack
LayerTechnologyMarkupHTML5StylingVanilla CSS (CSS Variables, Flexbox, Grid)LogicVanilla JavaScript (ES6+)StorageBrowser localStorageFontsGoogle Fonts – Plus Jakarta Sans, DM Sans, Montserrat
No external frameworks, build tools, or backend required. Fully self-contained in a single index.html file.

Getting Started
Prerequisites

Any modern web browser (Chrome, Firefox, Edge, Safari)
No installations or dependencies needed

Running the App

Clone or download this repository.
Open index.html directly in your browser.

bash# Optional: serve with a local server
npx serve .
# or
python -m http.server 8000

Navigate to http://localhost:8000 (if using a local server) or open the file directly.


Demo Credentials
RoleIDPasswordStudentAny student ID (e.g. B25CS001)passFacultyFAC001admin

Project Structure
index.html          # Entire application (HTML + CSS + JS in one file)
README.md           # This file
Key Screens (all rendered in a single HTML file)

#landing – Public landing page
#login-screen – Login for students and faculty
#student-dashboard – Student portal
#faculty-dashboard – Faculty admin panel


How It Works

Submit Waste – Students bring recyclable/organic waste to a campus collection point.
Faculty Logs It – Faculty logs the weight and assigns green credit points via the admin panel.
Points Awarded – The student's credit balance updates automatically.
Redeem Rewards – Students browse the shop and redeem points for real-world rewards.
Compete – Students see their rank on the leaderboard and aim for the top.


Color Palette
VariableHexUsage--green-deep#1a3a2aPrimary dark background--green-mid#2d6a4fButtons, active states--green-bright#40916cAccents, gradients--green-light#74c69dHighlights, stats--accent#f4a261Secondary accent (orange)--cream#fefae0Page background

Data & Storage
All application data is stored in the browser's localStorage under the key ഭoomify_students_v2. This means:

Data persists across page refreshes in the same browser.
Data does not sync across devices or browsers.
Clearing browser data will reset the application.

Faculty can also manually reset all student data to default values from the admin panel.

License
This project is intended for educational and demonstration purposes.

Credits
Made with 💚 for a greener campus.
© 2025 ഭoomify. All rights reserved.
