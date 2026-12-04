# Future Optimizations & Enhancements Checklist

This page tracks the prioritized **Feature** and **UI/UX** optimizations for **Gym Companion** beyond the Phase 1 MVP (`feat/gym-companion-mvp`).

All 10 items below have been implemented and verified on `feat/gym-companion-mvp`.

---

## 1. Feature Optimizations

- [x] **Last-Session Pre-fill & Auto-Progression** (`workoutLogger.ts`, `progressionHelper.ts`, `app/workout/[id].tsx`) — Shows `Last: ...` from SQLite, pre-fills steppers, and suggests `+2.5 kg` / `+1 rep` on `surplus_overload` / `standard` or holds weight on `moderate_deficit`.
- [x] **1-Tap "Swap Exercise" Mid-Workout** (`app/workout/[id].tsx`, `AppContext.tsx`) — Filters `allExercises` by the same `primaryMuscle` when equipment is occupied without restarting the session.
- [x] **Persist Daily AI Cap & Active Session Plans in SQLite** (`src/db/schema.ts`, `src/context/AppContext.tsx`) — Prevents cold restarts from resetting the 25/day cap or losing `/workout/[id]` state.
- [x] **Real Connectivity Detection & Auto-Sync** (`src/services/networkStatus.ts`, `@react-native-community/netinfo`) — Replaces `navigator.onLine` with native NetInfo and auto-runs `syncPendingSessions()` when signal returns.
- [x] **Barbell Plate Calculator** (`src/engine/progressionHelper.ts`, `app/workout/[id].tsx`) — Inline per-side plate breakdown under the weight stepper for compound exercises.

---

## 2. UI / UX Optimizations

- [x] **Focused Active-Exercise View in Live Workout** (`app/workout/[id].tsx`) — Horizontal exercise pill strip at top + single active exercise in the main viewport so steppers and **Complete Set** stay in the thumb zone.
- [x] **Rest Timer Progress Bar & Haptics** (`useRestTimer.ts`, `app/workout/[id].tsx`) — Thin `#D4FF33` progress bar on the sticky `restBar` + `expo-haptics` on set completion and rest end.
- [x] **Tap-to-Type Weight/Reps & Keep Screen Awake** (`app/workout/[id].tsx`) — Direct numeric input on tap for large weight jumps + `expo-keep-awake` during active sessions.
- [x] **1-Tap Calorie Quick-Chips on Home** (`app/index.tsx`) — Quick `Deficit` / `Maintenance` / `Surplus` chips and compact `Intake vs. Burn` bar directly on the Home card.
- [x] **Persistent Sync & Mode Status Pill in Header** (`app/_layout.tsx`) — Compact status badge (`Offline • Local` / `Online Pro • N Pending` / `Online Pro • Synced`).
