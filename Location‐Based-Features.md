# 📍 Location-Based Features Guide

ShadowTerm includes powerful location-based features that help system administrators and developers manage their server connections based on their physical location. This guide explains how these features work and how to configure them.

---

## 🎯 Overview

ShadowTerm offers three location-based features:

| Feature | Description |
|---------|-------------|
| 🚀 **Auto-Connect on Entry** | Automatically connect to a server when you arrive at a location |
| 📱 **Connect When Opening App** | Automatically connect when you open the app while at a location |
| 🔒 **Auto-Disconnect on Exit** | Automatically disconnect when you leave a location (security feature) |

These features use iOS geofencing technology to monitor when you enter or exit configured geographic areas.

---

## 💡 Use Cases

### 👨‍💻 For DevOps Engineers
- Automatically connect to office servers when arriving at work
- No need to manually open the app and select servers each morning
- Start your day connected and ready to go!

### 🛡️ For Security-Conscious Administrators
- Automatically disconnect from production servers when leaving the office
- Prevents sensitive sessions from remaining open when you're away
- Peace of mind knowing connections are closed when you leave secure areas

### 🏠 For Remote Workers
- Configure home office location to auto-connect to work servers
- Seamlessly resume work when opening the app at your home office
- Works great for hybrid work setups!

---

## ⚙️ How to Enable Location-Based Features

### Step 1: Enable Geofencing 🔛

1. Open ShadowTerm
2. Go to **Settings** ⚙️
3. Find **Location-Based Connections** section
4. Toggle **Enable Geofencing** on ✅
5. Grant "Always" location permission when prompted

> ⚠️ **Important:** "Always" location permission is required for geofencing to work when the app is in the background. Without this permission, auto-connect and auto-disconnect features will not function.

### Step 2: Configure a Server Geofence 🗺️

1. In Settings, tap **Configure Geofences**
2. Select a server from the list 🖥️
3. Toggle **Enable Geofence** on
4. Set the location:
   - 📍 Tap **Set Location** to pick on a map, or
   - 📌 Tap **Use Current Location** to use your current position
5. Give the location a name (e.g., "Office", "Home") 🏷️
6. Adjust the **Radius** (50m - 5km) 📏
7. Enable desired actions:
   - ✅ **Auto-Connect on Entry** - Connect when you physically arrive
   - ✅ **Connect When Opening App** - Connect when opening the app at this location
   - ✅ **Auto-Disconnect on Exit** - Disconnect when you leave (security feature)
8. Tap **Save** 💾

---

## 📚 Feature Details

### 🚀 Auto-Connect on Entry

When enabled, ShadowTerm will automatically open a terminal connection to the server when you physically enter the geofenced area.

**How it works:**
- ✨ Triggers when crossing the geofence boundary from outside to inside
- 🔄 Only connects if not already connected to that server
- 🔔 Sends a notification when auto-connecting
- 📴 Works even when the app is in the background

**Example:**
> You configure your office location with a 200m radius. When you arrive at the office parking lot 🚗, ShadowTerm automatically connects to your development server. By the time you sit down at your desk, you're already connected! ☕

---

### 📱 Connect When Opening App

When enabled, ShadowTerm will automatically connect to the server whenever you open the app while inside the geofenced area.

**How it works:**
- ✨ Triggers every time you open/foreground the app at the location
- 🔄 Only connects if not already connected to that server
- ⚡ Useful for quickly resuming work without manual server selection
- 🚫 Does not require crossing a geofence boundary

**Example:**
> You're at your home office 🏠 and open ShadowTerm. The app detects you're inside your configured "Home Office" geofence and automatically connects to your work server. No tapping required! 🎉

---

### 🔒 Auto-Disconnect on Exit (Security)

When enabled, ShadowTerm will automatically terminate all connections to the server when you leave the geofenced area.

**How it works:**
- ✨ Triggers when crossing the geofence boundary from inside to outside
- 🔌 Disconnects all session types: terminals, file transfers, and port forwards
- 🔔 Sends a notification when auto-disconnecting
- 🛡️ Critical security feature for sensitive servers

