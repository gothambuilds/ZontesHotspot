# OpenCfMoto for Zontes: phone hotspot mode

**Android Auto on Zontes dashes that connect to your phone's hotspot.**

[Download the latest APK](../../releases/latest) · [Leer en español](README.es.md)

Some Zontes TFT dashes don't broadcast their own Wi‑Fi network. They work the other way round: you turn
on your phone's hotspot and the bike joins it. [OpenCfMoto](https://github.com/zanderp/open-cfmoto)
expects the phone to join the bike, so it could not link to these dashes. This repository holds a patch
that adds the missing mode, and builds a ready-to-install APK.

## Does it work with my bike?

| Bike | Phone | Status |
| --- | --- | --- |
| Zontes T310 T2 | OnePlus CPH2655, Android 16, Android Auto 18.2 | Working: 800×480 video, link, automatic start and stop with root |

That is the only combination tested so far. Yours is a good candidate if:

- the bike asks you to create a hotspot with a name and password shown on its screen (the T310 T2 name
  starts with `ZT`), and
- its official app is made by Carbit: 驾驶伴侣 (`net.easyconn.carman.neutral`), Carbit Ride or similar, or
  the QR on the dash opens a `carbit.com.cn` page.

If you try another model, please open an issue and say how it went, whether it worked or not.

## Setup

You need a 64-bit phone with Android 10 or later and Android Auto installed.

### 1. Install

Download the APK from [Releases](../../releases/latest). If you already have OpenCfMoto from another
source, uninstall it first: this build is signed with a different key.

### 2. Start Android Auto's head unit server

Since Android Auto 17.4, Google blocks the automatic start this app relied on.

1. Open the Android Auto settings and tap **Version** about 10 times to enable developer mode.
2. Tap **⋮ → Developer settings** and turn on **Unknown sources**.
3. Tap **⋮ → Start head unit server**.

Repeat step 3 whenever you restart the phone. On a rooted phone the app can do it for you, see below.

### 3. Connect

1. Force-stop the official Carbit/Zontes app. It uses the same ports.
2. Turn on the phone's hotspot with the exact name and password the dash shows.
3. Leave the dash on its phone connection screen.
4. In OpenCfMoto, add the bike in **Garage** by entering the Wi‑Fi details by hand, and tick **The bike
   joins my phone's hotspot**. A QR that only opens the Carbit download page cannot be used.
5. Tap **Connect**.

The T310 T2 has no touchscreen, so use the on-screen pad in **Controls**, or voice. Set your route before
you ride. Whether the handlebar buttons reach the phone on this bike has not been confirmed.

## Automatic start with root (optional)

Turn on **Setup → Automatic start with root**. Then:

- **Connect** starts the head unit server and the hotspot, using the name and password saved in Android.
- **Stop** turns the server off, and the hotspot too if the app turned it on.

By default the app also connects as soon as you open it. To start only when you tap **Connect**, turn off
**Setup → Auto-connect on launch**.

With or without root, everything stops by itself after 10 minutes without any sign of the bike.

## It doesn't connect

| Symptom | What to check |
| --- | --- |
| "Android Auto didn't attach" | The head unit server is not running. Repeat step 2. |
| The hotspot shows no connected devices | The name or password differs from the dash, or the bike needs the other band (2.4 / 5 GHz). |
| The hotspot turns itself off | Turn off the Android option that stops it when nothing is connected. |
| The dash is found but there is no picture | Open an issue with the log. |

To get a log, tap **Share Logs** in the app. The useful lines start with `[HOTSPOT]`, `[PROBE]` and
`[ROOT]`. Read it before posting: it can include your hotspot name and the names and addresses of your
Bluetooth devices.

## What the patch changes

- Listens on the hotspot interface and searches the whole subnet for the dash, instead of joining a
  network. It keeps searching, so the bike can join late or come back on another address.
- Introduces itself to the dash under several companion app names, starting with
  `net.easyconn.carman.neutral`, the one the T310 T2 accepted.
- Stops treating "no bike Wi‑Fi" as a lost connection, which would have closed Android Auto after
  3 minutes.
- Redoes the link if the dash connects but never asks for video.
- Adds the optional root automation and the 10-minute automatic stop.

## Build it yourself

[`zontes-hotspot.patch`](zontes-hotspot.patch) applies to OpenCfMoto 2.0.18, commit `0abbe2a`:

```sh
git clone https://github.com/zanderp/open-cfmoto
cd open-cfmoto
git checkout 0abbe2a70119d6dd46ac6b8a0715ff267fcdb316
git apply ../zontes-hotspot.patch
./gradlew assembleDebug
```

The [workflow](.github/workflows/apk.yml) does the same on GitHub and publishes each APK in Releases.

## Good to know

- This is an unofficial community build, provided without any warranty. Try it with the bike parked, and
  don't operate the phone while riding.
- Anonymous telemetry from the original app is on by default. See its
  [privacy notes](https://github.com/zanderp/open-cfmoto/blob/main/PRIVACY.md) and turn it off in **Setup**
  if you prefer.
- Not affiliated with Zontes, Carbit, CFMOTO or Google. Their names are trademarks of their owners and are
  used only to describe compatibility.

## Credits and license

- [OpenCfMoto](https://github.com/zanderp/open-cfmoto) by Alexandru and contributors does the heavy
  lifting. Please support the original project.
- [MOTO-HUB](https://github.com/vincenzobpt/MOTO-HUB) documented the companion app names that dashes
  accept.

Licensed under the [GNU AGPL v3.0 or later](LICENSE), like OpenCfMoto. See [NOTICE](NOTICE) for the full
attributions. The patch was written with the help of Claude, an AI assistant, and tested on a real bike.
