# Changelog

## 0.10.1-beta.2
- **The WoW fishing bite rumbles on every bite again.** *Only while fishing* is gone. Neither way of telling
  "fishing" held up in play: 0.10.0 measured the wrong part of the sound as the background, and the cast is
  20 dB quieter than the bite and lands under the last splash and the loot sound when you recast straight away, so
  it was never heard. Both dropped every real bite. Now every splash that matches rumbles, as in 0.9.0: the odd
  splash that isn't yours may rumble too, but bites aren't missed.
- The fourth bite splash from beta.1 stays: WoW plays one of four files for a bite, and IO Hub knows all four.

## 0.10.1-beta.1
- **WoW fishing bite rumbles again while you fish.** 0.10.0's *Only while fishing* went by how quiet WoW was just
  before a splash, expecting FishIO to have the music and ambience off. Fishing somewhere loud (or with that sound
  back on) read as not fishing, so real bites were dropped. It now listens for your **fishing cast** instead: a
  splash only rumbles within 30 seconds of IO Hub hearing you cast, which is how long a cast lasts. It works
  whatever the music, ambience and effects are doing, and doesn't need FishIO.
  - The cast is recognised from WoW's own cast sound (sound kit 3354), measured the same way as the bite. On WoW's
    files it was caught alone at three volumes and under zone music 6 to 20 dB quieter than it; the bite and jump
    splashes, 90 seconds of music and 146 random game sounds never came close.
  - The trigger shows when it last heard your cast. switch.log notes each cast heard, near misses, each splash
    ignored for having no cast before it, and how long after the cast each bite came.
- **The fourth bite splash.** WoW plays one of four splash files for a bite; IO Hub only knew three, so about one
  bite in four could be missed. It now knows all four.

## 0.10.0
- **PlayStation and Switch controllers work without extra software.** IO Hub reads DualShock 4, DualSense (and
  DualSense Edge), Switch Pro Controllers and Joy-Cons itself, over USB or Bluetooth. No DS4Windows, BetterJoy or Steam
  needed. They do everything an Xbox controller does here:
  - **Controller triggers**: presses, taps, holds, While held and the profile picker.
  - **Mouse mode**: sticks, clicks, scrolling and the D-pad.
  - **Rumble**: the Rumble function and the WoW fishing bite. Switch pads buzz at one strength on both sides, since
    their rumble works differently.
  - **Buttons map by position**, the way Steam does it: the bottom face button is A on every controller (Cross on
    PlayStation, B on Switch). Share/Create/Minus are View, Options/Plus are Menu, and the PS and Home buttons are
    the Xbox button. Triggers work on any controller, whichever one recorded them.
  - **Button names follow your controller.** With only PlayStation pads connected, triggers read *PS + Cross*; with
    only Switch pads, *Home + B*. Mixed or Xbox pads keep the Xbox names.
  - Three new buttons can be used in triggers: the PlayStation **touchpad click**, the DualSense **mic button** and the
    Switch **Capture** button.
  - A left and right Joy-Con together count as one controller.
  - The Devices page shows these pads as *read by IO Hub*, with their battery level on Bluetooth.
  - On Bluetooth, the first rumble switches a PlayStation pad to its full report mode, as Steam does. A game that reads
    it through old DirectInput loses it until it reconnects. If DS4Windows or BetterJoy hides the real pad, IO Hub
    reads the Xbox pad they make instead.
- **One press, one trigger.** In a game with Steam Input, Steam adds a virtual Xbox pad for a PlayStation or Switch pad,
  so IO Hub sees the same press twice. It now fires once.
- **Controllers go to sleep again.** With IO Hub running, an Xbox controller stayed on past its own 15-minute sleep.
  IO Hub asked it for its battery level every 1.5 seconds; now it asks once when the controller connects and then only
  while it's being used. Everything else IO Hub reads comes from Windows' copy of the controller's last report and
  sends the controller nothing.
