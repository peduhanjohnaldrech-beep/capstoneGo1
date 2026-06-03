# CapstoneGo — Project Documentation

---

## 1. What is CapstoneGo?

**CapstoneGo** is a mobile application designed to help students and panel members manage capstone research projects more efficiently. It provides a digital workspace where students can track their chapter progress, manage tasks, and receive feedback — while panel members can conduct and score defense sessions.

**Problem it solves:** Capstone project management is often done manually through paper checklists, group chats, and spreadsheets. CapstoneGo centralizes everything in one mobile app — tracking, feedback, defense scoring, and communication between students and panels.

---

## 2. Tech Stack

| Technology | Purpose |
|---|---|
| **React Native** (v0.81.5) | Cross-platform mobile framework (Android & iOS) |
| **Expo SDK 54** | Development platform, build tools, and native APIs |
| **Firebase Authentication** | User login, registration, password reset |
| **Firebase Firestore** | Real-time cloud database |
| **Firebase Storage** | File/image storage |
| **React Navigation** | Screen navigation (Stack + Bottom Tabs) |
| **expo-notifications** | Push and scheduled deadline notifications |
| **expo-print + expo-sharing** | PDF generation and sharing |
| **react-native-gifted-charts** | Bar chart for score comparison |
| **EAS Build** | Cloud build service to generate APK/IPA |

---

## 3. System Architecture

```
CapstoneGo/
├── App.js                        ← App entry point
├── app.json                      ← Expo configuration
├── src/
│   ├── config/
│   │   └── firebase.js           ← Firebase initialization
│   ├── context/
│   │   ├── AuthContext.js        ← Authentication state management
│   │   └── ThemeContext.js       ← Light/Dark theme management
│   ├── navigation/
│   │   └── AppNavigator.js       ← All screen routing
│   ├── screens/
│   │   ├── auth/                 ← Login, Register, Forgot Password
│   │   ├── student/              ← Student-facing screens
│   │   └── panel/                ← Panel/Judge-facing screens
│   ├── utils/
│   │   ├── notifications.js      ← Push notification helpers
│   │   └── theme.js              ← Color constants and styles
│   └── components/
│       └── ErrorBoundary.js      ← Crash error handler
```

---

## 4. User Roles

The app has **two types of users**, selected during registration:

### Student
- Creates and manages capstone projects
- Tracks chapter progress (Not Started → In Progress → For Review → Done)
- Adds sub-tasks inside each chapter
- Sets deadlines per chapter (gets notified 1 day before)
- Invites group members via email
- Views adviser feedback and panel revision notes
- Tracks revision status per chapter (Revisions Pending → In Progress → Approved)

### Panel Member (Judge/Adviser)
- Creates defense sessions with custom scoring criteria
- Times each presenter during defense
- Scores presenters per criterion with +/- controls
- Adds notes per criterion and general judge notes
- Sets verdict per group: **Passed / Passed with Revisions / Failed**
- Sends revision notes directly to the student's project
- Exports results as PDF (full scorecard or revision-only report)
- Views past and upcoming defense sessions

---

## 5. Firebase Database Structure

```
Firestore Collections:

users/
  {uid}/
    name, email, role ('student' | 'panel'), createdAt

projects/
  {projectId}/
    title, groupName, adviserName
    ownerId, ownerName
    members: [ { uid, email, name } ]
    chapters: [
      {
        name, status, deadline, notes,
        revisionStatus,
        tasks: [ { name, done } ]
      }
    ]
    feedbackLog: [
      {
        text, chapter, date,
        type ('panel_revision' | undefined),
        panelSession, verdict
      }
    ]
    createdAt, updatedAt

defenseSessions/
  {sessionId}/
    title, timeLimit, scheduledDate, scheduledTime
    createdBy, createdByName, createdAt
    criteria: [ { name, maxScore } ]
    presenters: [
      {
        name, groupName, completed, notes, verdict,
        criterionNotes: { "0": "note", "1": "note" },
        scores: [ { criterion, maxScore, score } ]
      }
    ]
```

---

## 6. Key Features Explained

### Authentication Flow
- Firebase Authentication handles login/register/logout
- On login, the app fetches the user's Firestore document to get their `role`
- If `role === 'panel'` → Panel interface loads
- If `role === 'student'` → Student interface loads
- This is handled in `AppNavigator.js` using React Context

### Real-Time Data
- All screens use Firestore's `onSnapshot()` listener
- This means data updates **instantly** without refreshing — if a panelist posts a revision, the student sees it immediately

### Chapter Progress Tracking
- Each chapter has a status: `Not Started`, `In Progress`, `For Review`, `Done`
- Progress bar at the top of Project Detail shows percentage of "Done" chapters
- Students can also track sub-tasks inside each chapter (check/uncheck)

### Deadline Notifications
- Students set deadlines per chapter (format: YYYY-MM-DD)
- The app schedules a local notification at **9:00 AM, 1 day before** the deadline
- Uses `expo-notifications` with `SchedulableTriggerInputTypes.DATE`

