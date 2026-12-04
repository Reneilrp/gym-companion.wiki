Welcome to the **Gym Companion** wiki!

Gym Companion is an **offline-first** mobile gym tracker and smart workout guide built with React Native (Expo Dev Client) and `expo-sqlite`, designed for basement/low-signal gyms with an optional **one-time Online Pro upgrade**.

### Wiki Pages
- **[[Roadmap]]** — Current MVP status, Play Store release milestones, and future feature implementation plan.
- **[[Optimizations]]** — Prioritized Feature and UI/UX optimizations checklist for upcoming iterations.

### Core Architecture at a Glance
- **Offline Core (Play Store Paid App):** Local SQLite storage, 36+ seeded exercises, deterministic calorie- & split-aware recommendations, User-in-Command custom builder, and a drift-free rest timer.
- **Health Sensor Sync:** Reads active/resting calories from **Google Health Connect** (Android) and **Apple HealthKit** (iOS / Apple Watch) with manual fallback.
- **Online Pro (One-Time IAP):** RevenueCat non-consumable upgrade (`online_pro_lifetime`) unlocking Supabase cloud sync and a daily-capped (25 msg/day) Gemini Flash-Lite AI Fitness Coach.
