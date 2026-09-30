# 🚀 Project Roadmap: Future Improvements & Backlog

This document outlines the planned improvements, missing features, and technical debt items identified during the development phase. It serves as a starting point for future iterations.

## 1. Core Business Features (High Priority)
* **Participations System:** This is the highest priority for the application. The complete flow allowing users to participate in events and manage their enrollments needs to be implemented. Without this core module, the app's main utility is heavily impacted.
* **Equipment / Object Rentals:** The reservation logic must be extended to properly include inventory management. Currently, there is no clear link between an `Inventory Item` and a `Reservation`. The implementation needs to support dynamic quantities (e.g., renting 5 balls) rather than being hardcoded to a default size of 1.

## 2. Social & User Experience (Profile & Interaction)
* **Friends & Groups Module:** Implement a system where users can add friends and form groups, making it easier to organize matches and activities.
* **User Profile Overhaul:**
  * **Profile Pictures:** Add support for user profile picture uploads and cropping.
  * **Public Profile Customisation:** Allow users to customize how their public profile appears to others.
  * **Settings Screens:** Create dedicated screens for account settings (personal data updates, privacy preferences, themes, etc.).

## 3. UI/UX Enhancements (Quality of Life)
* **Media Integration:** Add image support across the platform. The system should allow uploading and displaying representative images for `Venues`, `Resources`, and `Inventory Items`.
* **Interactive Maps:** Convert text-based addresses (in the `Venue` entity) into interactive Google Maps links or embed a direct map widget for easier navigation.
* **Notifications Panel:** Develop a notification module directly in the UI to alert users about reservation statuses, group invitations, or venue updates.

## 4. Technical Debt & Administration
* **ID Migration (Long to UUID):** Refactor the unique identifier data types in the database and backend, migrating from sequential `Long` IDs to `UUIDs`. This will improve security (preventing ID guessing/scraping) and help with future scalability.
* **Reporting Feature:** Implement an analytics and reporting module. This will be highly useful for both System Admins (global statistics) and `Venue Admins` (to track occupancy rates, resource rental history, and profitability).