- **Turn a controller off.** Each wireless controller's functions on the Devices page have *Turn off*, and triggers can
  do it too (*Change a device* → Controllers → *Turn off*, which turns off every wireless controller that's on).
  - Xbox controllers go off through Windows' own (undocumented) power-off call, or on Bluetooth by dropping the link,
    which makes the controller turn itself off. Switch pads get their own sleep command; PlayStation pads have their
    Bluetooth link dropped, as a PlayStation does.
  - A wired controller stays on while plugged in, so its *Turn off* says so.
- **Controllers turn off when left alone**, after 15 minutes by default, like on a console. Left alone means no
  button pressed and the sticks at rest, so a drifting stick doesn't keep it awake. Change it or set *Never* under the
  controller's functions → *Power settings*. Only wireless controllers.
- **Controllers that are off** are listed under the connected ones on the Devices page: each wireless controller IO
  Hub has seen, with the button that wakes it. A PC can't turn a wireless controller on, because its radio is off, so
  there's no on button. *Forget* takes one off the list until it connects again.
- **IO Hub installs FishIO**, on a new *Addons* page in the sidebar. IO Hub carries the FishIO addon inside the exe and
  updates installed copies when it starts with a newer one, so there's nothing to download.
  - A dropdown of every WoW version IO Hub finds, each with FishIO's state there, then *Install* (or *Update*) and
    *Open folder*. Reinstall, Remove and Copy folder path are in the *…* menu.
  - A copy with `.git` in its folder is a development copy: shown, never changed or removed.
  - FishIO is no longer in the DrangedAddons manager, so the two don't fight over its folder.
  - **FishIO 0.1.1** has its own icon, IO Hub's purple Penrose triangle, in WoW's addon list and the DrangedAddons
    window (`/dranged`).
- **WoW fishing bite: only while fishing.** With FishIO installed, a splash only rumbles when WoW's music and ambience
  were off just before it, which FishIO does while a fishing pole is in hand. A splash over music or ambience isn't
  yours, so it's ignored. On a day of play this kept the 4 rumbles that came with FishIO's quiet and dropped the 91
  that came over music or ambience. *Only while fishing* is a switch on the trigger, on by default; without FishIO for
  the WoW that's running, every matching splash still rumbles, and the trigger says so.
- **Record WoW's sound is gone** from the WoW fishing bite trigger. It was for tuning the bite detection, which is done.
- **Counters on the sidebar.** *Settings* and its *Updates* card show a counter when an IO Hub update is ready. *Addons*
  and FishIO's card show one when IO Hub has updated FishIO since you last looked, or when a copy couldn't be updated.
- **Checks for updates every hour** instead of every six hours, still one small request to GitHub each time.
- **The version is on the window**, at the bottom of the sidebar.
- switch.log notes controllers connecting, going idle, being used again and disconnecting, each turn-off attempt and
  its result, and each splash ignored because music or ambience was playing.

## 0.9.0
- **WoW fishing bite trigger.** On the Triggers page, *New trigger* → Integrations → *WoW fishing bite*, next to Steam
  Big Picture. It fires when your bobber splashes in World of Warcraft, and starts out rumbling your controller. It can
  do anything else a trigger can (switch a profile, mute a mic…) and doesn't show a notice card over the game.
  - WoW gives addons no event for the bite, so IO Hub listens to WoW's own sound (nothing from other apps) and
    recognises the bite splash itself: every 10 ms it compares how the loudness builds and how the sound splits from
    low to high against the three splashes WoW plays for a bite (sound kit 3355). Casting, reeling in, looting, fights
    and towns don't match. It rumbles about 0.6 s into the splash.
  - **Someone jumping, landing or walking in the water** doesn't rumble: the sound is also compared with WoW's
    jump/land-in-water splashes, and only rumbles if it's closer to the bite. Footsteps in water never come close.
  - **Other anglers' splashes** sound the same but quieter, since your bobber is the closest. The trigger learns how
    loud your splashes are and ignores one 20 dB or more quieter. What it learned is kept across restarts. An ignored
    splash doesn't hold off your own bite either.
  - **Sensitivity** (Low, Normal, High) sets how close to the bite a sound must be. One bite per splash.
  - **WoW sound meter**, live, to tune by. Drag on it to set the quietest splash that rumbles yourself; a grey tick holds
    the loudest of the last two seconds and a green one marks your last bite. *Auto* goes back to the learned level.
  - **Record WoW's sound** saves WoW's sound only to a WAV (*Open folder* shows them), with a list of every detection
    and every click, key or controller press, so clicking the bobber after each splash marks the real bites. Typing
    keys are listed only as *a typing key*. Stops by itself after 15 minutes, about 11 MB a minute.
  - switch.log notes each splash heard, each one ignored and why, and each near miss with how far off it was.
  - Matching the sound needs Windows 11. Elsewhere it goes by level: a loud sound after a couple of quiet seconds.
- **FishIO companion addon.** The trigger, and the controller's functions on the Devices page, say whether FishIO is
  installed and in which WoW version (*0.1.0 in WoW Forever*). FishIO turns WoW's music, ambience and chatter off
  while a fishing pole is in hand, so the splash stands out. IO Hub finds WoW from the running game, Blizzard's
  install path or the default folder. It can't tell whether the addon is turned on in game.
- **Rumble** is a new controller function: a buzz on every Xbox controller. Devices → the controller's functions →
  *Rumble settings* sets the pattern (Single, Double, Triple, Long buzz, Heartbeat, Rising, Flutter), strength (Light,
  Medium, Strong) and length (Short, Normal, Long) for every trigger that rumbles. Picking one plays it; *Try it*
  plays it again. Each buzz starts with a short kick so Light still spins the motors.

## 0.8.1
- **A controller's functions open when clicked.** Its "1 function" button did nothing until you left the Devices page
  and came back; the same went for an LG TV's display card. Sound devices weren't affected.

## 0.8.0
- **Device functions fold into the devices.** Instead of the *Show functions* switch and a table per tab, each device
  that can be changed has a "2 functions · 1 trigger" button. It opens that device's functions underneath (what it is,
  buttons to do it now, its triggers), and closes them again. Devices you leave open stay open.
  - Sound devices, Xbox controllers and LG TVs that are on have it on their own row or card.
  - Mouse mode's settings are under the controller's functions, behind *Mouse mode settings*.
  - Paired LG TVs that are off (so Windows doesn't list them) are under *TVs that are off* on the Video tab, so you
    can still turn one on.
  - Cameras have nothing to change yet, so they don't show the button.

## 0.7.0
- **While held works with every THEN.** On a key gesture or controller buttons:
  - *Switch to a profile*: switches while held, back to the previous setup when let go.
  - *Pick a profile*: the list stays open while held (pick with a number or button), and closes when let go.
  - *Change a device*: does the chosen action while held, then puts the device back how it was: on or off, the TV's
    input or app, the default sound device. If it couldn't tell how it was, an on/off is undone the obvious way.
- **Trigger rows don't wrap.** In the Rows layout WHEN, THEN and OPTIONS are fixed columns side by side, and the window
  can't be made narrower than they need (about 1520 px). The key or buttons sit under the gestures, and a device
  pick shows as two lines (the device, then what it does).
- A picker opened by holding a key no longer closes itself on that key's repeats, and key releases while a picker is
  open reach the gesture detector (they were swallowed, which could leave a key looking held).

## 0.6.1
- **The device menu opens.** On the Triggers page, *Change a device* → *Pick a device and what to change* listed the
  kinds of device, but clicking one did nothing: the app's menu style had no room for a submenu. Menus now open their
  submenus to the right (Controllers → your controller → Mouse mode → Toggle), with an arrow on items that have more.

## 0.6.0
- **The profile picker is a THEN choice now.** *Profile picker* and *Controller picker* are no longer separate trigger
  types: a *Key gesture* or *Controller buttons* trigger's THEN is *Switch to a profile*, *Pick a profile* or *Change
  a device*. Existing picker triggers carry over as they were.
- **While held for profiles.** Key gestures and controller buttons can switch to a profile while held, and back to
  the previous setup when let go (a press and let-go counts as one switch for the loop guard). While held on an on/off
  device function was already there; it isn't offered for pickers or one-off actions.
- **Single controller buttons.** A controller trigger can be one button on its own, like the Xbox button. The Triggers
  page says when that button also does something in games (or, for the Xbox button, opens Game Bar). Combinations
  still only count when exactly their buttons are held.

## 0.5.0
- **Triggers can change a device.** A trigger's *Then* is now either *Switch to a profile* or *Change a device*: pick
  the kind of device, the device, the feature and what to do with it. To start with:
  - Xbox controllers: Mouse mode (toggle, on, off).
  - Paired LG TVs: Power (toggle, on, off) and Input (HDMI 1-4).
  - Sound output and microphones: Mute (toggle, mute, unmute) and Make it the default.

  The list comes from what's connected, so a device only offers what it can do. Big Picture triggers can change a
  device too, with *Undo it when Big Picture closes*.
- **While held.** A new gesture for keys and controller buttons, offered when the trigger changes something that's
  on or off: on while held, back off when let go (like Steam's hold-the-Xbox-button mouse).
- **Mouse mode.** An Xbox controller drives the mouse, for the desktop on a TV. Switch it on under Devices → Input →
  Mouse mode ("Let IO Hub control the mouse with Xbox controllers"), then turn it on and off with a trigger.
  - Left stick moves the pointer (hold LT for slow and precise), right stick scrolls, A/B/X click left/right/middle,
    LB/RB are back/forward, the D-pad is the arrow keys, Menu is Enter, View is Esc and Y opens the on-screen keyboard.
  - Menu, View and Y act when let go and only on their own, so a View + Menu trigger doesn't also press Esc and Enter.
  - It pauses while a game or other fullscreen app is in front (games still see the controller), unless that's
    switched off. Four pointer speeds.
  - Turn off Steam's controller mouse (Guide Button Chord Layout and Desktop Layout) so the two don't fight.
- **Devices page shows what can be changed** when *Show functions* (top right) is on. Each tab has a functions table: *Controller functions* (Input), *TV
  functions* (Video, for paired LG TVs) and *Sound functions* (Audio, sound output and microphones), grouped by device.
  Every row is one function, with buttons to do it now and its triggers on the right (click one to open it).
  *Add a trigger* opens a new trigger on the Triggers page with the device already picked. Sound devices also have
  a ⋯ menu with the same things.

## 0.4.1
- **A TV turned off stays off.** Auto return switched the TV back to its old input and turned it off straight away.
  Switching inputs wakes the device there over HDMI-CEC (an Apple TV, say); one still waking when the TV went off
  missed the TV's "everyone off" signal and turned the TV back on. IO Hub now leaves the TV on the old input for
  8 seconds first, so that device is awake and goes to sleep with the TV. For 20 seconds after turning a TV off (Auto
  off or Auto return), if it comes back on by itself IO Hub turns it off once more, and `switch.log` says so.
- This happens in the background, so switching doesn't wait for it. Switching back to a profile that uses the TV,
  or *Turn it on now*, cancels it straight away.
- A TV that's in the middle of turning off counts as off (it can still report itself on for a few seconds).

## 0.4.0
- **Xbox controller triggers.** New trigger types under *Xbox controller*:
  - *Controller buttons*: press, double tap, triple tap or hold a button combination (like View + Menu) to switch
    to a profile, or to switch back with *Do it again to switch back*.
  - *Controller picker*: a button combination opens the profile list, then A, B, X, Y or a D-pad direction picks
    the profile (profile 1 is A, 2 is B, and so on, up to eight). View cancels.

  Click the buttons box, hold the buttons together on the controller, then let go. A combination needs two buttons
  or more, and only counts when exactly those buttons are held, so it won't go off mid-game while you're holding
  something else. LT and RT count as buttons; so does the Xbox button, in a combination. Controllers are only read
  while a controller trigger is on.
- **Auto return leaves the input as it was.** If the TV was off when IO Hub turned it on, IO Hub notes the input it
  woke up on (say HDMI 1 for the Apple TV). Leaving, it switches back to that input, then turns the TV off, so the
  remote turns it on there next time.

## 0.3.0
- **LG TVs turn on reliably.** IO Hub used to skip the wake-up whenever the TV answered on the network, and a TV with
  Quick Start+ answers while it's off, so nothing was sent. It now asks the TV whether it's on. If it's in standby it
  gets Wake-on-LAN plus the TV's own "turn on", repeated until the TV says it's on (up to 40 seconds). If only the
  picture is off, the picture is turned back on. A profile with *Auto on* now does this even while Windows still
  lists the TV.
- Wake-on-LAN goes out every network adapter, to each one's subnet and to the TV's address, so a VPN or virtual
  adapter can't swallow it. IO Hub learns the TV's network cards (wired and Wi-Fi) from the TV itself when pairing
  and whenever it's on.
- If LGTV Companion is installed, IO Hub asks it to turn the TV on as well, in case its route works where IO Hub's
  doesn't. It isn't needed.
- **Auto return.** A second choice under *When leaving*, next to *Auto off*. It returns the TV to how it was before
  IO Hub switched to it: off if it was off, otherwise the input or app it was showing (Apple TV on HDMI 1,
  Netflix…). Turn on one or the other; with neither, the TV is left on the PC's input.
- Searching for TVs to pair asks from every network adapter. With a TV already paired, an empty search says "No other
  LG TVs found to pair" (the paired TV is reached by its address either way).
- "Turn it on now" shows that it's working, and every step of turning a TV on goes to `switch.log`: its power state,
  where the wake-up went, and how long it took.

## 0.2.0
- **Displays come back at their own refresh rate.** Turning a display back on (switching from the TV to the monitor)
  let Windows pick its mode, which is often 60 Hz. IO Hub now remembers each display's resolution and refresh rate
  while it's on and asks for exactly that when it turns it back on. If a display still comes up different, the switch
  notice says so.
- **Safer switching.** Switches now queue instead of overlapping, display changes are at least 3 seconds apart, and
  Big Picture is given time to settle after the displays change (Steam recreates its window, which could look like
  Big Picture closing and set off a switch back and forth). If triggers switch 8 times within 2 minutes, they pause
  and say so instead of carrying on.
- **Switch log.** Every switch, its steps, how long Windows took and any problem go to `switch.log` in the data
  folder (Settings → Your data → Open folder), so a problem can be traced.
- **LG TV power, built in.** An LG TV gets an "LG TV power" row under its display in Profiles. *Pair this TV* finds
  LG TVs on the network (or takes an IP address); the TV asks once to allow IO Hub. Then, per profile: *Auto on* turns
  the TV on when switching to that profile (IO Hub waits for it to come up before changing displays), *Auto off*
  turns it off when switching to a profile that doesn't use it, and *Input* switches it to an HDMI input (sent a few
  times, and again after the displays change, because a TV that's just woken up often ignores the first one).
  Turning on needs "Turn on via Wi-Fi" (or Quick Start+) enabled on the TV. Nothing else to install.

## 0.1.3
- **Uses about a third of the memory.** Sitting in the tray: 32 MB instead of 115 MB. In use, after opening every
  page: about 50 MB instead of about 175 MB.
- The download is bigger, about 165 MB instead of 72 MB. The exe is no longer compressed: a compressed one has to
  unpack all of .NET into memory every time it starts, which was most of that 115 MB.
- The Overview's light beam does less work per frame.

## 0.1.2
- **Switches stop replaying their slide.** A switch now only animates when you flip it; before, every switch on a page
  slid back into place whenever the page refreshed, which made the page look like it was constantly reloading.
- **Much less work in the background.** Downloading an update refreshed the Settings page hundreds of times; now only
  the progress text changes, once per percent. Pages that aren't on screen (all of them, while the app is in the
  tray) no longer redraw when devices or triggers change; they catch up when you open them.

## 0.1.1
- **Beta updates.** Settings → Updates has a new "Get beta updates" switch. With it on, the app also offers
  pre-release versions to try new features early. Leave it off to get full releases only; if you turn it off while on
  a beta, you move to the next full release when it's out.

## 0.1.0

First release.

- **Devices:** lists displays (including ones on standby), audio outputs and inputs with live level meters, controllers, keyboards, mice and cameras. Updates on its own as things are plugged in or changed.
- **Profiles:** a table with profiles as columns and devices as rows. Pick which displays are on and which is the main one, the default sound and mic, the main input and the camera. Blank sections are left alone. Drag columns to reorder, pick colours, and start from your current setup.
- **Triggers:** hotkeys, double tap, triple tap or hold of a key, a profile picker (a gesture, then 1–9), and a Steam Big Picture integration that switches while Big Picture is open and reverts when it closes.
- **Overview:** this PC wired to each profile, with the active one lit. Flow, Hub and Tree layouts.
- **Switching** sets the default audio devices and turns displays on and off. A new display layout asks to be kept and undoes itself after 15 seconds if nobody answers.
- **Runs in the tray,** starts with Windows, installs per-user, and updates itself from GitHub releases.
