
# Human Detection from IP Webcam

Detects people in real time from your phone's camera using the **IP Webcam**
Android app + OpenCV + YOLOv8, and draws a box around each person found.

## 1. Set up your phone
1. Install **IP Webcam** by Pavel Khlebovich from the Play Store.
2. Open the app, scroll down, tap **Start server**.
3. It will show an address such as:
   ```
   http://192.168.1.42:8080
   ```
4. Make sure your phone and your computer are connected to the **same
   Wi-Fi network**.

## 2. Set up your computer
```bash
pip install -r requirements.txt
```
The first time you run the script, `ultralytics` will auto-download the
small YOLOv8 model file (~6 MB) — this needs an internet connection once.

## 3. Configure the script
Open `human_detector.py` and edit this line near the top with the address
from your phone:
```python
IP_WEBCAM_URL = "http://192.168.1.42:8080/video"
```
Keep the `/video` at the end — that's the MJPEG stream endpoint OpenCV can
read directly. If it doesn't connect, try `/videofeed` instead.

## 4. Run it
```bash
python human_detector.py
```
A window pops up showing the live feed with a green box around every
person, a live person-count, and FPS. Press **q** to quit.

## Tuning
- `CONFIDENCE_THRESHOLD` — raise it (e.g. 0.6–0.7) if it's flagging false
  positives, lower it if it's missing people.
- `MODEL_NAME` — `yolov8n.pt` (default) is fastest; `yolov8s.pt` or
  `yolov8m.pt` are more accurate but slower on CPU.

## Common issues
- **Can't connect**: double check the IP/port matches what's shown in the
  app, and that no firewall is blocking your PC from reaching the phone.
- **Low FPS**: the nano model is CPU-friendly, but a high stream
  resolution still slows things down — in the IP Webcam app's video
  preferences you can lower the resolution (e.g. 640x480) for smoother
  real-time detection.
- **Stream keeps dropping**: this is normal on some phones' power-saving
  modes — the script automatically retries the connection.

## Extending this
Ideas I'm happy to add if useful:
- Save a snapshot every time a new person is detected
- Log detections with timestamps to a CSV file
- Send a desktop/phone notification or sound an alert on detection
- Only trigger on motion + person (reduces CPU use when no one's around)