# SANJAYA EDGE

Watches traffic video, spots possible road violations, and shows which Indian traffic law may apply and what the fine is.

Built for the IIT Madras CoERS Road Safety Hackathon 2026, DriveLegal track. It is a prototype that runs on six sample clips.

![SANJAYA EDGE running on a traffic clip](screenshots/01_01_Hello_everyone_-_this_is_SANJAYA_EDGE.png)

A full recording is in [`demo.mp4`](demo.mp4).

## What it detects

| Check | How it decides |
|---|---|
| Red light | YOLOv8n finds the traffic light. HSV colour picks red, yellow or green, and several frames must agree. |
| Helmet | A separate helmet model looks for bare heads. See the note below. |
| Wrong side | Tracks how vehicles move and flags one heading more than 140° away from the main flow. |
| Blocked road | Flags a tight cluster of six or more vehicles. |
| Pedestrian in lane | Finds a standing person inside the central part of the frame. |

**Helmet note:** the trained helmet model is not in this repo. Without `backend/helmet_model.pt`, the app shows a "helmet compliance unverified" alert whenever it sees a motorcycle. It does not check the rider's head.

## How it works

```text
video file -> FastAPI backend -> YOLOv8n and OpenCV checks -> WebSocket -> React dashboard
                                        |
                                   rules.json (law, fine, state amounts)
```

The model runs on every third frame at a reduced size to keep up with the video, using a GPU if there is one. Each alert is matched to an entry in `rules.json`, which has national fines and amounts for Tamil Nadu, Maharashtra and Karnataka. The browser can read alerts aloud.

## Run it

You need Python 3.11 and Node.js 20+.

```bash
git clone https://github.com/Rajbharti06/SANJAYA-EDGE.git
cd SANJAYA-EDGE/backend
pip install -r requirements.txt
uvicorn main:app --reload
```

In a second terminal:

```bash
cd SANJAYA-EDGE/frontend
npm install
npm run dev
```

Open http://localhost:5173, pick a clip and press **Start scan**. To try your own video, add it to `Videos/` and restart the backend.

## Limits

- Accuracy has not been measured. There is no labelled test set, so treat alerts as suggestions.
- Some alerts are loose. A red light can raise one even when no vehicle is in the crossing zone.
- Some confidence values are formulas, not model probabilities. The blocked road value depends only on the number of vehicles.
- The fines and sections were entered by hand and have not been reviewed by a lawyer. Check the current law before relying on them.
- It reads video files, not live cameras, and there are no automated tests.

It uses [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics), which has its own AGPL-3.0 licence.
