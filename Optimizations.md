# Future Optimizations & Enhancements Checklist

This page tracks the prioritized **Feature** and **UI/UX** optimizations for **Gym Companion** beyond the Phase 1 MVP (`feat/gym-companion-mvp`).

---

## 1. Feature Optimizations

- [ ] **Last-Session Pre-fill & Auto-Progression** (`workoutLogger.ts`, `app/workout/[id].tsx`) — Show `Last: 80 kg × 8` from SQLite, pre-fill steppers, and suggest `+2.5 kg` / `+1 rep` on `surplus_overload` or hold weight on `moderate_deficit`.
- [ ] **1-Tap "Swap Exercise" Mid-Workout** (`app/workout/[id].tsx`) — Filter `SEED_EXERCISES` by the same `primaryMuscle` when equipment is occupied without restarting the session.
- [ ] **Persist Daily AI Cap & Active Session Plans in SQLite** (`src/db/schema.ts`, `src/context/AppContext.tsx`) — Prevent cold restarts from resetting the 25/day cap or losing `/workout/[id]` state.
- [ ] **Real Connectivity Detection & Auto-Sync** (`@react-native-community/netinfo`) — Replace `navigator.onLine` with native NetInfo and auto-run `syncPendingSessions()` when signal returns.
- [ ] **Barbell Plate Calculator** (`app/workout/[id].tsx`) — Inline per-side plate breakdown under the weight stepper (20 kg bar default).

---

## 2. UI / UX Optimizations

- [ ] **Focused Active-Exercise View in Live Workout** (`app/workout/[id].tsx`) — Horizontal exercise pill strip at top + single active exercise in the main viewport so steppers and **Complete Set** stay in the thumb zone.
- [ ] **Rest Timer Progress Bar & Haptics** (`useRestTimer.ts`, `app/workout/[id].tsx`) — Thin `#D4FF33` progress bar on the sticky `restBar` + `expo-haptics` on set completion and rest end.
- [ ] **Tap-to-Type Weight/Reps & Keep Screen Awake** (`app/workout/[id].tsx`) — Direct numeric input on tap for large weight jumps + `expo-keep-awake` during active sessions.
- [ ] **1-Tap Calorie Quick-Chips on Home** (`app/index.tsx`) — Quick `Deficit` / `Maintenance` / `Surplus` chips and compact `Intake vs. Burn` bar directly on the Home card.
- [ ] **Persistent Sync & Mode Status Pill in Header** (`app/_layout.tsx`) — Compact status badge (`Offline • Local` / `Online Pro • N Pending` / `Synced`).
