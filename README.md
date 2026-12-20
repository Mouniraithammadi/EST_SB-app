# EST SB Attendance

A Java Android app for tracking attendance by class group, subject, student, and date. The app stores records locally in SQLite.

## Run a sample class

Open the project root in Android Studio, install Android SDK 33, and sync Gradle. Run the app on an emulator or device with API 21 or newer.

1. Start with a test account and create a group for one subject.
2. Add two students and select a date.
3. Mark their attendance, then switch to another date and record different values.
4. Return to the first date and check the attendance table. Both dates should retain their own entries.

## Where to make changes

The Java sources are in [the app package](app/src/main/java/com/project/est_sb/).

| File | Responsibility |
| --- | --- |
| `MainActivity.java` | Group selection and editing |
| `EtudiantActivity.java` | Student list and attendance interactions |
| `MyCalendar.java` | Date selection |
| `Tableau_Activity2.java` | Attendance table |
| `DataBaseHLPR.java` | SQLite tables and operations for groups, students, and dated status records |

Use synthetic records while testing schema changes. Clearing the app's storage removes the local database.
