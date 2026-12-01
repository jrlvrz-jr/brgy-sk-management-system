# Barangay SK Management System — System Modules & Features

This document outlines all core modules, features, and role-based capabilities covered in the **Barangay SK Hub (Sangguniang Kabataan Management System)** web application.

## 1. Authentication & Role-Based Access Control (`modules/auth/login.html`)
* **Youth & Official Registration:** Account creation with validation for KK age bracket (15–30), Purok assignment (Purok 1–5), and role selection.
* **Login & Session Management:** Login validation and session handling (`barangaySkSession.v2`).
* **Role-Based Permissions:**
  * **Youth Member:** Can report issues, upvote concerns, view announcements/projects, and register for SK events.
  * **SK Kagawad / Committee Head:** Can manage events, announcements, committee activities, and update project statuses.
  * **SK Chairperson / Admin:** Full system access including youth account verification, official PPA project creation/deletion, adopting AI recommendations, and printing transparency reports.

## 2. Executive Dashboard (`dashboard/index.html`)
* **Real-Time KPI Summary Cards:** Displays total registered youth, reported community issues, approved SK projects, and upcoming events.
* **Top Trending Community Issues:** Ranks citizen-reported issues by community upvotes.
* **Purok-by-Purok Snapshot:** Summarizes registered user counts and issue volume across Purok 1 to Purok 5.

## 3. AI Community Issue Search & Project Recommender (`modules/ai_feature.html`)
* **Multilingual Issue Analysis:** Supports issue descriptions in English, Filipino, and Taglish.
* **Automated Category Detection:** Classifies concerns into *Environment & Sanitation*, *Sports & Recreation*, *Education & Digital Skills*, *Health & Mental Wellness*, or *Peace, Safety & Infrastructure*.
* **Cross-Purok Similarity Matching:** Calculates similarity scores against existing reports in other puroks.
* **Actionable SK Project Generator:** Recommends a targeted youth project title, overview, estimated budget range, affected puroks, and phased action plan.

## 4. Katipunan ng Kabataan (KK) Youth Profiling
* **Youth Directory & Filtering:** Searchable directory of registered youth members filterable by name and Purok.
* **Account Verification:** Allows the SK Chairperson/Admin to verify pending youth accounts.

## 5. SK Projects & Budget (PPA)
* **Programs, Projects & Activities Tracker:** Tracks official SK projects, target areas, PHP budgets, sources (*Manual Entry* vs. *AI Recommendation*), and statuses (*Planned*, *Approved*, *Completed*).

## 6. Events & Attendance Management
* **Event Publishing:** SK officials can schedule events with dates, venues, and descriptions.
* **Youth Registration & Attendance Roster:** Youth members can join/cancel event registration, while officials can view participant counts and attendee lists.

## 7. SK Announcements
* **Official Bulletin Board:** Allows SK officials to publish, view, and manage timestamped updates and notices.

## 8. SK Officials & Committees Directory
* **Governance Roster:** Displays registered SK Chairpersons and Kagawads alongside their assigned committees and Purok assignments.

## 9. Committee Activities Log
* **Internal Committee Tracking:** Enables SK officials to record and monitor committee meetings, outreach initiatives, and follow-up actions.

## 10. Reports & Transparency Export
* **Printable Summary Reports:** Generates a print-ready summary report covering registered youth, community issues, events, and total project budget.
