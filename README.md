# Paw.s 🐾

**Your smart companion for a better life with pets.**

Paw.s is a mobile app concept for dog and cat owners. It aims to make everyday pet care easier to organize, safer, and more motivating.

> Project status: early development / milestone 1 foundation. This repository is public. Do not commit credentials, private personal data, real pet health records, or other sensitive information.

## Product vision

Paw.s brings pet profiles, care routines, health information, documents, learning, and household coordination together in one place. It is designed to be friendly and playful without compromising clarity, transparency, or safety.

## Planned modules

- **Start / Dashboard** — a clear overview of relevant tasks, appointments, notices, and progress.
- **Calendar** — appointments, tasks, reminders, recurring events, and family assignments.
- **Health** — per-pet health profile, allergies, medication records, vaccinations and prevention, measurements, and health history.
- **Safe** — organized storage for pet documents, with user confirmation before recognized data is used elsewhere.
- **Family** — shared household, pets, calendar, tasks, permissions, and time-limited sitter access.
- **Rewards** — positive XP, levels, badges, and shared household challenges without penalties or guilt.
- **Academy** — learning, training, and understanding pet behavior.
- **Starter** — guided checklists and support for new pet owners.

The main navigation is planned as **Start · Kalender · Lernen · Dokumente · Mehr**.

## Product principles

1. **Pet-first safety:** allergies and health information must never be guessed.
2. **Honest uncertainty:** unknown or incomplete information stays unknown; it is never silently treated as safe or confirmed.
3. **No diagnosis or prescribing:** Paw.s records and organizes information; medical decisions and schedules must be confirmed by a veterinarian.
4. **User control:** permissions, reminders, sharing, and data changes should be understandable and reversible.
5. **Positive motivation:** rewards encourage care without punishing missed days or encouraging excessive activity.
6. **Privacy by design:** minimize data, protect access, and keep household and sitter permissions explicit.

## Planned technology

- React Native
- Expo
- TypeScript
- Expo Router
- Local SQLite storage for the initial offline-capable app
- Supabase is a possible later backend for authentication, database, and private file storage
- Expo Notifications for later reminder delivery

These are the current architectural intentions, not a claim that every service is already implemented.

## Development roadmap

The current plan is split into six milestones:

1. Native app foundation and navigation
2. Calendar and Health
3. Safe documents
4. Family and Rewards
5. Academy and Starter
6. Integration, testing, and device validation

Cloud sync, production security and privacy work, and release preparation require explicit implementation and validation before a public product launch.

## Current implementation status

A local Android debug build for the first milestone has been reported as successful. It has **not yet been confirmed as installed and fully tested on a physical device**. The first milestone still requires device-level checks, including navigation, SQLite runtime behavior, persistence, and upgrade/migration testing.

This repository currently captures the product direction and development handover. Application source files and verified build artifacts should only be added from the actual project workspace; they are not recreated from this overview.

## Repository structure

- `docs/product/` — product scope and decisions
- `docs/architecture/` — intended technical architecture
- `docs/roadmap/` — milestones and current status
- `docs/quality/` — safety, privacy, and testing principles

## Contributing

This is an early-stage project. Changes should be discussed before major architectural or product decisions are made. Never commit secrets, production credentials, personal data, or real pet records.

## License

No license has been selected yet. Until one is added, do not assume that the code or materials may be reused, modified, or redistributed.
