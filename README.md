# UNIT I – PART C
## Programming Mobile Devices (19AI540) – Questions and Answers

**Exam-friendly notes:** Simple and shortened answers with important keywords, steps, examples, and essential code snippets. Prepared from the Unit I Part C section of the uploaded Programming Mobile Devices answer key.

---

## Q1. Explain in detail about the components of the Room Persistence Library.

### Answer
**Room Persistence Library** is part of Android Jetpack. It provides an easy layer over **SQLite** to store and manage data. It reduces extra code and checks SQL queries during compilation.

### Three main components

1. **Entity (`@Entity`)**
   - Represents a database **table**.
   - Each object represents one row.
   - `@PrimaryKey` identifies each row uniquely.
   - `@ColumnInfo` changes a column name.
   - `@Ignore` prevents a field from being stored.

2. **Data Access Object – DAO (`@Dao`)**
   - Contains methods to access the database.
   - `@Insert` – adds records.
   - `@Update` – modifies records.
   - `@Delete` – removes records.
   - `@Query` – performs SQL queries.

3. **Database (`@Database`)**
   - Main access point to the database.
   - Must be an abstract class extending `RoomDatabase`.
   - Specifies entities and database version.
   - Provides DAO objects.
   - Created using `Room.databaseBuilder()`.

### How they work
1. The application gets a DAO from the Database class.
2. DAO methods perform database operations.
3. Room converts database rows into Entity objects.

**Key points:** Room, SQLite, Entity, DAO, Database, `@Insert`, `@Update`, `@Delete`, `@Query`.

---

## Q2. Explain SQLite Database architecture. Describe SQLiteOpenHelper, Database Contract, Cursor, and ContentValues with suitable examples.

### Answer
**SQLite** is a lightweight, serverless, local relational database used in Android. It stores data in **tables** and supports CRUD operations.

### Working / Architecture
- Application communicates with SQLite through `SQLiteOpenHelper`.
- **Database Contract** defines table and column names.
- **ContentValues** stores values before insert or update.
- **Cursor** reads query results.
- **SQLiteDatabase** performs database operations.

### 1. SQLiteOpenHelper
It manages database creation and version control.

**Important methods:**
- `onCreate()` – creates the database tables.
- `onUpgrade()` – upgrades the database when its version changes.
- `getReadableDatabase()` – opens a readable database.
- `getWritableDatabase()` – opens a writable database.

**Example:**
```java
public class DBHelper extends SQLiteOpenHelper {
    public DBHelper(Context context) {
        super(context, "StudentDB", null, 1);
    }

    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE Student(" +
                   "id INTEGER PRIMARY KEY, name TEXT)");
    }

    @Override
    public void onUpgrade(SQLiteDatabase db,
                          int oldVersion, int newVersion) {
        db.execSQL("DROP TABLE IF EXISTS Student");
        onCreate(db);
    }
}
```

### 2. Database Contract
A Contract class stores **table names and column names as constants**. It avoids spelling mistakes and makes code easy to maintain.

```java
public class StudentContract {
    public static class StudentEntry {
        public static final String TABLE_NAME = "Student";
        public static final String COLUMN_ID = "id";
        public static final String COLUMN_NAME = "name";
    }
}
```

### 3. Cursor
A **Cursor** reads and moves through records returned by an SQLite query.

Important methods: `moveToFirst()`, `moveToNext()`, `getString()`, `getInt()`, `close()`.

```java
Cursor cursor = db.rawQuery(
    "SELECT * FROM Student", null);

while (cursor.moveToNext()) {
    String name = cursor.getString(1);
}
cursor.close();
```

### 4. ContentValues
**ContentValues** stores data as key-value pairs. It is used for inserting and updating records.

```java
ContentValues values = new ContentValues();
values.put("name", "Rahul");
values.put("age", 20);

db.insert("Student", null, values);
```

**Key points:** SQLiteOpenHelper – database creation/version; Contract – names; Cursor – read results; ContentValues – insert/update values.

---

## Q3. Discuss SQL Injection attacks in SQLite databases. Explain techniques to prevent SQL Injection with examples.

