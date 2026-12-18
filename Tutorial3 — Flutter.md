Page **1** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

# TUTORAL CROSSPLATEFORME

# MATERIALS COURSE

# CASE STUDY 2: FOCUSFLOW APPLICATION

**Technology Stack:** Flutter, Dart, SQLite (local storage), Node.js, Express.js and MariaDB **Total Marks: 20** **General Instructions **

Read the case study carefully before answering. 1. Answer all 20 questions.

2. Select the single best answer (A, B or C) for each question.

3. Complete the missing part of the SQL, Dart or JavaScript code.

4. For every question, provide a concise explanation covering:

| o | What: What does the selected instruction or code do? |
|:--- |:--- |
| o | Why: Why is it necessary in FocusFlow? |
| o | How: How does it work in the application? | o **Why:** Why is it necessary in FocusFlow?

o **How:** How does it work in the application? 5. Each question carries one (1) mark.

# CASE STUDY CONTEXT

FocusFlow is an offline-first study habit and focus timer application developed using Flutter and Dart.

The application helps students organize their study activities, establish daily targets, manage focus and break sessions, monitor their productivity and develop consistent study habits. Its main features include:

- **• Dashboard:** Displays daily targets, completed sessions and productivity information.

- **• Study Habits:** Allows students to create and manage study habits.

- **• Focus Timer:** Supports starting, pausing, resuming and cancelling focus sessions.

- **• Break Timer:** Allows students to take breaks between study sessions.

- **• Session History:** Records completed study sessions with their start time, end time and  duration.

- **• Statistics and Streaks:** Displays study progress and consistency.

- **• Reminders:** Notifies students when they need to study or take a break. Page **2** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

- **• Settings:** Allows students to configure application preferences.

- **• CSV Export:** Allows students to export their study history.

- **• Cloud Backup and Restore:** Provides optional backup and restoration of application data.

FocusFlow must continue working without an internet connection. Timer operations, habit management and session recording must therefore work locally on the device.

For this examination, assume that the application uses a local SQLite database accessed through a repository layer. The local database contains tables such as habits, sessions and settings. The Flutter interface communicates with these tables through repository methods rather than executing SQL directly inside widgets.

The application also provides an optional Node.js/Express backend on port 5001, connected to MariaDB (focus\_flow\_db), for authenticated cloud backup and restoration.

When a timer is running, FocusFlow records its start timestamp. This allows the application to calculate the correct elapsed time when the student minimizes or reopens the application, instead of depending only on a continuously running timer in the foreground.

# PART A: LOCAL DATABASE AND DATA MANAGEMENT (5 MARKS) **Technology:** SQLite and SQL

**Q1. Linking Study Sessions to Habits (1 mark) **

Each study session belongs to a particular study habit. If a habit is permanently deleted, its associated sessions should also be deleted from the local database.

Complete the foreign key definition in the sessions table: FOREIGN KEY (habit\_id)

# REFERENCES \[ BLANK A1 \]; Select the correct answer: - • A. habits(id) ON DELETE CASCADE - • B. settings(id) ON UPDATE SET NULL - • C. sessions(start\_time) **Explanation:**

- • What does the selected foreign key rule do? - • Why is it appropriate for FocusFlow?

- • How does it affect sessions when their associated habit is deleted?

**Q2. Allowing Sessions to Have an Optional End Time (1 mark) **

A focus session may still be running when its record is first created. Therefore, its end\_time must initially be allowed to contain no value. Page **3** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027 Complete the column definition: end\_time \[ BLANK A2 \], Select the correct answer:

# • • A. DATETIME NULL

# • • B. DATETIME NOT NULL

# • • C. INT AUTO\_INCREMENT

**Explanation:** Explain what the selected definition allows, why it is necessary for an active session and how the application updates the value when the session finishes.

**Q3. Retrieving a Student's Completed Sessions (1 mark) **

The Session History screen must display completed sessions only.

Assume that the sessions table contains a column named status. Complete the query: SELECT \* FROM sessions WHERE \[ BLANK A3 \] = 'completed'; Select the correct answer: - • A. status - • B. habit\_id - • C. start\_time

**Explanation:** Explain what the condition does, why it is useful and how it filters the session history.

**Q4. Improving Session History Performance (1 mark) **

As students use FocusFlow, the number of recorded sessions increases. The application frequently retrieves sessions ordered by their start time.

Which SQL command creates an index on start\_time? Select the correct answer:

- • A. CREATE INDEX idx\_sessions\_start\_time ON sessions(start\_time); - • B. DROP INDEX sessions;

- • C. ALTER TABLE sessions DELETE start\_time;

**Explanation:** Explain what an index does, why it is useful for session history and how it can improve query performance.

