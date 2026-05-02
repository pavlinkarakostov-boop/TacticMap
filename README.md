# TacticMap
Decentralized Tactical Mesh Map &amp; Radio for Airsoft/MilSim

[ ПРЕВКЛЮЧИ НА БЪЛГАРСКИ ]
SYSTEM INDEX:
[ INSTALLATION & NETWORK ]
[ CONNECTING WITH SQUAD ]
[ TEAM MANAGEMENT ]
[ BROADCAST MODES ]
[ TACTICAL STATUS ]
[ COMMS: PTT, CHAT & SIGNALS ]
[ MAP, PINS & DRAWINGS ]
[ CAPACITY & HIERARCHY ]
[ DATA MANAGEMENT ]
1. INSTALLATION & NETWORK (Yggdrasil)
TacticMap is a decentralized (Mesh) system. It does not rely on a central server, making it fully crash-resistant. To operate globally, it requires a private encrypted IPv6 network built via the Yggdrasil app.

Installation: Install TacticMap_Deploy.apk.
CRITICAL: For functions to work, you must approve all system permissions on startup. Also, allow battery-saving exceptions so the app isn't killed in the background.
Network: Download Yggdrasil (from F-Droid or GitHub).
Connecting: Open Yggdrasil, add a "Peer", and start it. When the status turns green, open TacticMap. The app will auto-detect your IPv6 address!
[ ⌖ ] TACTICAL IDEA: Mesh Resilience
Using a Mesh network ensures your data travels encrypted directly from phone to phone. If cell service drops, simply have one player start a Wi-Fi Hotspot (even without internet). The rest connect to it, and Yggdrasil will auto-link the squad locally!
[ 〶 ] ALTERNATIVE NETWORKS (Advanced)
TacticMap isn't locked to Yggdrasil. It works over any local or virtual network (WireGuard, ZeroTier, Tailscale, LAN). To switch networks, long-press your IP in the SCAN menu and select the desired interface (e.g., tun0, zt0, or wlan0).

2. CONNECTING WITH SQUAD
Enter the SCAN menu. Input your Callsign. To see teammates on the map, exchange network addresses via:

Fast Add (HANDSHAKE BLE): Press [ HANDSHAKE BLE ]. All nearby players will automatically swap addresses via Bluetooth. Turn it off afterward to save battery.
Tactical Broker (Remote Intro): If you know Player A and B, but they don't know each other, link them. Open the player's profile in the SCAN menu and tap [ ^ ]. Their data will broadcast to all your active teammates.

3. TEAM MANAGEMENT (TEAM Menu)
While the SCAN menu is your "phonebook", the TEAM menu is your operations center for the mission. These functions are also accessible directly on-screen via the [ ⌖ ] multi-button (see Section 7).

[ ⌖ ] TACTICAL IDEA: Radio Discipline
In the TEAM menu, players are grouped by Squads. To communicate, share a zone, or send a drawing strictly to one squad (e.g., snipers), just uncheck the other squads. This provides precise control over radio traffic.

4. BROADCAST MODES
Control how often your phone transmits its location (GPS TX) from the main menu. Proper mode selection is critical for battery life.

COMBAT (1s) / NORMAL (3s): High frequency for active firefights.
ECO (10s) / STEALTH (30s): Low frequency for long patrols.
OFF [RADIO SILENCE]: Total radio silence. You broadcast nothing, but still receive data.
QUIT [PING ONLY]: Extreme power-save. GPS sensor is fully off. The phone only sends a blank "Ping" every 30 seconds to keep the tunnel alive.
[ ⌖ ] TACTICAL IDEA

• Radio Silence is designed for 24+ hour ops. If the commander opens their map, their phone sends a hidden signal. Your phone catches it and automatically broadcasts your location while the commander is looking. Once they close the map, you "vanish" again.
• In QUIT mode, you receive all messages, drawings, and pins, remaining entirely invisible while saving maximum battery.

5. TACTICAL STATUS & [LAST SEEN]
Press the STATUS 〶 button to quickly update your squad on your condition.

🟢 ACTIVE: You are in play.
⚪ DEAD: Hit and heading to respawn.
🔴 SOS (Flashing): Immediate need for backup!
🟡 MEDIC: Used to indicate you need a medic.
[ ⌖ ] TACTICAL IDEA: [LAST SEEN] Indicator
If a player loses internet, their battery dies, or the app is closed, after 35 seconds the system tags them
[LAST SEEN]
. Their map marker turns dark gray and freezes at the last known location. Extremely useful for finding lost teammates.

6. COMMS: PTT, CHAT & SIGNALS
The COMMS panel (top right) handles text and voice. The network is Half-Duplex – only one operator can transmit audio at a time to maintain radio discipline.

