# Bloom 🌷
A colorful, lightweight personal productivity app for building gentle habits and keeping your life in one place.

## Run it
Open `index.html` in a modern browser. No installation or build step is required.

## MVP features
- Home dashboard with open tasks, completed tasks, streak, savings total, life areas and upcoming deadlines
- Customizable life areas (starter spaces: School, Christian Meetings, Work, Personal Projects, Personal Studies)
- Task list with area, course/subject, task type, due date and extra details
- Completion tracking and daily completion streak
- Notes library with pasted/typed notes and attachments (Word, PDF, text and images; demo limit 4MB per file)
- Weekly completion score and a self-reward prompt
- Savings contributions and history in Ghana cedis
- Browser notifications for approaching due dates, plus an in-app nudge if savings have not been updated in 14 days
- Local browser storage for persistence

## Important MVP limitations
This is a single-user browser prototype. Data and uploaded files live in that browser's local storage and are not synced between devices or backed up to a server. Notifications require browser permission and the app to be open; reliable scheduled reminders, sign-in, cloud storage, automatic weekly reports and mobile push notifications need a backend/service worker in a later version. The weekly score is a simple completion ratio and can be refined to account for overdue work, task importance and habits.

## Suggested next build
Add a proper database and authentication, cloud file storage, reminder scheduling, editable courses/subcategories, richer weekly analytics, and a settings page for reward thresholds and reminder frequency.
