# 🚀 lovelace-hass-foscam v0.1.0-beta.1 — Initial Beta Release

> ### 📢 Beta Release Notice
> **lovelace-hass-foscam** has moved out of alpha into its first beta release!
>
> Feedback, testing, and issue reports are welcome on [GitHub Issues](https://github.com/twrecked/lovelace-hass-foscam/issues).

---

## 🌟 Highlights

`v0.1.0-beta.1` consolidates all user interface and interaction features developed across the alpha phase:

### 1. Camera Glance & Live Streaming
- Responsive snapshot glance view with live RTSP stream playback.
- Camera status glance icons (motion, sound, I/O alarm) and motion detection quick toggle.
- Non-blocking preview interaction: tap to play stream or view latest clip based on `image_click` configuration.

### 2. On-Screen PTZ & Lens Controls
- **PTZ D-pad & Presets:** Integrated D-pad and preset position quick-action buttons with configurable corner positioning (`top-left`, `top-right`, `bottom-left`, `bottom-right`).
- **Touch & Desktop Optimized:** Automatic hover display on desktop pointers and explicit button toggle on touchscreens.
- **Optical Zoom & Manual Focus:** Dedicated overlay buttons for cameras supporting motorized zoom (`foscam.zoom`) and focus (`foscam.focus`), with unified center stop button.
- **Landscape Fullscreen:** Compact controls and viewport scaling optimized for mobile and tablet landscape viewing.

### 3. Media Library Browser & Video Playback
- Grid view of recorded camera clips fetched via WebSocket from `hass-foscam`.
- In-card video player supporting play/pause, scrub bar, and HTTP 206 Partial Content range requests for instant seeking.

### 4. Compatibility
- Compatible with [`hass-foscam v0.1.0-beta.1`](https://github.com/twrecked/hass-foscam/releases/tag/v0.1.0-beta.1) or later.
