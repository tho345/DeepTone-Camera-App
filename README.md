[한국어](README.ko.md) | **English** | [中文](README.zh.md)

![DeepTone Camera](images/en/banner.jpg)

# DeepTone Camera

An Android camera that gets the color right for whatever you're shooting.

Food looks tasty, skies look deep, and a dim room keeps its mood. Just press the shutter and DeepTone AI takes care of the color. If a shot comes out shaky, Fix shake can make it sharp again.

**[Download the APK](../../releases/latest)** (206 MB, Android 10 or later)

<table>
<tr>
<td width="33%"><img src="images/en/1-hero.jpg" alt="What the app does, with the camera screen"></td>
<td width="33%"><img src="images/en/3-room.jpg" alt="A dim room before and after DeepTone AI"></td>
<td width="33%"><img src="images/en/4-shake.jpg" alt="A shaken photo before and after Fix shake"></td>
</tr>
<tr>
<td width="33%"><img src="images/en/5-filters.jpg" alt="The four filters compared"></td>
<td width="33%"><img src="images/en/6-local.jpg" alt="Local AI built into the app"></td>
<td width="33%"><img src="images/en/7-screens.jpg" alt="The app on a tall and a square phone"></td>
</tr>
</table>

## How DeepTone AI gets the color right

<img src="images/en/2-scene.jpg" width="480" alt="How DeepTone AI adjusts each scene">

Colors that make food look good don't always suit a face. So DeepTone AI starts by looking at what you're shooting. It recognizes food, sky, flowers and trees, treats a picture with a face as a portrait, and a very dark one as a night shot. Then it checks the light and color and adjusts the photo to suit.

| Scene | What changes |
|---|---|
| People | Skin stays natural, shadows on the face get lighter |
| Food | Richer, warmer color |
| Sky | Deeper, clearer blue |
| Nature | Fuller greens and flowers |
| Night | Still feels like night, but dark areas open up |
| Dim room | Same mood, lighter shadows |

You can see which scene it has picked at the top of the camera screen.

## What else I think you'll like

**You can rescue shaky photos.** Tap Fix shake in the album and AI makes the photo sharp. Your original isn't deleted, so you can compare the two and go back if you prefer it.

**The AI is inside the app.** It's local AI: photos are processed right on your phone and never sent to a server. It works just the same in airplane mode.

**The buttons are big.** I made them large enough to press comfortably on the small screen of the Zinwa Q25. The layout fits regular tall phones too.

**You can start right away.** There's no sign-up and there are no ads.

## What's in it

- **Four filters:** Original, DeepTone AI, Natural, Vivid
- **Color controls:** strength, depth, color, warmth, sharpness
- **Shooting:** HDR, flash, zoom, timer (3, 5 or 10 seconds), focus lock, grid, front camera
- **Photo ratios:** eight, from 1:1 to 21:9
- **Shutter sounds:** silent, soft, classic
- **Album:** compare with the original, Fix shake, rotate, share, delete
- **Languages:** Korean, English, Chinese

## Installing

1. Open the [download page](../../releases/latest) on your phone and get the `.apk` file.
2. Tap the file. If your phone asks whether to allow the install, allow it.
3. You may see a Play Protect message. If you got the file from this page, go ahead.
4. Open the app, allow the camera, and you're done.

When a new version comes out, install it over the old one without uninstalling. Your settings and photos will still be there.

## Using it

**Taking photos**

- Press the shutter button. The volume keys and the space key on a keyboard work too.
- Tap the screen to focus on that spot, or press and hold to lock the focus.
- To zoom, spread two fingers or press the zoom button.

**Changing the filter**

- Swipe sideways, or tap a filter name at the bottom.
- If the effect is too strong or too weak, move the Strength slider.
- For finer changes, press the sliders button at the top.

**Fixing a shaky photo**

1. Press the button at the bottom left to open the album, then pick a photo.
2. Tap **Fix shake** and wait a moment. On a Zinwa Q25, a square photo takes about 80 seconds.
3. Hold **Original** to see how it looked before. To go back, tap **Undo fix**.

It works best on photos that are only a little shaky. Small letters can change shape slightly, so if you photographed a document, check the original too.

**Settings**

Language, shutter sound, photo ratio, grid and more are behind the gear button. If you shoot in silent mode, please be considerate of the people around you.

## Permissions

- **Camera:** for taking photos.
- **Photos:** only for viewing the other pictures on your phone in the album's Gallery tab.

The app doesn't use your location. Your photos are saved in the `DCIM/DeepTone` folder on your phone.

## Questions and problems

If something doesn't work right, please leave a note in [Issues](../../issues). Tell me your phone model and Android version, and paste in what you get from **Settings > Copy camera log**. It really helps me find the cause. The log has no photos or location in it. Anyone can read Issues, so please don't post private pictures.

## Other notes

- The desk scene in the pictures is a 3D example. Its color and shake fixes were made the same way the app does them.
- Scene recognition uses Google ML Kit. Fix shake uses NAFNet (MIT, trained on GOPRO, CC BY 4.0). The app also uses AndroidX, Kotlin and LiteRT (Apache 2.0). Full license texts are in Settings > About.
- Signing certificate (SHA-256): `D1:50:2B:03:CF:2A:73:D0:95:5C:19:6F:CE:5B:E1:52:F7:78:D7:A6:6D:AC:68:B4:F0:06:97:C9:09:D0:C4:69`
