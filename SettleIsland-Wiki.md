Welcome to the SettleIsland-Pre-release wiki!
SettleIsland is a lightweight, native Kotlin Android overlay application that brings an interactive, physics-driven Dynamic Island experience to Android devices. Built directly on Android's Canvas, WindowManager, and NotificationListenerService APIs with zero heavy UI framework overhead, SettleIsland renders 120Hz spring animations, optical Liquid Glass shaders, full-bleed album artwork, and interactive live activities over any screen.
​1. Architecture & Core Modules
​SettleIsland avoids Compose and external rendering libraries in favor of a single custom-drawn View attached to a TYPE_APPLICATION_OVERLAY window, keeping memory usage low and frame times consistent on 60Hz–120Hz+ displays.


Component File Responsibility
Rendering & Physics Engine IslandView.kt Custom Canvas renderer, 6-step damped harmonic spring solver, touch/gesture router, Liquid Glass & Album Poster shaders, and interactive HUD cards.
Overlay & System Bridge SettleIslandService.kt Manages the WindowManager overlay lifecycle, MediaSessionManager playback controls, NotificationListenerService parsing, Smart OTP extraction, and hardware blur flags.
Studio & Configuration UI MainActivity.kt In-app control center for island geometry, cutout offsets, Liquid Glass parameters, presets, preview mode, and OTA updates.
Live Activity State Hub LiveActivityHub.kt Tracks active media sessions, swipeable live cards, and concurrent background activities.
Type-Safe Storage Prefs.kt Wrapper around SharedPreferences providing type-safe getters (readInt, readFloat, readBoolean, readString) to prevent ClassCastException across upgrades.