**Example:**
> You configure your office location with auto-disconnect enabled for your production database server 🗄️. When you leave the office for lunch 🍕, all connections to that server are automatically closed, preventing unauthorized access. Security first! 🔐

---

## 🎛️ Geofence Settings Explained

### 🏷️ Location Name
A friendly name for the geofence (e.g., "Office", "Home", "Data Center"). This name appears in notifications and the geofence list.

### 📏 Radius
The size of the circular geofence area in meters:

| Size | Recommended For |
|------|-----------------|
| **50-100m** | Small offices, specific rooms |
| **100-200m** | Office buildings ✅ *Recommended* |
| **200-500m** | Campus, large facilities |
| **500m-5km** | Large areas, city districts |

> 💡 **Tip:** Larger radii may be less accurate. For office buildings, a radius of 100-200 meters typically works best!

### 📍 Location Selection
You can set the geofence center by:
- **🗺️ Map Picker:** Tap "Set Location" to manually place the center on a map
- **📌 Current Location:** Tap "Use Current Location" to use your device's current GPS position

---

## 🔐 Privacy & Data

Your privacy matters to us! Here's what you should know:

- ✅ **Location data is NOT stored** on any external servers
- ✅ **Location data is NOT transmitted** anywhere
- ✅ Location is only used **locally on your device** for geofence monitoring
- ✅ You can **disable geofencing at any time** in Settings
- ✅ Geofence configurations sync via **iCloud** (if enabled) - only to your own devices

---

## 🔧 Troubleshooting

### ❌ Geofencing not working?

1. **Check Location Permission:**
   - Go to iOS Settings > ShadowTerm > Location
   - Ensure **"Always"** is selected ✅

2. **Check Geofencing is Enabled:**
   - Settings > Location-Based Connections > Enable Geofencing must be **ON**

3. **Verify Geofence Configuration:**
   - Ensure the server has a valid geofence with coordinates and radius set

4. **Check Radius Size:**
   - If the radius is too small, GPS inaccuracy may prevent triggers
   - Try increasing to 150-200m

### ❌ Auto-connect not triggering?

- ✅ Ensure "Auto-Connect on Entry" or "Connect When Opening App" is enabled for the server
- ✅ Verify you're actually inside the geofence radius
- ✅ Check that you're not already connected to that server
- ✅ Try closing and reopening the app

### 🔋 Battery Concerns

Don't worry! Geofencing is **highly battery-efficient**:

- ⚡ Does **NOT** continuously track your location
- ⚡ Only wakes the app when crossing geofence boundaries
- ⚡ Uses cell tower and Wi-Fi positioning when possible (less battery than GPS)
- ⚡ Built on Apple's optimized region monitoring technology

---

## 📡 Background Location

ShadowTerm also offers a separate **Background Location** feature that keeps SSH connections alive when the app is in the background.

This is **independent of geofencing** and can be enabled/disabled separately in Settings > Background Location.

---

## 📋 Requirements

| Requirement | Details |
|-------------|---------|
| 📱 **iOS Version** | iOS 17.0 or later |
| 📍 **Location Permission** | "Always" for background geofencing |
| 🌐 **Location Services** | Must be enabled on device |

---

## 🆘 Support

If you have questions or issues with location-based features:

- 📖 Check this guide for troubleshooting steps
- 🐛 Visit our [GitHub Issues](https://github.com/serverleader/ShadowTermIssues) page
- 💬 Contact support through the app

---

## 🎬 Quick Start Summary

1. ⚙️ **Settings** → **Location-Based Connections** → Enable Geofencing
2. 📍 Tap **Configure Geofences** → Select a server
3. 🗺️ Set your location and radius
4. ✅ Enable your preferred actions (auto-connect, connect on open, auto-disconnect)
5. 💾 Save and you're done!

Now your servers will connect and disconnect automatically based on your location! 🎉

---

*Made with 😈 by the ShadowTerm Team*

*Last updated: January 2025*
