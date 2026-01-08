## Overview

ShadowTerm uses background location updates as a method to keep SSH connections alive when the app is in the background on iOS. This guide explains why this feature exists, how it works, and important privacy considerations.

## Why Background Location?

### The iOS Background Problem

iOS aggressively suspends apps that go into the background to preserve battery life and system resources. For a terminal/SSH application like ShadowTerm, this creates a significant problem: **your SSH connections will be dropped when the app is suspended**.

This means:
- Long-running commands get interrupted
- Interactive sessions (like editing in vim) are lost
- File transfers fail midway
- Port forwarding connections drop

### The Solution

iOS provides several approved methods for apps to remain active in the background:
- Audio playback
- VoIP
- Navigation/location updates
- Background fetch (limited time)

ShadowTerm uses **background location updates** as a reliable method to prevent iOS from suspending the app while you have active SSH connections.

## How It Works

### Technical Implementation

1. **Low Power Mode**: The location manager uses the lowest possible accuracy setting (`kCLLocationAccuracyThreeKilometers` - 3km accuracy) to minimize battery drain
2. **Minimal Updates**: Location updates only occur every 1000 meters of movement
3. **Conditional Activation**: Background location only activates when:
   - The setting is enabled in the app
   - You have active SSH connections (terminals, file transfers, or port forwards)
   - The app moves to the background
4. **Automatic Deactivation**: Stops automatically when:
   - The app returns to the foreground
   - All SSH connections are closed
   - The setting is disabled

### Privacy First

**Your location data is NOT used, stored, transmitted, or processed in any way.**

The location updates exist solely as a signal to iOS that the app needs to remain active. When a location update is received, the app simply logs that it's still alive and discards the location data entirely.

From the code:
```swift
func locationManager(_: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
    // We don't actually use the location data - this is just to keep the app alive
    if let location = locations.last {
        NSLog("BackgroundLocationManager: Location update received (keeping app alive)")
    }
}
```

## Enabling Background Location

### Step 1: Enable in App Settings

1. Open ShadowTerm
2. Go to **Settings**
3. Find the **Background Location** toggle
4. Enable it

### Step 2: Grant Permission

When you enable the feature, iOS will prompt you for location permission:

1. Select **"Allow While Using App"** initially, or
2. Select **"Allow Always"** (recommended for best background support)

For optimal background performance, "Always" permission is recommended. You can change this later in iOS Settings > ShadowTerm > Location.

### Step 3: Verify It's Working

When background location is active:
- A **blue location indicator** appears in your status bar
- This indicates the app is using location services
- It's visual confirmation your connections are being kept alive

## When to Use This Feature

**Enable Background Location when:**
- Running long commands that take minutes or hours
- Using interactive applications (vim, htop, etc.)
- Transferring large files
- Maintaining port forwards
- Any time you need to switch apps while connected

**You may not need it when:**
- Only doing quick terminal sessions
- You always keep ShadowTerm in the foreground
- Battery conservation is a top priority

## Battery Considerations

The feature is designed to minimize battery impact:

| Setting | Value | Purpose |
|---------|-------|---------|
| Accuracy | 3 kilometers | Lowest possible, reduces GPS usage |
| Distance Filter | 1000 meters | Minimizes update frequency |
| Pause Updates | Disabled | Ensures continuous background state |

In practice, battery impact is minimal because:
- No GPS lock is required at low accuracy
- Cell tower/WiFi positioning is typically used
- Updates are infrequent

However, some battery impact is unavoidable since the app remains active instead of being suspended.

## Troubleshooting

### Connections Still Dropping

1. **Check permission level**: Ensure "Always" is selected in iOS Settings
2. **Check the toggle**: Verify the feature is enabled in ShadowTerm settings
3. **Look for the indicator**: Blue bar should appear when backgrounded with active connections

### No Permission Prompt

If you don't see a permission prompt:
1. Go to iOS **Settings > ShadowTerm > Location**
2. Select your preferred permission level

### Blue Bar Not Appearing

The blue indicator only shows when:
1. Background location setting is ON
2. You have active SSH connections
3. The app is in the background

If all conditions are met but no indicator appears, try:
1. Toggle the setting off and on
2. Restart the app
3. Check iOS Settings for location permissions

## Alternatives

If you prefer not to use background location:

1. **Mosh Support**: ShadowTerm supports Mosh, which is designed for intermittent connectivity and can resume sessions after disconnects
2. **tmux/screen**: Use terminal multiplexers on your server to persist sessions
3. **Quick sessions**: Keep the app in foreground for important operations

## FAQ

**Q: Does this track my location?**
A: No. Location data is received but immediately discarded. Nothing is stored, transmitted, or used.

**Q: Why do I see a location icon?**
A: iOS displays this whenever an app uses location services. It's expected behavior and indicates the feature is working.

**Q: Can I use "While Using" instead of "Always"?**
A: Yes, but background support may be less reliable. "Always" provides the most consistent background operation.

**Q: How much battery does this use?**
A: Minimal. The extremely low accuracy setting (3km) means GPS is rarely activated. Most updates use cell towers or WiFi positioning.

**Q: Is this approved by Apple?**
A: Yes. Background location is a documented iOS capability. The app requests appropriate permissions and is transparent about its use.
