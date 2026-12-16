# UNIT V – PART C
## Android Security and Application Deployment – Questions and Answers

**Exam-friendly notes:** Short and simple answers with important keywords, steps, and examples. Prepared from the uploaded Unit V Part C question list and the two Unit V PPTs.

---

## Q1. Sketch the workflow for using permissions on Android.

### Answer

**Android permissions** protect user data and device features from unauthorized access. Examples include contacts, SMS, camera, and audio recording.

### Workflow

1. **Check necessity:** First, check whether the app can provide the required feature without permission.
2. **Declare permission:** If permission is required, add it in `AndroidManifest.xml`.
3. **Check permission type:** Find whether it is a runtime permission.
4. **Request permission:** If it is a runtime permission, ask the user while the app is running.
5. **User decision:** Continue the feature only when permission is granted. Handle denial properly.

### Example – Manifest

```xml
<uses-permission
    android:name="android.permission.RECEIVE_SMS" />
```

### Types of permissions

- **Normal permissions**
- **Signature permissions**
- **Runtime permissions**
- **Special permissions**

**Key points:** User privacy, declare permission, runtime check, request user approval.

---

## Q2. Discuss in detail how to change the icon of an Android App using Android Studio with necessary steps.

### Answer

An **application icon** is the image displayed on the mobile screen to identify an app. Android Studio provides **Image Asset Studio** to create and change app icons.

### Steps

1. Open the Android project in Android Studio.
2. In the Project window, select **Android** view.
3. Right-click the **res** folder.
4. Select **New → Image Asset**.
5. In the Icon Type field, select the required icon type, such as **Launcher Icons**.
6. Choose an image or clip art as the icon.
7. Adjust the icon using **Trim** and **Padding**, if required.
8. Click **Next**.
9. Select the resource directory.
10. Click **Finish**.

### Important points

- Android 8.0 and above supports **adaptive and legacy launcher icons**.
- Older versions up to Android 7.1 use legacy launcher icons.
- Image Asset Studio creates icon images for different screen densities.

**Key points:** `res` folder, New → Image Asset, Launcher Icon, Trim, Padding, Finish.

---

## Q3. Demonstrate how to support different screen sizes in Android Studio.

### Answer

Supporting different screen sizes means designing an Android app so that it works properly on **small phones, large phones, tablets, foldable devices, and different orientations**.

### Steps / Methods

1. Use **responsive and adaptive layouts**.
2. Arrange UI elements so they adjust to available screen space.
3. Test the app on different screen sizes using Android Virtual Devices (AVDs).
4. Test both **portrait and landscape** orientations.
5. Check the layout in split-screen and resizable window modes.
6. Make sure text, buttons, and images remain clear and usable.

### Window size classes

- **Compact:** Small available window width.
- **Medium:** Medium available window width.
- **Expanded:** Large available window width.

The PPT shows width classes using 600 dp and 840 dp boundaries. Height classes are also shown using 480 dp and 900 dp boundaries.

### Important point

The available window size can change when the user rotates the device, uses split-screen mode, or folds/unfolds a foldable device. Therefore, the app UI should adapt dynamically.

**Key points:** Responsive layout, adaptive layout, Compact, Medium, Expanded, portrait, landscape, AVD testing.

---

## Q4. How to create a Self-Signed Certificate for an Android App?

### Answer

A **self-signed certificate** is used to digitally sign an Android application. Android requires an APK to be digitally signed before it can be installed or updated.

### Steps in Android Studio

1. Open the Android Studio project.
2. Select **Build → Generate Signed Bundle / APK**.
3. Select **Android App Bundle** or **APK**, then click Next.
4. Select the application module.
5. Under Key store path, click **Create new**.
6. Enter the **Key store path** and password.
7. Enter the **Key alias** and key password.
8. Set the validity period. The PPT recommends at least **25 years**.
9. Enter certificate details such as name, organization, city, state, and country code.
10. Click OK, then continue with Next to generate the signed output.

