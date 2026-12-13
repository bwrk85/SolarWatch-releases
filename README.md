# SolarWatch

SolarWatch is an Android app that shows your solar, battery, EV charger, car and electricity prices together in one place, even when they come from different brands. It works out where your power is going (solar to the house, battery, grid or car) and keeps daily, weekly and monthly graphs with what you earned and spent.

This page is where SolarWatch is published. The app's source code isn't public.

## What it works with

- **Solar inverters and batteries:** GoodWe, SolarEdge, FoxESS, Sungrow, Tesla Powerwall (local or with a Tesla account), Sigenergy, Fronius, Enphase IQ Gateway, Deye / Sunsynk (Solarman logger), Huawei, SMA and Alpha ESS. You can have more than one.
- **EV chargers:** myenergi Zappi, Tesla Wall Connector, Fronius Wattpilot, Ohme, Easee, Wallbox, Sigen chargers, and any charger that speaks OCPP 1.6J (that one needs the SolarWatch server).
- **Cars:** Tesla (with a Tesla account), or an estimate of the charge for any other EV.
- **Electricity prices:** your own feed-in and purchase rates by time of day, or live Amber Electric prices (Australia).

## Install the app

1. On your Android phone (Android 8 or newer), open the [latest release](../../releases/latest) and tap the file named `SolarWatch-x.y.z.apk` to download it.
2. Open the downloaded file. Android will ask whether to allow installs from your browser or file manager: tap **Settings**, switch on **Allow from this source**, go back and tap **Install**.
3. Open SolarWatch. Google Play Protect may say it doesn't recognise the app, because it isn't from the Play Store. Tap **More details → Install anyway**.

## Set it up

1. Open **Settings** in the app.
2. Switch on each system you have. Every card has a **Help** button that explains what to enter and where to find it, such as logins, API keys, site IDs and inverter IP addresses.
3. Tap **Save**. The **Now** tab fills in within a minute.
4. Under **Energy and money**, enter your feed-in rate and, if you like, your purchase rates and daily supply charge, so Trends can show what you earned and spent.

The **Help** tab in the app has the full guide, including troubleshooting.

### App only, or with a server

SolarWatch works on its own: the phone reads your systems while the app is open and records history in the background. Some systems (local Modbus inverters, for example) can only be reached on your home Wi-Fi.

If you have a computer or NAS that's always on, you can also run the **SolarWatch server** in Docker, or as a Home Assistant add-on. It reads everything around the clock, keeps the history, and the app shows its data from anywhere. See [SolarWatch-server-releases](https://github.com/bwrk85/SolarWatch-server-releases) for how to set it up. You don't need it to get started.

The server also has a web interface that works in any browser, so **iPhone and iPad** owners can use SolarWatch without the Android app: open the server's address in Safari, set everything up under **Settings**, and tap Share → **Add to Home Screen** to open it like an app. With a server you can also use the Android app on several phones, tablets or a wall console at once; they all share the server's settings, and a change on one shows up on the others within seconds.

### Home Assistant

With the server, SolarWatch can send your solar, home, grid, battery and EV figures to Home Assistant over MQTT (Settings → SolarWatch server → Home Assistant (MQTT)), ready for Home Assistant's Energy dashboard. The app's **Help → Home Assistant** walks through it.

### Moving the server to a new machine

**Settings → SolarWatch server → Back up and restore → Back up server** saves everything on your server (history, settings and logins) in one passphrase-encrypted file, on your phone (or a cloud drive through the file picker) or on a Windows/NAS file share. Connect the app to the new server, in Portainer or as a Home Assistant add-on, and tap **Restore server**. **Help → Moving the SolarWatch server to a new machine** has the steps.

## Updates

SolarWatch checks this page for new versions by itself and asks before installing one: **Update now**, **Later** or **Skip** this version (Settings → App updates). If you run the SolarWatch server, the app can update that too (unless it's the Home Assistant add-on, which Home Assistant updates). The first time, Android asks you to allow SolarWatch to install apps: tap **Allow** and switch on **Allow from this source**. After each update, "What's new" shows what changed.

## Your details

Logins and keys are stored encrypted on your phone (or on your own server, if you run one) and are only sent to the companies whose systems you connect. A settings backup or full server backup holds them too, encrypted with a passphrase you choose. For the House view's weather, a rough location (about a kilometre) is sent to Open-Meteo. Nothing is sent to the author of SolarWatch.
