# SolarWatch

SolarWatch is an Android app that shows your solar, battery, EV charger and car together in one place, even when they come from different brands. It works out where your power is going (solar to the house, battery, grid or car) and keeps daily, weekly and monthly graphs with what you earned and spent.

This page is where SolarWatch is published. The app's source code isn't public.

## What it works with

- **Solar inverters and batteries:** GoodWe, SolarEdge, FoxESS, Sungrow, Tesla Powerwall (local or with a Tesla account), Sigenergy, Fronius, Enphase IQ Gateway, Deye / Sunsynk (Solarman logger), Huawei, SMA and Alpha ESS. You can have more than one.
- **EV chargers:** myenergi Zappi, Tesla Wall Connector, Fronius Wattpilot, Ohme, Easee, Wallbox, Evnex (E2), GoodWe EV chargers (HCA), Sigen chargers, and any charger that speaks OCPP 1.6J (that one needs the SolarWatch server).
- **Air conditioners:** ducted systems with a Polyaire AirTouch 5 console: what each air conditioner and zone is doing, their temperatures, and which rooms are outside your comfortable range. With a SolarWatch server it also learns what the air conditioner draws, has a guided test run, and suggests set temperatures when power is free or the battery would run short. It only reads and suggests, unless you switch on its control of the set temperature (off by default, not yet tried on a real AirTouch).
- **Cars:** Tesla (with a Tesla account), Volvo (with a free Volvo developer application), or an estimate of the charge for any other EV.
- **Your electricity rates:** your own feed-in and purchase rates by time of day (or pick your plan from the ones retailers publish on Energy Made Easy and fill them in). Optional add-on for Amber Electric (Australia): live prices, or an estimate of your bill on Amber.
- **Compare plans:** enter another plan's rates (time blocks, daily limits, feed-in tariff, supply charge) and see what a bill would have cost on it, or with no solar or battery at all. Or browse the plans retailers publish for your area (the ones Energy Made Easy shows) and fill a plan's rates in with a tap.
- **Car page:** with a car or an EV charger set up, see the car's charge, run the charger, check the plan for your next trip, see how much of the charge came from your own solar, and keep an odometer record with your charge history that you can export as CSV for a fleet company or tax.
- **SolarEdge extras:** open SolarEdge alerts show on the Home page, gaps in Trends are filled from SolarEdge's own history (FoxESS Cloud, Alpha ESS, Tesla Fleet API and Fronius history too, plus car charging from Easee, Ohme and Evnex), and you can see how many of its requests are left. An optional switch skips inverter cloud checks overnight where there's no battery.

## Home screen widgets

Six widgets put the figures on your phone's home screen: **Power now**, **Battery**, **Today** (forecast and battery plan), **Overview** (everything at once, with car charging and the last 7 days), **Bill so far** and **Car charging**. Press and hold the home screen, tap **Widgets** and find SolarWatch. They update about every 15 minutes, on a tap of the refresh arrow and while the app is open. The app's **Help → Home screen widgets** has the details.

## Install the app

1. On your Android phone (Android 8 or newer), open the [latest release](../../releases/latest) and tap the file named `SolarWatch-x.y.z.apk` to download it.
2. Open the downloaded file. Android will ask whether to allow installs from your browser or file manager: tap **Settings**, switch on **Allow from this source**, go back and tap **Install**.
3. Open SolarWatch. Google Play Protect may say it doesn't recognise the app, because it isn't from the Play Store. Tap **More details → Install anyway**.

## Set it up

1. Open **Settings** in the app.
2. Switch on each system you have. Every card has a **Help** button that explains what to enter and where to find it, such as logins, API keys, site IDs and inverter IP addresses.
3. Tap **Save**. The **Home** page fills in within a minute.
4. Under **Energy and money**, enter your feed-in rate and, if you like, your purchase rates and daily supply charge, so Trends can show what you earned and spent, and the Home page can keep score on this bill. Add your battery's size under **Battery and solar panels** to see how long it will last at the current rate, and check **Grid connection** for your phases, network and export limit. With a SolarWatch server and a GoodWe or (experimental) Sungrow SH hybrid, **Installer → Selling** can sell spare battery energy in a short full-power burst in your high feed-in windows (off by default, with a dry run). With a myenergi Zappi and a GoodWe, Sungrow, Huawei, SolarEdge, Fronius, Deye / Sunsynk, FoxESS, Sigenergy or SMA battery, **Installer → Spare solar for the car** can pause battery charging so the car in Eco+ gets the spare solar (off by default). Add your panels there too, and your location under **App → Sunrise and sunset**, and the Home page shows a **Next days** forecast of what the panels should make (as a likely range) and what the home uses, and Trends charts how the forecast compared with what your panels really made. Charge and discharge windows set on a GoodWe, Huawei LUNA2000 or Sungrow SH (a nightly TOU discharge, say) show as bands on the battery graph and are counted by the plan, when you use a SolarWatch server. With a battery set up, a **Battery plan** card says how long the battery lasts and how much to top up in a free power window to avoid paying for grid power. If your feed-in tariff has windows that pay more, it also says how much you could sell from the battery in them and still refill free; it only advises.
5. Under **App → Alerts**, choose which phone notifications you want: when you're paying for grid power, when the battery reaches its reserve, and, with a server, each time SolarWatch charges your battery or car (switch each kind on or off). With **Dry run** on, you also get a 5 minute warning before something it would have started is due to stop, so you can follow it by hand. With a server they come around the clock; without one, only while the app is open.

