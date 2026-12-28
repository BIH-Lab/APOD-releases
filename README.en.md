# Astro Wallpaper_BIH.ver (APOD)

[한국어](README.md)

An Android app that sets NASA's **Astronomy Picture of the Day (APOD)** as your wallpaper and shows **tonight's clouds and Moon** in a widget. It also has a day and night sky forecast and today's Sun. No ads and no account.

**[Download the app (Astro-Wallpaper.apk)](https://github.com/BIH-Lab/APOD-releases/releases/latest/download/Astro-Wallpaper.apk)** · Android 10 or later · about 4 MB

![From left: lock screen, Home, Sky and Sun](images/screens-en.png)

From left: lock screen, Home, Sky and Sun. The screens on this page were drawn on a PC as examples, so your phone may look slightly different.

## Install

1. On your phone, tap **Download the app** above.
2. Open the file when it has finished downloading.
3. If Android says it can't install unknown apps, allow it for the app you downloaded with, such as Chrome. This appears for any app from outside a store, and you can turn it off again afterwards.
4. Tap Install.

**Updates:** the app does not update itself. When a new version comes out, download it the same way and install it over the old one. Your settings stay.

## First start

The app opens with a five-step guide. Your wallpaper does not change until you tap **See today's photo** at the end.

![Choosing where the photo goes, the night sky place, the widget, and the final step](images/setup-en.png)

1. **Language:** 한국어, English, 日本語, 繁體中文, Español
2. **Where the photo goes:** lock screen, home screen or both. Lock screen is selected at first.
3. **Where you watch the night sky:** use your current location or enter a place. You can skip this and still get photos.
4. **Widget:** add it to your home screen right away.
5. **Check:** review your choices and start.

> **Check your current wallpaper first.** The photo on the screen you choose is replaced, and this app cannot bring it back. Make sure the original is in your gallery.

## The screens

### Home

Today's photo with its title and description.

- **Read more:** the full description from NASA.
- **Round arrow, top right:** check for a new photo and weather now.
- **Sliders, top right:** open Settings.

- **NASA APOD:** opens the original page.
- **Clouds tonight:** opens the Sky screen.

On days when NASA posts a video, a still from it becomes your wallpaper, and the lock screen shows "Today’s Movie" with the title of the video. If there is no suitable still, the previous photo stays. **Watch at NASA** on Home opens the page with the video.

### Sky

The next 24 hours, day and night, in one continuous chart, to help you decide whether to observe the stars or the Sun. It shows the numbers only, with no good or bad rating.

| Item | How to read it |
|---|---|
| Clouds | Average cloud for the day, evening, midnight and dawn. The small numbers below are the range between forecast models |
| Height of the Sun and Moon | A blue background is day and black is dark night. The yellow shape is the Sun and the gray shape is the Moon |
| Cloud height | Height is above sea level, and brighter means more cloud. The height within each layer is estimated from humidity |
| Total cloud, spread of models | Forecasts from several countries. The wider the gray band, the less certain the forecast |
| Direct sunlight | How strong the light coming straight from the Sun is. Useful for observing the Sun |
| Seeing | How steady and sharp stars look. Smaller is better |
| Transparency | How clear the air is. Smaller is better |
| Dew point | When it is close to the temperature, dew forms easily on lenses |
| Jet stream | The stronger it is, the more stars shimmer |

- **Tap the chart** to see the values for that hour on the left.
- **Tap ECMWF, ICON, GFS or JMA** at the top to switch forecasts. JMA covers only the area around Japan, Korea and Taiwan.
- **Scroll down** for rise and set times of the Sun and Moon, dark hours, Moon age and hourly numbers.

### Sun

Five recent views from NASA's Solar Dynamics Observatory (sunspots, corona, coronal holes, prominences and magnetic field), with sunspot regions, the strongest flare in 24 hours, the Kp index and daytime cloud. A Kp of 5 or more means a geomagnetic storm.

**Never look at the Sun with the naked eye or a telescope without a solar filter.**

### Widget

<img src="images/widget-en.png" alt="Widget with today's photo, tonight's clouds and the Moon" width="420">

Today's photo and title with tonight's clouds and Moon. To add it later, press and hold an empty spot on your home screen and choose **Widgets > Astro Wallpaper**. Menu names differ slightly between phones.

## Settings

| Setting | What it does |
|---|---|
| Automatic wallpaper | When off, photos and weather still update, but the wallpaper changes only when you set it yourself |
| Where the photo goes | Lock screen, home screen or both |
| How the photo fits | Fill the screen or show the whole photo |
| Which way to turn wide photos | Wide photos are rotated to fit. Choose the direction |
| Title on the lock screen photo | Show or hide the title and photographer |
| Check times | 04:00 and 16:00 at first |
| Place for the weather | Use your current location, or enter latitude and longitude |

## Questions

**The wallpaper doesn't change on time.**
Battery saving can delay it. Making this app an exception under **Battery saving exceptions** in Settings may help. To change it now, tap the round arrow on Home.

**I want my old wallpaper back.**
Choose **Don't change** in Settings first, then use **Choose another wallpaper** to pick the original from your gallery.

**I'm travelling, but the weather is still for home.**
Open the app once and it switches to where you are. The app does not check your location while it is closed.

**The Sky screen is empty.**
Allow location or enter a place. If you have allowed it, check that location is turned on for your phone, then tap **Load weather again**.

## Location and privacy

- Location is optional. If you allow it, the app checks your approximate location (about 1 km) only while you are using it.
- It is sent to the weather services Open-Meteo and 7Timer to get the forecast, never to the developer.
- Tapping the Windy or meteoblue button also passes the same location to that site.
- See the [privacy policy](https://bih-lab.github.io/APOD-releases/privacy.html#en) for details.

## Feedback

The app has not been tested on many phones yet. If something looks wrong, please open an [issue](https://github.com/BIH-Lab/APOD-releases/issues) and include your phone model. An email address is in the privacy policy.

## Credits

**This is an unofficial app and is not affiliated with NASA.** Copyright in the astronomy photos belongs to their creators.

- Photos and descriptions: [NASA APOD](https://apod.nasa.gov)
- Weather: [Open-Meteo.com](https://open-meteo.com) (CC BY 4.0), [7Timer!](https://www.7timer.info)
- Sun: NASA/SDO and the AIA, EVE, and HMI science teams, NOAA Space Weather Prediction Center
- Translation into other languages: MyMemory
- Typeface: Gmarket Sans
- Example photo on this page: "Pillars of Creation", NASA, ESA, CSA, STScI
