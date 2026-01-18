# 📱 Mobile Development Labs (Android)

This repository contains a series of progressive laboratory works for the Mobile Development course. Each lab represents a specific stage in Android app development history and architecture.

## 📂 Project Structure & Navigation

The project uses a **cumulative directory structure**. Each branch contains the work for the current lab plus all previous labs as separate, archived projects.

| Lab # | Topic | Directory | Branch | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Lab 1** | **Pure Activities**<br>No Fragments, Basic Intents. | [`lab-1/`](./lab-1) | `lab-1` | ✅ Completed |
| **Lab 2** | **Lifecycle & Data**<br>BaseActivity, Parcelable, Result API. | [`lab-2/`](./lab-2) | `lab-2` | ✅ Completed |
| **Lab 3** | **Fragments**<br>Single Activity, FragmentManager. | [`lab-3/`](./lab-3) | `lab-3` | ✅ Completed |
| **Lab 4** | **Jetpack Navigation**<br>NavController, ViewBinding, Safe Args. | [`lab-4/`](./lab-4) | `lab-4` | ✅ Completed |
| **Lab 5** | **Networking**<br>Retrofit, Repository, Coroutines. | [`lab-5/`](./lab-5) | `lab-5` | ✅ Completed |
| **Lab 6** | **Data Storage**<br>DataStore, SharedPrefs, File Backup. | [`lab-6/`](./lab-6) | `lab-6` | ✅ Completed |
| **Lab 7** | **Database**<br>Room, Flow, SSOT, SwipeRefresh. | [`lab-7/`](./lab-7) | `lab-7` | ✅ Completed |

## 🤖 Instructions for AI Agents / Developers

### Prerequisites
*   **JDK**: 17+
*   **Android SDK**: API 34 (Target) / API 24 (Min)

### How to switch between labs
```bash
git checkout lab-7  # Latest lab
```

### How to run a specific lab
```bash
cd lab-7
./gradlew assembleDebug
```

---
**Student Info:**
*   **Name**: [Your Name]
*   **Group**: [Your Group]
