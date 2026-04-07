# 🚗 AutoTrack Pro

A clean, offline-first mobile app to manage your cars, track expenses, and stay on top of maintenance — no login, no cloud, no ads.

---

## 📥 Download

👉 **[Download the latest APK from Releases](../../releases/latest)**

1. Go to the **Releases** section
2. Download the APK file (e.g. `autotrack-pro-v3.2.apk`)
3. Open the file on your Android phone
4. If blocked by your phone:
   - Go to **Settings → Security**
   - Enable **Install unknown apps**
5. Install and open the app

---

## ⚙️ Features

### 🚘 Car Management
- Add multiple cars (name, brand, model, year, VIN)
- Track current mileage and oil type
- Health score per car (Excellent → Critical)
- Maintenance progress bar

### 💰 Expense Tracking
- Log expenses per car: oil change, fuel, repair, insurance, tires, and more
- View total spend per car and monthly totals
- Expense breakdown chart (pie chart)
- Filter by car or expense type

### 🔧 Maintenance Presets
- 12 built-in service types (Oil Change, Brake Inspection, Spark Plugs, Coolant Flush, and more)
- Each preset has a default KM and month interval
- Fully customizable — change intervals to match your car (e.g. oil every 8,000 KM instead of default)

### 🔔 Reminders
- Set reminders per car (1 week, 1 month, 3 months, 6 months, 1 year, or custom date)
- Mark reminders as done
- Badge counter on bottom nav

### 💾 Backup & Restore
- Export all your data as a `.json` file
- Share it to WhatsApp, email, Google Drive — anywhere
- Re-import it anytime to restore your data
- Format is plain JSON — readable and future-proof

### 🌍 Arabic & English
- Full Arabic (RTL) and English support
- Switch language from the login screen or dashboard
- All screens, labels, and messages translated

### 🎨 Appearance
- Dark mode and light mode
- Personalized greeting (Good morning / Good evening)
- Name editable from Settings

---

## 📱 How to Use

1. **First launch** — enter your name to personalize the app
2. **Add a car** — tap the + button on the dashboard
3. **Log an expense** — open any car → Expenses tab → +
4. **Set a reminder** — open any car → Reminders tab → Add Reminder
5. **Backup your data** — Settings → Export Backup → share the `.json` file
6. **Restore data** — Settings → Import Backup → pick your `.json` file

---

## 🔄 Version History

| Version | Changes |
|---------|---------|
| **v3.2** | Performance improvements, bug fixes, and enhanced backup reliability |
| **v3.1** | Backup exports as `.json` (universally openable), import fixed |
| **v3.0** | Full rewrite — no login required, Arabic/English, welcome screen, backup system, service presets |
| **v2.0** | Migrated from SQLite to Hive (web + Android support), reminders, health score, manage mode |
| **v1.0** | Initial release — core car, expense, and maintenance tracking |

---

## 🏗️ Tech Stack

- **Flutter** (Dart) — cross-platform mobile framework
- **Hive** — local offline database (no internet required)
- **Provider** — state management
- **fl_chart** — expense charts
- **share_plus** — backup file sharing
- **file_picker** — backup import

---

## ⚠️ Notes

- This app is **100% offline** — no account, no server, no data collection
- All data stays on your device
- Use the backup feature to transfer data between phones
- iOS version coming soon

---

## 👨‍💻 Developer

Built by **Moe (FakeCode)**

> AutoTrack Pro — your car, your data, your control.
