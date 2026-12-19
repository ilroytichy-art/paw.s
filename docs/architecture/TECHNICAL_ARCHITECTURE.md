# Paw.s — Technical Architecture (Planned)

## Client
- React Native
- Expo
- TypeScript
- Expo Router
- Native Android app first; architecture should remain compatible with iOS.

## Initial persistence
The first local milestone is intended to use SQLite with versioned migrations and repository/data-access boundaries. Local persistence must be tested at runtime, including app restart and schema upgrade behavior.

## Later backend direction
Supabase is a possible later choice for:
- Authentication
- PostgreSQL database
- Private object storage
- Row Level Security (RLS)

This is a planned direction, not an implemented or production-ready backend.

## Notifications
Expo Notifications is a candidate for later push/local reminder delivery. The initial local prototype may use in-app notices only.

## Suggested repository organization
```text
src/
  app/                 # Expo Router routes
  components/          # Shared UI components
  features/
    calendar/
    health/
    safe/
    family/
    rewards/
    academy/
    starter/
  data/                # Local repositories and persistence
  database/            # SQLite schema and migrations
  theme/               # Design tokens and shared styling
  utils/
docs/
  product/
  architecture/
  roadmap/
  quality/
```

This is a suggested target structure. Do not assume these source directories already exist until the actual app workspace is committed.

## Engineering principles
- Keep feature logic separated and testable.
- Use typed data models and explicit migrations.
- Keep pet-specific data linked to a pet identifier.
- Model household membership and permissions explicitly.
- Keep health observations distinct from veterinarian-confirmed diagnoses.
- Do not put secrets or private user data in the repository.
- Document what is implemented versus merely planned.

## Build and validation
A local Android debug build for milestone 1 was reported successful. Physical-device installation and validation are still outstanding. Do not claim production readiness based on a successful debug build alone.
