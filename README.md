# CarRental

A premium, offline-first car rental app built with **Expo SDK 58**, **React Native**, **TypeScript** and **Expo Router**. It ships with a complete customer booking experience and a separate admin workspace, all backed by local device storage so every flow works without a network connection.

The UI is designed mobile-first with a dark/light theme system, eight accent colours, Inter typography and bundled automotive artwork. Prices are in **BDT** and the demo fleet is seeded with realistic Bangladesh-market vehicles.

---

## Demo accounts

| Role     | Email                    | Password      |
| -------- | ------------------------ | ------------- |
| Customer | `customer@carrental.com` | `Customer@123` |
| Admin    | `admin@carrental.com`    | `Admin@123`    |

Both accounts can be opened with one tap from the **Login** screen's “Instant demo access” cards. Passwords are stored as salted SHA-256 hashes (demo-only security — see [Limitations](#limitations)).

---

## Getting started

### Prerequisites

- Node.js 20 or newer
- npm (the project has a `package-lock.json`)
- **Expo Go** on a physical device, or an Android emulator / iOS simulator

### Install and run

```bash
npm install
npx expo start
```

Then:

- press `a` for Android,
- press `i` for iOS (macOS only),
- scan the QR code with Expo Go,
- or press `w` for a browser preview.

> The app targets iOS and Android. The web build is a convenience preview; native is the primary platform.

### Notifications

- The app schedules **local** notifications (booking confirmed, status changes, pickup reminders) and respects the preferences in **Profile → Settings → Notifications**.
- On Android 13+ and iOS, grant the notification permission when prompted.
- Expo Go supports local notifications. For the most reliable notification behaviour (custom icon, channels, production builds), use a development build:
  ```bash
  npx expo run:android
  npx expo run:ios
  ```
- Push notifications are intentionally not implemented; all data is local.

### Useful scripts

```bash
npm run start       # Expo dev server
npm run android     # open on Android
npm run ios         # open on iOS
npm run web         # browser preview
npm run lint        # ESLint (expo lint)
npm run typecheck   # tsc --noEmit
```

Regenerate the bundled artwork (Windows, uses GDI+):

```bash
powershell -ExecutionPolicy Bypass -File scripts/generate-artwork.ps1
```

---

## Features

### Customer app

- **Welcome / Login / Register / Forgot password** with validation and a persisted session.
- **Home** — greeting, category shortcuts, special-offer carousel, upcoming trip, popular vehicles and recently viewed cars.
- **Explore** — full-text search plus category, transmission, fuel, seats, price-band and availability filters, with sorting.
- **Car details** — image gallery, specs, features, rental conditions, reviews, live availability and a sticky booking bar.
- **Booking flow** — pickup/return date-time pickers, pickup and drop-off locations, self-drive or with-driver, customer details, payment method, live overlap check, itemised pricing and terms acceptance.
- **Bookings** — upcoming, completed and cancelled tabs with cancellation (reason + confirmation), status timeline and rebooking.
- **Wishlist** — saved vehicles in a responsive grid.
- **Notifications** — unread badge, filters, mark-as-read and deep links to bookings/cars.
- **Profile & settings** — edit profile and photo, theme mode (Light/Dark/System), eight accent colours, notification preferences, About screen and demo data reset.

### Booking rules

- Pickup cannot be in the past.
- Return must be after pickup.
- Overlapping reservations are rejected; **back-to-back** bookings are allowed.
- Pricing includes daily rate × duration, optional driver fee, service fee, promotional discount and total.
- Statuses: `pending → confirmed → active → completed`, with `cancelled` from allowed states.
- Payments are simulated locally; no money moves.

### Admin workspace

