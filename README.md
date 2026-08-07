<div align="center">

<img src="app/src/main/res/drawable/logo_peliwatch_new.png" alt="Peliwatch logo" width="180">

# Peliwatch

### Tu cine, a tu manera.

Explora películas y series, guarda lo que quieres ver, puntúa lo que ya viste y descubre tu próxima obsesión.

[![Última versión](https://img.shields.io/github/v/release/DamianAmigo/Peliwatch?style=for-the-badge&color=E9B44C&label=versi%C3%B3n)](https://github.com/DamianAmigo/Peliwatch/releases)
[![Android](https://img.shields.io/badge/Android-26%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.android.com/)
[![TMDB](https://img.shields.io/badge/datos-TMDB-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)](https://www.themoviedb.org/)

[Descargar APK](https://github.com/DamianAmigo/Peliwatch/releases/latest) · [Ver cambios](https://github.com/DamianAmigo/Peliwatch/releases) · [Reportar un problema](https://github.com/DamianAmigo/Peliwatch/issues)

</div>

---

## ✨ Qué puedes hacer

- Descubrir tendencias y ordenar las películas por valoración.
- Buscar películas, series, actores y directores.
- Guardar títulos en **Deseo ver**.
- Marcar películas y series como **Vistas**.
- Puntuar lo que has visto con tu propia valoración.
- Filtrar tu biblioteca por género, clásicos y culto.
- Ordenar tus vistas por fecha o por puntuación.
- Consultar fichas con sinopsis, reparto, director, tráiler y recomendaciones.
- Cambiar entre **Peliwatch** y **Seriewatch** con su propia identidad de color.
- Recibir avisos cuando haya una nueva versión disponible.

## 🎬 Dos formas de disfrutarlo

| Peliwatch | Seriewatch |
|:---:|:---:|
| Cine en amarillo | Series en azul |
| Películas, clásicos y cine de culto | Series y temporadas |

La app mantiene listas y valoraciones separadas para películas y series.

## 📲 Descargar

La versión estable más reciente está disponible en [GitHub Releases](https://github.com/DamianAmigo/Peliwatch/releases/latest).

También puedes descargar directamente el APK:

➡️ **[Descargar Peliwatch.apk](https://github.com/DamianAmigo/Peliwatch/releases/latest/download/Peliwatch.apk)**

> Android puede pedir autorización para instalar aplicaciones descargadas fuera de Google Play.

## 🛠️ Compilar el proyecto

### Requisitos

- Android Studio con Android SDK instalado.
- JDK incluido en Android Studio.
- Gradle Wrapper.
- Una API key de [TMDB](https://www.themoviedb.org/settings/api).

La API key no debe guardarse en el repositorio. Para compilar una versión de desarrollo:

```powershell
$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat assembleDebug -PTMDB_API_KEY="TU_API_KEY"
```

El APK se genera en:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 🔄 Publicar una actualización

1. Aumentar `versionCode` y `versionName` en `app/build.gradle`.
2. Compilar el APK con la API key de forma segura.
3. Crear una nueva GitHub Release usando una etiqueta como `v1.0.2`.
4. Adjuntar el APK con el nombre `Peliwatch.apk`.

Las instalaciones recientes comprueban al iniciar si existe una Release más nueva y ofrecen abrir su descarga.

## 🔐 Privacidad y claves

- La API key no forma parte del código publicado.
- Los datos de “Deseo ver”, “Vistas” y las valoraciones se guardan localmente en el dispositivo.
- La información de películas y series procede de TMDB.

## 📄 Estado del proyecto

Peliwatch es un proyecto personal en evolución. La interfaz, las funciones y el sistema de actualización seguirán mejorando con cada versión.

<div align="center">

Hecho con 🎬, curiosidad y muchas películas.

</div>
