# PhantomDASH

**A 5-inch digital dash for your VW or Audi.** Big, clean gauges and a shift light on your windshield, fed live by your
[PhantomCAN](https://github.com/NotActuallyBlue/PhantomCAN) dongle. You set it up from your phone, sitting in the seat. There's no app to install.

<p align="center"><img src="img/in_car_live.jpg" width="720" alt="PhantomDASH on a windshield mount in a Golf GTI at dusk, six live gauges"></p>

**What you get**

* **Gauges you read at a glance:** four or six big numbers, a shift-light bar, and colors that turn yellow, then red, when something's off.
* **Made for tuned cars:** warning limits set for a Stage 1 or Stage 2 EA888 out of the box, and you can enter your own tune's numbers.
* **Looks right day and night:** eleven themes, with a day one and a night one that switch at the hours you set, seven number fonts, and brightness that follows the clock.
* **HSL when your tune has it,** mode 22 when it doesn't. It figures out your car and picks for you.
* **Hands off while driving:** settings lock above 10 mph, so nobody fiddles with it on the move.

*Why does this exist? [Here's the story](https://github.com/NotActuallyBlue/PhantomCAN#why-i-built-this).*

**It comes ready to use,** with its firmware and the list of values installed. Firmware updates will show up in this page's
[Releases](../../releases) (`phantomdash.bin` and a checksum file). Until the first one, what your dash came with is the newest.

**Contents:** [The details](#the-details) · [What you need](#what-you-need) · [Supported cars](#supported-cars) · [First start](#first-start) ·
[The phone page](#the-phone-page) · [Driving lockout](#driving-lockout) · [Updating the firmware](#updating-the-firmware) ·
[Troubleshooting](#troubleshooting) · [Safety and legal](#safety-and-legal) · [Credits and licenses](#credits-and-licenses)

---

## The details

<p align="center"><img src="img/in_car_live.gif" width="560" alt="PhantomDASH live in the car: the gauges move as the engine revs"></p>

![The dash at night (Pure Dark): four gauges and the shift lights](img/gauges.png)

![The same gauges in a day theme (High Noon): light backdrop, black numbers, the oil temperature in its yellow warning](img/gauges_day.png)

* **Three layouts: Quad (four big gauges), Grid (six) and Focus (one large and three small)** (by default boost, oil temperature, knock and coolant temperature, then intake air temperature and battery voltage). You choose what each gauge shows from your phone, and each number is sized automatically to fill its gauge.
* **Start-up sweep:** at power-on a tachometer sweeps to 8,000 rpm and back, then the gauges appear and the shift lights and scales sweep once, like an instrument cluster (the second sweep can be switched off).
* **Day and night themes:** eleven themes. Five light ones for the day, named after the time of day (Daybreak, High Noon, Afternoon, Golden Hour, and the soft Pastel Day; dark numbers on a light backdrop, easiest to read in direct sun) and six dark ones for the night (Pure Dark, Indigo, Magma, Aviation Amber, Phosphor, Pastel Night). Each has its own number color, and the numbers have a soft glow at night and a light shadow by day. The two pastel themes also have rounder shapes. The dash switches between your day and night theme automatically at the night hours (the same schedule as the brightness), and picks the right one before the first frame at power-on. Or keep one theme at any time of day.
* **Your look:** seven number fonts (clean, digital, italic, condensed, wide, technical, rounded), gauges in the open style with thin lines between them or on cards, a thin scale under each number in the theme's color (warning zones marked, the max value as a tick), and shift lights in green-to-red or the theme's colors.
* **Shift lights:** a bar of 16 lights across the top that fills from green to red over the whole rev range, from 1,500 rpm (idle shows nothing) to 6,000 rpm, where the tachometer's red zone starts and the whole bar flashes red.
* **Warning colors:** a gauge turns yellow, then red. Most cars this dash goes into are tuned, so it comes with limits for an EA888 Gen 3 on a Stage 1 or Stage 2 tune: yellow where a stock or Stage 1 car reaches its limit, red at a Stage 2 ceiling (for example boost 1.85 / 2.05 bar, 26.8 / 29.7 psi; turbo speed 189 / 212 thousand rpm, and higher for an IS38 turbo, which the dash recognizes from your car or you choose on the phone page; coolant 110 / 116 °C, 230 / 241 °F; oil 125 / 135 °C, 257 / 275 °F; lambda yellow at 0.85 and below, red at 0.75). Set your own tune's values on the phone page; one tap goes back to these. A gauge in the red also flashes its frame, so it catches your eye when you are not looking at it.
* **Max values:** each gauge shows the highest value since the dash started (the lowest for knock). Clear them from the phone page.
* **Brightness:** a day and a night level, set from the phone page; the night level follows the dash's clock. The screen also says why the gauges are empty: NO DONGLE, CAR OFF or NO DATA.
* **While you log with PhantomLOG:** the gauges stay live, filled from what PhantomLOG is reading. They need to read the car the same way (HSL or mode 22); if they don't, PhantomLOG tells you once how to match them.
* **While Simos.app has the car:** when Simos.app connects to the dongle (or a flash starts), the dash shows an idle screen with the logo, the time and **DONGLE ACTIVE · APP CONNECTED**, and goes back to the gauges a few seconds after the app disconnects.

  ![The idle screen while Simos.app has the car](img/app_connected.png)

* **Set up from your phone:** pair the dongle, choose the gauges, theme, units, the engine list, the clock, update the firmware, and load a new list of values if you are sent one (no computer needed). The dash is a live view; it does not record (logging is done in PhantomLOG or Simos.app).
* **ECU detection:** the dash reads which ECU the car has (through the dongle) and picks the matching list of values by itself. You can still choose by hand.
* **Pure gauge view while driving:** above 10 mph the phone page refuses changes, so nobody fiddles with it on the move.

## What you need

* A **PhantomCAN dongle** in the car's OBD-II port, in Simos mode, its normal mode (see the dongle's README). The dash does not read the car itself. While Simos.app is connected to the dongle, the dash shows its idle screen (**APP CONNECTED**); the gauges come back a few seconds after the app disconnects. With PhantomLOG the gauges stay live.
* The dash: a 5-inch 800 x 480 ESP32-S3 display board from Waveshare running PhantomDASH, powered over USB Type-C.
* A **phone** with a browser (any phone).

## Supported cars

PhantomDASH reads what the ECU answers to standard diagnostic requests, through the PhantomCAN dongle. It's built for the **Simos 18** ECUs of the 2.0 and 1.8 TSI (EA888 Gen 3) engines in MQB cars, and also has a list for the Mk8.

| ECU | Software code the car reports | Status |
|---|---|---|
| Simos 18.1 / 18.6 | `SC8...` | **Supported.** The dash reads the ECU's identity from the car and, with **Engine list** on automatic, picks the list for it. |
| Simos 18.10 | `SCG...` | **Uses the same list as the Mk7.** If a value looks wrong, choose the list by hand under **Engine list** on the phone page. |
| Simos 19 (Gen 4, Mk8 and newer) | `SCR...` and others | **Logging supported.** The dash reads the ECU's identity and loads the Mk8 list by itself. Flashing these cars is not supported yet. |

Other engines and cars may work with the OBD-II list (the standard emissions-related values).

**Kinds of lists.** Mode 22 lists (the ECU's standard identifiers) are what the dash uses by default. HSL lists (high-speed logging, marked "(HSL)" in the list picker) need a tune with the HSL patch; the dongle supports them for the ECU and the DSG gearbox (TCU). On automatic, a module that refuses HSL gets its mode 22 list instead.


## First start

<p align="center"><img src="img/in_car_startup.jpg" width="520" alt="PhantomDASH starting up in daylight: the Ghostwerks PhantomDASH screen"></p>

When the dash starts it shows a welcome screen with two QR codes:

![The welcome screen: scan the first code to join the Wi-Fi, the second to open the page](img/welcome.png)

1. Scan the **first code** with your phone's camera to join the dash's Wi-Fi (the network name and password are printed under it). The dash keeps its password, so your phone joins by itself next time.
2. Scan the **second code** (or open `http://192.168.4.1/`) to open the phone page. If your phone says "connected without internet" and shows nothing, tap the network's **Manage router** link (Android) or open the address in the browser.
3. The welcome screen leaves a few seconds after the page opens (or after three minutes). It comes back each time the dash starts until you turn it off: on the phone page, under **Phone & Wi-Fi**, switch off **Show welcome screen on start-up**. Then the dash goes straight to the gauges.
4. To see the welcome screen once more (the Wi-Fi name, password and page address), **press RESET on the dash twice within 3 seconds** (or switch the power off and on twice). The BOOT button cannot be used for this on this board.

## The phone page

It looks and works like your phone's own settings: grouped lists, switches and sliders in four tabs (**Gauges**, **Look**, **Dash** and **Update**), and its text follows the text size set on your phone. The first time you open it, it reminds you to save it to your Home Screen or as a bookmark (**Show Me How!** walks you through it). Under **Page appearance** choose Light, Dark or Automatic (follows your phone); the choice is kept on that phone.

![The setup page on a phone](img/phone_setup.png)

* **Gauges tab**
  * **Status:** the ECU the dongle found, the list in use, the dongle link.
  * **Gauges:** tap a gauge to choose what it shows from the list; clear the max values.
  * **Warning limits:** for each gauge shown, the stock yellow and red limits and where they come from, and fields to set your own if your car is tuned (**Stock** goes back).
  * **Engine list:** automatic (the dash picks the list from the car: the faster HSL list when your tune's software has one, else mode 22) or choose by hand. **Automatic follows** the engine (the default) or the DSG gearbox; the dash shows one of them at a time, and with the gearbox it still reads engine speed and road speed from the engine for the shift lights and the driving lock. Switching between them clears the gauges the other list does not have, so set your gauges again afterwards.
* **Look tab**
  * **Theme:** automatic day and night (choose a day theme and a night theme), or one theme always.
  * **Layout:** Quad, Grid or Focus; Open (thin lines between the gauges) or Cards.
  * **Numbers and details:** seven number fonts; the scale under each number on or off; shift lights in green to red or in the theme's colors; the start-up sweep.
  * **Brightness:** a day and a night level, and the night hours.
* **Dash tab**
  * **Units:** imperial or metric.
  * **Pairing:** close any app connected to the dongle, hold **BOOT** (the left button) on the dongle until its screen says **Let go to Pair dash** (about 4 seconds) and let go, then tap **Pair with the dongle**. Both screens show the same six digits: tap **Same code** on the page, then press **KEY** (the right button) on the dongle. If they differ, tap **Different** (or press **BOOT** on the dongle). Arrows on the dongle's screen point at both buttons.
  * **Clock:** it sets itself from your phone when you open the page; there is also a button.
  * **Phone and Wi-Fi:** the dash's network and password, how to add the page to your Home Screen, and a QR code on the dash for another phone.
* **Update tab:** check for a new firmware, update it, load a new list of values, or download the dash's log to send with a problem.

![Pairing on the phone page](img/phone_pair.png)

Every action shows a message at the top of the page ("Not while driving", and so on), so you always see whether it worked.

## Driving lockout

Above 10 mph the page refuses changes ("Not while driving"); only the clock is accepted. It unlocks again below 9 mph. If the speed is missing for more than 5 seconds, it unlocks so you are never locked out of a stopped car.

## Updating the firmware

You can update over Wi-Fi without any cable. The first step has to happen while your phone still has internet, because the dash's own network has none.

1. **Get the file.** On the phone page's **Update** tab, tap **Check for updates**: it says whether your dash already runs the newest firmware and, if not, gives you a link to download `phantomdash.bin`. This needs internet on your phone (turn on mobile data while you are on the dash's Wi-Fi). You can also download the file from this page's [Releases](../../releases).
2. **Send the file.** Join the dash's Wi-Fi, open the phone page, go to the **Update** tab, tap **Choose the update file** and pick `phantomdash.bin`. The upload starts at once and the dash restarts by itself.

Only the PhantomDASH file is accepted; the dongle's file is refused with a message. If the new software does not start properly, the dash goes back to the previous version on its own.

### Loading a new list of values

The list of values the dash can read comes already loaded. If you are sent a new list file (`.pdv`), open the **Update** tab, tap **Choose the list file** and pick it. The dash checks it, keeps the old list until the new one is stored, and restarts with the new one. A file that is not a PhantomDASH list changes nothing.

## Sending a log

If something did not work, the dash's log shows what happened. It keeps its last 12 starts.

1. Join the dash's Wi-Fi, open the phone page and go to the **Update** tab.
2. Under **SOMETHING WRONG?**, tap **Download log**. The phone saves `phantomdash-log-` with the date, for example `phantomdash-log-2026-10-27.txt`.
3. Open a new issue under this page's **Issues** tab, attach the file and say what you did, what happened and roughly when. The Wi-Fi password in the log is replaced by stars.

If the problem may be the dongle's side, send its log too (see the PhantomCAN dongle's instructions, "Sending a log").

## Troubleshooting

| Problem | Try this |
|---|---|
| The gauges show `--` and **NO DONGLE** | The dash hears nothing from the dongle. Check that it is plugged in and awake, and the link on the page; pair again if needed. |
| The gauges show `--` and **CAR OFF** | The dongle hears nothing on the car's network (ignition off). The values come back when the car wakes. |
| The gauges show `--` and **NO DATA** | The dongle is linked, but no values have come for a few seconds: the car is not answering it. If it stays, turn the ignition off and on, or unplug the dongle and plug it back in, and send both logs (see [Sending a log](#sending-a-log)). |
| The gauges show `--` | The dongle is connected but the car has not answered yet, or the value is not offered by the list in use. |
| The idle screen (logo and **APP CONNECTED**) stays | Simos.app is still connected to the dongle, perhaps in the background on your phone: close it. The gauges come back a few seconds after it disconnects. If the dongle lost power during the app session, the dash shows **NO DONGLE** after an hour, or at once when the ignition is turned off and on. |
| An HSL list shows nothing | The ECU or the gearbox didn't accept HSL (it needs a tune with the HSL patch). Choose a mode 22 list, or turn on automatic, which does so by itself. |
| The night brightness never changes | It needs the dash's clock. The clock sets itself from your phone when you open the page, but it keeps the time with the power off only if a coin cell (CR927) sits in the board's battery holder. |
| The page says "No list of values loaded" | Load the list file (`.pdv`) you were sent under **Update**, LIST OF VALUES. |
| "Not while driving" | The car is moving faster than 10 mph; slow down or stop. |
| The page looks half loaded, or says "If this stays, the page did not load completely" | Reload it. Turning off mobile data while you are on the dash's Wi-Fi helps the page arrive in one piece. |
| The page does not open | Turn off mobile data while you are on the dash's Wi-Fi, then type `http://192.168.4.1/` in full (with `http://`, not `https://`), or use the network's **Manage router** link. |
| Pairing times out | Both sides need your confirmation within 45 seconds: **Same code** on the page, then **KEY** on the dongle. |
| The update page does not open a file picker | Open `http://192.168.4.1/` in your phone's normal browser instead of the pop-up sign-in window. |

## Safety and legal

PhantomDASH shows what the ECU reports. It is not a substitute for the car's own warning lights and gauges, and its warning limits are not a safety system: they are general limits for the engine on a Stage 1 or Stage 2 tune, or values you set yourself, so check them against what your car and its tune allow. Do not use the phone page while driving (it refuses changes above 10 mph). Use at your own risk; there is no warranty. The dash does not change anything in the car.
It does not hide or alter any fault codes or emissions data.

PhantomDASH and Ghostwerks are names of this product and its maker. Simos.app is a separate product by its own developer. PhantomDASH works beside it through the PhantomCAN dongle; it is not made, sponsored, endorsed or supported by them.


## Credits and licenses

PhantomDASH itself is released under the **MIT license** (see [LICENSE](LICENSE)), Copyright (c) 2026 Ethan Crouse (Ghostwerks). The source code is kept in a private repository; this page holds the README, the release files and the license texts.

PhantomDASH is built on open-source work, used under the licenses named in [licenses/THIRD_PARTY.md](licenses/THIRD_PARTY.md) (full texts):
LVGL (MIT), the QR code generator by Project Nayuki (MIT), stb_truetype, the Fira Sans, DSEG seven-segment, Barlow, Saira, Chakra Petch and Inter fonts (SIL Open Font License 1.1) and ESP-IDF (Apache 2.0 and others).
The dongle is a separate product; its README lists its own credits.
