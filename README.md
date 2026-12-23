# Gundam Assemble Data & Stats

Mobile-first Expo / React Native / TypeScript companion app for Gundam Assemble.

## Included

- Unit database with search and Unit Code filters (ALL, ST01, EX01, EX02; new prefixes are picked up from the unit data).
- Unit Card Viewer with bundled ST01, EX01, and EX02 card images and transcribed unit details (12 units total).
- Squad builder for up to three unique units.
- Battle Session with editable session name and automatic local save/restore using AsyncStorage.
- Damage Taken counter, final-damage entry, and remaining HP display.
- Selectable Upgrade tracking: Shield, Speed, Strength. Energy is tracked separately.
- Individual Shield state (active / used), automatic Shield blocking when applying final damage, and reactivation at the start of a unit's next activation.
- Speed Advance bonus and Strength attack-dice bonus displayed from Upgrade counts.
- Manual Disarm, Fracture, and Slow status reminders.
- Battle History for squad, damage, Upgrade, Energy, Shield activation, and status changes, tagged by phase and turn.
- Quick Guide describing the relevant official rules and app limitations.
- In-app searchable Core Rulebook v1.3: all 59 PDF pages are indexed by text, with matching page results that expand to the full extracted page. The original supplied PDF is bundled under `assets/rulebook/`.

## Expo SDK

This project targets Expo SDK 58, React 19.3, and React Native 0.88. The installed Expo Go app on the device must also support SDK 58.

Use Node.js 22.13 or later (SDK 58 requirement), then run:

```bash
npm install
npx expo install --fix
npx expo-doctor
npx expo start --clear
```

Scan the QR code with Expo Go. If `expo-doctor` reports version mismatches, follow its recommended package versions before running the app.

## Battle rules handling

The Upgrade tracker follows the Gundam Assemble Official Core Rulebook v1.3 (updated December 11, 2026):

- A unit collects a map Upgrade or Energy only when it ends a movement action in that hex, or deploys directly into it. Passing through does not collect it.
- Each active Shield prevents one damage. Used Shields become inactive and reactivate at the start of that unit's next activation.
- Resolve other damage-reducing effects before applying Shield prevention. When using **APPLY FINAL DAMAGE**, enter the damage amount after those other effects have been resolved.
- Each Speed Upgrade adds one hex to Advance; each Strength Upgrade adds one attack die.
- Energy is a separate resource, not an Upgrade.

The app does not roll dice or automatically resolve unit abilities, critical effects, terrain, movement, objective scoring, or status-effect timing. Status effects are manual reminders and must be resolved using the rulebook. Token collection from the map is a manual entry; record it only when the tabletop game state allows it. The match tracker is limited to 2 phases with 10 turns per phase (20 turns total).

## Unit data

The bundled ST01, EX01, and EX02 Unit Card images and transcribed details originate from the materials supplied for this project. Verify card text against the physical / official card before competitive play.

## Notes

Battle session data is saved locally on the device. It is not synchronized to another device or backed up to a cloud account.

## Latest UI and battle-tracking updates

- Removed the Damage Dealt counter; the battle screen now tracks Damage Taken only.
- Enlarged Energy controls with separate, high-touch-area plus/minus buttons and event logging.
- Rebuilt the Unit Code filter as fixed-size, wrapping buttons instead of a horizontal chip scroller to prevent label clipping and layout expansion.
- Replaced the note panel with a single End Turn button. The button shows the current phase and turn.
- End Turn advances through Phase 1 Turns 1–10, then Phase 2 Turns 1–10, and marks the battle complete after the final turn.
- Phase, turn, battle-complete state, and history are saved with the battle session using AsyncStorage. Older saved turn counters are migrated to the two-phase format.


## In-app Core Rulebook

The CORE RULES tab includes searchable text extracted page-by-page from the user-supplied `GA_Official Core Rulebook_en_1211.pdf` (Official Core Rulebook v1.3, updated December 11, 2026). Search supports multiple terms (all terms must appear on a page). Tap a result to expand the full extracted page. The original PDF is bundled in `assets/rulebook/` as a source reference.


## DX01 Unit Cards

The DX01 set contains 12 units (DX01-001 through DX01-012). Card images are stored in `assets/unit-cards/` and structured unit data is in `src/data/units.json`.

## EAS Update (OTA) and Android APK

This project is configured for EAS Update on the `preview` channel and internal Android APK builds. The app must first be rebuilt once with `expo-updates` included; an APK built before OTA was configured cannot receive EAS Updates.

From the project root, run:

```bash
npm install
npx expo install expo-updates
npx expo-doctor
npx eas-cli build --platform android --profile preview
```

After installing that new APK on the Android device, publish JavaScript/UI/assets updates with:

```bash
npx eas-cli update --channel preview --message "Describe the update"
```

The app checks for updates on launch. A downloaded update is normally applied on the next app launch. Native dependencies, native configuration, or Expo SDK changes still require a new APK. Keep `expo.version` unchanged for compatible OTA-only changes. When native runtime compatibility changes, increment `expo.version` and build a new APK.