**Q5. Saving a Session and Updating Its Habit Together (1 mark) **

When a focus session is completed, FocusFlow must:

1. Insert the completed session into sessions. Page **4** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

2. Update the corresponding habit's completed-session counter.

Both operations must succeed together. If one fails, the changes should be cancelled.

Which SQL command cancels the changes made in the current transaction? Select the correct answer:

# • • A. COMMIT

# • • B. ROLLBACK

# • • C. CREATE

**Explanation:** Explain what the selected command does, why it is important for data consistency and how it works with COMMIT.

# PART B: FLUTTER AND DART DEVELOPMENT (7 MARKS) **Technology:** Flutter and Dart **Q6. Starting a Focus Timer (1 mark) **

In FocusTimerScreen, the student presses the Start button. The application must record the current date and time so that elapsed time can be calculated later. Complete the statement: final startTime = \[ BLANK B6 \]; Select the correct answer: - • A. DateTime.now() - • B. Timer.cancel() - • C. Navigator.pop(context)

**Explanation:** Explain what the selected method returns, why the timestamp is important and how FocusFlow uses it to calculate elapsed time.

**Q7. Updating the Timer Display Periodically (1 mark) **

While the focus timer is running, the interface must refresh periodically to display the updated remaining time. Complete the timer initialization: \_timer = Timer.periodic( const Duration(seconds: 1), (timer) \{

# \[ BLANK B7 \]; \}, Page **5** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027 ); Select the correct answer: - • A. setState(() \{\}); - • B. Navigator.pop(context); - • C. dispose();

**Explanation:** Explain what the selected instruction does, why the interface must be refreshed and how Flutter rebuilds the affected widget.

**Q8. Stopping the Timer When a Screen Is Removed (1 mark) **

When the FocusTimerScreen is permanently removed from the widget tree, its periodic timer should be cancelled to prevent unnecessary background execution. Complete the dispose() method: @override void dispose() \{

# \[ BLANK B8 \]; super.dispose(); \} Select the correct answer: - • A. \_timer?.cancel() - • B. \_timer = Timer.periodic(...) - • C. setState(() \{\})

**Explanation:** Explain what the selected method does, why resource cleanup is necessary and how it prevents the timer from continuing after the screen is disposed.

**Q9. Loading Local Sessions Asynchronously (1 mark) **

When the student opens the Session History screen, FocusFlow retrieves the stored sessions from the local database.

The repository method getAllSessions() returns a Future\<List\<StudySession\>\>. Complete the statement: final sessions = \[ BLANK B9 \]; Select the correct answer:

- • A. await sessionRepository.getAllSessions() - • B. setState(() \{\}) - • C. Navigator.push(context, route) Page **6** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

**Explanation:** Explain what await does, why it is needed when accessing the local database and how it allows the application to wait for the result without blocking the interface.

**Q10. Safely Updating State After an Asynchronous Operation (1 mark) **

A database operation may finish after the user has already left the current screen.

Before calling setState() after an asynchronous operation, the application should verify that the widget is still mounted. Complete the condition:

final sessions = await repository.getAllSessions();

# if (\[ BLANK B10 \]) \{ setState(() \{ \_sessions = sessions; \}); \} Select the correct answer: - • A. mounted - • B. isRunning - • C. Navigator.canPop(context)

**Explanation:** Explain what mounted represents, why it is important after asynchronous operations and how it prevents updating a disposed widget.

**Q11. Calculating the Total Study Duration (1 mark) **

The Statistics screen must display the total number of minutes spent studying.

Assume that sessions is a list of completed sessions and each session has a durationMinutes property of type int. Complete the calculation:

final totalMinutes = sessions.\[ BLANK B11 \](

(total, session) =\> total + session.durationMinutes, 0, ); Select the correct answer: - • A. fold - • B. where Page **7** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027 - • C. firstWhere

**Explanation:** Explain what the selected method does, why it is appropriate for calculating total study time and how the accumulator produces the final value.

**Q12. Exporting Study History as CSV (1 mark) **

The student selects Export History from the FocusFlow settings. The application must generate a CSV representation of the session records. Complete the CSV header: final csvContent = \[

# \[ BLANK B12 \],...sessionRows, \]; Select the correct answer:

- • A. \['Date', 'Habit', 'Duration (minutes)', 'Status'\]

- • B. \['Image', 'Password', 'JWT', 'Token'\]

- • C. \['Widget', 'Build', 'Context', 'State'\]

**Explanation:** Explain what the header represents, why it is needed and how it helps organize exported session information into columns.

# PART C: BACKEND AND CLOUD BACKUP INTEGRATION (4 MARKS)

**Technology:** Node.js, Express.js and MariaDB

**Q13. Retrieving a Specific Cloud Backup (1 mark) **

A student opens the Cloud Backup screen and selects a previously saved backup. The backend must retrieve that backup using its ID. Complete the route:

router.get('/:id', verifyToken, async (req, res, next) =\> \{

const backup = await BackupModel.\[ BLANK C13 \]( req.params.id, req.user.id ); \}); Select the correct answer: - • A. getByIdAndUser Page **8** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027 - • B. deleteAll - • C. createUser

**Explanation:** Explain what the selected model method should do, why the user ID must also be checked and how this prevents one student from retrieving another student's backup.

**Q14. Validating Backup Data Before Restoration (1 mark) **

Before restoring a cloud backup, FocusFlow must verify that the backup payload contains valid data. Assume the received payload is a JSON string. Complete the validation operation: let backupData; try \{ backupData = \[ BLANK C14 \]; \} catch (error) \{ return res.status(400).json(\{ success: false, message: 'Invalid backup data.' \}); \} Select the correct answer: - • A. JSON.parse(data\_payload) - • B. JSON.stringify(data\_payload) - • C. bcrypt.hash(data\_payload, 10)

**Explanation:** Explain what the selected method does, why the payload must be parsed before restoration and how the backend detects invalid JSON.

**Q15. Protecting an Existing Backup During Restoration (1 mark) **

A student restores an older cloud backup. The application must not accidentally create duplicate backup records when the same backup is uploaded again after an interrupted network connection. Which approach is most appropriate? Select the correct answer:

- • A. Use a stable backup ID and perform an update-or-insert operation (upsert).

- • B. Generate a new backup ID every time a request is retried.

- • C. Delete all existing backups before every upload. Page **9** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

**Explanation:** Explain what an upsert operation does, why it is useful in an offline-first application and how a stable identifier prevents duplicate records.

**Q16. Handling a Missing Cloud Backup (1 mark) **

A student requests a backup that does not exist or is not accessible to their account. Which HTTP status should the backend return? Select the correct answer: - • A. 404 Not Found - • B. 201 Created - • C. 500 Internal Server Error

**Explanation:** Explain what the selected status means, why it is appropriate and how it helps the frontend respond to an unavailable backup.

# PART D: APPLICATION TESTING AND QUALITY ASSURANCE (4 MARKS)

**Technology:** Flutter Test, Dart and HTTP testing

**Q17. Testing the Focus Timer Display (1 mark) **

The development team wants to verify that the FocusTimerScreen displays the text Start Focus Session when the timer has not started. Complete the Flutter widget test assertion:

testWidgets('displays the start button', (tester) async \{ await tester.pumpWidget( const MaterialApp(home: FocusTimerScreen()), ); expect(

# \[ BLANK D17 \], findsOneWidget, ); \}); Select the correct answer: - • A. find.text('Start Focus Session')

- • B. screen.getByText('Start Focus Session') - • C. find.byType(Database) Page **10** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

**Explanation:** Explain what the selected finder does, why it is appropriate and how findsOneWidget verifies the interface. **Q18. Testing Timer Interaction (1 mark) **

The development team wants to verify that tapping the Start button changes the timer interface. Complete the test interaction: await tester.tap(

# \[ BLANK D18 \], ); await tester.pump(); Select the correct answer: - • A. find.text('Start Focus Session') - • B. find.byType(SQLiteDatabase) - • C. find.byType(MaterialApp)

**Explanation:** Explain what the selected finder identifies, why the button must be tapped and how pump() processes the resulting widget update.

**Q19. Testing Timer Recovery After Reopening the Application (1 mark) **

A student starts a 25-minute focus session, minimizes the application and returns after several minutes.

The development team wants to verify that the timer displays the correct remaining time instead of restarting from 25 minutes. Which testing approach is most appropriate? Select the correct answer:

- • A. Save a start timestamp, simulate a later current time and verify the calculated remaining  duration.

- • B. Verify only that the Start button is visible.

- • C. Restart the application and always reset the timer to 25 minutes.

**Explanation:** Explain what the test verifies, why timestamp-based recovery is important and how the test can simulate elapsed time without waiting for several minutes.

**Q20. Testing Offline Functionality (1 mark) **

A student disables Wi-Fi and mobile data but continues using FocusFlow.

Which test best verifies the application's offline-first requirement? Select the correct answer:

- • A. Create a habit, start a focus session, complete it and verify that the session is stored locally  without internet access. Page **11** of **11**

# TUTORIAL3 BY AZOBOU FOR 2026-2027

- • B. Verify that the cloud backup API returns HTTP 200 while the device is offline.

- • C. Verify that the application cannot open without an internet connection.

**Explanation:** Explain what offline functionality means, why local operations must remain independent of the backend and how this test verifies that requirement.