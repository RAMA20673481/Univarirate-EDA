# UNIT II – PART C
## Programming Mobile Devices (19AI540) – Questions and Answers

**Exam-friendly notes:** Simple explanations, highlighted keywords, important steps, and short code snippets based on the uploaded Unit II question bank and answer key. These notes retain the main points needed for university exams.

---

## Q1. Explain the architecture of HTTP communication in Android. Discuss HTTP GET and HTTP POST requests with suitable examples.

### Answer
**HTTP (HyperText Transfer Protocol)** is used by Android applications to communicate with web servers through the Internet. It helps an app send and receive data.

### HTTP Architecture / Working
1. User performs an action in the Android application.
2. App sends an **HTTP request** to the server.
3. Server processes the request.
4. Server accesses the database if needed.
5. Server sends an **HTTP response**, usually JSON or XML.
6. App receives and displays the response.

**Flow:** Android App → HTTP Request → Web Server → Database → HTTP Response → Android App

### 1. HTTP GET Request
**GET** is used to retrieve data from a server without changing server data.

**Features:**
- Retrieves data.
- Parameters are included in the URL.
- Generally safe and idempotent.
- URL length is limited.
- Not suitable for sensitive information because URL data may be visible.

**Example URL:** `https://example.com/api/student?id=101`

```java
URL url = new URL(
    "https://example.com/api/student?id=101");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();

connection.setRequestMethod("GET");
```

**Uses:** Fetch student details, weather information, product lists, and search results.

### 2. HTTP POST Request
**POST** is used to send data from the app to the server. It is commonly used to create records.

**Features:**
- Sends data in the request body.
- Suitable for larger data.
- Used for form submission and inserting records.
- HTTPS should be used to protect sensitive data; POST alone does not provide encryption.

```java
URL url = new URL(
    "https://example.com/api/student");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();

connection.setRequestMethod("POST");
connection.setDoOutput(true);

OutputStream os = connection.getOutputStream();
os.write("name=Rahul&age=20".getBytes());
os.close();
```

**Uses:** User registration, login form submission, uploading forms, and saving student records.

### GET vs POST

| GET | POST |
|---|---|
| Retrieves data | Sends data |
| Data is in URL | Data is in request body |
| Used for reading | Commonly used for creating/submitting |
| URL length is limited | Suitable for larger request data |

**Conclusion:** HTTP GET retrieves information, while HTTP POST sends information to the server.

---

## Q2. Describe the process of consuming HTTP services in Android applications. Explain the steps involved in sending and receiving data from a web server.

### Answer
**Consuming HTTP services** means communicating with a remote web server or REST API to send and receive data. The response is commonly in **JSON or XML** format.

### Steps

1. **Obtain Internet Permission**
   Add permission in `AndroidManifest.xml`.

```xml
<uses-permission
    android:name="android.permission.INTERNET"/>
```

2. **Create the HTTP Request**

```java
URL url = new URL(
    "https://example.com/api/students");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();
```

3. **Select Request Method**
   - GET – retrieve data.
   - POST – send new data.
   - PUT – update data.
   - DELETE – remove data.

```java
connection.setRequestMethod("GET");
```

4. **Send Data (POST)**

```java
connection.setRequestMethod("POST");
connection.setDoOutput(true);

OutputStream os = connection.getOutputStream();
os.write("name=Rahul&age=20".getBytes());
os.close();
```

5. **Connect to Server**

```java
connection.connect();
```

6. **Receive Server Response**

```java
InputStream input = connection.getInputStream();
```

7. **Read the Response**

```java
BufferedReader reader = new BufferedReader(
    new InputStreamReader(input));

String line;
while ((line = reader.readLine()) != null) {
    System.out.println(line);
}
```

8. **Parse the Response**
   Convert received JSON or XML data into usable application data.

Example JSON:
```json
{
  "id": 101,
  "name": "Rahul",
  "age": 20
}
```

9. **Handle Exceptions**
   Common exceptions:
   - `IOException`
   - `MalformedURLException`
   - `SocketTimeoutException`
   - `UnknownHostException`

10. **Close Connection**

```java
reader.close();
connection.disconnect();
```

**Conclusion:** HTTP services allow Android apps to exchange data with web servers. Network operations should run on a background thread, not the main UI thread.

**Key points:** Internet permission, URL, HttpURLConnection, GET/POST, response, JSON/XML, exception handling, disconnect.