### Defense Session Flow
1. Panel creates a session (title, time limit, criteria, presenters)
2. Session starts → timer runs per presenter
3. Panel scores each criterion using +/− buttons
4. Panel adds notes per criterion (tap chat bubble icon)
5. When done → marks presenter complete → moves to next
6. After all done → Views Results screen
7. Sets verdict (Passed/Revisions/Failed) per presenter
8. Sends revision notes to matching student project
9. Exports PDF (full scorecard or revision report)

### PDF Export
- Uses `expo-print` to convert HTML to PDF
- Uses `expo-sharing` to share/download the PDF
- Two export types:
  - **Full PDF** — scores, criterion notes, verdict, judge notes per presenter
  - **Revision Report PDF** — verdict + revision notes only (clean report for students)
  - **Individual PDF** — per-presenter scorecard

---

## 7. Navigation Structure

```
Not Logged In:
  Login → Register → Forgot Password

Student (Bottom Tabs):
  Projects (Dashboard)
    → New Project
    → Project Detail
  Tasks
  Checklist
  Profile

Panel (Bottom Tabs):
  Sessions (Dashboard)
    → New Session
    → Defense Session (with Timer + Scorecard)
    → Session Results (with PDF export)
    → Quick Timer
  Profile
```

---

## 8. How Role-Based Access Works

During **registration**, the user selects their role (Student or Panel). This is saved to Firestore:

```js
await setDoc(doc(db, 'users', uid), {
  name, email,
  role: 'student', // or 'panel'
  createdAt: new Date().toISOString(),
});
```

On every app launch, `AuthContext.js` checks `onAuthStateChanged` and fetches the user's Firestore profile. The navigator then decides which interface to show:

```js
{!user ? <AuthStack /> : userProfile?.role === 'panel' ? <PanelStack /> : <StudentStack />}
```

---

## 9. How Panel Revisions Reach Students

1. After a defense session, the panelist clicks **"Send Revision Notes to Project"**
2. The app searches Firestore for a project whose `title` matches the presenter's project title
3. If found, the revision note is added to that project's `feedbackLog` with `type: 'panel_revision'`
4. The student opens their project → Feedback tab → sees the revision marked with a **purple "Panel Review" badge** and the verdict (Passed/Failed/Revisions)
5. The student then updates the **revision status** on each chapter as they work on it

---

## 10. Possible Teacher Questions & Answers

**Q: Why React Native and not a web app?**
A: Capstone management is done on-the-go — students and panelists need access during defense events and consultations. A mobile app is more accessible than opening a browser, and React Native lets us build for both Android and iOS from one codebase.

**Q: How is data secured?**
A: Firebase Authentication ensures only logged-in users can access the app. Firestore stores data per user — projects are linked to `ownerId` so only the owner (and invited members) can see them. Panel data is linked to `createdBy` (the panelist's UID).

**Q: What happens if there's no internet?**
A: Firebase Firestore has offline persistence by default — it caches recently viewed data locally. The app will show the last loaded data and sync changes once the connection is restored.

**Q: How does the scoring system work?**
A: Panelists define custom criteria (e.g., Methodology – 20pts, Delivery – 20pts) when creating a session. During defense, they use +/− buttons to score each criterion. The total is calculated in real-time and displayed. After the session, all scores are saved to Firestore and can be exported as PDF.

**Q: What is EAS Build?**
A: EAS (Expo Application Services) is Expo's cloud build service. Instead of needing Android Studio and complex local setup, EAS compiles the app in the cloud and provides a downloadable APK link. This made it possible to test on real Android devices without a computer setup.

**Q: How do notifications work?**
A: When a student sets a deadline on a chapter, the app uses `expo-notifications` to schedule a local notification that fires at 9:00 AM the day before the deadline. This runs on the device itself (no server needed).

**Q: Can multiple students share one project?**
A: Yes. The project owner can invite members by email. The app searches Firestore for a registered user with that email and adds them to the project's `members` array.

**Q: What design pattern did you use?**
A: The app follows a **Context + Component** pattern:
- `AuthContext` manages user session globally
- `ThemeContext` manages light/dark mode globally
- Each screen is a functional React component using hooks (`useState`, `useEffect`)
- Data is fetched via Firestore real-time listeners (`onSnapshot`)

---

## 11. Tools & Services Used

| Tool | Use |
|---|---|
| Visual Studio Code | Code editor |
| GitHub | Version control and source hosting |
| Firebase Console | Database management and user monitoring |
| Expo Go | Quick testing during development |
| EAS Build | Building APK for real device testing |
| expo-doctor | Checking for missing dependencies and config issues |

---

## 12. GitHub Repository

https://github.com/peduhanjohnaldrech-beep/capstoneGo

---

*Documentation prepared for CapstoneGo — Capstone Project Management Mobile Application*
