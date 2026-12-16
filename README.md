# UNIT 3 – PART C
## Android Programming – Questions and Answers

### Q1. Explain the architecture of Android Media Framework. Discuss how audio and video files are played in Android applications with suitable code snippets.

**Answer:**

The Android Media Framework provides APIs and system services to play, record, stream, and manage multimedia files such as audio, video, and images.

**Architecture Layers:**
1. **Application Layer:** Contains applications that use multimedia features.
2. **Java Media APIs:** Provides APIs such as MediaPlayer, MediaRecorder, and VideoView.
3. **Media Framework Services:** Manages playback, encoding, and decoding.
4. **Native Multimedia Libraries:** Includes Stagefright and codec libraries.
5. **Hardware Abstraction Layer (HAL):** Connects Android software with hardware devices.
6. **Hardware Layer:** Includes speakers, display, camera, GPU, and microphone.

**Working of Media Framework:**
1. User selects an audio or video file.
2. Application calls the MediaPlayer API.
3. MediaPlayerService processes the request.
4. MediaExtractor separates audio and video tracks.
5. MediaCodec decodes the media data.
6. Audio is sent to the speaker and video is displayed on the screen.

**Audio Playback Code:**
```java
MediaPlayer player = MediaPlayer.create(this, R.raw.song);
player.start();
```

**Video Playback Code:**
```java
VideoView videoView = findViewById(R.id.videoView);

String path = "android.resource://" +
        getPackageName() + "/" + R.raw.samplevideo;

Uri uri = Uri.parse(path);
videoView.setVideoURI(uri);
videoView.start();
```

**Advantages:**
- Supports multiple media formats.
- Provides hardware acceleration.
- Supports smooth playback.
- Uses system resources efficiently.

---

### Q2. Describe the working of the Media Router and Cast Application Framework. Explain how media content is streamed from an Android device to external devices with suitable examples.

**Answer:**

Media Router and Cast Application Framework (CAF) allow Android applications to stream audio, video, and images to external devices such as Smart TVs, Chromecast, and wireless speakers.

**Media Router:**
- Discovers available casting devices.
- Allows users to select an external device.
- Routes media playback to the selected device.

**Cast Application Framework (CAF):**
- Provides Cast buttons and media controllers.
- Establishes a connection with the receiver.
- Manages casting sessions and playback controls.

**Working Process:**
1. **Discovery:** Finds available Cast devices through Wi-Fi.
2. **Selection:** User selects a device using the Cast button.
3. **Connection:** The application connects to the selected device.
4. **Session Launch:** The receiver application starts on the TV.
5. **Content Streaming:** Media is played on the external device.
6. **Control:** User can play, pause, and stop the media.

**Example:** A user can play a YouTube video on an Android phone and cast it to a Smart TV.

**Advantages:**
- Supports wireless media sharing.
- Provides remote playback controls.
- Displays content on larger screens.
- Improves the entertainment experience.

---

### Q3. Develop an Android application for background audio playback. Explain the implementation of background audio services with suitable code snippets.

**Answer:**

Background audio playback allows an Android application to continue playing music even when the user minimizes the application or locks the phone.

It is implemented using **Service** and **MediaPlayer**.

**Steps:**
1. Create a new Android project.
2. Create a `raw` folder inside the `res` directory.
3. Add an audio file named `song.mp3`.
4. Create an AudioService class.
5. Use MediaPlayer to play the audio.
6. Start and stop the service using buttons.

**AudioService.java:**
```java
public class AudioService extends Service {

    MediaPlayer mediaPlayer;

    @Override
    public void onCreate() {
        super.onCreate();

        mediaPlayer = MediaPlayer.create(this, R.raw.song);
        mediaPlayer.setLooping(true);
    }

    @Override
    public int onStartCommand(Intent intent,
                              int flags, int startId) {
        if (!mediaPlayer.isPlaying()) {
            mediaPlayer.start();
        }
        return START_STICKY;
    }

    @Override
    public void onDestroy() {
        if (mediaPlayer != null) {
            mediaPlayer.stop();
            mediaPlayer.release();
        }
        super.onDestroy();
    }

    @Override
    public IBinder onBind(Intent intent) {
        return null;
    }
}
```

**Starting the Service:**
```java
Intent intent = new Intent(this, AudioService.class);
startService(intent);
```

**Stopping the Service:**
```java
Intent intent = new Intent(this, AudioService.class);
stopService(intent);
```

**Advantages:**
- Audio continues in the background.
- Supports continuous music playback.
- Useful for music and podcast applications.

---

### Q4. Design an Android application to record audio using MediaRecorder. Explain the recording process with suitable code snippets.

