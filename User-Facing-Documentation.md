# User Interface Documentation

This document describes the user interface of the Robot Visual Perception application. The interface is designed to provide real-time video streaming with advanced object detection and analysis capabilities.

## Overview

The application consists of three main areas:
1.  **Header**: Provides global controls, status indicators, and settings.
2.  **Main View (Video Player)**: Displays the real-time video stream with object detection overlays.
3.  **Control Panel (Left Sidebar)**: Contains detailed widgets for filtering objects, monitoring stream health, and viewing detection lists.

---

## 1. Header

The header bar at the top of the screen provides quick access to connection states and system preferences.

-   **Panel Toggle**: A filter icon button on the left allows you to show or hide the Control Panel sidebar.
-   **Language Selector**: A dropdown menu to switch the application language.
-   **Connection Status**:
    -   **Video Icon**: Indicates the status of the raw video stream connection.
        -   *Green*: Connected.
        -   *Gray/Slash*: Disconnected.
        -   *Yellow*: Connecting.
        -   Clicking this button toggles the video connection.
    -   **Activity Icon (Pulse)**: Indicates the status of the Analyzer service (metadata/detections).
        -   *Green*: Connected.
        -   *Gray*: Disconnected.
        -   Clicking this button toggles the analyzer connection.
-   **Theme Toggle**: Switches between Light and Dark mode (if available).

---

## 2. Main View (Video Player)

The central area displays the camera feed.

### Player Controls
Hovering over the video reveals the player controls at the bottom:
-   **Play/Pause**: Toggles the video playback. Pause allows you to inspect specific frames.
-   **Fullscreen**: Expands the video to fill the entire screen.

### Zoom Controls
You can zoom in/out of the video feed to inspect details:
-   **Mouse Wheel**: Hold `Ctrl` (or `Meta` on Mac) and scroll to zoom in/out.
-   **Keyboard Shortcuts**:
    -   `Ctrl` + `+` or `=`: Zoom In
    -   `Ctrl` + `-` or `_`: Zoom Out
    -   `0`: Reset Zoom to 100%

### Interactive Overlay
When the Analyzer is connected, bounding boxes appear around detected objects.
-   **Selection**: Clicking the "Select All" or specific class checkboxes in the Control Panel highlights only those objects.

---

## 3. Control Panel (Left Sidebar)

The semi-transparent sidebar on the left organizes tools into tabs.

### Object Filter Tab
Allows you to filter which detected objects are shown on the overlay.
-   **Confidence Threshold**: A slider to set the minimum confidence level (0% - 100%). Detections below this confidence are hidden.
-   **Action Buttons**:
    -   **Select All**: fast-selects all currently detected classes.
    -   **Clear All**: deselects all classes.
-   **Class List**: A dynamic list of detected object classes (e.g., "person", "car", "cup").
    -   Each item shows the class name and the count of detections in the current frame.
    -   Check/Uncheck a class to show/hide its bounding boxes.

### Stream Info Tab
Displays technical statistics about the video stream and connection health.
-   **Status Overview**: Shows current Video State, Latency (ms), Analyzer FPS, and Overlay FPS.
-   **Video Resolution**: Current dimensions of the video stream.
-   **Network Quality**:
    -   **Packet Loss**: Percentage of data lost (color-coded: Green=Good, Red=Bad).
    -   **Jitter**: variance in packet arrival time.
    -   **Bitrate**: Current data transfer rate.
-   **Video Quality**: Counts of frames received and decoded.

### Detections Tab
(Visible only when detections are present)
-   Shows a detailed list of all objects currently detected in the frame.
-   **Group By Type**: Toggle to group identical objects (e.g., "3 Persons") or list them individually.
