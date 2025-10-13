Smart Quizzer – AI-Enabled Adaptive Quiz Platform

Smart Quizzer is a Django-based application combining quiz functionality, AI question generation, adaptive progression, analytics, and gamification to provide a dynamic learning experience.

Features
AI & Question Generation

Hybrid Question Generation: Extracts questions from uploaded PDFs using pattern matching, and also generates new questions using AI, targeting around 50 questions per topic.

Topic Request System: Users may request topics not yet available; the system uses AI to generate those in full.

Adaptive Learning & Progression

Automatic Difficulty Adjustment: Quiz difficulty is adjusted based on user performance and consistency.

Foundation Checks: Prevents advancing to harder levels without sufficient mastery of previous levels.

Topic-wise Progress Tracking: Each topic is tracked separately, and recommendations are made per topic.

Learning Paths: Suggests the next topics or quizzes in a guided sequence.

Gamification & Engagement

XP & Levels: Users earn experience points and level up through quiz participation.

Achievements & Badges: Milestones like accuracy, streaks, or completed topics unlock awards.

Streak Bonuses: Daily quiz streaks provide bonus rewards or multipliers.

Leaderboards: Compare performance with other users in real time.

Progress Visuals: Charts, progress bars, and color indicators show learning advancement.

Analytics & Insights

Dashboard Visualization: Real-time charts reflect performance trends, topic breakdowns, and user metrics.

Time Filters: Analyze results over weekly, monthly, or yearly periods.

Topic Mastery Indicators: Use visual cues (e.g. color codes) to reflect competence levels.

Admin Analytics: Aggregated views of user engagement, growth, and platform usage.

Quiz & UI Features

Unified Question Flow: Seamless integration of PDF-extracted and AI-generated questions.

Filtering & Selection: Filter quizzes by topic, subtopic, difficulty, or status.

Detailed Result Review: Show correct answers, explanations, mistakes, and statistics.

Quiz History: Store and display past quiz attempts with stats.

Timed Questions: Each question has a countdown (e.g., 5 minutes), with auto-submit when time expires.

Confidence Ratings: Users rate their confidence in each answer for deeper insights.

Keyboard Navigation: Keys (A/B/C/D) for options, Enter for submission, and shortcuts to streamline use.

User & Admin Management

Role-based Access: Separate interfaces for administrators and learners, with appropriate permissions.

User Profiles & Settings: Users can customize their preferences and view progress summaries.

Secure Authentication: Password change, validation, and account security features.

User Moderation: Admins can block/unblock users, view analytics, and manage content.

Content Moderation: Tools to search, review, and bulk manage quiz questions or PDFs.

UI / Frontend Design

Responsive Design: Optimized for different screen sizes, including mobile devices.

Modern Aesthetics: Clean layouts, smooth transitions, and visual cues for user feedback.

Dynamic Forms: Input fields that change contextually based on user choices.

Live Updates: Dashboards and analytics refresh automatically without page reloads.

Installation & Setup
Prerequisites

Python 3.8 or higher

Django (4.x or compatible)

SQLite (default) or PostgreSQL / MySQL

Steps

Clone the Repo

git clone <your-repo-url>
cd <[repo-directory](https://github.com/Hanushree29/Ai_smart_quizzer_Infy)>


Set Up Virtual Environment

python -m venv venv
# Unix / macOS:
source venv/bin/activate
# Windows:
venv\Scripts\activate


Install Dependencies

pip install -r requirements.txt


Configure Environment Variables

Copy .env.example to .env

Add your secret keys, API credentials, and database settings

Do not commit .env

Apply Migrations & Create Superuser

python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser


Run Development Server

python manage.py runserver

Configuration & Rules
Quiz Progression Logic

Easy → Medium: After ~5 attempts with ≥ 80% average

Medium → Hard: After ~5 attempts with ≥ 75% average

Hard → Next Topic: After ~3 attempts with ≥ 80% average

Foundation Requirement: Cannot skip levels without meeting thresholds

Gamification Settings

Base XP per quiz: e.g. 10 points

Bonus XP for high accuracy: e.g. +5 points

Streak multiplier: e.g. ×1.5 for daily quiz streaks

Achievement triggers: various milestones (accuracy, streak, topic mastery)

AI & Caching

API keys for AI services (e.g. Google Gemini) are required

Intelligent caching is used to reduce repeated API requests

Chatbot / AI explanations available for topic help

Deployment & Production

Set DEBUG = False

Configure SECRET_KEY and ALLOWED_HOSTS

Ensure environment variables for AI credentials are properly set

Use a robust production server (e.g. Gunicorn + Nginx)

Enable HTTPS, logging, and security hardening

Contributing

Fork the repository

Create a feature branch (git checkout -b feature/my-feature)

Commit your changes

Push to your branch

Open a Pull Request for review

License

This project is distributed under the MIT License.