### Answer
**SQL Injection** is an attack in which a person enters harmful SQL statements through user input. It may allow unauthorized access, modification, or deletion of database information.

### Vulnerable query
Directly joining user input with an SQL query is unsafe.

```java
String query = "SELECT * FROM User WHERE username='" +
    username + "' AND password='" + password + "'";

Cursor cursor = db.rawQuery(query, null);
```

An attacker may enter SQL conditions such as `' OR '1'='1` to make a condition always true.

### Effects of SQL Injection
- Unauthorized access to data.
- Bypasses user authentication.
- Modifies or deletes records.
- Exposes sensitive information.
- Damages database integrity.

### Prevention techniques

1. **Use Parameterized Queries:** Keep user input separate from SQL commands.
```java
Cursor cursor = db.query(
    "User", null,
    "username=? AND password=?",
    new String[]{username, password},
    null, null, null);
```

2. **Validate User Input:**
   - Accept only valid characters.
   - Check input length.
   - Reject unexpected input.

3. **Use Prepared Statements:**
   - Prepare the SQL query first.
   - Bind user values separately.
   - Helps prevent SQL Injection.

4. **Restrict User Privileges:**
   - Give the application only the required database access.
   - Protect sensitive tables.

**Conclusion:** Use parameterized queries, input validation, and restricted access to protect SQLite databases.

**Key points:** SQL Injection, malicious input, unauthorized access, parameterized query, validation, prepared statements.

---

## Q4. Explain CRUD operations in SQLite. Illustrate Insert, Update, Delete, and Query operations with code snippets.

### Answer
**CRUD** means **Create, Read, Update, and Delete**. These are the four basic operations used to manage database records in Android SQLite.

| Operation | Purpose | SQLite method |
|---|---|---|
| Create | Add a new record | `insert()` |
| Read | Retrieve records | `query()` / `rawQuery()` |
| Update | Modify a record | `update()` |
| Delete | Remove a record | `delete()` |

### 1. Create – Insert
Adds a new record. `ContentValues` stores the column values.

```java
ContentValues values = new ContentValues();
values.put("name", "Rahul");
values.put("age", 20);

db.insert("Student", null, values);
```

### 2. Read – Query
Retrieves records. A **Cursor** reads the result.

```java
Cursor cursor = db.query(
    "Student", null, null, null,
    null, null, null);

while (cursor.moveToNext()) {
    String name = cursor.getString(1);
}
cursor.close();
```

### 3. Update
Changes an existing record based on a condition.

```java
ContentValues values = new ContentValues();
values.put("age", 22);

db.update("Student", values,
          "id=?", new String[]{"1"});
```

### 4. Delete
Removes a record based on a condition.

```java
db.delete("Student", "id=?",
          new String[]{"1"});
```

**Conclusion:** SQLite uses `insert()`, `query()`, `update()`, and `delete()` to perform CRUD operations.

**Key points:** CRUD, ContentValues, Cursor, SQLiteDatabase.

---

## Q5. Describe the process of integrating Firebase Realtime Database into an Android application. Explain the configuration steps.

### Answer
**Firebase Realtime Database** is a cloud-hosted **NoSQL database** from Google. It stores data in a **JSON tree** and synchronizes data across connected devices in real time.

### Steps to integrate Firebase

1. **Create a Firebase Project**
   - Open Firebase Console.
   - Click Create Project.
   - Enter the project name and complete setup.

2. **Register Android Application**
   - Select Add App → Android.
   - Enter the Android application's package name.
   - Register the app.

3. **Download Configuration File**
   - Download `google-services.json`.
   - Copy it into the Android Studio project's `app/` folder.
   - This file connects the app with Firebase.

4. **Add Firebase SDK**
   - Add the required Firebase dependencies in the Gradle files.

5. **Synchronize Project**
   - Click **Sync Project with Gradle Files**.
   - Android Studio downloads the required libraries.

6. **Create Realtime Database**
   - Open Realtime Database in Firebase Console.
   - Click Create Database.
   - Choose the database location.
   - Select Test Mode or Locked Mode and complete setup.

