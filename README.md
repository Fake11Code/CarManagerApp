# 🚗 Car Manager — Flutter App > this is for Devs ONLY

A complete, production-ready Flutter mobile application for managing multiple cars, tracking expenses, and scheduling maintenance reminders.

---

## 📁 Project Structure

```
car_manager/
├── lib/
│   ├── main.dart                          # App entry point
│   ├── models/
│   │   ├── car.dart                       # Car data model
│   │   ├── expense.dart                   # Expense data model + ExpenseType enum
│   │   └── maintenance_reminder.dart      # Maintenance reminder model
│   ├── database/
│   │   └── database_helper.dart           # SQLite helper (sqflite) — full CRUD
│   ├── providers/
│   │   ├── car_provider.dart              # Car state management (Provider)
│   │   ├── expense_provider.dart          # Expense state management
│   │   └── theme_provider.dart            # Dark/Light mode toggle
│   ├── screens/
│   │   ├── main_shell.dart                # Bottom navigation shell
│   │   ├── dashboard/
│   │   │   └── dashboard_screen.dart      # Home — fleet overview
│   │   ├── cars/
│   │   │   ├── cars_list_screen.dart      # All cars with search + swipe delete
│   │   │   ├── car_detail_screen.dart     # Car detail with tabs (Overview, Expenses, Charts)
│   │   │   └── add_edit_car_screen.dart   # Add / edit car form
│   │   ├── expenses/
│   │   │   ├── expenses_screen.dart       # All expenses across all cars
│   │   │   └── add_expense_screen.dart    # Add expense form
│   │   └── maintenance/
│   │       └── maintenance_screen.dart    # Maintenance status by car
│   ├── widgets/
│   │   ├── car_status_card.dart           # Car card with progress bar
│   │   ├── expense_tile.dart              # Expense list item with delete
│   │   ├── stat_card.dart                 # Summary statistic card
│   │   └── info_row.dart                  # Label + value row
│   ├── theme/
│   │   └── app_theme.dart                 # Dark & Light ThemeData
│   └── utils/
│       ├── constants.dart                 # App constants + formatters
│       └── notification_service.dart      # Local notifications
├── android/
│   ├── app/
│   │   ├── build.gradle
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── kotlin/com/carmanager/app/MainActivity.kt
│   ├── build.gradle
│   ├── settings.gradle
│   └── gradle.properties
├── ios/
│   └── Runner/
│       └── Info.plist
├── assets/
│   ├── images/                            # Car images go here
│   └── icons/
└── pubspec.yaml
```

---

## ✨ Features

| Feature | Status |
|---|---|
| Add / Edit / Delete cars | ✅ |
| Car details (brand, model, year, VIN, oil type) | ✅ |
| Current mileage tracking | ✅ |
| Expense tracking per car (7 types) | ✅ |
| Expense history with delete | ✅ |
| Total expenses per car | ✅ |
| Maintenance interval settings (5K–15K KM) | ✅ |
| Auto-calculate next service mileage | ✅ |
| Maintenance progress bar | ✅ |
| Overdue / Due Soon alerts & banners | ✅ |
| Local push notifications | ✅ |
| Dark mode / Light mode toggle | ✅ |
| Pie chart — expense breakdown | ✅ |
| Search cars by name/brand/model | ✅ |
| Filter expenses by type | ✅ |
| Swipe-to-delete cars | ✅ |
| Car photo from gallery | ✅ |
| Pre-loaded dummy data (3 cars, 7 expenses) | ✅ |
| SQLite local database | ✅ |
| Clean Architecture (models/providers/UI) | ✅ |

---

## 📦 Required Packages (pubspec.yaml)

```yaml
dependencies:
  provider: ^6.1.1         # State management
  sqflite: ^2.3.2          # SQLite database
  path: ^1.9.0             # File path utilities
  flutter_local_notifications: ^17.2.2  # Push notifications
  timezone: ^0.9.4         # Timezone support for notifications
  image_picker: ^1.1.2     # Pick car photos from gallery
  cached_network_image: ^3.3.1
  fl_chart: ^0.68.0        # Pie charts
  intl: ^0.19.0            # Date/currency formatting
  google_fonts: ^6.2.1     # Poppins font
  flutter_svg: ^2.0.10+1
  lottie: ^3.1.0
  shimmer: ^3.0.0
  flutter_slidable: ^3.1.0 # Swipe-to-delete
  animate_do: ^3.3.4       # Fade/slide animations
  gap: ^3.0.1
  uuid: ^4.4.0             # Unique IDs
  shared_preferences: ^2.2.3  # Theme persistence
  permission_handler: ^11.3.1
```

---

## 🚀 Setup Instructions

### Prerequisites