**Answer:**

MediaRecorder is an Android class used to record audio and video using the device's microphone and camera.

**Steps for Audio Recording:**
1. Request microphone permission.
2. Create a MediaRecorder object.
3. Set the audio source.
4. Set the output format.
5. Set the audio encoder.
6. Specify the output file.
7. Prepare and start recording.
8. Stop and release the recorder.

**Java Code:**
```java
MediaRecorder recorder = new MediaRecorder();

recorder.setAudioSource(
        MediaRecorder.AudioSource.MIC);

recorder.setOutputFormat(
        MediaRecorder.OutputFormat.MPEG_4);

recorder.setAudioEncoder(
        MediaRecorder.AudioEncoder.AAC);

recorder.setOutputFile(
        getExternalFilesDir(null) + "/record.mp4");

recorder.prepare();
recorder.start();
```

**To Stop Recording:**
```java
recorder.stop();
recorder.release();
```

**Important Methods:**
- `setAudioSource()` – Selects the microphone.
- `setOutputFormat()` – Sets the recording format.
- `setAudioEncoder()` – Selects the audio encoder.
- `start()` – Starts recording.
- `stop()` – Stops recording.
- `release()` – Releases resources.

**Applications:**
- Voice recorder.
- Lecture recording.
- Podcast recording.

---

### Q5. Describe how Android applications control the camera directly. Explain camera initialization, preview, image capture, and resource management with suitable examples.

**Answer:**

Android provides the Camera API to access and control the device camera directly. It allows applications to capture images and display camera previews.

**Steps:**
1. **Camera Permission:** Request camera permission.
2. **Camera Initialization:** Open the camera using `Camera.open()`.
3. **Camera Preview:** Display the live camera preview using SurfaceView.
4. **Image Capture:** Use `takePicture()` to capture an image.
5. **Save Image:** Store the captured image in a file.
6. **Release Resources:** Release the camera using `release()`.

**Java Code:**
```java
Camera camera;

camera = Camera.open();

camera.setPreviewDisplay(surfaceHolder);
camera.startPreview();

camera.takePicture(
    null, null,
    new Camera.PictureCallback() {
        @Override
        public void onPictureTaken(
                byte[] data, Camera camera) {

            // Save captured image
        }
    }
);
```

**Resource Management:**
```java
camera.stopPreview();
camera.release();
camera = null;
```

**Advantages:**
- Provides direct camera control.
- Supports image capture.
- Displays live preview.
- Useful for camera applications.

---

### Q6. Explain the process of reading and writing JPEG images in Android. Discuss image compression, storage, and retrieval with suitable examples.

**Answer:**

Android provides Bitmap and BitmapFactory classes to read, write, compress, and store JPEG images.

**Reading JPEG Images:**
1. Specify the image file path.
2. Use BitmapFactory to decode the image.
3. Store the decoded image in a Bitmap object.
4. Display the image using ImageView.

**Code:**
```java
Bitmap bitmap = BitmapFactory.decodeFile(
        "/storage/emulated/0/image.jpg");

imageView.setImageBitmap(bitmap);
```

**Writing JPEG Images:**
1. Create or obtain a Bitmap image.
2. Create a file to store the image.
3. Use `compress()` to save it in JPEG format.
4. Close the output stream.

**Code:**
```java
FileOutputStream out =
    new FileOutputStream("image.jpg");

bitmap.compress(
    Bitmap.CompressFormat.JPEG,
    90,
    out
);

out.close();
```

**Image Compression:**
- JPEG reduces image file size.
- Quality value ranges from 0 to 100.
- Higher quality produces better image details.
- Lower quality reduces file size.

**Applications:**
- Gallery applications.
- Photo editing applications.
- Image sharing applications.

---

### Q7. Design an Android application to record video using the Camera and MediaRecorder APIs. Explain the complete workflow with suitable code snippets.

**Answer:**

Android uses the Camera API and MediaRecorder API to record videos using the device camera and microphone.

**Steps for Video Recording:**
1. Request camera and audio permissions.
2. Open the camera using `Camera.open()`.
3. Display the camera preview using SurfaceView.
4. Create a MediaRecorder object.
5. Set the camera and audio source.
6. Set the video source.
7. Set the output format and encoders.
8. Specify the output file.
9. Prepare and start recording.
10. Stop recording and release resources.