---

## Q3. Explain Interprocess Communication (IPC) in Android. Describe how a client application communicates with a service using IPC.

### Answer
**IPC (Interprocess Communication)** allows different Android applications or processes to communicate and exchange data. Android apps run in separate processes, so IPC is needed to share services and information.

### Features of IPC
- Communication between different applications.
- Sharing data and services.
- Uses the **Binder framework**.
- Supports synchronous and asynchronous communication.
- Improves code reuse and modularity.

### Client–Service Communication Steps

**Step 1: Create a Service**

```java
public class MyService extends Service {

    private final IBinder binder = new LocalBinder();

    public class LocalBinder extends Binder {
        MyService getService() {
            return MyService.this;
        }
    }

    @Override
    public IBinder onBind(Intent intent) {
        return binder;
    }

    public int add(int a, int b) {
        return a + b;
    }
}
```

**Step 2: Define AIDL (for remote services)**

```java
interface ICalculator {
    int add(int a, int b);
}
```

AIDL defines the methods that a remote client can call.

**Step 3: Bind the Service**

```java
Intent intent = new Intent(this, MyService.class);

bindService(intent, connection, BIND_AUTO_CREATE);
```

**Step 4: Create ServiceConnection**

```java
private ServiceConnection connection =
    new ServiceConnection() {

    @Override
    public void onServiceConnected(
        ComponentName name, IBinder service) {
        // Service connected
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
        // Service disconnected
    }
};
```

**Step 5: Access Service Methods**

For a local service, obtain the service through its Binder and call its method. For a remote AIDL service:

```java
int result = calculator.add(10, 20);
```

**Step 6: Receive Response**
The service returns the result and the client displays it.

**Step 7: Unbind Service**

```java
unbindService(connection);
```

**Conclusion:** IPC allows Android processes to communicate using Binder, Messenger, Intents, and AIDL.

**Key points:** IPC, Binder, Service, AIDL, bindService(), ServiceConnection, unbindService().

---

## Q4. Describe the implementation of an AIDL Interface in Android. Explain the steps involved in creating and using AIDL services with appropriate code snippets.

### Answer
**AIDL (Android Interface Definition Language)** allows one Android application (client) to communicate with another application's service (server). It supports **IPC through the Binder framework**.

### Features
- Communication between applications.
- Remote method calling.
- Uses Binder.
- Exchanges data between processes.
- Useful for sharing services.

### Steps to Implement AIDL

**Step 1: Create AIDL File**

Create `ICalculator.aidl` inside the `aidl` folder.

```java
interface ICalculator {
    int add(int a, int b);
}
```

It defines the methods available to the client.

**Step 2: Implement the Service**

```java
public class CalculatorService extends Service {

    private final ICalculator.Stub binder =
        new ICalculator.Stub() {

        @Override
        public int add(int a, int b) {
            return a + b;
        }
    };

    @Override
    public IBinder onBind(Intent intent) {
        return binder;
    }
}
```

**Step 3: Register the Service**

In `AndroidManifest.xml`:

```xml
<service
    android:name=".CalculatorService"
    android:exported="true"/>
```

**Step 4: Bind the Service from Client**

```java
Intent intent = new Intent();
intent.setClassName(
    "com.example.server",
    "com.example.server.CalculatorService");

bindService(intent, connection,
    Context.BIND_AUTO_CREATE);
```

**Step 5: Create ServiceConnection**

```java
private ServiceConnection connection =
    new ServiceConnection() {

    @Override
    public void onServiceConnected(
        ComponentName name, IBinder service) {
        calculator =
            ICalculator.Stub.asInterface(service);
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
    }
};
```

**Step 6: Call Remote Method**

```java
int result = calculator.add(10, 20);
```

The service calculates and returns the result.

**Step 7: Unbind Service**

```java
unbindService(connection);
```

**Conclusion:** AIDL defines a common interface and allows client applications to call methods of a remote Android service using Binder.

**Key points:** AIDL file, ICalculator, Stub, Binder, Service, bindService(), remote method, unbindService().

---

## Q5. Design an Android application that communicates with a remote web service using HTTP requests. Explain the application architecture with suitable code snippets.

### Answer
An Android application communicates with a **remote web service or REST API** using HTTP requests. **GET** retrieves data and **POST** sends data. The server usually returns JSON data.

### Application Architecture

**Flow:** Activity (UI) → HTTP Client → REST API / Web Server → Database → JSON Response → Activity

