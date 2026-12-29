# POCO X7 Pro — HyperOS Debloat & BGMI 120 FPS Recovery Guide
**Device:** POCO X7 Pro (`rodin`) | **SoC:** MediaTek Dimensity MT6899 | **OS:** HyperOS 3.0 / 4.0 (Android 16 / 17)

> [!IMPORTANT]
> Run these commands **after any OTA update** if BGMI goes back to 60 FPS or bloat comes back.
> Plug phone to PC → Enable USB Debugging → Open PowerShell → Paste and run.
>
> **FOR HYPEROS 4 / ANDROID 17 — DO THIS FIRST BEFORE TUNING THE SYSTEM:**  
> Set up **`Shark-en` + `KernelSU`** (plus `Termux` and **grant `Shell` / `com.android.shell` in KernelSU > Superuser**) **FIRST** so the AI / PC ADB has full temporary `su` system access (`adb shell su -c ...`) — Android 17 blocks non-root `pm uninstall --user 0` on system apps and `setprop persist.sys.*`. Do **NOT** open banking/UPI apps until you reboot and finish full cleanup after all commands are done. (See **Manual Config — HyperOS 4** below for exact setup & cleanup steps.)

---

## STEP 1 — Verify Device is Connected & Check ROM Region
```powershell
adb devices
# Should show: <DEVICE_SERIAL>   device

# Check your exact ROM build version & region
adb shell getprop ro.build.version.incremental
adb shell getprop ro.product.build.version.incremental
```

> **ROM Region Identification (Crucial for Dialer & Call Recording):**
> Look at the 4th and 5th letters in your build string (e.g. `OS3.0.x.x.VOJ**IN**XM` vs `VOJ**MI**XM`):
> * **`IN` (India ROM):** Native MIUI dialer and silent call recording are already present out of the box! **SKIP STEP 2B entirely.**
> * **`MI` (Global ROM) / `EU` (EEA):** Restricted by Xiaomi overlay. **Run STEP 2B** to unlock the MIUI dialer and enable native call recording.

---

## STEP 2 — Remove All Bloatware (Safe Debloat)

> [!NOTE]
> These are 100% safe. Banking apps, WhatsApp, Facebook app, Google apps are all untouched.
> `--user 0` means it only removes for your user account. Factory reset restores them if needed.

```powershell
$pkgs = @(
  'com.facebook.appmanager',   # Facebook background installer stub
  'com.facebook.services',     # Facebook background telemetry stub
  'com.facebook.system',       # Facebook background system stub
  'com.xiaomi.joyose',         # THERMAL FPS THROTTLER — kills 120 FPS in BGMI
  'com.miui.daemon',           # MIUI telemetry daemon (background CPU drain)
  'com.xiaomi.mipicks',        # GetApps store notifications
  'com.mi.appfinder',          # App recommendation daemon
  'com.xiaomi.discover',       # Promotional push service
  'com.mi.global.pocobbs',     # POCO Community app
  'com.mi.global.shop',        # Xiaomi Store app
  'com.miui.bugreport',        # Bug report background daemon
  'com.miui.yellowpage',       # Yellow Pages / spam caller listings
  'com.mi.globalminusscreen',  # App Vault (-1 screen news/promo feed)
  'com.xiaomi.glgm',           # Xiaomi Game Center bloat
  'com.miui.videoplayer',      # Mi Video (ad-heavy)
  'com.mi.globalbrowser',      # Mi Browser (ad & tracking heavy)
  'com.xiaomi.ugd',            # User Growth Daemon (ad profiling)
  'com.bsp.catchlog',          # CatchLog background debug daemon
  'com.debug.loggerui',        # Mediatek Logger UI
  'com.miui.virtualsim',       # Virtual SIM roaming stub
  'com.miui.vsimcore',         # Virtual SIM core stub
  'com.xiaomi.payment',        # Mi Pay (skip if you use Mi Pay)
  'com.miui.msa.global',       # MIUI System Ads (MSA)
  'com.miui.analytics'         # MIUI Analytics / telemetry
)
foreach ($pkg in $pkgs) {
  $output = adb shell pm uninstall -k --user 0 $pkg
  "$pkg : $output"
}
```

