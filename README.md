# UNIT IV – PART C
## Android Hardware Sensors – Questions and Answers

**Exam preparation notes:** Simple explanations with important keywords, steps, and short code snippets. The answers follow the Unit IV question list and the two uploaded Unit IV PPTs.

---

## Q1. Explain Android Sensor Framework. Discuss the role of SensorManager, Sensor, SensorEvent, and SensorEventListener in accessing hardware sensors with suitable examples.

### Answer

The **Android Sensor Framework** allows an application to access sensors available in a mobile device. Sensors measure **movement, position, and environmental conditions**.

### Main components

1. **SensorManager**
   - Manages the sensors in the device.
   - Finds available sensors.
   - Registers and unregisters sensor listeners.

2. **Sensor**
   - Represents one particular sensor.
   - Provides information about its type and capabilities.

3. **SensorEvent**
   - Contains the data received from a sensor.
   - Includes sensor type, raw values, accuracy, and timestamp.

4. **SensorEventListener**
   - Receives updates when sensor values change.
   - Contains two methods:
     - `onSensorChanged()` – called when sensor values change.
     - `onAccuracyChanged()` – called when sensor accuracy changes.

### Basic working

1. Get the SensorManager service.
2. Select the required sensor.
3. Register a SensorEventListener.
4. Read values inside `onSensorChanged()`.
5. Unregister the listener when it is no longer needed.

**Example:** An accelerometer detects phone movement, while a proximity sensor detects an object near the phone.

**Key points:** SensorManager, Sensor, SensorEvent, SensorEventListener, sensor values.

---

## Q2. Develop an Android application to discover and identify the sensors available on a device. Explain the process of retrieving sensor information using the SensorManager API with suitable code snippets.

### Answer

Android provides the **SensorManager API** to find and identify sensors available in a mobile device.

### Steps

1. Create an Android project.
2. Get the SensorManager service using `getSystemService()`.
3. Use `getSensorList()` to get all available sensors.
4. Use a loop to display the sensor information.
5. Use `getDefaultSensor()` to check for a particular sensor.

### Java code

```java
SensorManager sensorManager;

sensorManager = (SensorManager)
        getSystemService(Context.SENSOR_SERVICE);

// Get all available sensors
List<Sensor> sensors =
        sensorManager.getSensorList(Sensor.TYPE_ALL);

// Display sensor information
for (Sensor sensor : sensors) {
    Log.d("SENSOR", sensor.getName());
}
```

### Check a particular sensor

```java
Sensor magneticSensor =
        sensorManager.getDefaultSensor(
                Sensor.TYPE_MAGNETIC_FIELD);

if (magneticSensor != null) {
    Log.d("SENSOR", "Magnetic sensor available");
} else {
    Log.d("SENSOR", "Magnetic sensor not available");
}
```

**Result:** The application displays the sensors available on the device.

**Key points:** `getSystemService()`, `getSensorList()`, `TYPE_ALL`, `getDefaultSensor()`.

---

## Q3. Explain the different methods with description for SensorManager class in Android.

### Answer

**SensorManager** is an Android class used to manage and access the sensors available in a device.

### Important methods

| Method | Description |
|---|---|
| `getSystemService(Context.SENSOR_SERVICE)` | Gets the sensor service. |
| `getSensorList(Sensor.TYPE_ALL)` | Returns the list of all available sensors. |
| `getDefaultSensor(type)` | Returns the default sensor of the given type. |
| `registerListener()` | Starts receiving sensor data. |
| `unregisterListener()` | Stops receiving sensor data. |

### Example

```java
SensorManager sm = (SensorManager)
        getSystemService(Context.SENSOR_SERVICE);

Sensor sensor =
        sm.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);

sm.registerListener(
        listener,
        sensor,
        SensorManager.SENSOR_DELAY_NORMAL
);
```

To stop receiving sensor data:

```java
sm.unregisterListener(listener);
```

**Key points:** SensorManager is used to **identify, access, monitor, and manage sensors**.

---

## Q4. Develop a simple application for temperature sensor in Android Studio.

### Answer

A **temperature sensor** measures the temperature of the surrounding environment. Android supports the ambient temperature sensor using `TYPE_AMBIENT_TEMPERATURE`.

### Steps

1. Create a new Android Studio project.
2. Add a TextView in the layout to display temperature.
3. Get the SensorManager service.
4. Get the ambient temperature sensor.
5. Register the sensor listener.
6. Display the temperature value.
7. Unregister the listener when the activity is paused.

### Java code

```java
public class MainActivity extends Activity
        implements SensorEventListener {

    SensorManager sensorManager;
    Sensor temperature;
    TextView temperatureText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        temperatureText = findViewById(R.id.text);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        temperature = sensorManager.getDefaultSensor(
                Sensor.TYPE_AMBIENT_TEMPERATURE);
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (temperature != null) {
            sensorManager.registerListener(
                    this, temperature,
                    SensorManager.SENSOR_DELAY_NORMAL);
        } else {
            temperatureText.setText(
                    "Temperature sensor not available");
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.sensor.getType()
                == Sensor.TYPE_AMBIENT_TEMPERATURE) {
            temperatureText.setText(
                    "Temperature: " + event.values[0] + " °C");
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
}
```