**Java Code:**
```java
Camera camera = Camera.open();

MediaRecorder recorder = new MediaRecorder();

camera.unlock();

recorder.setCamera(camera);

recorder.setAudioSource(
    MediaRecorder.AudioSource.CAMCORDER);

recorder.setVideoSource(
    MediaRecorder.VideoSource.CAMERA);

recorder.setOutputFormat(
    MediaRecorder.OutputFormat.MPEG_4);

recorder.setVideoEncoder(
    MediaRecorder.VideoEncoder.H264);

recorder.setAudioEncoder(
    MediaRecorder.AudioEncoder.AAC);

recorder.setOutputFile("video.mp4");

recorder.prepare();
recorder.start();
```

**To Stop Recording:**
```java
recorder.stop();
recorder.reset();
recorder.release();

camera.lock();
camera.release();
```

**Advantages:**
- Records video and audio together.
- Supports video storage.
- Useful for camera and video applications.

---

### Q8. Explain how media files are stored in Android using MediaStore. Discuss inserting, querying, updating, and deleting media files with suitable examples.

**Answer:**

MediaStore is an Android system provider used to store and manage media files such as images, videos, and audio files.

It allows applications to access media files using ContentResolver.

**Operations in MediaStore:**

**1. Insert:** Used to add a new media file.
```java
ContentValues values = new ContentValues();
values.put(MediaStore.Images.Media.DISPLAY_NAME,
           "photo.jpg");

values.put(MediaStore.Images.Media.MIME_TYPE,
           "image/jpeg");

Uri uri = getContentResolver().insert(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    values
);
```

**2. Query:** Used to retrieve media files.
```java
Cursor cursor = getContentResolver().query(
    MediaStore.Images.Media.EXTERNAL_CONTENT_URI,
    null, null, null, null
);
```

**3. Update:** Used to modify media file information.
```java
ContentValues values = new ContentValues();
values.put(MediaStore.Images.Media.DESCRIPTION,
           "My Photo");

getContentResolver().update(
    uri, values, null, null
);
```

**4. Delete:** Used to remove a media file.
```java
getContentResolver().delete(
    uri, null, null
);
```

**Advantages:**
- Organizes media files.
- Provides easy access to images and videos.
- Supports insert, query, update, and delete operations.
- Helps applications manage media efficiently.

---

### Q9. Demonstrate the MediaRecorder class to capture audio and then MediaPlayer class to play that recorded audio in Android Studio.

**Answer:**

MediaRecorder is used to record audio, while MediaPlayer is used to play the recorded audio.

**Step 1: Create MediaRecorder**
```java
MediaRecorder recorder = new MediaRecorder();

recorder.setAudioSource(
    MediaRecorder.AudioSource.MIC);

recorder.setOutputFormat(
    MediaRecorder.OutputFormat.MPEG_4);

recorder.setAudioEncoder(
    MediaRecorder.AudioEncoder.AAC);

recorder.setOutputFile(
    getExternalFilesDir(null) + "/audio.mp4");
```

**Step 2: Start Recording**
```java
recorder.prepare();
recorder.start();
```

**Step 3: Stop Recording**
```java
recorder.stop();
recorder.release();
```

**Step 4: Play Recorded Audio**
```java
MediaPlayer player = new MediaPlayer();

player.setDataSource(
    getExternalFilesDir(null) + "/audio.mp4");

player.prepare();
player.start();
```

**Step 5: Release MediaPlayer**
```java
player.release();
```

**Working:**
1. MediaRecorder captures audio through the microphone.
2. Audio is encoded and saved in a file.
3. MediaPlayer loads the saved audio file.
4. The `start()` method plays the recorded audio.

**Applications:**
- Voice recording applications.
- Audio notes.
- Lecture recording applications.

---

### Q10. Implement how to take pictures with a camera on Android programmatically.

**Answer:**

Android allows applications to capture pictures programmatically using the Camera API.

**Steps:**
1. Add camera permission in the AndroidManifest.xml file.
2. Request runtime camera permission.
3. Open the camera using `Camera.open()`.
4. Display the camera preview.
5. Capture an image using `takePicture()`.
6. Save the image.
7. Release the camera resources.

**Permission:**
```xml
<uses-permission
    android:name="android.permission.CAMERA"/>
```

**Java Code:**
```java
Camera camera;

camera = Camera.open();

camera.takePicture(
    null,
    null,
    new Camera.PictureCallback() {

        @Override
        public void onPictureTaken(
                byte[] data, Camera camera) {

            try {
                File file = new File(
                    getExternalFilesDir(null),
                    "photo.jpg");

                FileOutputStream out =
                    new FileOutputStream(file);

                out.write(data);
                out.close();

            } catch (Exception e) {
                e.printStackTrace();
            }
        }
    }
);
```

**Release Camera:**
```java
camera.release();
camera = null;
```

**Applications:**
- Camera applications.
- Photo capture applications.
- Document scanning applications.

---

## END OF UNIT 3 – PART C