> [!TIP]
> Some packages may say `Failure [not installed for 0]` — this is fine. It means they were already removed or were never present on your build.

---

## STEP 2B — [CONDITIONAL] Unlock MIUI Dialer & Call Recording (Global & EU ROM Only)

> [!WARNING]
> **DO NOT RUN THIS IF YOU HAVE THE INDIA (`IN`) ROM.**  
> The India ROM already has MIUI Contacts, Dialer, and silent call recording baked in.  
> **Only run this step if your phone is running Global (`MI`) or European (`EU`) ROM** where Google Dialer is forced and call recording is blocked.

```powershell
# 1. Remove the Global regional carrier restriction overlay (Canta: com.android.phone.cust.overlay.miui)
adb shell pm uninstall -k --user 0 com.android.phone.cust.overlay.miui

# 2. (Optional) Remove Google Dialer & Contacts if you want pure MIUI dialer only
adb shell pm uninstall -k --user 0 com.google.android.dialer
adb shell pm uninstall -k --user 0 com.google.android.contacts

# 3. Restore and activate native MIUI Contacts and InCallUI
adb shell pm install-existing com.android.contacts
adb shell pm install-existing com.android.incallui

# 4. Grant missing core telephony & call-log permissions to com.android.incallui
# (Fixes SecurityException on ContactProfileProvider.queryProfileSync in Global HyperOS 4 ROMs)
adb shell pm grant com.android.incallui android.permission.READ_CALL_LOG
adb shell pm grant com.android.incallui android.permission.WRITE_CALL_LOG
adb shell pm grant com.android.incallui android.permission.READ_PHONE_STATE
adb shell pm grant com.android.incallui android.permission.CALL_PHONE
adb shell pm grant com.android.incallui android.permission.ANSWER_PHONE_CALLS
adb shell pm grant com.android.incallui android.permission.READ_PHONE_NUMBERS

# 5. Ensure ongoing in-call controls & heads-up banners work + Power button ends call safety net
adb shell settings put secure in_call_notification_enabled 1
adb shell settings put global heads_up_notifications_enabled 1
adb shell settings put system game_dnd_mode 1
adb shell settings put secure incall_power_button_behavior 2
```

> **Setup on Phone (Global / EU ROM only):**
> 1. Go to **Settings > Apps > Manage Apps > (three dots top-right) > Default Apps > Dialing** → Set to **Contacts and Dialer (MIUI)**.
> 2. Go to **Settings > Apps > Manage Apps > Contacts and Dialer > App Permissions** → Grant **Microphone, Phone, Call Logs, and Storage**.
> 3. Open the **MIUI Phone app** → Tap the **Gear icon (top right)** → **Call Recording** → Toggle **Record calls automatically** ON.  
>    *(Saves silently without any "This call is being recorded" announcement).*

---

## STEP 2C — Fix In-Game Full-Screen Call Takeover (Both Global & India ROMs)

Fixes the HyperOS bug where receiving/answering a call during BGMI pulls up the full-screen dialer instead of staying in a compact floating banner.

```powershell
# Grant Alert / Pop-up Window permissions over full-screen games
adb shell appops set com.android.incallui SYSTEM_ALERT_WINDOW allow
adb shell appops set com.android.contacts SYSTEM_ALERT_WINDOW allow
adb shell pm grant com.android.incallui android.permission.SYSTEM_ALERT_WINDOW

# If still using Google Dialer:
adb shell appops set com.google.android.dialer SYSTEM_ALERT_WINDOW allow
adb shell pm grant com.google.android.dialer android.permission.SYSTEM_ALERT_WINDOW
```

