# Word Ladder

### A Daily Word Transformation Platform

Transform one word into another, one letter at a time!

Word Ladder is a daily word transformation platform where users find a path between two words by changing exactly one letter per move. Every intermediate word must be valid.
## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Target Audience](#2-target-audience)
3. [Tech Stack](#3-tech-stack)
4. [Key Features](#4-key-features)
5. [Authentication](#5-authentication)
6. [CRUD Operations](#6-crud-operations)
7. [API Endpoints](#7-api-endpoints)
8. [UI Design](#8-ui-design)
9. [Project Milestones](#9-project-milestones)
10. [Team Members](#10-team-members)
## 1. Project Overview

Word Ladder is a daily word transformation platform where users connect a starting word to a target word by changing exactly one letter at a time. Each intermediate word must be valid.

The platform offers daily puzzles in two modes:
- **4-Letter Mode:** Complete the puzzle within 7 moves.
- **5-Letter Mode:** Complete the puzzle within 9 moves.
## 2. Target Audience

- Word puzzle enthusiasts.
- Students and casual players who enjoy vocabulary challenges.
- Users looking for short, daily brain-training activities.
## 3. Tech Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Laravel (PHP) |
| Database | PostgreSQL |
| API | REST API |
| Rendering | Client-Side Rendering (CSR) |
## 4. Key Features

- **Daily Puzzles:** New 4-letter and 5-letter word challenges every day.
- **Word Validation:** Only valid words that follow the one-letter transformation rule are accepted.
- **Rare Word Rewards:** Earn extra points and golden stars for discovering and using rare words.
- **Attempt Limits:** A fixed number of attempts for each puzzle mode.
- **Puzzle Archive:** Access previously published puzzles.
- **Daily Leaderboard:** Compare performance with other players.
- **Hall of Fame:** Track top players based on their completed puzzles.
- **Player Statistics:** View personal progress, solve history, and streaks.
- **Profile Transfer:** Move an anonymous player profile between devices using a temporary transfer code.
<img width="1280" height="720" alt="sidebar" src="https://github.com/user-attachments/assets/db01f318-877e-43b8-ab99-ec2dd534f93f" />

## 5. Authentication

Word Ladder uses anonymous player profiles.

- Each player receives a unique ID stored in their browser.
- Players can customize their display name and avatar.
- A temporary transfer code allows profiles to be transferred between devices.
<img width="1280" height="720" alt="settings" src="https://github.com/user-attachments/assets/072412c1-aa4f-4ee2-a122-87e36355e3bf" />

## 6. CRUD Operations

| Operation | Description |
|---|---|
| Create | Create and save player profiles and game records. |
| Read | Retrieve player statistics, puzzle history, and leaderboard data. |
| Update | Update display names, avatars, and player information. |
| Delete | Delete saved player profile information. |
<img width="1280" height="720" alt="lb" src="https://github.com/user-attachments/assets/829c6545-c257-40d9-9238-d22a4a9a0d73" />

## 7. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/profile` | Create a player profile |
| GET | `/api/profile/{id}` | Retrieve player information |
| PUT | `/api/profile/{id}` | Update player information |
| DELETE | `/api/profile/{id}` | Delete a player profile |
| GET | `/api/puzzles/daily` | Retrieve daily puzzles |
| POST | `/api/puzzles/submit` | Submit a word transformation |
| GET | `/api/leaderboard` | Retrieve leaderboard data |
| GET | `/api/player/stats` | Retrieve player statistics |

## 8. UI Design

The user interface is designed to provide a clean and engaging word puzzle experience.

[View Word Ladder UI Design](https://canva.link/1sja9rqhrgvjte6)

## 9. Project Milestones

| Milestone | Planned Work |
|---|---|
| **Milestone 1: Foundation** | Set up the project, database, Laravel backend, frontend, and player profiles. |
| **Milestone 2: Core Platform** | Implement daily puzzles, word validation, attempt limits, and puzzle archive. |
| **Milestone 3: Competition & Completion** | Implement leaderboards, Hall of Fame, rewards, player statistics, and final testing. |

## 10. Team Members

| Roll No. | Name | Email | Role |
|---|---|---|---|
| 00724105101052 | Jayed Raihan | jayed.cse.00724105101052@aust.edu | Team Leader |
| 00724105101073 | Mithila Hasan | mithilatithy567@gmail.com | Frontend Developer |
| 00724105101092 | Raisa Tabassum | raisaone96@gmail.com | Backend Developer |



