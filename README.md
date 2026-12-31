# Scenic Screensaver

A free screensaver for Android TV and Google TV. It plays videos of real places that change with the seasons and holidays, with a clock and a three-day forecast for your ZIP code.

My TV kept showing me AI ads when it was idle, so I replaced its screensaver.

**[Preview it in your browser](https://dangerunicorn.github.io/TV-Screensaver/)** | **[Download the app](https://github.com/Dangerunicorn/TV-Screensaver/raw/main/ScenicScreensaver.apk)**

I use it on a Hisense Android TV. Other brands may name their menus a little differently. It will not work on Roku, Fire TV, Samsung, LG or VIDAA TVs.

## What you need

- A TV that runs Android TV or Google TV
- A Mac or Windows computer on the same Wi-Fi as the TV
- About 4 GB of free space on the TV for saved videos
- About 15 minutes

**Data use:** the screensaver downloads up to about 1 GB of new video a day. It saves clips on the TV and replays them, so this drops over time. Keep that in mind if your internet plan has a data cap.

## Step 1: Download two things to your computer

1. [ScenicScreensaver.apk](https://github.com/Dangerunicorn/TV-Screensaver/raw/main/ScenicScreensaver.apk)
2. [Platform Tools](https://developer.android.com/tools/releases/platform-tools), a free tool from Google

Unzip Platform Tools. Leave the `platform-tools` folder and the `.apk` file in your Downloads folder.

## Step 2: Get the TV ready

1. On the TV, open **Settings**.
2. Turn on Developer options. The TV will say you are now a developer.
   - **Android TV:** go to **Device Preferences > About** and click **Build** 7 times.
   - **Google TV:** go to **System > About** and click **Android TV OS build** 7 times.
3. Go back one screen and open **Developer options**.
4. Turn on **USB debugging**. If you also see **Network debugging**, turn that on too. You do not need a USB cable.
5. Find the TV's IP address in **Settings > Network & Internet**, under your Wi-Fi network. It looks something like `192.168.1.50`. Write it down.

## Step 3: Connect your computer to the TV

Use your TV's IP address in place of `192.168.1.50`.

**Mac:** press Command + Space, type `Terminal` and press Return. Then run these one at a time:

```
cd ~/Downloads/platform-tools
```

```
./adb connect 192.168.1.50:5555
```

**Windows:** press the Windows key, type `cmd` and press Enter. Then run these one at a time:

```
cd %USERPROFILE%\Downloads\platform-tools
```

```
adb connect 192.168.1.50:5555
```

If Windows can't find the folder, look inside Downloads. Unzipping sometimes puts one folder inside another.

The TV will ask if you want to allow debugging. Choose **Allow** or **OK** with the remote. If your TV showed a different port number next to Network debugging, use that number instead of 5555.

> **Windows users:** the rest of the commands start with `./adb` for Mac. Type `adb` instead.

To check the connection, run:

```
./adb devices
```

You should see your TV's address with the word `device` next to it.

## Step 4: Install the screensaver

**Mac:**

```
./adb install ~/Downloads/ScenicScreensaver.apk
```

**Windows:**

```
adb install %USERPROFILE%\Downloads\ScenicScreensaver.apk
```

It should say `Success`.

## Step 5: Enter your ZIP code

1. Open **Scenic Screensaver** from the apps on your TV. You can also open it from your computer:

   ```
   ./adb shell am start -n com.scenic.screensaver/.Preview
   ```

2. Enter your ZIP code with the remote. Up and Down change the number. Left and Right move between numbers. Press OK to save.
3. You should see a video, the clock and your forecast. The first video can take a minute to load.

The forecast comes from the US National Weather Service, so it only works in the United States. If you live somewhere else, leave the ZIP code at 00000 and press OK. You will still get the videos and clock.

Your ZIP code is saved on your TV. The app sends an approximate location to the National Weather Service to get your forecast.

While the app is open:

| Button | What it does |
| --- | --- |
| OK or Right | Skips to the next video |
| Down | Lets you change your ZIP code |
| Back | Closes the app |

## Step 6: Make it your screensaver

- **Android TV:** go to **Settings > Device Preferences > Screen saver** and choose **Scenic Screensaver**.
- **Google TV:** look for **Screen saver** or **Ambient mode** under **Settings > System**. Many Google TVs don't list other screensavers there.

If you don't see Scenic Screensaver in the list, use your computer:

1. Run this and save what it prints. You need it to undo the change later.

   ```
   ./adb shell settings get secure screensaver_components
   ```

2. Then run this:

   ```
   ./adb shell settings put secure screensaver_components com.scenic.screensaver/.SceneDream
   ```

To test it right away, run:

```
./adb shell am start -n com.android.systemui/.Somnambulator
```

If that gives an error, leave the TV alone until the screensaver starts by itself.

## Step 7: Turn debugging off

Go back to **Developer options** on the TV and turn off USB debugging and Network debugging. Don't skip this. Leaving them on makes it easier for someone else on your network to get into your TV.

## If something goes wrong

| Problem | What to try |
| --- | --- |
| The computer can't connect to the TV | Check that both are on the same Wi-Fi and that debugging is on. The TV's IP address can change, so check it again. |
| It says `unauthorized` | Look at the TV and allow the connection. Then run the connect command again. |
| Your Mac blocks adb | Open **System Settings > Privacy & Security** and click **Allow Anyway**. Then run the command again. |
| It says `more than one device` | Unplug any Android phones from your computer and try again. |
| The app won't install and mentions signatures | You have an older version. Uninstall it first with the command below, then install again. |
| No weather is showing | Open the app, press Down and check your ZIP code. The weather service is sometimes down for a while. The app tries again every few minutes. |
| It says "This device can't save clips" | The screensaver still works but downloads each video every time, which uses much more data. Don't use it on a plan with a data cap. |

## How to remove it

1. Turn debugging back on (Step 2) and connect again (Step 3).
2. If you used the commands in Step 6, put your old screensaver back. Replace `OLD_VALUE` with what you saved:

   ```
   ./adb shell settings put secure screensaver_components OLD_VALUE
   ```

3. Uninstall the app:

   ```
   ./adb uninstall com.scenic.screensaver
   ```

4. Turn debugging off again.

## Credits

- Videos: [Pixabay](https://pixabay.com)
- Weather: [US National Weather Service](https://www.weather.gov)
- ZIP code data: [davglass/zipcodes](https://github.com/davglass/zipcodes) (BSD license, included in `zips.js`)

This app is not made or endorsed by any of them or by any TV maker. Use it at your own risk.