The **Help** tab in the app has the full guide, including troubleshooting, in sections you can open and fold, with a search box that finds your brand, model or any keyword.

### Set it up from a computer

Typing long API keys on a phone is a pain. If you have a ConfigBridge server's web page, open it on a computer and, on the phone, tap **Settings → Edit settings on a computer → Scan the code**. Your settings appear on the computer; save there and the phone asks you to apply the changes. Saved passwords and keys aren't sent to the computer. **Help → Edit settings on a computer** has the steps.

### App only, or with a server

SolarWatch works on its own: the phone reads your systems while the app is open and records history in the background. Some systems (local Modbus inverters, for example) can only be reached on your home Wi-Fi.

If you have a computer or NAS that's always on, you can also run the **SolarWatch server** in Docker, or as a Home Assistant add-on. It reads everything around the clock, keeps the history, and the app shows its data from anywhere. See [SolarWatch-server-releases](https://github.com/bwrk85/SolarWatch-server-releases) for how to set it up. To try it on your home network you don't need Cloudflare or a certificate: enter its address with http:// and port 8787, like http://192.168.1.10:8787. You don't need it to get started.

The server also has a web interface that works in any browser, so **iPhone and iPad** owners can use SolarWatch without the Android app: open the server's address in Safari, set everything up under **Settings**, and tap Share → **Add to Home Screen** to open it like an app. With a server you can also use the Android app on several phones, tablets or a wall console at once; they all share the server's settings, and a change on one shows up on the others within seconds. To connect a device that can't paste, such as a locked-down wall console, tap **Share connection** on a phone that's already connected (Settings → SolarWatch server → Use a SolarWatch server) and **Scan QR code** on the new device; it fills in the server address, API key and Cloudflare Access details for you. No phone set up yet? The server's web interface shows the same code under Settings → Server → **Share connection with an app**. **Help → Setting up another device by QR code** has the steps.

### Home Assistant

With the server, SolarWatch can send your solar, home, grid, battery and EV figures to Home Assistant over MQTT (Settings → SolarWatch server → Home Assistant (MQTT)), ready for Home Assistant's Energy dashboard. It can also read power sensors you already have in Home Assistant, such as a hot water system or pool pump, and show them on the Home page (**Read from Home Assistant** in the same place). The app's **Help → Home Assistant** and **Help → Reading Home Assistant sensors** walk through it.

### Moving the server to a new machine

**Settings → Installer → Back up server** (unlocked with the installer password set on the server) saves everything on your server (history, settings and logins) in one passphrase-encrypted file, on your phone (or a cloud drive through the file picker) or on a Windows/NAS file share. Connect the app to the new server, in Portainer or as a Home Assistant add-on, and tap **Restore server**. **Help → Moving the SolarWatch server to a new machine** has the steps.

### Scheduled backups

**Settings → Installer → Scheduled backups** has the server back itself up every day, week or month, everything or settings only, keeping the newest few. They go to the server's data folder, your own Google Drive or a Windows/NAS file share, encrypted with a passphrase you choose. Off until you switch it on. **Help → Scheduled server backups** has the steps, including setting up Google Drive.

**Settings → Installer → Polling** (also in the web interface) sets how often the server reads each source, for installers who want a local inverter read faster or a cloud service more gently. Every source you change has **Back to default**, so its usual pace never has to be remembered. **Help → How often each source is read (Polling)** has the details.

**Eco mode check** (GoodWe): Settings → GoodWe says whether a hybrid inverter is in Eco mode, which its own timed charge and discharge slots need. It reads over the home network and changes nothing.

**Schedules** (in the menu of the app and web interface) shows what SolarWatch has planned, is doing and has done for the battery and the car, what is set on a GoodWe's time slots (up to eight) (such as SEMS+ timed charge and discharge) or a Huawei's or Sungrow's periods, and a myenergi Zappi's boost timers. Planned items can be skipped, restored or deleted. A GoodWe's slots can be disabled, re-enabled or deleted with the installer password; Huawei and Sungrow periods and Zappi timers are shown only.