**Conclusion:** After configuration, the Android application can connect to Firebase Realtime Database and store or synchronize data.

**Key points:** Firebase Console, Create Project, Register App, `google-services.json`, Firebase SDK, Gradle Sync, Realtime Database.

---

## Q6. Explain Firebase Realtime Database architecture. Discuss adding, modifying, deleting, and querying data with examples.

### Answer
**Firebase Realtime Database** is a cloud-based NoSQL database. It stores information in a **JSON tree** and automatically synchronizes changes with connected devices.

### Architecture / Working
1. Android application communicates using the **Firebase SDK**.
2. `DatabaseReference` points to a location in the database.
3. Data is stored in the cloud as JSON.
4. When data changes, Firebase synchronizes it with connected devices.
5. `ValueEventListener` receives data updates.

### 1. Adding Data
Use `setValue()` to add data.

```java
FirebaseDatabase database =
    FirebaseDatabase.getInstance();

DatabaseReference ref =
    database.getReference("Students");

ref.child("101").setValue("Rahul");
```

### 2. Modifying Data
Use `setValue()` or `updateChildren()`.

```java
DatabaseReference ref =
    FirebaseDatabase.getInstance()
    .getReference("Students");

ref.child("101").setValue("Rohit");
```

### 3. Deleting Data
Use `removeValue()`.

```java
DatabaseReference ref =
    FirebaseDatabase.getInstance()
    .getReference("Students");

ref.child("101").removeValue();
```

### 4. Querying / Retrieving Data
Use `ValueEventListener`.

```java
DatabaseReference ref =
    FirebaseDatabase.getInstance()
    .getReference("Students");

ref.addValueEventListener(new ValueEventListener() {
    @Override
    public void onDataChange(DataSnapshot snapshot) {
        for (DataSnapshot data : snapshot.getChildren()) {
            System.out.println(data.getValue());
        }
    }

    @Override
    public void onCancelled(DatabaseError error) {
    }
});
```

**Key points:** JSON tree, Firebase SDK, DatabaseReference, `setValue()`, `updateChildren()`, `removeValue()`, `ValueEventListener`.

---

## Q7. Explain Firebase Database Security Rules. Discuss different access control mechanisms with suitable examples.

### Answer
**Firebase Database Security Rules** control who can **read, write, and modify** data in Firebase Realtime Database. They protect information from unauthorized access. Rules are written in JSON format.

### Purpose
- Control read and write access.
- Authenticate users.
- Protect sensitive data.
- Prevent unauthorized changes.
- Improve database security.

### Access control mechanisms

#### 1. Public Read and Write
Allows everyone to read and write. Mainly used for testing.

```json
{
  "rules": {
    ".read": true,
    ".write": true
  }
}
```

#### 2. Authenticated User Access
Only signed-in users can access the database.

```json
{
  "rules": {
    ".read": "auth != null",
    ".write": "auth != null"
  }
}
```

#### 3. Read-Only Access
Everyone can read, but nobody can write.

```json
{
  "rules": {
    ".read": true,
    ".write": false
  }
}
```

#### 4. Write-Only Access
Users can write but cannot read.

```json
{
  "rules": {
    ".read": false,
    ".write": true
  }
}
```

#### 5. User-Specific Access
Users can access only their own data.

```json
{
  "rules": {
    "Users": {
      "$uid": {
        ".read": "auth.uid == $uid",
        ".write": "auth.uid == $uid"
      }
    }
  }
}
```

#### 6. Data Validation Rules
Checks whether required data is present and valid.

```json
{
  "rules": {
    "Students": {
      ".validate": "newData.hasChildren(['name','age'])"
    }
  }
}
```

**Conclusion:** Firebase Security Rules protect database data by controlling access and validating information. Public access rules should be used only for testing, not for production applications.

**Key points:** Read, Write, Authentication, User-specific access, Data validation, JSON rules.

---

## Q8. Compare Room Database, SQLite Database, and Firebase Realtime Database with suitable examples.

### Answer
Android provides different databases for storing application data.

- **Room:** Android Jetpack library and abstraction layer over SQLite.
- **SQLite:** Local relational database.
- **Firebase Realtime Database:** Cloud-based NoSQL database with real-time synchronization.

