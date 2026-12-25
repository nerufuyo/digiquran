<img src=".github/banner.jpg" alt="DigiQuran: a Qibla compass and the five daily prayer times" width="100%">

# DigiQuran

Subuh, Dzuhur, Ashar, Maghrib, Isya. DigiQuran finds your city by GPS, shows today's five times with a countdown to the next one, and points you to the Qibla.

<img src="screenshot/banner.jpg" alt="DigiQuran screens" width="100%">

**Works now**
- Prayer times for Indonesian cities, from `api.myquran.com`
- The Hijri date
- The Qibla compass
- Islamic study videos from a YouTube playlist, played in the app

**Built, waiting for a new data source**
- The Quran reader, Asmaul Husna, daily duas and daily reminders. They read from `apimuslimify.vercel.app`, which is offline, so those pages show an error for now

**Planned**
- Hadith and two of the four bottom tabs, marked "Coming Soon"

Run it with `flutter pub get` and `flutter run`, on a real phone if you want the compass to move. For the videos, put your own YouTube Data API key in `apiKey` in `lib/common/static.dart`.

The compass is `flutter_qiblah`, the date is `hijri`, the location is `geolocator` and the videos are `youtube_player_flutter`.
