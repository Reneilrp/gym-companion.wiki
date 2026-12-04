# Gym Companion — Roadmap & Future Feature Implementation

This roadmap tracks what is already implemented in `feat/gym-companion-mvp` and the planned phases for Play Store launch, wearable integration, and Online Pro expansion.

---

## Phase 1: Offline-First MVP Foundation (Completed)
Implemented on branch `feat/gym-companion-mvp` (36/36 unit tests passing, 0 TypeScript errors):

- **Local SQLite Core (`expo-sqlite`):** 6-table schema (`user_profile`, `calorie_snapshots`, `exercises`, `workout_sessions`, `workout_sets`, `entitlements`) with 36 pre-seeded exercises across 6 muscle groups.
- **Calorie & Split-Aware Recommendation Engine:** Deterministic on-device engine (`recommendNextWorkout`, `evaluateCustomOverride`) with a 36-hour muscle recovery window, PPL / Upper-Lower / Full Body rotation, and calorie-deficit intensity/rest scaling.
- **Health Sensor Sync Adapter:** Offline-capable reader for **Google Health Connect** (Android) and **Apple HealthKit** (iOS / Apple Watch) with manual fallback.
- **Live Workout & Drift-Free Rest Timer:** Timestamp-anchored countdown (`targetEndMs - Date.now()`), `AppState` foreground resync, local notifications, and sticky thumb-zone controls (`+15s`, `-15s`, `Skip Rest`).
- **Core Mobile UI (60-30-10 Dark Theme):** Home Dashboard, User-in-Command Custom Override Builder (non-blocking warnings), Live Workout logger, AI Coach screen, and Settings.
- **Online Pro Scaffolding:** RevenueCat one-time non-consumable entitlement (`online_pro_lifetime`), `pending_sync` → `synced` cloud sync service, and 25/day fair-use capped AI Coach + Supabase Edge Function (`gemini-2.5-flash-lite`).

---

## Phase 2: Production Hardening & Google Play Store Launch (Next)
Goal: Take the MVP from tested TypeScript modules to a production-ready paid Android release on Google Play.

1. **Persist Daily AI Quota & Session Plans in SQLite**
   - Move `coachDailyCount` from in-memory React state to a `coach_usage` SQLite row keyed by `YYYY-MM-DD` so app restarts don't reset the daily cap.
   - Persist active/draft workout plans in SQLite so deep-linking `/workout/[id]` survives cold restarts.
2. **Real Network & Supabase Sync Integration**
   - Replace `navigator.onLine` with `@react-native-community/netinfo` for accurate offline/online detection on Android & iOS.
   - Wire `syncWorkoutsToCloud` in `AppContext` to authenticated Supabase Postgres tables (`workout_sessions`, `workout_sets`, `calorie_snapshots`) with Row-Level Security (RLS).
   - Add Google Sign-In / Email magic link in `settings.tsx` to link Online Pro purchases across devices.
3. **Play Store Release Pipeline**
   - Configure EAS Build (`eas.json`) for Android App Bundle (`.aab`) with Health Connect permissions (`READ_ACTIVE_CALORIES_BURNED`, `READ_BASAL_METABOLIC_RATE`) and Google Play Billing.
   - Complete Google Play Health Connect declaration & privacy policy.

---

## Phase 3: Smart Progression & Wearable Enhancements
Goal: Deepen training intelligence while keeping the core 100% offline.

1. **Offline Progressive Overload Engine**
   - Analyze historical `workout_sets` per exercise to auto-suggest target weight/reps for the next session (e.g., double-progression: +1 rep until top of rep range, then +2.5 kg).
   - Detect personal records (PRs) and estimated 1RM trends locally.
2. **Custom Exercises & Templates**
   - Allow users to create custom exercises, save favorite custom splits, and superset/circuit-group exercises with shared rest timers.
3. **Watch & Lock-Screen Rest Controls**
   - **Android Wear OS / Notification Actions:** Add `+15s` and `Skip` action buttons directly on the Android ongoing rest notification.
   - **iOS Live Activities / Dynamic Island:** Show live rest countdown on the iOS Lock Screen when expanding to App Store.
4. **Expanded Offline Food & Barcode Quick-Log (Optional)**
   - Add a lightweight local food/calorie presets library so users without a smartwatch can log meals in 2 taps.

---

## Phase 4: iOS App Store & Online Pro Expansion
Goal: Expand to iOS and add high-value Online Pro features without introducing monthly subscriptions.

1. **iOS App Store Release**
   - Enable Apple HealthKit entitlements for automatic Apple Watch active/resting calorie sync and StoreKit 2 via RevenueCat.
2. **Online Pro Enhancements (Included in One-Time Fee)**
   - **AI Plan Generator & Form/Swap Assistant:** Ask the AI Coach to generate a 4-week block or swap exercises for injuries/busy gym equipment, then save directly into local SQLite.
   - **Export & Backup:** One-tap CSV / JSON export of all workout history and PR charts.
   - **Cross-Device Restore:** Seamless restore of workout history + `online_pro_lifetime` entitlement when switching phones.