> **Phone Settings for In-Game Floating Calls:**
> 1. Go to **Settings > Additional Settings > Developer Options** → Scroll down and turn ON:
>    * **Enable freeform windows**
>    * **Force activities to be resizable**
> 2. Go to **Settings > Apps > Manage Apps > Phone / Contacts and Dialer > Other permissions**:
>    * **Display pop-up windows while running in the background** → Set to **Always allow**.
>    * **Display pop-up window** → Set to **Always allow**.
> 3. **During BGMI:** When a call heads-up notification drops from the top, tap **Answer directly on the banner**. If it ever expands, a single upward swipe on the gesture bar immediately minimizes it to a floating pill without exiting BGMI.

---

## STEP 2D — Deep Privacy, Telemetry & AI Engine Debloat

```powershell
$deepPkgs = @(
  'com.miui.misightservice',               # MiSight diagnostic telemetry logger
  'com.miui.guardprovider',                # Guard Provider (Tencent/Cheetah definitions scanner)
  'com.miui.cleaner',                      # Xiaomi Cleaner (Tencent engine, ad-heavy)
  'cn.wps.xiaomi.abroad.lite',             # Mi Doc Viewer (WPS Lite ad/promo stub)
  'com.xiaomi.simactivate.service',        # Xiaomi SIM Activation (background SMS to Mi Cloud)
  'com.google.android.apps.wellbeing',     # Digital Wellbeing (24/7 background usage tracker)
  'com.google.android.feedback',           # Google Feedback crash/telemetry reporter
  'com.google.android.printservice.recommendation', # Print recommendation scanner
  'com.xiaomi.aiasst.vision'               # HyperOS AI Assistant Vision service
)
# Note: com.xiaomi.aicr & com.xiaomi.aiservice are KEPT/RESTORED for Depth Effect, AI Wallpapers & Stacked Widgets.
foreach ($pkg in $deepPkgs) {
  adb shell pm uninstall -k --user 0 $pkg
}
# Note: com.miui.misound (Earphones / Dolby Atmos) is intentionally KEPT to preserve sound presets & EQ.
```

---

## STEP 3 — Apply BGMI 120 FPS & Performance Tweaks

```powershell
# Lock display to 120Hz (bypasses HyperOS's hidden 90Hz cap on miui_refresh_rate)
adb shell settings put system peak_refresh_rate 120.0
adb shell settings put system min_refresh_rate 120.0
adb shell settings put system user_refresh_rate 120
adb shell settings put --user 0 secure miui_refresh_rate 120
# Prevent HyperOS thermal/powerkeeper refresh drop (was 0 on HyperOS 3, null on HyperOS 4)
adb shell settings put system thermal_limit_refresh_rate 0

# Snappy UI animations (0.5x = twice as fast touch response)
adb shell settings put global window_animation_scale 0.5
adb shell settings put global transition_animation_scale 0.5
adb shell settings put global animator_duration_scale 0.5

# Clear Battery & Performance cloud game-throttle cache (ONLY if stuck at 60/90 Hz — resets battery learning for 24–48h)
adb shell pm clear com.miui.powerkeeper

# Enable Full Video Toolbox & Screen-Off Sound (Style, Dolby Atmos, Cast, Record)
adb shell settings put system video_tool_box_enable 1
adb shell settings put secure video_tool_box_enable 1
adb shell settings put global screen_off_sound_enable 1

# Route games through MediaTek Game Driver & enable Performance Mode (WildBoost 3.0)
adb shell settings put global game_driver_all_apps 1
adb shell settings put system speed_mode 1
adb shell settings put secure speed_mode_enable 1
adb shell settings put system power_mode_open 1

# Anti-Theft: Require PIN/Password to Power Off or Reboot When Locked
# Real HyperOS 4 key read by com.miui.permcenter.shutdown.ShutDownPasswordActivity:
adb shell settings put secure miui_shut_down_password_enabled 1
# Legacy/companion flags (kept for compatibility across HyperOS 3/4):
adb shell settings put secure miui_power_off_verify 1
adb shell settings put global power_off_verify_enable 1
```

> [!TIP]
> **Optional 90 Hz / 120 Hz Quick Override (via ADB):**
> Settings only shows 60 Hz and 120 Hz. To lock a steady **90 Hz** for daily battery balance:
> ```powershell
> adb shell "settings put system user_refresh_rate 90; settings put secure user_refresh_rate 90; settings put system peak_refresh_rate 90"
> ```
> To revert to **120 Hz** for BGMI, re-run the 120 Hz lines in STEP 3 (or open Display > Refresh rate in Settings).