Main components:
- **Activity (UI):** Accepts input and displays results.
- **HTTP Client:** Sends GET and POST requests.
- **Web Service:** Processes requests.
- **Database:** Stores and retrieves data.
- **JSON Response:** Sends results to the app.

### Example: Student Information App

Functions:
- Retrieve student details.
- Add a student record.
- Display server data.

**Step 1: Add Internet Permission**

```xml
<uses-permission
    android:name="android.permission.INTERNET"/>
```

**Step 2: Create HTTP GET Request**

```java
URL url = new URL(
    "https://example.com/api/student");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();

connection.setRequestMethod("GET");
```

**Step 3: Read Server Response**

```java
BufferedReader reader = new BufferedReader(
    new InputStreamReader(connection.getInputStream()));

String line;
while ((line = reader.readLine()) != null) {
    System.out.println(line);
}
```

**Step 4: Send HTTP POST Request**

```java
URL url = new URL(
    "https://example.com/api/student");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();

connection.setRequestMethod("POST");
connection.setDoOutput(true);

OutputStream os = connection.getOutputStream();
os.write("name=Rahul&age=20".getBytes());
os.close();
```

**Step 5: Parse JSON Response**

Example:
```json
{
  "id": 101,
  "name": "Rahul",
  "age": 20
}
```
The app extracts the values and displays student details.

**Step 6: Handle Exceptions**

```java
try {
    // Network operation
} catch (Exception e) {
    e.printStackTrace();
}
```

Common exceptions: `IOException`, `MalformedURLException`, `SocketTimeoutException`, `UnknownHostException`.

**Step 7: Close Connection**

```java
connection.disconnect();
```

**Conclusion:** HTTP requests connect the Android app to a remote server. GET retrieves student details and POST sends new student information.

**Key points:** Client–Server, Activity, HTTP Client, REST API, GET, POST, JSON, Internet permission.

---

## Q6. Develop an Android application to implement a Local Service. Explain the lifecycle and communication between the Activity and the Service with code snippets.

### Answer
A **Local Service** runs in the same application process as the Activity. The Activity communicates with it using a **Binder object**. It is useful for background tasks such as music playback and downloads.

### Lifecycle of Local Service

1. **onCreate()** – Called when the service is created; initializes resources.
2. **onBind()** – Called when an Activity binds; returns the Binder.
3. **Service Running** – Performs background work and provides methods.
4. **onUnbind()** – Called when the client disconnects.
5. **onDestroy()** – Called when the service is destroyed; releases resources.

### Communication Between Activity and Service

**Step 1: Create Local Service**

```java
public class MyService extends Service {

    private final IBinder binder = new LocalBinder();

    public class LocalBinder extends Binder {
        MyService getService() {
            return MyService.this;
        }
    }

    @Override
    public IBinder onBind(Intent intent) {
        return binder;
    }

    public String getMessage() {
        return "Hello from Local Service";
    }
}
```

**Step 2: Bind Service from Activity**

```java
Intent intent = new Intent(this, MyService.class);

bindService(intent, connection,
    Context.BIND_AUTO_CREATE);
```

**Step 3: Create ServiceConnection**

```java
private ServiceConnection connection =
    new ServiceConnection() {

    @Override
    public void onServiceConnected(
        ComponentName name, IBinder service) {

        MyService.LocalBinder binder =
            (MyService.LocalBinder) service;

        myService = binder.getService();
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
    }
};
```

**Step 4: Call Service Method**

```java
String msg = myService.getMessage();
textView.setText(msg);
```

**Step 5: Unbind Service**

```java
unbindService(connection);
```

**Conclusion:** A Local Service performs background work within the same app. Binder allows the Activity to call its methods.

**Key points:** Local Service, same process, Binder, onCreate(), onBind(), onUnbind(), onDestroy(), bindService().

---

## Q7. Compare HTTP Services, Local Services, and AIDL Services in Android. Justify their usage based on different application scenarios.

### Answer
Android uses different services based on communication needs.

- **HTTP Service:** Communicates with remote web servers.
- **Local Service:** Performs background work in the same app.
- **AIDL Service:** Allows communication between different applications.

### Comparison