Make sure you have the following installed:
- [Flutter SDK](https://flutter.dev/docs/get-started/install) (>=3.0.0)
- Android Studio or VS Code with Flutter extension
- An Android emulator or physical device (Android 5.0+ / iOS 12+)
- Xcode (for iOS — macOS only)

Verify Flutter installation:
```bash
flutter doctor
```

---

### Step 1 — Clone / Copy the Project

```bash
# If using git
git clone <your-repo-url> car_manager
cd car_manager

# Or just navigate to the project folder
cd car_manager
```

---

### Step 2 — Install Dependencies

```bash
flutter pub get
```

---

### Step 3 — (iOS only) Install CocoaPods

```bash
cd ios
pod install
cd ..
```

---

### Step 4 — Run the App

**Android:**
```bash
flutter run
```

**iOS (macOS only):**
```bash
flutter run -d ios
```

**Specific device:**
```bash
flutter devices         # list all devices
flutter run -d <device-id>
```

---

### Step 5 — Build for Release

**Android APK:**
```bash
flutter build apk --release
# Output: build/app/outputs/flutter-apk/app-release.apk
```

**Android App Bundle (Google Play):**
```bash
flutter build appbundle --release
```

**iOS (macOS only):**
```bash
flutter build ios --release
```

---

## 🗄️ Database Schema

The app uses SQLite (sqflite) with 3 tables:

### `cars`
| Column | Type | Description |
|--------|------|-------------|
| id | TEXT (PK) | UUID |
| name | TEXT | Car nickname |
| brand | TEXT | e.g. Toyota |
| model | TEXT | e.g. Camry |
| year | INTEGER | e.g. 2021 |
| vin | TEXT | Chassis number |
| currentMileage | REAL | KM |
| oilType | TEXT | e.g. 5W-30 |
| imagePath | TEXT | Local file path |
| maintenanceInterval | REAL | KM between services |
| lastServiceMileage | REAL | KM at last service |
| createdAt | TEXT | ISO 8601 datetime |

### `expenses`
| Column | Type | Description |
|--------|------|-------------|
| id | TEXT (PK) | UUID |
| carId | TEXT (FK) | References cars.id |
| type | INTEGER | ExpenseType enum index |
| cost | REAL | Amount |
| date | TEXT | ISO 8601 |
| notes | TEXT | Optional notes |
| mileageAtExpense | REAL | Optional KM reading |

### `maintenance_reminders`
| Column | Type | Description |
|--------|------|-------------|
| id | TEXT (PK) | UUID |
| carId | TEXT (FK) | References cars.id |
| title | TEXT | Reminder title |
| description | TEXT | Details |
| type | INTEGER | 0=mileage, 1=date |
| targetMileage | REAL | KM target |
| targetDate | TEXT | Date target |
| isCompleted | INTEGER | 0 or 1 |
| createdAt | TEXT | ISO 8601 |

---

## 🎨 Theming

The app supports **Dark Mode** (default) and **Light Mode**, toggled via the moon/sun icon on the dashboard. Theme preference is persisted using `shared_preferences`.

**Key colors:**
- Primary background: `#1A1A2E`
- Accent / action: `#E94560` (red-pink)
- Success: `#10B981`
- Warning: `#F59E0B`
- Danger: `#EF4444`

---

## 📱 App Screenshots (Description)

1. **Dashboard** — Fleet overview with stat cards, maintenance alert banner, and car cards showing progress bars
2. **My Cars** — Searchable list with swipe-to-edit/delete
3. **Car Detail** — 3-tab view: Overview (maintenance progress + car info), Expenses list, Pie chart
4. **Add Car** — Full form with photo picker, brand dropdown, oil type, maintenance interval chips
5. **Expenses** — All expenses across cars with car filter chips and type filter
6. **Maintenance** — Cars grouped by status: Overdue 🔴 / Due Soon 🟡 / Up to Date 🟢

---

## 🐛 Troubleshooting

**`flutter pub get` fails:**
```bash
flutter clean
flutter pub get
```

**`MissingPluginException` on notifications:**
```bash
flutter clean
flutter run
```

**iOS build fails (CocoaPods):**
```bash
cd ios
pod deintegrate
pod install
cd ..
```

**Database not loading / blank screen:**
- Delete the app from the emulator and reinstall — this forces `_createDB` and inserts fresh dummy data.

**Image picker doesn't open on Android 13+:**
- Ensure `READ_MEDIA_IMAGES` permission is in `AndroidManifest.xml` (already included)

---

## 🔧 Customization

| What | Where |
|------|-------|
| Currency symbol | `lib/utils/constants.dart` → `AppConstants.currency` |
| Car brands list | `lib/utils/constants.dart` → `AppConstants.carBrands` |
| Oil types | `lib/utils/constants.dart` → `AppConstants.oilTypes` |
| Maintenance intervals | `lib/utils/constants.dart` → `AppConstants.maintenanceIntervals` |
| Colors & theme | `lib/theme/app_theme.dart` |
| Dummy/seed data | `lib/database/database_helper.dart` → `_insertDummyData()` |
| "Due soon" threshold | `lib/models/car.dart` → `isMaintenanceApproaching` (currently 500 KM) |

---

## 📐 Architecture

```
UI Layer (Screens / Widgets)
       ↕  Consumer<Provider>
State Layer (Providers — ChangeNotifier)
       ↕  async calls
Data Layer (DatabaseHelper — sqflite)
       ↕
SQLite Database (car_manager.db)
```

- **Models** are pure Dart classes with `toMap()` / `fromMap()` serialization
- **Providers** hold app state, call the DB, and call `notifyListeners()`
- **Screens** consume providers via `Consumer<>` or `context.read<>()`
- **DatabaseHelper** is a singleton with static instance pattern

---

## 📄 License

MIT — free to use, modify, and distribute.

---

Built with ❤️ using Flutter & Dart