- Separate guarded navigation, launched automatically when an admin signs in.
- **Dashboard** — completed revenue, upcoming revenue, fleet health, pending approvals, monthly revenue chart and top vehicles.
- **Fleet** — search/filter vehicles, create and edit vehicles with image upload, pricing, specs, features, conditions and availability.
- **Bookings** — status filters, search, detail view with approve / start / complete / reject actions and an audit timeline.
- **Customers** — searchable customer list with lifetime metrics and a detail screen with full booking history.
- **Categories** — create, rename, re-describe and delete categories (guarded while vehicles are assigned).
- **Reports** — six-month revenue, booking mix, workload, fleet performance and recent activity.
- **More** — admin profile, theme/accent controls, workspace summary and sign out.

The admin and customer modules read and write the **same local database**, so changes made in the admin workspace are visible to the customer after a refresh (or after signing in again).

---

## Data and offline behaviour

- Storage: `@react-native-async-storage/async-storage`.
- The database is seeded on first launch with **14 vehicles, 6 categories, 5 users, 10 bookings**, wishlists, reviews and notifications.
- All vehicle images are bundled PNGs; no remote URLs are needed for core functionality.
- Admin-uploaded vehicle/profile images are copied into the app's document directory.
- Reset the demo at **Profile → About → Reset demo data**. This clears only CarRental-owned keys and returns to the welcome screen.

### Seed highlights

- Toyota Corolla, RAV4, Honda Civic/CR-V, BMW 5 Series/X5, Mercedes C-Class, Audi A4, Nissan X-Trail/GT-R, Hyundai Creta/i20, Tesla Model 3 and Toyota Aqua.
- Realistic BDT daily rates, driver fees, seating, luggage and transmission data.

---

## Architecture

```
app/                     Expo Router routes
  (auth)/                Welcome, login, register, forgot password
  (tabs)/                Home, explore, bookings, wishlist, profile
  car/[carId].tsx        Car details
  booking/new.tsx        Booking creation
  booking/[bookingId]    Booking details
  admin/                 Admin stack + tabs and management screens
  notifications.tsx      Notification centre
  settings.tsx           Theme + notification settings
components/
  common/                Shared design-system components
  admin/                 Admin-specific components
contexts/                Theme, Auth, App, Admin, Toast providers
repositories/            AsyncStorage data access
services/                Business logic and validation
data/seed.ts             Seeded demo database
types/                   Domain models
utils/                   Currency, dates, pricing, validation, routing helpers
constants/theme.ts       Design tokens, palettes and accents
scripts/                 Local artwork generator
```

- Routes never touch AsyncStorage directly: screens → contexts → services → repositories → storage.
- Domain types are shared by both modules.
- Pricing and booking validation live in services/utils so seed data and live bookings stay consistent.

---

## Theme

- Modes: **System**, **Light**, **Dark** (persisted).
- Accents: Orange (default `#F47B35`), Lavender, Ocean Blue, Emerald, Rose, Teal, Amber and Slate.
- All surfaces, buttons, badges, charts and navigation respond to the active theme.

---

## Limitations

This is a complete local demo, not a production service:

- **Authentication is demo-only.** Passwords use salted SHA-256 via `expo-crypto`; a real backend must use a proper password hashing algorithm and HTTPS.
- **Payments are simulated.** No gateway is integrated.
- **Data is device-local.** There is no sync, backend or multi-device support; uninstalling the app or clearing storage removes it.
- **Customer management is read-only** from the admin workspace (view profile, bookings, email/call). Customer contact details are edited by the customer in their profile.
- **Notifications are local.** Remote push, delivery receipts and background scheduling are out of scope.
- **Artwork is generated illustration**, bundled locally for the offline prototype.
- Bundle identifiers (`com.carrental.demo`) are placeholders; change them before publishing.

The service/repository split is ready for a Node/Express/MySQL API: replace repository implementations with HTTP calls and keep the service layer intact.

---

## Verification

Run before shipping:

```bash
npm run typecheck
npm run lint
npx expo export --platform all
```

The project has been checked with TypeScript strict mode, ESLint (`eslint-config-expo`) and a production export for iOS, Android and web.
#   C a r R e n t a l _ f u l l - p r o j e c t  
 