### Comparison

| Feature | Room | SQLite | Firebase Realtime Database |
|---|---|---|---|
| Type | ORM over SQLite | Relational | Cloud NoSQL |
| Storage | Local device | Local device | Cloud |
| Data format | Objects and tables | Tables and rows | JSON tree |
| SQL knowledge | Minimal | Required | Not required |
| Internet | Not required | Not required | Needed for cloud synchronization |
| Real-time sync | No | No | Yes |
| Offline support | Yes | Yes | Offline cache support |
| Best use | Modern Android apps | Small local databases | Real-time applications |

### 1. Room Database
Room provides an easy way to work with SQLite using annotations such as `@Entity`, `@Dao`, and `@Database`.

**Example:**
```java
@Entity
public class Student {
    @PrimaryKey
    int id;
    String name;
}
```

**Applications:** Student management, notes, inventory, library management.

### 2. SQLite Database
SQLite stores data locally in tables. Developers write SQL queries directly.

**Example:**
```java
ContentValues values = new ContentValues();
values.put("name", "Rahul");
db.insert("Student", null, values);
```

**Applications:** Banking, hospital, employee management, billing systems.

### 3. Firebase Realtime Database
Firebase stores data in a cloud JSON tree and synchronizes changes in real time.

**Example:**
```java
DatabaseReference ref =
    FirebaseDatabase.getInstance()
    .getReference("Students");

ref.child("101").setValue("Rahul");
```

**Applications:** Chat apps, online shopping, food delivery, live tracking, IoT.

### Conclusion
Choose **Room** for modern local Android storage, **SQLite** for direct SQL-based local storage, and **Firebase** for cloud storage and real-time data sharing.

**Key points:** Room – local and easy; SQLite – local relational database; Firebase – cloud and real-time.

---

## Q9. Design an Android application for Student Management using Room Database to perform CRUD operations. Explain the architecture with code snippets.

### Answer
A **Student Management Application** using Room stores student details locally. Room uses three main components: **Entity, DAO, and Database**. It supports CRUD operations.

### Architecture
`Activity → DAO → Room Database → SQLite`

### Step 1: Create Entity (`Student.java`)
Entity represents the Student table.

```java
@Entity
public class Student {
    @PrimaryKey(autoGenerate = true)
    public int id;

    public String name;
    public int age;
}
```

### Step 2: Create DAO Interface
DAO contains CRUD methods.

```java
@Dao
public interface StudentDao {
    @Insert
    void insert(Student student);

    @Update
    void update(Student student);

    @Delete
    void delete(Student student);

    @Query("SELECT * FROM Student")
    List<Student> getAllStudents();
}
```

### Step 3: Create Room Database

```java
@Database(entities = {Student.class}, version = 1)
public abstract class AppDatabase extends RoomDatabase {
    public abstract StudentDao studentDao();
}
```

### Step 4: Create Database Instance

```java
AppDatabase db = Room.databaseBuilder(
    getApplicationContext(),
    AppDatabase.class,
    "StudentDB")
    .build();
```

### Step 5: Insert Student – Create

```java
Student s = new Student();
s.name = "Rahul";
s.age = 20;

db.studentDao().insert(s);
```

### Step 6: Retrieve Student – Read

```java
List<Student> students =
    db.studentDao().getAllStudents();
```

### Step 7: Update Student

```java
student.name = "Rohit";
student.age = 21;

db.studentDao().update(student);
```

### Step 8: Delete Student

```java
db.studentDao().delete(student);
```

**Conclusion:** Room uses Entity, DAO, and Database to perform student record CRUD operations easily.

**Key points:** Student Entity, `@PrimaryKey`, DAO, `@Insert`, `@Update`, `@Delete`, `@Query`, RoomDatabase.

---

## Q10. Explain the complete process of structured data storage in Android. Compare Room, SQLite, and Firebase databases and justify their suitable applications.

### Answer
**Structured data storage** means storing, organizing, retrieving, and managing data in an organized format. Android commonly uses **Room, SQLite, and Firebase Realtime Database**.

