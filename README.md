# Yakja

LMS, Zambeel, Outlook, Slack, Piazza and the PDC menu in one app, for Windows, Mac, Android and iPhone.

Yakja is made by a student. It is not an official LUMS app.

**It was called LUMS Hub until version 2.2.1.** It is the same app. If you have it, update from inside the app: your sign-ins and data stay.

## Download

| Your device | File | Needs |
|---|---|---|
| Windows | [Yakja-Windows-Setup.exe](https://github.com/Huzaifa-616/LUMS-Hub-Downloads/releases/latest/download/Yakja-Windows-Setup.exe) | Windows 10 or 11, 64-bit |
| Mac | [Yakja-macOS-universal.dmg](https://github.com/Huzaifa-616/LUMS-Hub-Downloads/releases/latest/download/Yakja-macOS-universal.dmg) | macOS 13 or newer, Apple chip or Intel |
| Android | [Yakja-Android.apk](https://github.com/Huzaifa-616/LUMS-Hub-Downloads/releases/latest/download/Yakja-Android.apk) | Android 7 or newer |
| iPhone and iPad | [Yakja-iOS.ipa](https://github.com/Huzaifa-616/LUMS-Hub-Downloads/releases/latest/download/Yakja-iOS.ipa) | iOS 15 or newer, **and a computer** (see below) |

Only download Yakja from this page. A copy from anywhere else could be a fake that reads your sign-ins.

## Install

Your device will warn you, because the app is not signed with a paid Microsoft or Apple certificate and is not in an app store.

### Windows
1. Open the downloaded file.
2. If you see "Windows protected your PC", click **More info**, then **Run anyway**.
3. Yakja installs, opens, and adds a shortcut to your desktop.
4. If the Windows Firewall asks about Yakja, click **Allow**. This lets your own phone sync with your laptop over the Wi-Fi. Without a phone you can also click Cancel.
   If the phone finds the laptop on one Wi-Fi but not on another, search for **Allow an app through Windows Firewall** in the Start menu, click **Change settings**, and tick both **Private** and **Public** next to Yakja (it can also be listed as lums hub.exe).

### Mac
1. Open the downloaded file and drag **Yakja** onto **Applications**.
2. Open Yakja from Applications. Your Mac says it could not check the app. Click **Done**.
3. Open **System Settings > Privacy & Security**, scroll down to the message about Yakja, and click **Open Anyway**. You only do this once. The button disappears after about an hour, so if it is gone, open the app again first.

If you already had LUMS Hub on your Mac and installed Yakja by hand, move the old LUMS Hub in Applications to the Bin. Your sign-ins and data stay.

If your Mac says the app is damaged, open **Terminal**, paste this line and press Return:

```
xattr -cr "/Applications/Yakja.app"
```

### Android
1. Open this page on your phone and tap the Android file.
2. Open the download. If your phone asks, allow your browser to install apps.
3. If Play Protect warns you, tap **More details**, then **Install anyway**.

### iPhone and iPad
Apple does not let an iPhone install an app straight from a web page like this one. You need a Windows PC or a Mac, a cable, and an Apple Account. A free one works.

1. Install [Sideloadly](https://sideloadly.io) on the computer. On Windows, also install iTunes from Apple.
2. Connect the iPhone with the cable, open Sideloadly, drag in `Yakja-iOS.ipa`, and sign in with your Apple Account.
3. On the iPhone, open **Settings > General > VPN & Device Management** and trust your account.
4. Turn on **Settings > Privacy & Security > Developer Mode**. The iPhone restarts.

With a free Apple Account the app stops opening after 7 days. Repeat step 2 to renew it. Your sign-ins stay on the phone.

## First start
Open Yakja and connect the services you use with your own LUMS account. You can skip any of them.

## Your data
- Your sign-ins, marks and messages are kept on your own device. Yakja has no server of its own.
- The app talks to the services you connect, to the PDC menu page, and to GitHub to look for a new version.
- Your sign-in for the Registrar's portal is only used to read course outlines, for the weightages.
- On a computer, the search panel looks through your messages and course files without sending them anywhere.
- To find internships and scholarships, a computer looks again at a few likely emails you have already read, and keeps their text on your device. It never opens unread ones.

## Updates
The app tells you when there is a new version. On Windows, Mac and Android you can update from inside the app. On iPhone, install the new file the same way as the first time.