**Result:** The temperature value is displayed in degrees Celsius if the device has this sensor.

**Key points:** `TYPE_AMBIENT_TEMPERATURE`, `registerListener()`, `onSensorChanged()`, `event.values[0]`.

---

## Q5. Demonstrate how to check whether an Android mobile supports the MAGNETIC FIELD sensor with suitable examples.

### Answer

A **Magnetic Field Sensor** measures the surrounding geomagnetic field along the X, Y, and Z axes. It is mainly used in **compass applications** to identify direction.

### Steps

1. Create a new Android project.
2. Add a TextView in the layout.
3. Get the SensorManager service.
4. Check the magnetic field sensor using `getDefaultSensor()`.
5. Display whether the sensor is available.

### Java code

```java
public class MainActivity extends AppCompatActivity {

    SensorManager sensorManager;
    TextView actionEvent;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        actionEvent = findViewById(R.id.actionEvent);

        sensorManager = (SensorManager)
                getSystemService(Context.SENSOR_SERVICE);

        if (sensorManager.getDefaultSensor(
                Sensor.TYPE_MAGNETIC_FIELD) != null) {

            actionEvent.setText(
                    "MAGNETIC FIELD sensor supports");

        } else {
            actionEvent.setText(
                    "No MAGNETIC FIELD sensor supports");
        }
    }
}
```

**Result:** The application displays whether the magnetic field sensor is available on the mobile device.

**Key points:** `SensorManager`, `getDefaultSensor()`, `TYPE_MAGNETIC_FIELD`, compass.

---

## Q6. Develop a simple application for Proximity Sensors in Android Studio.

### Answer

A **Proximity Sensor** detects how close an object is to the mobile phone. It is usually located near the top of the phone.

**Example:** During a phone call, the screen turns off when the phone is held near the user's ear. This prevents unwanted touches.

### Steps

1. Create a new Android project.
2. Add a TextView to display the sensor status.
3. Get the SensorManager service.
4. Get the proximity sensor using `TYPE_PROXIMITY`.
5. Register the sensor listener.
6. Display **Near** or **Away** based on the sensor value.

### Java code

```java
SensorManager sensorManager;
Sensor proximitySensor;
TextView sensorStatusTV;

sensorManager = (SensorManager)
        getSystemService(Context.SENSOR_SERVICE);

proximitySensor = sensorManager.getDefaultSensor(
        Sensor.TYPE_PROXIMITY);

if (proximitySensor != null) {
    sensorManager.registerListener(
            proximityListener,
            proximitySensor,
            SensorManager.SENSOR_DELAY_NORMAL);
}
```

### Sensor event listener

```java
SensorEventListener proximityListener =
        new SensorEventListener() {

    @Override
    public void onSensorChanged(SensorEvent event) {
        if (event.values[0] == 0) {
            sensorStatusTV.setText("Near");
        } else {
            sensorStatusTV.setText("Away");
        }
    }

    @Override
    public void onAccuracyChanged(
            Sensor sensor, int accuracy) {
    }
};
```

**Key points:**
- `TYPE_PROXIMITY` identifies the proximity sensor.
- `0` indicates an object is near in the PPT example.
- A non-zero value indicates the object is away.
- Used during phone calls to turn off the screen.

---

## Q7. Implement suitable code for a sensor application to use the SensorManager class to identify and get the list of available sensors on a device.

### Answer

The **SensorManager class** is used to identify and retrieve all sensors available on an Android device.

### Steps

1. Create a new Android project.
2. Create a TextView to display sensor details.
3. Get the SensorManager service.
4. Use `getSensorList(Sensor.TYPE_ALL)` to get all sensors.
5. Use a loop to read each sensor name.
6. Display the list in the TextView.

### Java code

```java
public class MainActivity extends Activity {

    SensorManager sensorManager;
    TextView sensorText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        sensorText = findViewById(R.id.sensorText);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        List<Sensor> sensors =
                sensorManager.getSensorList(Sensor.TYPE_ALL);

        String result = "";

        for (Sensor sensor : sensors) {
            result += sensor.getName() + "\n";
        }

        sensorText.setText(result);
    }
}
```

**Result:** All available sensor names are displayed on the screen.

**Key points:** `SensorManager`, `getSensorList()`, `Sensor.TYPE_ALL`, `getName()`.

---

## Q8. Develop an Android application using the Accelerometer Sensor to detect device movement.

### Answer

An **Accelerometer** measures the acceleration force applied to a mobile device along the **X, Y, and Z axes**. It measures movement, vibration, and gravity.

### Uses

1. Detects phone movement and shaking.
2. Changes screen orientation from portrait to landscape.
3. Counts steps in fitness applications.
4. Controls motion-based games.
5. Helps detect device tilt.

### Steps