---

## STEP 3B — Privacy & RAM Optimization (Run Once)

```powershell
# 1. Private DNS — Cloudflare 1.1.1.1
# Blocks Xiaomi/ad tracking at network level, faster browsing
# Works on WiFi AND mobile data. Survives reboots permanently.
adb shell settings put global private_dns_mode hostname
adb shell settings put global private_dns_specifier one.one.one.one

# 2. Disable Google Ad Tracking ID
# Stops apps tracking you for targeted ads. No app functionality affected.
adb shell settings put global advertising_id_limit_ad_tracking 1
```

> [!TIP]
> **DNS can also be set manually on your phone (no PC needed):**
> Settings → More Connection Settings → Private DNS → Private DNS provider hostname → type `one.one.one.one` → Save

> [!NOTE]
> **Background Process Limit (manual — permanent):**
> Settings → Developer Options → Background Process Limit → **"At most 4 processes"**
> This keeps more RAM free for BGMI at all times. Survives all reboots.

---

## STEP 3C — Background Process Lockdown, Cached Apps Freezer & Adaptive Battery (No Root Needed)

Locks background polling on heavy non-critical apps (`Instagram`, `Facebook`, `Amazon`, `Flipkart`, shopping/travel/social/browser apps, etc.) while keeping `WhatsApp`, `Phone`, `SMS`, **Banking/UPI/Auth**, media/music apps, and **Google Play Services (FCM)** unrestricted.

> [!NOTE]
> **Does NOT need root or `POST_NOTIFICATION` blocks.** High-priority order/delivery/OTP alerts for shopping and delivery apps still arrive through Google Play Services (`com.google.android.gms`) while idle background polling stays dead.  
> To mute **promo/ad notifications only**, turn off Deals/Offers/Marketing channels in **Settings → Apps → Manage apps → [App] → Notifications** (keeping Orders/Delivery ON).

```powershell
# 1. Enable Cached Apps Freezer, Adaptive Battery & App Standby
adb shell settings put global cached_apps_freezer enabled
adb shell settings put global adaptive_battery_management_enabled 1
adb shell settings put global app_standby_enabled 1

# 2. Customize this list with apps that must stay unrestricted (messaging, banking/UPI, alarms, etc.)
$keepUnrestricted = @(
  # Messaging & media
  'com.whatsapp',
  'org.telegram.messenger',
  # Add your preferred banking / UPI / auth / payment package names here, e.g.:
  # 'com.google.android.apps.nbu.paisa.user',
  # 'net.one97.paytm',
  # 'in.org.npci.upiapp',
  # 'com.google.android.apps.authenticator2',
  # Functional guardrails (alarms, recorders, calendars, weather, games, Google security stubs)
  'com.android.deskclock',
  'com.android.soundrecorder',
  'com.miui.screenrecorder',
  'com.google.android.calendar',
  'com.xiaomi.calendar',
  'com.miui.weather2',
  'com.pubg.imobile',
  'com.google.android.apps.adm',
  'com.google.android.safetycore',
  'com.google.android.contactkeys',
  'com.google.ar.core',
  'com.google.android.apps.wallpaper'
)

$all3p = (adb shell pm list packages -3 --user 0) | ForEach-Object { $_ -replace '^package:', '' -replace '\r', '' } | Sort-Object -Unique
$lockList = @('com.android.chrome') + ($all3p | Where-Object { $keepUnrestricted -notcontains $_ })
foreach ($pkg in $lockList) {
  adb shell appops set $pkg RUN_IN_BACKGROUND ignore | Out-Null
  adb shell appops set $pkg RUN_ANY_IN_BACKGROUND ignore | Out-Null
  adb shell am set-standby-bucket $pkg restricted | Out-Null
  adb shell am force-stop $pkg | Out-Null
}
"Locked down $($lockList.Count) apps (kept $($keepUnrestricted.Count) 3P + system Phone/SMS/GMS unrestricted)."

# 3. Revert any single app later (example: restore background access for a specific app)
# adb shell "appops set <package.name> RUN_IN_BACKGROUND allow; appops set <package.name> RUN_ANY_IN_BACKGROUND allow; am set-standby-bucket <package.name> active"
```

