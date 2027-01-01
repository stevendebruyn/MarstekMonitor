# Marstek Monitor — Installation & User Guide

**Platform:** macOS 14 (Sonoma) or later — Apple Silicon and Intel

---

## Quick Start

**Marstek Monitor is available on the Mac App Store.** After installation, the app appears as a battery icon in your menu bar.

### First Run: Enable the Marstek Local API

Before the app can connect to your batteries, you must enable the local API on each device:

1. Open the **Marstek app** on your phone
2. Select the battery
3. Tap the **settings** icon
4. Enable the **Local API** option
5. Leave the port at the default value of **30000**

You only need to do this once per battery.

> **Venus E v1 and v2 systems do not support the Local API** and cannot be monitored by Marstek Monitor.

### Add Your First Battery

1. Click the battery icon in the menu bar to open the dashboard
2. Click the **+** button in the top right corner
3. The app automatically scans your network for Marstek devices (takes a few seconds). Click **Scan Again** to rescan
4. Every battery that is found is listed. Give each one a name of your choice and untick any you do not want to monitor. Batteries you already added are marked *already added*
5. Click **Add N Devices** to add all selected batteries in one go

**Manual entry:** If you prefer to add a device manually, open **Add manually** and enter the name and IP address directly instead of scanning.

---

## Important: Static IP Addresses

The app connects to your batteries using their local IP address. If your router assigns addresses dynamically (the default), your battery's address may change after a restart or power cut, causing the battery to show as offline.

**We strongly recommend assigning a fixed IP address to each battery in your router settings** (usually called "DHCP reservations" or "Static leases"). If an address does change, you can update it by clicking the pencil icon on the battery card.

---

## Features Overview

### Menu Bar Icon

The battery icon changes colour to reflect the average state of charge across all your batteries:

- 🔴 **Red** — below 35%
- 🟠 **Orange** — 35% to 60%
- 🟡 **Yellow** — 60% to 85%
- 🟢 **Green** — 85% and above

On each battery card, the bolt symbol shows what the battery is doing:

- ⚡➜ **Discharging** — the battery is delivering power to your home (bolt with an arrow to the right)
- ⚡⬅ **Charging** — the battery is storing power (bolt with an arrow to the left)

### Dashboard Tabs

#### Batteries

Shows live state of charge, power, and operating mode for each device.

- **Battery card** displays name, IP address, mode, SOC (%), power (W), and online/offline status
- **Combined totals** (if you have multiple batteries): average SOC, combined power, total capacity
- **Reorder batteries** by clicking the arrow button (top right) and using the chevron buttons on each card

#### Grid Flow

Real-time energy flow between your solar panels, battery, home, and the electricity grid.

- **Energy flow diagram** — animated arrows show which direction energy is moving
- **Grid power gauge** — colour-coded display (orange = importing, green = exporting, white = balanced)
- **Phase detail** (optional) — view individual Phase A, B, C power if you have a three-phase connection
- **Energy meters** — cumulative import/export for today, this week, and this month
- **Standby power** — your home's estimated idle consumption when no appliances are running
- **Import / Export chart** — time-series view of grid and battery power throughout the day

#### PV Solar *(optional; hidden by default)*

Shows live solar output broken down per string (P1, P2, P3, P4).

- Green dot = string is active
- Grey dot = string is inactive or not connected
- Total output shown in the top right

Enable this tab in Settings if your Marstek device supports solar monitoring.

#### Weather & Solar Forecast

A solar energy forecast for today and tomorrow, including:
- Expected energy yield (kWh)
- Expected peak output (W) and time
- Sunrise and sunset times
- Hourly power output chart

**To use this feature:**

1. Click the Settings button in the Weather tab
2. Enter your location (address, city, or postal code) — click the 🔍 to auto-lookup coordinates
3. Set your solar panel details:
   - **Tilt angle** (degrees): 0 = flat roof, 90 = vertical; typical roof ~30–40°
   - **Panel direction** (azimuth): South (180°) is optimal for northern hemisphere
   - **Peak power (kWp)**: Total installed capacity of your system (check your inverter or installer report)

The forecast updates automatically once every 20 minutes (free API tier limit).

#### Info

Technical details about each battery:

- Device model name
- Firmware version
- Operating mode
- Battery temperature (°C or °F, depending on your settings)
- Capacity (remaining and rated)
- IP address and MAC
- WiFi SSID

Click the refresh button (top right) to force a reload.

---

## Web Dashboard

Marstek Monitor can serve a live web dashboard accessible from any device on your home network (phone, tablet, laptop, etc.). Perfect for viewing your battery status from the couch or another room.

### Enable the Web Dashboard

1. Open **Settings** (gear icon in the bottom bar)
2. Scroll to **Web Dashboard**
3. Toggle **Enable Web Dashboard** to **On**
4. Note the **recommended URL** — it uses your Mac's mDNS hostname, so it survives DHCP lease changes
5. Open the URL in a browser on any device on your home network

### Access the Web Dashboard

**Default:** The web dashboard is PIN-protected to prevent unauthorized access from guests on your home network. A randomly generated 4-digit PIN is set automatically (visible in Settings).

**To change the PIN:** Enter a new 4-digit code in Settings.

**If you're the only person at home and don't want a PIN:** Set it to `0000` to disable PIN protection.

### Web Dashboard Features

The web dashboard includes the same live data as the macOS app:

- **Batteries tab** — live SOC, power, and mode per device
- **Grid Flow tab** — energy flow diagram, power gauge, and energy meters
- **PV Solar tab** — (if enabled) live string output
- **Weather tab** — solar forecast
- **Settings tab** — toggle visible tabs, alarms, enable phone notifications, configure ntfy topic, and manage web dashboard PIN

**Important:** The web dashboard is read-only for data viewing. Some reversible settings (alarms, toggles, ntfy topic) can be changed via the Settings tab, but destructive actions like "Reset all data" or "Force Rescan" remain Mac-only.

### Progressive Web App (PWA)

Add the web dashboard to your home screen on iOS or Android for quick access:

- **iOS:** Open the page in Safari, tap Share, and tap **Add to Home Screen**
- **Android:** Open the page in Chrome, tap the menu (⋮), and tap **Install app**

---

## Alarms & Notifications

Marstek Monitor can alert you when something needs attention.

### Available Alarms

| Alarm | Triggered When |
|-------|---|
| **Battery offline** | A battery stops responding (IP changed, lost power, API disabled) |
| **CT disconnected** | The current transformer (CT clamp) measuring your grid connection is no longer detected. This is one single alarm for your whole system and it is not repeated while the CT stays disconnected |
| **State of charge too low** | Battery level drops below the threshold you set (default 10%) |
| **Operating mode changed** | Mode switches unexpectedly (e.g., Auto → Standby without you changing it) |
| **Battery temperature** | Battery temperature goes above the maximum (default 50°C) or below the minimum (default -5°C) you configured |

### Configure Alarms

1. Open **Settings** (gear icon)
2. Go to **Alarms**
3. Enable or disable each alarm individually
4. Adjust thresholds (low SOC threshold, minimum and maximum battery temperature)
5. Toggle **Alarm sound** to hear an audio alert when an alarm fires

### Phone Notifications via ntfy

In addition to on-screen alerts, you can receive push notifications on your phone using **ntfy** — a free, open-source notification service.

#### Set Up ntfy Notifications

1. Install the **ntfy app** on your phone (iOS or Android — link available in the Marstek Monitor Settings)
2. Copy the **ntfy topic** from Marstek Monitor's Settings
3. Open the ntfy app on your phone
4. Tap **+** and enter your topic code
5. Tap **Subscribe**

Once configured, any alarm will send a push notification to your phone.

**Test your setup:** Click the **Test ntfy** button in Settings to verify everything is working.

**Note:** ntfy topics are public by design. Use a random, non-identifying topic name.

---

## Settings

Open **Settings** by clicking the gear icon in the bottom bar.

### Display & Preferences

- **Launch at login** — Start Marstek Monitor automatically when you log in (runs quietly in the menu bar)
- **Temperature units** — Toggle between Celsius and Fahrenheit
- **Show totals** — Display the combined battery level bar when you have multiple batteries

### Tab Visibility

- **Show PV Solar tab** — Enable or disable the solar string output tab
- **Show Weather tab** — Enable or disable the forecast tab

### Grid Flow Details

- **Show phase details in Grid Flow** — View Phase A, B, and C power separately (three-phase connections only)