### Process of structured data storage

1. **Data Collection**
   - User enters information.
   - Example: Student ID, Name, Age, Department.

2. **Data Validation**
   - Check empty fields and invalid values.
   - Use parameterized queries to prevent SQL Injection.

3. **Database Selection**
   - Room – local structured storage.
   - SQLite – local SQL database.
   - Firebase – cloud-based real-time storage.

4. **Store Data**
   - Room uses DAO methods.
   - SQLite uses SQL commands.
   - Firebase uses `DatabaseReference`.

5. **Retrieve Data**
   - Read stored records and display them in the application.

6. **Update Data**
   - Modify existing records when the user edits information.

7. **Delete Data**
   - Remove unwanted records.

### Comparison

| Feature | Room | SQLite | Firebase Realtime Database |
|---|---|---|---|
| Database type | ORM over SQLite | Relational | Cloud NoSQL |
| Storage | Local device | Local device | Cloud |
| Data format | Objects and tables | Tables and rows | JSON tree |
| Internet | Not required | Not required | Required for cloud synchronization |
| SQL knowledge | Minimal | Required | Not required |
| Real-time updates | No | No | Yes |
| Offline support | Yes | Yes | Offline cache |
| Best for | Modern Android apps | Small local databases | Real-time applications |

### Suitable applications and reasons

**1. Room Database**
- Applications: Student management, note-taking, inventory, library management.
- Reason: Easy development, annotations, compile-time SQL validation, local storage.

**2. SQLite Database**
- Applications: Banking, hospital management, employee management, billing.
- Reason: Direct SQL support, lightweight, fast local storage, control over queries.

**3. Firebase Realtime Database**
- Applications: Chat apps, online shopping, food delivery, multiplayer games, live tracking, IoT.
- Reason: Cloud-hosted, real-time synchronization, automatic updates, supports multiple users.

### Conclusion
- Choose **Room** for easy and modern local storage.
- Choose **SQLite** when direct SQL control is required.
- Choose **Firebase** when cloud storage and real-time synchronization are needed.

**Key points:** Data collection, validation, database selection, storage, retrieval, update, delete; Room, SQLite, Firebase.

---

## QUICK REVISION – UNIT I PART C

| Q.No. | Topic | Important keywords |
|---|---|---|
| 1 | Room components | Entity, DAO, Database |
| 2 | SQLite architecture | SQLiteOpenHelper, Contract, Cursor, ContentValues |
| 3 | SQL Injection | Parameterized query, validation, prepared statement |
| 4 | SQLite CRUD | Insert, Read, Update, Delete |
| 5 | Firebase integration | Firebase Console, JSON file, SDK, Gradle |
| 6 | Firebase operations | DatabaseReference, setValue, removeValue, Listener |
| 7 | Firebase Security Rules | Read, Write, Authentication, Validation |
| 8 | Database comparison | Room, SQLite, Firebase |
| 9 | Student Management using Room | Entity, DAO, Database, CRUD |
| 10 | Structured data storage | Collection, Validation, Store, Retrieve, Update, Delete |

### Important code methods to remember

| Class / Method | Purpose |
|---|---|
| `@Entity` | Defines a table |
| `@Dao` | Defines database operations |
| `@Database` | Defines Room database |
| `@Insert` | Inserts a record |
| `@Update` | Updates a record |
| `@Delete` | Deletes a record |
| `@Query` | Executes a query |
| `onCreate()` | Creates SQLite tables |
| `onUpgrade()` | Upgrades SQLite database |
| `ContentValues` | Stores column values |
| `Cursor` | Reads query results |
| `setValue()` | Adds or changes Firebase data |
| `removeValue()` | Deletes Firebase data |
| `ValueEventListener` | Reads Firebase updates |

### Exam writing tip
For a 12-mark answer, write:
1. **Introduction / Definition**
2. **Main components or steps**
3. **Important explanation**
4. **Suitable code or example**
5. **Conclusion**

Underline the **bold keywords** and important method names. For code-based questions, write the main code snippets and explain what each method does.

---
**END OF UNIT I – PART C**