**Additional HyperOS 4 (`OS4.0.x.x`) Notes:**
* **SystemUI Tuner permission (optional):** `adb shell pm grant com.zacharee1.systemuituner android.permission.WRITE_SECURE_SETTINGS`
* **AOD 10-second limit (`rodin`):** `com.miui.aod.doze.MiuiAodService` enforces `<bool name="is_only_support_keycode_goto">true</bool>` from read-only EROFS/AVB `/product/etc/device_features/rodin.xml`. No-root flags (`aod_mode_time=0`, `aod_show_style=1/2`, `doze_always_on=1`) and temp-root `persist.sys.aod.*` props cannot permanently bypass it on a locked bootloader. Use stock 10s tap-to-show, or a third-party/FOSS AOD app with pixel-shifting if desired.

---

## STEP 4 — Verify Everything Applied Correctly

```powershell
adb shell settings get system peak_refresh_rate
# Expected: 120.0

adb shell settings get system min_refresh_rate
# Expected: 120.0

adb shell settings get secure miui_refresh_rate
# Expected: 120

adb shell settings get global window_animation_scale
# Expected: 0.5

adb shell settings get global private_dns_mode
# Expected: hostname

adb shell settings get global private_dns_specifier
# Expected: one.one.one.one

adb shell settings get global advertising_id_limit_ad_tracking
# Expected: 1

# Verify joyose & daemon are NOT installed
adb shell pm list packages --user 0 | findstr /i "joyose"
# Expected: (empty — no output)

adb shell pm list packages --user 0 | findstr /i "com.miui.daemon"
# Expected: (empty — no output)

# (If Global/EU ROM) Verify overlay is removed
adb shell pm list packages --user 0 | findstr /i "cust.overlay.miui"
# Expected: (empty — no output)
```

---

## STEP 5 — Final Steps on Phone (No PC Needed)

After running the above commands:

1. **Settings > Display & Brightness > Refresh Rate**
   - Select **Custom**
   - Tap **"Apps using high refresh rate"**
   - Find **BGMI** → Set to **120 Hz**

2. **Inside BGMI > Settings > Graphics & Audio**
   - Graphics: **Smooth**
   - Frame Rate: **120 FPS / Extreme+**

3. **Reboot the phone** once for clean daemon termination.

---

## What Is Protected — NEVER Touched

| Category | Example Packages | Status |
|:---------|:-----------------|:-------|
| Messaging | `com.whatsapp`, `com.android.mms` | ✅ Kept |
| Dialer & Call Recording | `com.android.contacts`, `com.android.incallui`, `com.mediatek.callrecorder` | ✅ Kept |
| Social & Shopping Apps | `com.facebook.katana`, `com.twitter.android`, shopping apps | ✅ Kept |
| Banking, UPI & Gov ID Apps | All third-party banking, UPI, wallet, and ID apps | ✅ Kept |
| Google Play Services | `com.google.android.gms` | ✅ Kept |
| Mi Security | `com.miui.securitycenter` | ✅ Kept |
| Battery & Performance | `com.miui.powerkeeper` | ✅ Kept |
| Sound / Dolby Atmos | `com.miui.misound` | ✅ Kept |
| Game Space | *(inside `com.miui.securitycenter`)* | ✅ Kept |

---

## 30 Hz On The Go (No PC Needed)

> [!TIP]
> **SystemUI Tuner** (`com.zacharee1.systemuituner`) can optionally be used with `WRITE_SECURE_SETTINGS` granted via ADB.
> However on HyperOS 3/4 (Android 16/17), the refresh rate option may not be exposed.
> **Alternative:** Use 60Hz for trips (Settings > Display > Refresh Rate > 60Hz). The battery difference between 30Hz and 60Hz is minimal; the big win is 120Hz → 60Hz which you already have.

