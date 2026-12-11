# Settings

The Settings page controls how the manager behaves: interaction timing, sim connection, display preferences, and software updates. All settings take effect immediately and persist automatically. There is no Apply button.

![The Settings page showing the Interaction and Simulator sections](images/settings-page.png)

Each section has a **Reset section** button that restores just that section to defaults. **Reset all to defaults** at the bottom restores everything.

---

## Interaction

These settings control how the manager handles the timing of cockpit switch actions.

**Click-respect window** *(default: 600 ms)*

After you click a switch in the manager, it ignores incoming state updates from DCS for this duration. This prevents DCS from immediately snapping the switch back to its in-sim position when you're trying to move it. Raise this value if switches snap back after clicking.

**Momentary spring-return** *(default: 300 ms)*

How long a spring-loaded knob position stays engaged before the manager releases it. Applies to controls like FUEL QTY TEST that have a momentary detent. The manager holds the position for this duration then returns automatically.

**Toggle spring-return** *(default: 500 ms)*

How long a spring-loaded toggle stays active before releasing. Applies to toggles like FLCS BIT that spring back after being held.

**Magnetic-hold simulation** *(default: on)*

Some switches in the real F-16 latch magnetically and stay in their active position until released by the aircraft's systems. When this is on, switches like JFS START and AP PITCH hold in their engaged position in the manager until DCS signals them to release. Turn off if you want the manager to spring back immediately regardless of sim state.

It also drives the **Magnet coil** outputs: while it is off, no coil turns on. See [Magnet coils](open-hardware.md#magnet-coils).

---

## Simulator

**DCS refresh interval** *(default: 3 s)*

How often the manager refreshes its connection to DCS. The default is fine for normal use. Setting this to 0 disables periodic refresh.

**DCS update rate** *(default: 20 Hz)*

How often DCS sends cockpit state updates back to the manager. Higher values feel more responsive but use more CPU. 20 Hz is a good balance; 60 Hz is the maximum.

**Sync panels at mission start** *(default: off, experimental)*

When a mission starts in DCS, or you enter the cockpit in BMS, the manager sets the sim's switches and knobs to match your panels. Off, the sim starts the way the mission set it up. The manager asks you to confirm before turning it on.

**BMS display refresh rate** *(default: 30 Hz)*

How often BMS renders the exported cockpit display textures that RTTClient draws on your secondary monitors. Higher is smoother but costs BMS GPU and CPU. This setting takes effect the next time you click **Apply BMS Displays** in the Multi-Display Management dialog and restart BMS.

**Auto-launch BMS displays** *(default: off)*

When enabled, the manager detects when BMS starts running and automatically launches RTTClient. When off, you start RTTClient yourself by navigating to `[BMS install]\Tools\RTTRemote\RTTClient64.exe`. See [Cockpit Displays in BMS](cockpit-displays-in-bms.md).

**BMS displays always on top** *(default: on)*

Draws RTTClient's cockpit display windows above other windows on secondary monitors, so they aren't covered by the taskbar. Takes effect the next time you click **Apply BMS Displays** and restart BMS.

---

## Display

**Show control hints** *(default: on)*

Shows a short description when you hover a button or control in the manager. Turn off for a cleaner view once you know your way around.

**Hint display delay** *(default: 400 ms)*

How long you hover before a control hint appears. This setting is grayed out when Show control hints is off.

---

## App Behavior

> [!NOTE]
> This section and the three below it arrive with manager **1.6.0**.

**Close button hides to the system tray** *(default: off)*

With this on, closing the window keeps the manager running in the system tray so your boards, sim forwarding, and displays stay live. Reopen from the tray icon, which also offers **Hot start (launch session)**. Quit fully from the tray icon's menu.

**Start with Windows** *(default: off)*

Launches the manager automatically when you sign in to Windows. Pairs naturally with the tray option for a cockpit PC that should always be ready to fly.

**Repair DCS integration automatically** *(default: on)*

Checks the DCS integration at startup and reinstalls anything a DCS update wiped: export script, aircraft patches, and stick input profile. See the **Surviving DCS updates** section of [Set Up DCS](set-up-dcs.md).

---

## Flight Session

The ordered list of apps that [Hot Start](hot-start.md) launches, with per-app delays, admin elevation, and the **Restore display layout first** option. Full details on the [Hot Start](hot-start.md) page.

---

## Display Layout

**SAVE CURRENT LAYOUT** and **RESTORE SAVED LAYOUT** snapshot and restore your multi-monitor arrangement. Full details on the [Display Layout](display-layout.md) page.

---

## Backups

Backs up and restores DCS bindings and the BMS keyfile, and exports or imports the manager's whole configuration. Backups land in **Documents\AIM Cockpit Manager Backups**. Full details on the [Backups](backups.md) page.

---

## Software

**Check for updates automatically** *(default: on)*

Checks the manager release page when the app starts, then every few hours while it runs, including from the system tray, and shows a banner if a newer version is available. See [Update the Manager](update-the-manager.md).

**Version and update status**

Shows the installed manager version and whether an update is available. The **CHECK NOW** button triggers a manual check. The version is also at the bottom of the left sidebar; clicking it checks too, and the small **i** next to it opens the About window with the release notes. If an update is available, a **GET UPDATE** button opens the releases page. See [Update the Manager](update-the-manager.md).

---

**See also:** [Cockpit Displays in BMS](cockpit-displays-in-bms.md), [Update the Manager](update-the-manager.md)
