# PC Club Daily Leaderboard - Project Documentation

## Project Status: In Development / Pre-Production

This document serves as the official landing page and development roadmap for our local PC Club Leaderboard application while the production server and GitHub repository are being set up.

## Overview
The goal of this project is to create a private, localized dashboard for our PC gaming club. It will display a daily leaderboard to encourage friendly competition among local community members.

## Technical Stack & Infrastructure
- Backend: Python (using RiotWatcher / requests library)
- Database: SQLite (to store local player IDs and daily scores)
- Frontend: A private local web dashboard displayed on screens inside the PC club.
- Hosting: Local server deployment within the club premises.

## Development Roadmap
1. Phase 1 (Current): Designing the database schema and registering for the Riot Production API key.
2. Phase 2: Building the backend script to fetch match history and calculate daily metrics (KDA, Win Rate).
3. Phase 3: Creating the local UI/Dashboard for the club screens.
4. Phase 4: Full deployment and live testing with club members.

The application code will be hosted on a private repository during development to protect local configuration settings and will be made accessible once the core layout is stable.