---

## Battery Savings Unlocked After Debloat

| Removed Service | Battery Impact It Was Causing |
|:----------------|:------------------------------|
| `joyose` | Constantly polling temp sensors & GPU |
| `miui.daemon` | Phoning home to Xiaomi every ~60 seconds |
| `miui.msa.global` | Fetching ads every few minutes |
| `xiaomi.ugd` | Profiling usage in background |
| `facebook.appmanager/services/system` | GCM wakeups every 2–3 min |
| `xiaomi.discover` | Fetching promo content in background |
| `mi.globalminusscreen` | Refreshing news on lock screen |
| `bsp.catchlog` | Writing debug logs to disk non-stop |

**Estimated gain: ~45–90 minutes extra screen-on time per charge.**

---

## Trip Mode Quick Reference

| Scenario | What To Do |
|:---------|:-----------|
| Daily use / travel | **60Hz** — Settings > Display > Refresh Rate > 60Hz |
| Playing BGMI | **120Hz** — Settings > Display > Refresh Rate > Custom > 120Hz |
| Reading / idle / max battery save | Open **SystemUI Tuner** → Display → Set **30Hz** |
| Very low battery | Settings > Battery > **Ultra Battery Saver** |
| Back from trip | Switch to 120Hz — everything works immediately, no PC needed |

---

## After OTA Update — What To Recheck

| Item | Affected by OTA? | Action |
|:-----|:-----------------|:-------|
| Debloated packages | ⚠️ Sometimes re-enabled on major update | Re-run STEP 2 |
| `cust.overlay.miui` (Global/EU only) | ⚠️ Re-enables on major update | Re-run STEP 2B |
| `peak/min_refresh_rate = 120` | ⚠️ May reset on major update | Re-run STEP 3 |
| `miui_refresh_rate = 120` | ⚠️ May reset on major update | Re-run STEP 3 |
| Animation scales `0.5x` | ⚠️ May reset on major update | Re-run STEP 3 |
| BGMI in-game settings | ✅ Never affected by OTA | No action needed |
| Per-app 120Hz toggle for BGMI | ✅ Saved in your profile | No action needed |

> [!CAUTION]
> After a **major version OTA** (e.g. HyperOS 3.0 → 4.0), always re-run Steps 2, 2B (if on Global/EU), 3, and 4 to restore everything. Takes less than 2 minutes.

---

## Manual Config — HyperOS 4 Flagship Features (Locked Bootloader)

> [!WARNING]
> **Phase 1 is a MANUAL on-phone process** using temporary RAM root (`Shark-en` + `KernelSU`).  
> Never open banking, UPI, or password manager apps while `Shark-en`, `KernelSU`, or `Termux` are installed. Complete the full cleanup before using financial apps.

### Phase 1 — Manual Flagship Visual Tweaks (Temporary Root)

1. **Install Required APKs on Phone:**
   * `Shark-en` (`Shark-en-2.6.0-stable.apk`), `KernelSU Manager` (`arm64-v8a`), and `Termux` (`arm64-v8a`).
   * Temporarily disable **Play Protect** (Play Store > Profile > Play Protect > Gear icon) and **Security Scan before installing** (Security app > Gear icon > Security scan).
   * After installing all three, go to **Settings > Apps > Manage apps > [App] > Allow restricted settings** for each.
