# A Real-Time Vehicle Counting System for Detecting Traffic Surveillance

A traffic surveillance system that detects and counts vehicles in images, recorded video and live camera feeds. A Java web application handles users and uploads, and Python detectors built on OpenCV with YOLOv3 and MobileNet-SSD do the detection.

This project is the basis of my book chapter [*A Real Time Vehicle Counting System for Detecting Traffic Surveillance*](https://www.cambridgescholars.com/product/9781036462024), published by Cambridge Scholars Publishing in *Advancing Engineering and Technology through Interdisciplinary Approaches* (2026), and of a paper presented at ICATIA 24.

![Real-time detection demo](Object_vehicle_Count/real-time-object-detection/real_time.gif)

## What it does

- **Detects vehicles in three modes:** a single image, a recorded video, or a live webcam stream
- **Uses two detectors:** YOLOv3 trained on the COCO dataset (80 classes, including cars, trucks, buses and motorbikes) for accuracy, and MobileNet-SSD for faster real-time detection
- **Web front end:** registration, login, an admin area and video upload, built with JSP and servlets
- **Runs detection from the browser:** an uploaded traffic video is passed to the Python detector on the server

## Architecture

![Real-Time Vehicle Counting System architecture](docs/architecture.png)

## Project structure

```text
.
├── src/control/                      Java servlets: login, admin, upload, database access
├── WebContent/                       JSP pages, CSS, JavaScript and WEB-INF deployment files
├── Object_vehicle_Count/
│   ├── Object dection using image/   YOLOv3 detection on a single image (yolo.py)
│   ├── Object detection using video/ YOLOv3 detection on a video file (yolo_video.py)
│   ├── real-time-object-detection/   MobileNet-SSD detection on a webcam stream
│   └── yolo-coco/                    YOLOv3 config and COCO class names
└── docs/                             Architecture diagram
```

## Tech stack

| Part | Tools |
| --- | --- |
| Detection | Python, OpenCV (`cv2.dnn`), YOLOv3, MobileNet-SSD, NumPy |
| Web application | Java, JSP, Servlets, Apache Tomcat |
| Database | MySQL over JDBC |
| Front end | HTML, CSS, Bootstrap, JavaScript |

## Running the detectors

```bash
pip install numpy opencv-python imutils
```

The YOLOv3 weights file is too large for GitHub. Download `yolov3.weights` from the [Darknet YOLO page](https://pjreddie.com/darknet/yolo/) and place it in `Object_vehicle_Count/yolo-coco/`.

```bash
# Image
cd "Object_vehicle_Count/Object dection using image"
python yolo.py --image images/baggage_claim.jpg

# Video
cd "Object_vehicle_Count/Object detection using video"
python yolo_video.py --input <video file> --output output.avi --yolo ../yolo-coco

# Live webcam (MobileNet-SSD; needs the MobileNetSSD_deploy.caffemodel file next to the prototxt)
cd Object_vehicle_Count/real-time-object-detection
python real_time_object_detection.py --prototxt MobileNetSSD_deploy.prototxt.txt --model MobileNetSSD_deploy.caffemodel
```

## Running the web application

1. Install a Java JDK, Apache Tomcat and MySQL.
2. Import the project into Eclipse as an existing project (it is an Eclipse Dynamic Web Project).
3. Create the MySQL database and set your own connection details in `src/control/ConnectionManager.java` and `src/control/DAO.java`.
4. Add a Tomcat server runtime in Eclipse and choose **Run As > Run on Server**.

Email and SMS notifications read their credentials from environment variables, so no account details are stored in the code:

| Variable | Purpose |
| --- | --- |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP account used to send email |
| `SMS_USER`, `SMS_PASSWORD` | SMS gateway account |

## Notes

- This was built as a final year engineering project. The database credentials in the source are local development defaults and should be changed before any real deployment.
- Model weights, compiled classes and build output are excluded from version control.

## Author

**Devendra Chaudhari** · [Portfolio](https://devachaudhari.github.io/Devendra-Portfolio/) · [LinkedIn](https://www.linkedin.com/in/devendra-chaudhari-40a79321a/)
