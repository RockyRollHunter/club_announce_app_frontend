# InSync — Campus Club & Event Hub (Frontend)

InSync is a cross-platform Flutter application designed to centralize school club announcements, event schedules, registrations, and student feedback in one structured mobile and web experience.

## Key Features

- **Centralized Event & Announcement Feed:** Browse school-wide events and club bulletins with clear schedules, venues, rules, and organizer contacts.
- **Event Registration & QR Check-In:** Register for upcoming events and verify attendance via on-screen QR codes.
- **Club Filtering & Discovery:** Filter events and announcements by hosting student clubs.
- **Feedback System:** Submit post-event feedback and daily canteen/meal ratings.

## Intended Features

- **Event Timeline & Campus Navigation:** View period-by-period event run-of-show schedules and interactive campus zone layouts.
- **Community Engagement (Polls & Discussions):** Participate in event polls and view student discussion threads.

## Tech Stack

- **Framework:** Flutter (Dart)
- **Platforms:** Web (Chrome), Android, iOS, Desktop
- **Backend API:** Django REST Framework (`club_announce_app_backend`)

## Project Structure

```text
lib/
├── models/        # Data models (Event, Club, Announcement, Meal, etc.)
├── screens/       # UI screens (Event List, Event Detail, Timeline, Map, QR, Feedback)
├── services/      # API client and backend communication
├── widgets/       # Reusable UI components
└── main.dart      # App entry point
```
## AI Usage Notes

- **AI Assistance:** Used AI tools during development to brainstorm UI copy, troubleshoot environment/build errors, and speed up boilerplate and documentation drafting, with all code and seeded data reviewed and integrated manually.

```text
To test the app on a website, here is the link: https://rockyrollhunter.github.io/club_announce_app_frontend/
Note: Hosted on Render’s free tier—please allow ~45 seconds for the backend server to wake up on first load, or watch the 1-minute demo video above.