2. **Trigger Temporary Root & Pre-Grant Permissions (For Both Termux & PC ADB):**
   * Enable **Shark-en** in **Settings > Additional settings > Accessibility > Downloaded apps**.
   * In **Developer options**, enable **USB debugging**, **Install via USB**, and **USB debugging (Security settings)**.
   * Pair **Wireless debugging** using the 6-digit pairing code in Shark-en's notification prompt.
   * Close all recent apps except **Shark-en** and **KernelSU** → tap **One Click Root** in Shark-en.
   * Pre-grant all required permissions in **Shark-en**, **Termux**, and **KernelSU > Superuser** (toggle **Termux ON**; also toggle **Shell** / `com.android.shell` if executing commands directly from PC via `adb shell su -c ...`, which avoids Termux multiline backslash/paste errors!).
   * **Android 17 / HyperOS 4 (`OS4.0.x.x`) Note:** Non-root `adb shell pm uninstall --user 0` on system apps is blocked by Android 17 (`only root can delete system app for a particular user`) and `pm disable-user` is blocked by HyperOS (`Cannot disable system packages`). Execute the full removal loop via PC ADB `adb shell su -c ...` (or single-line in Termux `#`, with no nested `su` and no `\` continuations) while temp root is active, then reboot and clean up.
3. **Run Persistent Flagship Properties in Termux (`su`) or PC ADB (`adb shell su -c`):**
   ```bash
   # Unlock Advanced Textures & Soft/Liquid Glass
   setprop persist.sys.advanced_visual_release 4
   setprop persist.sys.bionic_material_supported true
   setprop persist.sys.background_blur_supported true

   # Unlock Flagship Animation & Rendering Tier (including Computility V2)
   setprop persist.sys.computilityV2.devicelevel 3
   setprop persist.sys.computilityV2.cpulevel 6
   setprop persist.sys.computilityV2.gpulevel 6
   setprop persist.sys.computility.cpulevel 6
   setprop persist.sys.computility.gpulevel 6

   # Optional extra visuals / scheduler (leave thermal_break false for BGMI heat safety)
   setprop persist.sys.support_ai_wakeup_effect true
   setprop persist.sys.turbosched.enable true
   # setprop persist.sys.device.freeform_hwui_corner_supported true  # note: HyperOS init may reset on boot
   # setprop persist.sys.device.freeform_hwui_shadow_supported true  # note: HyperOS init may reset on boot

   # Enable Native Stacked Recents Menu & Layout
   setprop persist.sys.miui_recents_enable_stack true
   settings put global task_stack_view_layout_style 3
   settings put system miui_home_animation_rate 2

   # Verify
   getprop persist.sys.advanced_visual_release   # Expected: 4 or 6
   getprop persist.sys.miui_recents_enable_stack # Expected: true
   ```
4. **Reboot & Full Cleanup (Mandatory for Banking/UPI):**
   * **Restart your phone** to wipe temporary root from RAM.
   * Enable **Advanced textures** and **Visual style (Soft/Translucent Glass)** in **Settings > Display & brightness**, and check **Settings > Home screen > Arrange items in Recents** (clear **POCO Launcher** cache if hidden).
   * Uninstall **Shark-en**, **KernelSU**, and **Termux**, and delete their `.apk`/`.zip` files from `/sdcard/Download`.
   * Turn **OFF** Wireless debugging, USB debugging, and **Developer options**, re-enable **Google Play Protect**, run **Cleaner** in Security, and **reboot once more**.

---

### Phase 2 — Selective Restore (AI Engine & AI Service Only)

Only **`com.xiaomi.aicr`** (HyperAI Engine) and **`com.xiaomi.aiservice`** (AI Service) are restored for **Depth Effect, AI Wallpapers, and Stacked Widgets**.  
*(Packages like `com.xiaomi.joyose`, `com.xiaomi.ugd`, `com.xiaomi.discover`, and `com.mi.globalminusscreen` remain **uninstalled** to preserve 120 FPS in BGMI and keep bloat/ads away).*

```powershell
# Restore only AI Engine & AI Service
adb shell cmd package install-existing com.xiaomi.aicr
adb shell cmd package install-existing com.xiaomi.aiservice
```

**On-Phone Steps After Restoring:**
1. Disable **Wallpaper Carousel** under **Settings > Lock screen > Wallpaper Carousel**.
2. Clear cache on **Themes** (**Settings > Apps > Manage apps > Themes > Clear data > Clear cache**).
3. Enable Video Toolbox apps in **Settings > Additional settings > Floating windows > Sidebar > Video apps**.
4. **Restart your phone** so the restored AI services bind cleanly with SystemUI.

---

*Note: All commands are intended for personal devices with user consent. Re-run after major OTA updates as needed.*