1. Create a new Android project.
2. Get the SensorManager service.
3. Get the accelerometer using `TYPE_ACCELEROMETER`.
4. Register the sensor listener.
5. Read X, Y, and Z values.
6. Display the values on the screen.

### Java code

```java
public class MainActivity extends Activity
        implements SensorEventListener {

    SensorManager sensorManager;
    Sensor accelerometer;
    TextView sensorText;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        sensorText = findViewById(R.id.sensorText);

        sensorManager = (SensorManager)
                getSystemService(SENSOR_SERVICE);

        accelerometer = sensorManager.getDefaultSensor(
                Sensor.TYPE_ACCELEROMETER);
    }

    @Override
    protected void onResume() {
        super.onResume();

        if (accelerometer != null) {
            sensorManager.registerListener(
                    this, accelerometer,
                    SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        float x = event.values[0];
        float y = event.values[1];
        float z = event.values[2];

        sensorText.setText(
                "X: " + x + "\nY: " + y + "\nZ: " + z);
    }

    @Override
    public void onAccuracyChanged(
            Sensor sensor, int accuracy) {
    }

    @Override
    protected void onPause() {
        super.onPause();
        sensorManager.unregisterListener(this);
    }
}
```

**Key points:** `TYPE_ACCELEROMETER`, X-axis, Y-axis, Z-axis, movement detection, screen orientation.

---

## Q9. Create a simple application for a Pressure Sensor with a suitable example.

### Answer

A **Pressure Sensor** measures the surrounding air pressure. Android provides this sensor using `Sensor.TYPE_PRESSURE`.

It is used to monitor changes in air pressure.

### Steps

1. Create a new Android project.
2. Add a TextView to display the result.
3. Get the SensorManager service.
4. Check whether the pressure sensor is available.
5. Display the sensor availability.

### Java code

```java
public class MainActivity extends AppCompatActivity {

    SensorManager sensorManager;
    TextView actionEvent;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        actionEvent = findViewById(R.id.actionEvent);

        sensorManager = (SensorManager)
                getSystemService(Context.SENSOR_SERVICE);

        if (sensorManager.getDefaultSensor(
                Sensor.TYPE_PRESSURE) != null) {

            actionEvent.setText(
                    "PRESSURE sensor supports");

        } else {
            actionEvent.setText(
                    "No PRESSURE sensor supports");
        }
    }
}
```

**Result:** The application displays whether the pressure sensor is supported by the device.

**Key points:** `TYPE_PRESSURE`, `getDefaultSensor()`, air pressure, sensor availability.

---

## Q10. Explain the working of Near Field Communication (NFC) Sensors in Android.

### Answer

**NFC (Near Field Communication)** is a short-range wireless communication technology. It allows two supported devices or an NFC device and tag to exchange data when they are brought close together.

### Important features

1. Works over a very short distance, around **4 cm or less**.
2. Uses electromagnetic induction to transfer data.
3. Operates at a frequency of **13.56 MHz**.
4. Can transfer information such as pictures, songs, and documents.

### Working process

1. Bring two NFC-supported devices close together.
2. NFC establishes wireless communication.
3. Data is transferred using electromagnetic induction.
4. The receiving device reads the shared information.

### Three NFC modes

1. **Reader/Writer Mode:** Reads or writes information stored in NFC tags.
2. **Peer-to-Peer (P2P) Mode:** Exchanges information between two NFC devices.
3. **Card Emulation Mode:** Allows a mobile device to act like an NFC card for an external reader.

### How to activate NFC

1. Open the phone **Settings**.
2. Select **Connected Devices** or **Wireless & Networks**.
3. Open **Connection Preferences** or the NFC option.
4. Turn **NFC ON**.

### Applications of NFC

- Sending phone numbers.
- Sharing pictures and documents.
- Sharing directions and apps.
- Making payments.
- Reading NFC tags.

**Key points:** Short-range communication, 4 cm, 13.56 MHz, electromagnetic induction, Reader/Writer, P2P, Card Emulation.

---

## QUICK REVISION – UNIT IV PART C

| Q.No. | Topic | Important keywords |
|---|---|---|
| 1 | Android Sensor Framework | SensorManager, Sensor, SensorEvent, Listener |
| 2 | Discover sensors | getSensorList(), getDefaultSensor() |
| 3 | SensorManager methods | registerListener(), unregisterListener() |
| 4 | Temperature Sensor | TYPE_AMBIENT_TEMPERATURE |
| 5 | Magnetic Field Sensor | TYPE_MAGNETIC_FIELD, Compass |
| 6 | Proximity Sensor | TYPE_PROXIMITY, Near, Away |
| 7 | List available sensors | TYPE_ALL, getName() |
| 8 | Accelerometer | X, Y, Z, Movement |
| 9 | Pressure Sensor | TYPE_PRESSURE, Air pressure |
| 10 | NFC | 4 cm, 13.56 MHz, Three modes |

**Exam tip:** For application-based questions, write the **definition, purpose, steps, important API methods, code, and result**. Underline the bold keywords and sensor constants.

---
