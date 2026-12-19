# Paw.s — Product Brief

## Vision
Paw.s is a friendly, practical companion app for people who care for dogs and cats. It brings everyday organization, health records, documents, learning, and household coordination into one clear experience.

## Audience and platform
- Initial focus: dog and cat households.
- Mobile app for Android and iOS.
- Android-first implementation, with iOS compatibility in mind.
- Freemium concept; final pricing and monetization are not decided.

## Version 0.1 scope
Seven core modules:
1. **Calendar:** appointments, care tasks, reminders, recurring events, priorities, and pet/family assignment.
2. **Rewards:** shared household XP, levels, badges, and optional challenges.
3. **Starter:** species- and life-stage-aware onboarding checklists.
4. **Academy:** learning content, training exercises, and quizzes.
5. **Safe:** pet document storage and user-confirmed document recognition.
6. **Family:** household members, shared tasks, permissions, and sitter access.
7. **Health:** per-pet health profile, medication records, vaccinations/prevention, measurements, and health history.

Daily content is a small dashboard feature, not a separate v0.1 module.

## Navigation and dashboard
Bottom navigation: **Start · Kalender · Lernen · Dokumente · Mehr**.

Dashboard priority:
1. Health and safety notices
2. Urgent tasks
3. Upcoming appointments
4. Normal tasks
5. Rewards and progress
6. Academy and daily tips

Keep the dashboard uncluttered. A household overview can show multiple pets; tasks and health data remain associated with the relevant individual pet.

## Onboarding
- Account registration: email/password, Apple, or Google.
- Create one initial pet profile; adding more pets can happen later.
- Five pet setup steps: species/name, optional photo, age/basic data, needs/goals, health information.
- Unknown health information remains unknown. Optional details can be skipped and edited later.
- A skippable dashboard introduction follows onboarding.

## Household and roles
- Admin: household and pet management, calendar/task management, and explicit permission grants.
- Member: calendar and task management; health and document access only with explicit Admin permission.
- Guest/Sitter: only explicitly assigned pets, tasks, and information; access is time-limited and revocable.
- Sitter permissions are granular, per pet, and per task.

## Rewards
Rewards should encourage healthy, positive routines. No penalties for missed streaks, no shame, and no XP incentives for excessive activity, food quantities, or medical treatment. Household progress is shared while tasks remain linked to individual pets.

## Deferred decisions
- Final subscription prices and limits.
- Partner offers / advertising (not in the initial prototype).
- Production backend and cloud synchronization details.
- Final legal, privacy, and retention policies.