### Important terms

- **Keystore:** Stores the signing key.
- **Key alias:** Name used to identify the key.
- **Password:** Protects the keystore and key.
- **Validity:** Period for which the key remains valid.
- **Certificate:** Contains information about the owner.

**Key points:** Build menu, Generate Signed Bundle/APK, Create new, Keystore, Alias, Password, 25 years.

---

## Q5. Explain the required steps for signing and publishing Android applications.

### Answer

**App signing** is the process of digitally signing an Android application using a certificate. It confirms the app's identity and allows secure updates.

### Steps

1. **Generate an upload key and keystore** in Android Studio.
2. **Sign the application** using the upload key.
3. **Configure Play App Signing** in Google Play Console.
4. **Upload the app** to Google Play Console.
5. **Prepare the release** by checking the app details and settings.
6. **Roll out the release** so users can access the application.

### Important points

- All APKs must be digitally signed before installation or update.
- Android App Bundles are signed with an upload key before uploading.
- Play App Signing manages the app signing process for app bundles.
- Keep the keystore and passwords safe because they are important for app updates.

**Key points:** Upload key, Keystore, Digital signature, Play App Signing, Google Play Console, Release.

---

## Q6. Explain Custom Permissions in Android. Develop two Android applications to demonstrate creating a custom permission and accessing a protected component using suitable examples.

### Answer

**Custom permissions** are permissions created by an application developer to protect the app's own components and features.

An app can define a permission, and another app must request that permission to access the protected component.

### Application 1 – Create a custom permission

Declare a permission in the first app's `AndroidManifest.xml`.

```xml
<permission
    android:name="com.example.myapp.permission.ACCESS_PAGE"
    android:label="Access protected page"
    android:description="Allows access to the protected page"
    android:protectionLevel="normal" />
```

Protect an Activity using that permission:

```xml
<activity
    android:name=".ProtectedActivity"
    android:exported="true"
    android:permission="com.example.myapp.permission.ACCESS_PAGE" />
```

### Application 2 – Request the custom permission

Add the permission to the second app's `AndroidManifest.xml`.

```xml
<uses-permission
    android:name="com.example.myapp.permission.ACCESS_PAGE" />
```

Then the second app can request access to the protected Activity using an Intent.

```java
Intent intent = new Intent();
intent.setClassName(
    "com.example.myapp",
    "com.example.myapp.ProtectedActivity"
);
startActivity(intent);
```

### Working

1. First application creates and declares a custom permission.
2. The permission is attached to a protected Activity.
3. Second application requests the same permission.
4. Android checks the permission before allowing access.

**Key points:** Custom permission, `<permission>`, `<uses-permission>`, protected Activity, AndroidManifest.xml.

---

## Q7. Describe the complete process of preparing an Android application for deployment.

### Answer

**Application deployment** means preparing an Android app and making it ready for distribution to users.

### Steps

1. **Configure application details:** Check the app name, package information, and other settings.
2. **Prepare application icon:** Add suitable app icons and images.
3. **Update version code:** Increase the version code for a new release.
4. **Set permissions:** Declare the permissions required by the app.
5. **Choose Release build:** Select the Release build configuration.
6. **Create or select Keystore:** Provide the keystore file for signing.
7. **Test the application:** Check functionality and performance on different devices.
8. **Generate signed APK or App Bundle:** Create the final release file.
9. **Upload and publish:** Upload the application to the app store and roll out the release.

### Important point

The PPT explains that important deployment properties are stored in `AndroidManifest.xml`. Check the settings before building and signing because changing them later may require rebuilding the application.

**Key points:** App details, Icon, Version code, Permissions, Release build, Keystore, Testing, Signed APK/App Bundle.

---

## Q8. Demonstrate how to test an Android application on different devices and Android versions.

### Answer

**Android application testing** checks the functionality and performance of an app on different devices to find and fix errors before publishing.

### Steps