| Feature | HTTP Service | Local Service | AIDL Service |
|---|---|---|---|
| Purpose | Remote server communication | Background tasks in same app | Communication between apps |
| Communication | Client–Server | Same app process | IPC |
| Internet | Required | Not required | Not required |
| Uses | HTTP GET/POST | Binder object | AIDL + Binder |
| Performance | Depends on network | Fast | Moderate |
| Data | JSON/XML | Java objects | Supported AIDL data types |
| Complexity | Moderate | Simple | Higher |

### 1. HTTP Services
Used to communicate with remote servers through the Internet.

**Features:**
- Uses GET and POST.
- Supports REST APIs.
- Exchanges JSON/XML data.
- Requires Internet permission.

**Example:**
```java
URL url = new URL(
    "https://example.com/api/students");

HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();

connection.setRequestMethod("GET");
```

**Applications:** Online banking, weather apps, e-commerce, news, food delivery.

### 2. Local Services
Run inside the same application process. Activities communicate using Binder.

**Features:**
- No Internet required.
- Fast communication.
- Easy to implement.
- Suitable for background tasks.

**Example:**
```java
Intent intent = new Intent(this, MyService.class);

bindService(intent, connection,
    Context.BIND_AUTO_CREATE);
```

**Applications:** Music player, file download, database operations, sensor monitoring.

### 3. AIDL Services
Used when different Android applications need to communicate.

**Features:**
- Supports IPC.
- Uses Binder framework.
- Requires an AIDL interface.
- Supports remote method calls.

**Example:**
```java
interface ICalculator {
    int add(int a, int b);
}
```

Client call:
```java
int result = calculator.add(10, 20);
```

**Applications:** Shared calculator service, services used by multiple apps.

### Suitable Scenarios

1. **Online Shopping App – HTTP Service**
   - Retrieves products from a server.
   - Sends orders using POST.
   - Needs Internet.

2. **Music Player – Local Service**
   - Plays music in the background.
   - Activity communicates using Binder.
   - Runs in the same process.

3. **Calculator Shared by Multiple Apps – AIDL Service**
   - Multiple apps access one service.
   - Uses Binder IPC.
   - Supports code reuse.

**Conclusion:** Use HTTP for remote communication, Local Service for tasks within one app, and AIDL for communication between apps.

**Key points:** HTTP – Internet; Local – same app; AIDL – different apps; Binder; IPC.

---

## Q8. Write a code for the basic pattern for opening an internet data stream in Android.

### Answer
An **Internet data stream** is used to receive data from a web server. Android uses `URL`, `HttpURLConnection`, `InputStream`, and `BufferedReader` to open and read the data.

### Java Code

```java
import java.io.*;
import java.net.*;

public class HttpExample {

    public static void main(String[] args) {
        try {
            // 1. Create URL
            URL url = new URL("https://example.com");

            // 2. Open connection
            HttpURLConnection connection =
                (HttpURLConnection) url.openConnection();

            // 3. Set request method
            connection.setRequestMethod("GET");

            // 4. Open input stream
            InputStream inputStream =
                connection.getInputStream();

            // 5. Read data
            BufferedReader reader = new BufferedReader(
                new InputStreamReader(inputStream));

            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }

            // 6. Close resources
            reader.close();
            inputStream.close();
            connection.disconnect();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Steps
1. Create a URL object.
2. Open an `HttpURLConnection`.
3. Set the request method (GET or POST).
4. Open the input stream using `getInputStream()`.
5. Read data using `BufferedReader`.
6. Close the stream and disconnect.

**Conclusion:** The input stream reads data from the Internet, and BufferedReader reads it line by line.

**Key points:** URL, HttpURLConnection, GET, InputStream, BufferedReader, close, disconnect.

---

## Q9. How to connect to the Internet Resources in Android?

### Answer
Connecting to Internet resources allows an Android application to communicate with **web servers, REST APIs, and cloud services** using HTTP or HTTPS.

### Steps

**Step 1: Add Internet Permission**

In `AndroidManifest.xml`:

```xml
<uses-permission
    android:name="android.permission.INTERNET"/>
```

**Step 2: Create URL Object**

```java
URL url = new URL("https://example.com");
```

**Step 3: Open HTTP Connection**

```java
HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();
```

**Step 4: Set Request Method**

```java
connection.setRequestMethod("GET");
```

or

```java
connection.setRequestMethod("POST");
```

**Step 5: Connect to Server**

```java
connection.connect();
```

**Step 6: Read Server Response**

```java
BufferedReader reader = new BufferedReader(
    new InputStreamReader(connection.getInputStream()));

