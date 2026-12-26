[한국어](README.ko.md) | **English** | [中文](README.zh.md)

![DeepTone Camera](images/en/banner.jpg)

# DeepTone Camera

An Android camera that gets the color right for whatever you're shooting.

Food looks tasty, skies look deep, and a dim room keeps its mood. Just press the shutter and DeepTone AI takes care of the color. For people, Beauty AI evens out the skin, and you can shoot video in the same colors. If a shot comes out shaky, Fix shake can make it sharp again.

**[Download the APK](../../releases/latest)** (241 MB, Android 10 or later)

<table>
<tr>
<td width="33%"><img src="images/en/1-hero.jpg" alt="What the app does, with the camera screen"></td>
<td width="33%"><img src="images/en/3-room.jpg" alt="A dim room before and after DeepTone AI"></td>
<td width="33%"><img src="images/en/4-shake.jpg" alt="A shaken photo before and after Fix shake"></td>
</tr>
<tr>
<td width="33%"><img src="images/en/5-filters.jpg" alt="Filters compared"></td>
<td width="33%"><img src="images/en/6-local.jpg" alt="Local AI built into the app"></td>
<td width="33%"><img src="images/en/7-screens.jpg" alt="The app on a tall and a square phone"></td>
</tr>
</table>

## New in 0.55

<table>
<tr>
<td width="20%"><img src="images/en/8-new.jpg" alt="What's new"></td>
<td width="20%"><img src="images/en/9-beauty.jpg" alt="What Beauty AI does"></td>
<td width="20%"><img src="images/en/10-film.jpg" alt="Video with filters"></td>
<td width="20%"><img src="images/en/11-dial.jpg" alt="The filter dial"></td>
<td width="20%"><img src="images/en/12-focus.jpg" alt="Shutter and focus"></td>
</tr>
</table>

- **Video:** filters, strength, zoom and ratio are recorded just as you see them.
- **Beauty AI:** evens out redness and blotches and brightens the face. The shape of your face and your moles stay as they are.
- **Filter dial:** turn the half circle on the right to pick a filter.
- **Shutter and focus:** a tap shoots at once, without waiting. Hold it and, like AF-S on a DSLR, it locks focus and then shoots by itself for a sharper photo.
- **Face-priority AF:** when there is a face, the camera focuses on it first.

## How DeepTone AI gets the color right

<img src="images/en/2-scene.jpg" width="480" alt="How DeepTone AI adjusts each scene">

Colors that make food look good don't always suit a face. So DeepTone AI starts by looking at what you're shooting. It recognizes food, sky, flowers and trees, and treats a picture with a face as a portrait. Then it checks the light and color and adjusts the photo to suit.

| Scene | What changes |
|---|---|
| People | Skin stays natural, shadows on the face get lighter |
| Food | Richer, warmer color |
| Sky | Deeper, clearer blue |
| Nature | Fuller greens and flowers |
| Dim room | Same mood, lighter shadows |

## What else I think you'll like

**You can rescue shaky photos.** Tap Fix shake in the album and AI makes the photo sharp. Your original isn't deleted, so you can compare the two and go back if you prefer it.

**The AI is inside the app.** It's local AI: photos are processed right on your phone and never sent to a server. It works just the same in airplane mode.

**The buttons are big.** I made them large enough to press comfortably on the small screen of the Zinwa Q25. The layout fits regular tall phones too.

**You can start right away.** There's no sign-up and there are no ads.

## What's in it

- **Five filters:** Original, DeepTone AI, Beauty AI, Natural, Vivid. You can save your own too.
- **Color controls:** strength, depth, color, warmth, sharpness
- **Shooting:** HDR, flash, zoom, timer (3, 5 or 10 seconds), face-priority AF, touch AF, focus lock, grid, front camera
- **Video:** 720p up to 4K at 24, 30 or 60 frames per second, depending on your phone
- **Ratios:** eight, from 1:1 to 21:9
- **Shutter sounds:** silent, soft, classic
- **Album:** compare with the original, Fix shake, rotate, share, delete, play videos
- **Languages:** Korean, English, Chinese

## Installing

1. Open the [download page](../../releases/latest) on your phone and get the `.apk` file.
2. Tap the file. If your phone asks whether to allow the install, allow it.
3. You may see a Play Protect message. If you got the file from this page, go ahead.
4. Open the app, allow the camera, and you're done.

When a new version comes out, install it over the old one without uninstalling. Your settings and photos will still be there.

## Using it

**Taking photos**

- For a quick shot, tap the shutter button. It shoots at once without waiting for focus.
- For a sharp shot, hold the shutter button. Like AF-S on a DSLR, it focuses on the face or the middle, locks focus and then shoots by itself. To cancel, slide your finger off the button.
- The volume keys and the space key on a keyboard work too.
- Tap the screen to focus on that spot, or press and hold to lock the focus. On fixed-focus lenses (some front cameras) this only sets the brightness.
- To zoom, spread two fingers or press the zoom button.

**Taking videos**

- Swipe sideways or tap **Video** above the shutter, then press the red button.
- Change the quality and frame rate at the top of the video screen. Only what your phone can do is shown.
- Focus stays put while you record. Tap a spot to focus there instead.
- Photos and videos from the front camera are saved the way you see them on the screen.

**Changing the filter**

- Touch the half circle on the right and it grows. Turn it up or down, or tap a filter name.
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
- **Microphone:** only while you record a video. If you say no, videos have no sound.
- **Photos and videos:** only for viewing the other pictures and videos on your phone in the album's Gallery tab.

The app doesn't use your location. Your photos and videos are saved in the `DCIM/DeepTone` folder on your phone.

## Questions and problems

If something doesn't work right, please leave a note in [Issues](../../issues). Tell me your phone model and Android version, and paste in what you get from **Settings > Copy camera log**. It really helps me find the cause. The log has no photos or location in it. Anyone can read Issues, so please don't post private pictures.

## Other notes

- The desk scene in the pictures is a 3D example. Its color and shake fixes were made the same way the app does them.
- The person in the pictures is not real but made by AI (StyleGAN). Beauty AI was applied the same way the app does it. Source: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Woman_1.jpg) (public domain)
- Scene and face recognition use Google ML Kit. Skin recognition uses MediaPipe Selfie Multiclass (Apache 2.0). Fix shake uses NAFNet (MIT, trained on GOPRO, CC BY 4.0). The app also uses AndroidX, Kotlin and LiteRT (Apache 2.0). Full license texts are in Settings > About.
- Signing certificate (SHA-256): `D1:50:2B:03:CF:2A:73:D0:95:5C:19:6F:CE:5B:E1:52:F7:78:D7:A6:6D:AC:68:B4:F0:06:97:C9:09:D0:C4:69`