**Settings → Installer → Export limit** (also in the web interface) shows the grid export limit your inverter holds, and can change it on GoodWe hybrid, Huawei and Sigenergy inverters, with a supervised test to find out a GoodWe's unit, never above the limit you enter under Grid connection. It is new and not yet tried on real hardware.

**Settings → Installer → Automatic control** (also in the web interface) is one place for everything SolarWatch can do by itself: charging the battery from the grid, selling from it, charging the car to plan and using spare solar for the car. Each has its own switch, showing Off, Dry run or Live; switching one on starts its dry run. You can also choose a charging priority: the usual order, the house battery or the car, which also fills both up in free power windows. A bill target (a bill of nothing, a set credit or a most-you'll-pay amount) holds selling to what gets you there, after its own dry run. If selling what's spare can't get there, it can optionally fill the battery from free power to sell (off by default). It can also optionally buy at your cheapest rate to avoid dearer power (off by default, live only after a 7-day dry run). It offers only the battery and charger you have set up, keeps one log for all four (with **Changes only** to hide all but what was changed, or would have been), and has **Put everything in dry run** and **Stop everything** buttons. **Help → Automatic control** has the steps.

**Charge the battery from the grid** lets the server charge a GoodWe, Sungrow SH or Huawei SUN2000 hybrid's battery, or a Tesla Powerwall, from the grid in the free windows the Battery plan picks, so you don't pay for imports later. Alpha ESS, Deye / Sunsynk, Fronius, FoxESS, Sigenergy, SMA (Sunny Boy Storage) and SolarEdge (StorEdge) batteries are supported too, as experimental: they have not been tried on real hardware. It works over your home network (Modbus), starts off, begins with a dry run that only logs what it would do, keeps to limits you set (highest battery level, share of the inverter's power, changes per day) reads and lists the inverter's time slots (up to eight) (your own TOU schedule is never changed; it writes only to the first empty one) and stops itself if the inverter's clock is wrong, a write isn't kept or something else changes the same setting. The Huawei and Tesla Powerwall controls are new and haven't been tried on real hardware. Switching it off is always one tap away. **Help → Charging the battery from the grid (Grid charging)** has the steps.

**Charging by hand** (Zappi): the EV charging card has Charge now (Fast), Eco+, Eco and Stop, with an optional end time or car charge level (with a SolarWatch server) after which automatic control takes over again.

**Charge the car to plan** lets the server tell a myenergi Zappi, an Easee, a Wallbox, an Ohme, Wattpilot or GoodWe EV charger (all experimental), a Sigen AC or DC charger, an Evnex (experimental, unofficial), any OCPP 1.6J charger connected to the server, or a Tesla car itself (with your private key added to the car, only while plugged in at home), when to charge (all but the Zappi are paused and resumed, unless you switch on following spare solar), following the car plan: full speed in a free window or at the cheapest paid hours to reach the car's minimum by departure, and only spare solar otherwise. It starts off, begins with a 7-day dry run that only logs, stops itself if a change isn't kept or you change the charger yourself, and switching it off puts the charger back as it was. It is new and hasn't been tried on real chargers or cars; the Tesla Wall Connector can't be controlled. **Help → Charging the car at the right time (Car charging)** has the steps. With any of them but the Zappi (which is switched between Stopped and Eco+ instead) it can also follow spare solar (experimental): most are told how many amps to take, and an Ohme or Sigen DC charger is switched on and off.

## Updates

SolarWatch checks this page for new versions by itself and asks before installing one: **Update now**, **Later** or **Skip** (Settings → App → App updates). If you run the SolarWatch server, the same pop-up covers it too, once both have been checked, with a tick box for the server and one for the app so you can update just one. The server updates first and the app follows once the server is back (unless the server is the Home Assistant add-on, which Home Assistant updates). The first time, Android asks you to allow SolarWatch to install apps: tap **Allow** and switch on **Allow from this source**. After each update, "What's new" shows what changed.

## Your details

Logins and keys are stored encrypted on your phone (or on your own server, if you run one) and are only sent to the companies whose systems you connect. A settings backup or full server backup holds them too, encrypted with a passphrase you choose. If you use Edit settings on a computer, your other settings go, encrypted, through the ConfigBridge server whose code you scan; it can't read them. For the House view's weather, a rough location (about a kilometre) is sent to Open-Meteo. If you add a Solcast key for a better solar forecast, your own server sends it, with your Solcast site IDs, to Solcast. Nothing is sent to the author of SolarWatch unless you switch on Settings → Share with developer. It has two separate switches, both off by default: anonymous usage readings (including the forecast SolarWatch worked out, and how close it was), and error reports and logs. Each says exactly what is shared, passwords, keys, addresses and serial numbers are removed first, you can preview anything sent by hand, and you can delete what you've shared.