1. Select different device sizes and Android versions for testing.
2. Create or select **Android Virtual Devices (AVDs)** in Android Studio.
3. Install and run the application on each device.
4. Test all important features and user interactions.
5. Check screen layouts in portrait and landscape modes.
6. Test performance and identify errors.
7. Fix the errors and test again.

### Types of testing devices

- **Physical devices:** Real Android phones and tablets.
- **Virtual devices:** Emulators created using AVDs.

### Benefits of virtual device testing

- Tests can start quickly.
- Useful for testing small updates and regression testing.
- Supports longer test durations than physical-device tests in the Test Lab comparison shown in the PPT.

**Key points:** Device compatibility, Android versions, AVD, Physical devices, Virtual devices, Functionality, Performance, Bug fixing.

---

## Q9. Develop a multilingual Android application using localization.

### Answer

**Localization** is the process of adapting an application to different languages and geographic regions. It helps users understand and use the app in their preferred language.

### Steps

1. Create an Android application.
2. Store the default text in the `res/values/strings.xml` file.
3. Create a language-specific resource folder, such as `res/values-ta` for Tamil.
4. Add translated strings using the same string names.
5. Android selects the suitable language resources based on the device language.
6. Test the app by changing the device language.

### Example

Default English strings – `res/values/strings.xml`

```xml
<resources>
    <string name="app_name">My Application</string>
    <string name="welcome">Welcome</string>
</resources>
```

Tamil strings – `res/values-ta/strings.xml`

```xml
<resources>
    <string name="app_name">எனது பயன்பாடு</string>
    <string name="welcome">வரவேற்கிறோம்</string>
</resources>
```

In the layout, use the string resource:

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/welcome" />
```

**Key points:** Localization, `strings.xml`, `res/values`, language folder, translated strings, device language.

---

## Q10. Explain the role of AndroidManifest.xml in application deployment.

### Answer

**AndroidManifest.xml** is an important file in every Android application. It provides essential information about the app to Android build tools, the Android operating system, and Google Play.

### Main uses

1. **App components:** Declares Activities, Services, Broadcast Receivers, and Content Providers.
2. **Permissions:** Declares permissions required by the app, such as camera, SMS, and Internet access.
3. **Hardware features:** Declares the hardware features required by the application.
4. **Software features:** Declares software requirements that affect device compatibility.
5. **App information:** Provides essential information used during app installation and deployment.

### Example

```xml
<manifest xmlns:android=
    "http://schemas.android.com/apk/res/android">

    <uses-permission
        android:name="android.permission.CAMERA" />

    <application
        android:label="My Application">

        <activity
            android:name=".MainActivity"
            android:exported="true" />

    </application>
</manifest>
```

**Key points:** AndroidManifest.xml, App components, Permissions, Hardware features, Software features, Google Play.

---

## QUICK REVISION – UNIT V PART C

| Q.No. | Topic | Important keywords |
|---|---|---|
| 1 | Permission workflow | Declare, Check, Request, User approval |
| 2 | Change app icon | Image Asset Studio, Launcher Icon |
| 3 | Different screen sizes | Responsive, Adaptive, Compact, Medium, Expanded |
| 4 | Self-signed certificate | Keystore, Alias, Password, Validity |
| 5 | Signing and publishing | Upload key, Play App Signing, Release |
| 6 | Custom permissions | `<permission>`, `<uses-permission>`, Protected Activity |
| 7 | Preparing for deployment | Version code, Permissions, Release build, Keystore |
| 8 | Testing different devices | AVD, Physical device, Compatibility |
| 9 | Localization | `strings.xml`, Language folders, Translation |
| 10 | AndroidManifest.xml | Components, Permissions, Hardware features |

**Exam tip:** For each answer, write the **definition, purpose, steps, important terms, code/example, and result** wherever applicable. Draw the permission workflow for Q1 and use the Android Studio steps for Q2 and Q4. Underline the bold keywords.

---