### Monitoring

- **Show SOC sparkline** — Display a small historical chart of battery charge over time

### Alarms

- **Enable alarms** — Turn alarm notifications on or off
- **Alarm sound** — Play an audio alert when an alarm triggers
- **Configure thresholds** — Set the low SOC limit and the minimum and maximum battery temperature
- **Enable phone notifications** — Send push alerts via ntfy
- **ntfy topic** — Your unique topic code for phone notifications
- **Test ntfy** — Send a test notification to verify your setup

### Web Dashboard

- **Enable Web Dashboard** — Serve a live dashboard accessible from other devices on your home network
- **Web Dashboard port** — (default 8324) Change if needed for network reasons
- **Web Dashboard PIN** — 4-digit code protecting the web dashboard (set to `0000` to disable)
- **Recommended URL** — Copy-paste link using your Mac's mDNS hostname (survives DHCP changes)

---

## Temperature Units

Marstek Monitor supports both Celsius and Fahrenheit:

- All temperatures displayed in the app (battery temperature, weather, etc.) respect your chosen unit
- The web dashboard inherits this setting from the macOS app
- Change units anytime in Settings — the change applies immediately

---

## Troubleshooting

### App does not find my battery during network scan

- **Local API:** Make sure it's enabled for each battery in the Marstek phone app (select the battery, tap the settings icon and enable Local API)
- **Supported models:** Venus E v1 and v2 systems do not support the Local API and cannot be monitored
- **Network:** Ensure your Mac and battery are on the same network
- **Permissions:** Check System Settings → Privacy & Security → Local Network, and enable Marstek Monitor
  - (You can open this directly from Settings → Troubleshooting)

### Battery shows a red dot (offline)

- Right after the app starts, a battery briefly shows a red dot until its first data has arrived. With several batteries this can take a few seconds per battery
- If the dot stays red, the battery's IP address is no longer reachable
- Check your router to see if the address changed
- Click the pencil icon on the battery card to update the IP address
- Assign a static IP address to the battery in your router to prevent future changes

### Energy meters show no data or reset unexpectedly

- Meters are calculated from the battery's internal counters
- A battery restart or firmware update may reset these counters
- Daily totals reset at midnight; weekly totals reset on Monday

### Web dashboard is not accessible from my phone

- Verify the phone is on the same home network as your Mac
- Copy the recommended URL from Settings (uses mDNS hostname, survives DHCP)
- If using a custom IP address instead, the address may have changed — assign your Mac a static IP
- Check your Mac's firewall — add a rule to allow the web dashboard port if needed

### ntfy notifications are not arriving

- Check the topic name in Marstek Monitor matches exactly what you subscribed to in ntfy (case-sensitive)
- Verify your phone has an internet connection and notifications are allowed for the ntfy app
- Use the **Test ntfy** button in Settings to verify your configuration

### Solar forecast shows no data

- Open the Weather tab and click Settings
- Verify that your location and panel details are configured correctly

### Which Marstek batteries are supported?

All, except Venus E v1 and v2

---

## Privacy

Marstek Monitor respects your privacy:

- **Local network only** — All communication with your batteries happens on your home network; no data is sent to external servers
- **No personal data collection** — No user accounts, no analytics, no advertising SDKs
- **Local storage only** — Your settings, battery configurations, and preferences are stored only on your Mac
- **Third-party features** — A few features send limited data to optional third-party services:
  - **Open-Meteo** — Your coordinates (for weather forecast)
  - **Forecast.Solar** — Your coordinates, panel orientation, and system size (for solar forecast)
  - **ntfy.sh** — Your alert message and topic name (only if you enable phone notifications)
  - **GitHub** — Anonymous request to fetch the in-app manual and privacy policy

For full details, see the **Privacy Policy**
[https://github.com/stevendebruyn/marstekmonitor/blob/main/PRIVACY_POLICY.md](https://github.com/stevendebruyn/marstekmonitor/blob/main/PRIVACY_POLICY.md)

---

## Support

Questions, feedback, or issues? Contact the developer:

**Email:** MarstekMonitor@telenet.be

---

**© 2027 Steven Debruyn**

Marstek Monitor is available on the Mac App Store for macOS 14 (Sonoma) or later.