String line;
while ((line = reader.readLine()) != null) {
    System.out.println(line);
}
```

**Step 7: Close Connection**

```java
reader.close();
connection.disconnect();
```

**Conclusion:** Android connects to Internet resources using Internet permission, URL, HttpURLConnection, and input streams.

**Key points:** INTERNET permission, URL, HttpURLConnection, GET/POST, response, disconnect.

---

## Q10. How to make the HTTP GET request to the server in Android with a suitable example?

### Answer
An **HTTP GET request** is used to retrieve data from a web server without modifying the server's data. Android commonly uses `HttpURLConnection` to send GET requests and receive responses.

### Steps

1. **Add Internet Permission**

```xml
<uses-permission
    android:name="android.permission.INTERNET"/>
```

2. **Create URL**

```java
URL url = new URL(
    "https://example.com/api/students");
```

3. **Open HTTP Connection**

```java
HttpURLConnection connection =
    (HttpURLConnection) url.openConnection();
```

4. **Set Request Method**

```java
connection.setRequestMethod("GET");
```

5. **Connect to Server**

```java
connection.connect();
```

6. **Read Server Response**

```java
BufferedReader reader = new BufferedReader(
    new InputStreamReader(connection.getInputStream()));

String line;
while ((line = reader.readLine()) != null) {
    System.out.println(line);
}

reader.close();
connection.disconnect();
```

### Complete Example

```java
import java.io.*;
import java.net.*;

public class HttpGetExample {

    public static void main(String[] args) {
        try {
            URL url = new URL(
                "https://example.com/api/students");

            HttpURLConnection connection =
                (HttpURLConnection) url.openConnection();

            connection.setRequestMethod("GET");
            connection.connect();

            BufferedReader reader = new BufferedReader(
                new InputStreamReader(
                    connection.getInputStream()));

            String line;
            while ((line = reader.readLine()) != null) {
                System.out.println(line);
            }

            reader.close();
            connection.disconnect();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### Working
1. App creates a URL.
2. Opens HttpURLConnection.
3. Sets GET method.
4. Sends request to server.
5. Server processes the request.
6. Server returns JSON/XML response.
7. App reads and displays data.
8. Connection is closed.

**Conclusion:** HTTP GET retrieves information from a server using HttpURLConnection and an input stream.

**Key points:** GET, URL, HttpURLConnection, connect(), getInputStream(), BufferedReader, disconnect().

---

## QUICK REVISION – UNIT II PART C

| Q.No. | Topic | Important keywords |
|---|---|---|
| 1 | HTTP Architecture, GET and POST | HTTP, Request, Response, GET, POST |
| 2 | Consuming HTTP Services | URL, HttpURLConnection, JSON, XML |
| 3 | IPC | Binder, Service, AIDL, bindService |
| 4 | AIDL Implementation | AIDL file, Stub, Binder, ServiceConnection |
| 5 | App with Remote Web Service | Client–Server, REST API, GET, POST |
| 6 | Local Service | onCreate, onBind, Binder, onDestroy |
| 7 | HTTP vs Local vs AIDL | Internet, same process, IPC |
| 8 | Opening Internet Data Stream | InputStream, BufferedReader |
| 9 | Connecting to Internet | INTERNET permission, URL, connection |
| 10 | HTTP GET Request | GET, HttpURLConnection, response |

### Important methods to remember

| Method / Class | Purpose |
|---|---|
| `URL` | Specifies web address |
| `HttpURLConnection` | Opens HTTP connection |
| `setRequestMethod()` | Sets GET or POST |
| `getOutputStream()` | Sends data |
| `getInputStream()` | Receives data |
| `BufferedReader` | Reads response |
| `disconnect()` | Closes connection |
| `bindService()` | Connects Activity to Service |
| `onBind()` | Returns Binder |
| `unbindService()` | Disconnects from Service |
| `ServiceConnection` | Handles service connection callbacks |
| `ICalculator.Stub` | Implements AIDL methods |

### Exam writing tip
For a 12-mark answer, write:
1. **Introduction / Definition**
2. **Architecture or working steps**
3. **Important features**
4. **Suitable code snippets**
5. **Applications / conclusion**

Underline important terms such as **HTTP, GET, POST, IPC, Binder, AIDL, Local Service, HttpURLConnection**. For network code in a real Android app, run network operations on a background thread and handle errors.

---
**END OF UNIT II – PART C**
