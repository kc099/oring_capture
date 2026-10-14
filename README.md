# RoboViz Image Collection (PySide6)

Image-collection front end with the same look and the same hardware-trigger
capture flow as the RoboViz WPF inspection app, without any inference: every
hardware-triggered frame is saved to disk instead of being inspected.

## Run

```
run.bat
```

or `.venv\Scripts\python.exe main.py`. To recreate the environment:

```
uv venv --python 3.12 .venv
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

The Hikrobot MVS SDK must be installed (the app loads its Python bindings from
`%MVCAM_COMMON_RUNENV%\Samples\Python\MvImport`).

## Configuration

| File | Purpose |
|---|---|
| `Assets/trigger_config.json` | Same file and schema as the WPF app: trigger coil labels, `CommunicationMode` (`http`/`modbus`), COM port, READY output addresses/URLs. |
| `Assets/camera_slots.json` | Same schema as the WPF app. Written by the Camera Setup dialog: device, trigger group, trigger line and in-camera trigger delay per slot. |
| `Assets/collection_config.json` | This app only: save location, image format (BMP/PNG), selected model, 2/4 camera view. |

## Capture flow

1. **Start Stream** opens the Camera Setup dialog, then arms each assigned camera with
   `TriggerMode=On`, `TriggerSource=<line>`, `TriggerActivation=RisingEdge`, `TriggerDelay=<delay>`.
2. For each trigger group the lowest-numbered camera is the sentinel. When it delivers a
   frame, the group's set is collected: every camera in the group must deliver a frame
   newer than the last one saved (2 s timeout per camera, otherwise it is reported as `NO FRAME`).
3. Frames are saved to `<save location>/<model1|model2>/CAM<n>/<model>_CAM<n>_T<group>_<timestamp>_<set>.<ext>`.
   Mono8 frames are saved as 8-bit greyscale, colour frames as 24-bit RGB.
4. The group's READY output is set to 0 while its set is being saved and back to 1 afterwards
   (1 when trigger mode starts, 0 when it stops). Reject/rework outputs are never driven.

Saved cameras and trigger mode start automatically at launch. `collection.log` holds the run log.