VOICE COMMS (PTT)
1. Tactical Headset (Toggle Mode): Connect wired or Bluetooth headsets. The media button (Play/Pause) acts as a switch: 1 click to start, 1 click to stop. Works flawlessly even with the screen off in your pocket. Hot Mic Warning: To prevent open mics, you'll hear a very quiet beep in your earpiece every 4 seconds while transmitting.
2. Hardware Button (Hold Mode): Tap [ SET PTT ] in the chat menu to assign a physical phone button (e.g., Volume Down). The mic transmits only while holding it. Requires Accessibility permissions. Check REQUIRE SCREEN ON to prevent the OS from "sticking" the button when the screen is dark.
3. Remote Jammer (Kill Switch): If a teammate hogs the net with an open mic, jam them remotely. Tap your [ PTT ] button 5 times fast (within 1.5 seconds). This blasts a Kill-signal forcing all transmitting mics closed.
TEXT CHAT & TTS
Usage: Chat is perfect for coordinates or orders. Messages get exact Timestamps to order correctly in history, even if devices lose signal at different times.
Text-to-Speech (TTS): Keep eyes on the battlefield by enabling [TTS:ON] in the chat menu. Incoming messages are read aloud in your earpiece.
NETWORK TECHNICALS
Smart ACK (Store & Forward): If you message an offline teammate, your phone queues the packet. When they reconnect, data is auto-forwarded and you get a > MSG DELIVERED confirmation.
Opus Audio Codec: Audio is compressed to just 12 kbps. This guarantees stable voice comms even with critically weak cell signals where standard apps would drop.

7. MAP, PINS, DRAWINGS & ZONES
The map interface is built for maximum speed on the move.

Multi-Center Button [ ⌖ ]
1 Click: Centers the camera on your location.
2 Clicks: Opens a transparent HUD. Tap a player's name to instantly locate them.
3 Clicks: Opens the HUD with checkboxes. Allows lightning-fast selection of squads for comms without leaving the map.
Long Press: Automatic "Overview" – zooms the map out just enough to fit all active squadmates on screen.
Tools
Range Rings: Enable via MAPS -> [ TOGGLE RANGE RINGS ]. Rings auto-adapt to scale (m/km) for instant distance estimation.
Jump to Coords: From MAPS, select [ JUMP TO COORDS ]. Enter lat/long coordinates to instantly snap the camera there.
Tactical Pins: Long-press the map to drop a Pin with a name, icon, color, and expiration Timer.
Freehand Drawing: Long-press the map and select DRAWING.
1 finger draws. 2 fingers pan. 3 fingers (or ↺ button) undo.
Tap [ SEND DRAWING ] to launch it to selected squads.
Tactical Zones (AO): Select "+ ADD ZONE" from MAPS. Draw the mission perimeter. Tap the [ ^ ] arrow next to it to share with teammates.
[ ⌖ ] TACTICAL IDEA: Visual Communication & Offline Navigation (Grid, Drawing & Pins)
Combining the Coordinate Grid with Freehand Drawing and Pins creates a powerful visual language. Instead of explaining complex maneuvers, you can simply draw an approach arrow, outline a perimeter, or mark a specific position with a pin (event point, entry/exit, or base). In poor connection conditions, a quick drawing conveys more information than 5 minutes of explanation.

The Advantage of the Grid in Total Data Loss:

If mobile internet and the Mesh network drop completely, the shared coordinate grid saves the mission! It allows you to switch to voice comms with classic two-way radios (walkie-talkies) and instantly transmit exact positions via short codes (e.g., "Contact in sector B4"). This is much faster and more reliable than dictating long and complex GPS coordinates over a noisy radio channel, ensuring the entire squad remains perfectly oriented on the exact same map.

8. CAPACITY & HIERARCHY (Chain of Command)
Because the network is decentralized, your phone encrypts data individually for every active player.

For squads up to 20, battery/CPU load is minimal.
In massive ops (50+ players), if everyone is on COMBAT (1s) mode, phones will strain heavily.
[ ⌖ ] TACTICAL IDEA: Building Hierarchy
To scale to hundreds of players smoothly, filter traffic via TEAM menu checkboxes:
•
Squad Level:
Leaders maintain contact only with their 10 operators. Main infantry stays on ECO or QUIT, keeping the airwaves clean.
•
Company Level (General):
The op commander checks ONLY the squad leaders (e.g., Alpha Actual) in their menu. Orders and voice go only to them. This saves battery and prevents chaos.

9. DATA MANAGEMENT
CLEAR ALL DATA: This button (bottom of main menu) wipes all pins, drawings, and chat history. Recommended post-op.
BACKUP / RESTORE: Export your entire profile (teammates, zones, settings) into a JSON file via the MAPS menu. Perfect for instantly transferring command to a new player.
DEPLOY APP: Packages the TacticMap app directly from your phone to share (via Bluetooth, Wi-Fi Direct, or NFC) with a new player in the woods—no internet required!




## Acknowledgements and Third-Party Libraries
This application is made possible thanks to the following incredible projects and APIs:

* **Opus Codec** (BSD 3-Clause License) - Used for high-efficiency tactical audio compression. Copyright (c) 2001-2011 Xiph.Org, Skype Limited, Octasic, Jean-Marc Valin, Timothy B. Terriberry, CSIRO, Gregory Maxwell, Mark Borgerding, Erik de Castro Lopo.
* **OSMDroid** (Apache License 2.0) - Used for offline/online map rendering.
* **Google Nearby Connections API** (Proprietary) - Used for local peer discovery and Bluetooth/Wi-Fi Direct mesh bridging. Usage is subject to the [Google APIs Terms of Service](https://developers.google.com/terms).