2. 120Hz Damped Spring Physics Engine
​All size, position, and state transitions in IslandView are driven by real-time harmonic spring physics rather than fixed-duration curves:
​6-Step Sub-Frame Integration: Each frame subdivides delta time (frameDt) into subSteps = 6 integration steps so spring stiffness and damping behave identically at 60Hz, 90Hz, and 120Hz without numerical overshoot.
​Decoupled Axis Springs: Width (kW), height (kH), and content crossfade (k) run on independent spring constants, allowing horizontal pill expansion to lead slightly ahead of vertical card opening.
​Cushioned Touch & Jelly Recovery: Holding a finger on the pill smoothly interpolates touch compression (press) and triggers subtle squash-and-stretch (jellyX, jellyY) upon release.
​Smooth Height Morphing (smoothHE): Switching between expanded states of different heights (such as Media Player 212dp and Notification Banner 120dp–154dp) interpolates smoothly instead of snapping.
​Spring-Accelerated Dismissal: Swiping up on active notifications or live cards applies upward velocity (dismissVelY) to glide the card off the status bar before clearing state.
​3. Visual Themes & Cutout Geometry
​Supported Cutout Shapes
​Floating Pill: Detached capsule positioned below the status bar or centered around a punch-hole camera.
​Punch-Hole: Anchored tightly around centered or off-center circular camera cutouts with configurable GAP spacing.
​Notch & Waterdrop: Top-edge anchored silhouettes with concave ear fillets that blend into hardware display notches.
​Background Shaders & Optical Effects
​Luminous Frosted Liquid Glass:
​Combines WindowManager.LayoutParams.FLAG_BLUR_BEHIND (scaled by display density up to Android's 150px limit with dimAmount = 0f) and a multi-layered Canvas optical shader.
​Renders a luminous frosted crystal base, dp-scaled white/ice micro-grain scattering, out-of-focus internal color bokeh clouds, curved-lens chromatic edge refraction, an upper specular caustic sheen, and a dual Fresnel rim.
​Album Poster:
​Scales the active track's album cover center-crop edge-to-edge across the entire island path in both compact and expanded states, featuring 120Hz track crossfades and a bottom readability scrim.
​OLED Black & Adaptive Tint:
​Pure #000000 fill for seamless blending with physical OLED bezels, or reactive dark tinting derived from the active track's dominant palette.
​Luminance-Aware Text Shadows:
​Automatically applies a soft dark drop shadow behind bright white typography based on text luminance and fade alpha, keeping titles legible over white wallpapers without bleeding onto borders.
​4. Features & Interactive Live Activities
​Media Player & Audio Controls
​Compact & Expanded Views: Displays album art, scrolling track title, artist metadata, animated audio visualizer bars, and elapsed/remaining timestamps.
​Interactive Seekbar & Volume Slider: Scrub directly along the waveform progress bar or drag the horizontal media volume slider (STREAM_MUSIC) with live percentage readout and haptic ticks.
​Synced Mini-Lyrics Strip: Tapping the lyrics button in the expanded header opens a glowing scrolling lyric bar above the seekbar.
​Multi-Session & Output Switching: Swipe horizontally on the compact pill to cycle active media players, or tap the output chip to switch audio routing.
​Smart Notifications & 1-Tap OTP
​Spring Arrival & Action Chips: Incoming notifications drop in with a damped arrival bounce; expanding reveals full message text and interactive notification action buttons (Reply, Mark as Read, etc.).
​1-Tap Smart OTP Copy Pill: Automatically detects 4–8 digit verification/2FA codes in incoming notifications, morphing the island into a monospace code pill with a countdown bar that copies the code to the clipboard on a single tap (COPIED ✓).
​Built-In Timer, Stopwatch & Metaball Bridge
​Self-Contained Timer & Stopwatch: Launch a countdown timer or stopwatch directly from the expanded idle island with a circular progress ring and +1m, Pause / Resume, and Reset controls.
​Liquid Metaball Twin-Pill Bridge: When music plays alongside an active timer or stopwatch, a quadratic Bézier liquid neck bridges the main pill and trailing circular bubble, pinching and releasing smoothly during expand/collapse transitions.
​Utility Quick Dock & Drag Alignment HUD
​Quick Dock: Provides rapid access to Camera, Clock, Flashlight, and Studio from the idle expanded card, automatically collapsing after launch or outside tap.
​Camera Cutout Reticle HUD: Enabling Drag to position in Studio displays a cyan alignment crosshair at the top center of the island alongside a live X / Y / GAP pixel readout badge underneath.

​5. Gesture & Touch Controls
State Gesture / Input Action
Compact Pill Tap anywhere on pill Expands into the full interactive card
Compact Pill Swipe Left / Right Cycles between active media sessions, notifications, and live cards
Compact Pill Swipe Up Dismisses the active notification or live card with spring glide
Compact OTP Pill Single Tap Copies detected verification code to clipboard (COPIED ✓)
Expanded Card Tap outside the island Collapses immediately (ACTION_OUTSIDE escape)
Expanded Card Swipe Up Dismisses active notification or collapses expanded card
Expanded Media Drag Waveform Bar Scrubs track playback position
Expanded Media Drag Volume Bar Adjusts media volume (STREAM_MUSIC)
Expanded Media Tap ` </▶/>
Drag Mode Drag anywhere on pill Moves island X / Y offset in real time with reticle HUD

6. Permissions & Setup

Permission Required For Notes
Display over other apps (SYSTEM_ALERT_WINDOW) Rendering the island overlay above the status bar and apps Required core permission
Notification Access (BIND
_NOTIFICATION_LISTENER_SERVICE) Reading media sessions, album art, notifications, inline actions, and OTP codes Required for music & notification cards
Battery Optimization Unrestricted Keeping the overlay service responsive in the background Recommended on HyperOS, One UI, and ColorOS

7. Building & Saving This Wiki to Your Repository
​To save this documentation directly into your GitHub repository (or GitHub Wiki) from Termux:

cd ~/SettleIsland-Pre-release
mkdir -p docs
# Save this page as docs/WIKI.md and push to GitHub
git add docs/WIKI.md && git commit -m "Add SettleIsland project wiki documentation" && git push

End!