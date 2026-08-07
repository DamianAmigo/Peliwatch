<div align="center">

<img src="app/src/main/res/drawable/logo_peliwatch_new.png" alt="Peliwatch logo" width="180">

# Peliwatch

### Your cinema, your way.

Explore movies and series, save what you want to watch, rate what you have seen and discover your next obsession.

[![Latest version](https://img.shields.io/github/v/release/DamianAmigo/Peliwatch?style=for-the-badge&color=E9B44C&label=version)](https://github.com/DamianAmigo/Peliwatch/releases)
[![Android](https://img.shields.io/badge/Android-26%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![TMDB](https://img.shields.io/badge/data-TMDB-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)](https://www.themoviedb.org/)

[Download APK](https://github.com/DamianAmigo/Peliwatch/releases/latest) · [View changelog](https://github.com/DamianAmigo/Peliwatch/releases) · [Report an issue](https://github.com/DamianAmigo/Peliwatch/issues)

</div>

---

## ✨ What you can do

- Discover trending titles and sort movies by rating.
- Search for movies, series, actors and directors.
- Save titles to **Want to Watch**.
- Mark movies and series as **Watched**.
- Rate everything you have watched with your own score.
- Filter your library by genre, classics and cult titles.
- Sort your watched titles by date or personal rating.
- Browse details with synopsis, cast, director, trailer and recommendations.
- Switch between **Peliwatch** and **Seriewatch**, each with its own color identity.
- Get notified when a new version becomes available.

## 🎬 Two ways to enjoy it

| Peliwatch | Seriewatch |
|:---:|:---:|
| Movies in yellow | Series in blue |
| Films, classics and cult cinema | Series and seasons |

Movie and series lists, ratings and preferences are kept separate.

## 📲 Download

The latest stable version is available on [GitHub Releases](https://github.com/DamianAmigo/Peliwatch/releases/latest).

You can also download the APK directly:

➡️ **[Download Peliwatch.apk](https://github.com/DamianAmigo/Peliwatch/releases/latest/download/Peliwatch.apk)**

> Android may ask for permission to install applications downloaded outside Google Play.

## 🛠️ Build the project

### Requirements

- Android Studio with the Android SDK installed.
- The JDK bundled with Android Studio.
- Gradle Wrapper.
- A [TMDB](https://www.themoviedb.org/settings/api) API key.

The API key must not be stored in the repository. To build a development version:

```powershell
$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat assembleDebug -PTMDB_API_KEY="YOUR_API_KEY"
```

The APK is generated at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 🔄 Publishing an update

1. Increase `versionCode` and `versionName` in `app/build.gradle`.
2. Build the APK using the API key securely.
3. Create a new GitHub Release using a tag such as `v1.0.2`.
4. Attach the APK with the name `Peliwatch.apk`.

Recent installations check for newer Releases when they start and offer to open the download page.

## 🔐 Privacy and keys

- The API key is not included in the published source code.
- Want-to-watch lists, watched titles and personal ratings are stored locally on the device.
- Movie and series data is provided by TMDB.

## 📄 Project status

Peliwatch is a personal project under active development. The interface, features and update system will continue to evolve with each release.

<div align="center">

Made with 🎬, curiosity and a lot of movies.

</div>
