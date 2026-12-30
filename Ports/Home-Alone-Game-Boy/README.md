# Home Alone (Game Boy) — Android Port

Port de **Home Alone para Nintendo Game Boy** orientado a Android.

## Ficha del proyecto

| Campo | Dato |
|---|---|
| Juego | Home Alone |
| Plataforma original | Nintendo Game Boy |
| Plataforma destino | Android |
| Nombre de la aplicación | Home Alone |
| Identificador Android | `com.hectorezzz.homealoneportgb` |
| Tecnología | GB Recompiled + runtime SDL2 |
| Controles táctiles | RetroTouch (AAR precompilado) |
| Arquitectura de compilación | Android NDK / Gradle |
| SDK de compilación | Android 34 |
| Java | 17 |
| Workflow | GitHub Actions |
| Repositorio de desarrollo | [HomeAlonePortGB](https://github.com/hectorezzz/HomeAlonePortGB) |

## Enfoque técnico

Este proyecto no recrea manualmente el juego ni utiliza un emulador convencional. Utiliza **GB Recompiled** para recompilar el código de la ROM de Game Boy a código C y enlazarlo con su runtime. El proyecto Android generado se construye con SDL2, Android NDK y Gradle.

El runtime conserva la lógica y los componentes de hardware modelados por GB Recompiled; por tanto, técnicamente es una recompilación con runtime compatible, no un port nativo escrito desde cero.

### Componentes

- **GB Recompiled:** https://github.com/arcanite24/gb-recompiled
- **SDL2:** https://github.com/libsdl-org/SDL
- **RetroTouch:** https://github.com/Andiweli/RetroTouch
- **Android Gradle Plugin / Gradle:** construcción del APK.
- **Parche Android:** integra controles táctiles, oculta la interfaz de menú/overlay de GB Recompiled y añade el indicador FPS.
- **Pantalla inmersiva:** la actividad oculta ActionBar, barra de estado y navegación Android.

## Controles

La interfaz táctil utiliza la biblioteca RetroTouch, con cruceta y botones A, B, SELECT y START. Los eventos se traducen a teclas SDL/Game Boy.

| Control táctil | Acción |
|---|---|
| Cruceta | Direcciones |
| A | A |
| B | B |
| SELECT | Select |
| START | Start |

## Interfaz

- Pantalla inmersiva para aprovechar toda la pantalla.
- ActionBar y barras del sistema ocultas.
- Menú y overlay genéricos del runtime desactivados en Android.
- Indicador de FPS discreto y transparente.
- Nombre de ventana/aplicación: **Home Alone**.

## Compilación

La compilación automatizada se encuentra en `.github/workflows/android.yml` del repositorio privado de desarrollo.

Resumen del proceso:

1. Instalar dependencias nativas, Java 17, Android SDK y NDK.
2. Descargar GB Recompiled.
3. Aplicar `patches/android_touch_controls.py` al runtime SDL.
4. Compilar GB Recompiled con CMake y Ninja.
5. Descargar SDL2 y RetroTouch.
6. Ejecutar `gbrecomp` con `--android`, el package ID y el nombre de la app.
7. Sincronizar el runtime completo en el proyecto Android generado.
8. Integrar el AAR de RetroTouch en la actividad Android.
9. Construir el APK debug con Gradle (`:app:assembleDebug`).
10. Publicar el APK como artefacto de GitHub Actions.

### Requisitos para reproducir la compilación

- Ubuntu compatible con GitHub Actions.
- Java 17.
- Android SDK Platform 34.
- Android Build Tools 34.0.0.
- Android NDK 27.2.12479018.
- CMake y Ninja.
- SDL2 y el AAR de RetroTouch.
- ROM original de Home Alone, que debe obtenerse legalmente por separado.

## APK

El APK debug fue generado por GitHub Actions. El archivo APK no se incluye todavía como binario dentro de esta carpeta del repositorio; el ZIP aportado para esta publicación contiene `app-debug.apk` (15.63 MB).

- [Repositorio privado de desarrollo y builds](https://github.com/hectorezzz/HomeAlonePortGB)
- [Última compilación completada](https://github.com/hectorezzz/HomeAlonePortGB/actions/runs/52757386523)

**Importante:** los artefactos de GitHub Actions tienen retención limitada (7 días en el workflow actual). Para distribuir una versión estable conviene adjuntar el APK como asset de una release.

## Estado

- [x] Recompilación Android automatizada.
- [x] Integración de controles táctiles RetroTouch.
- [x] HUD de FPS.
- [x] Desactivación del menú/overlay genérico en Android.
- [x] Pantalla inmersiva y ocultación de ActionBar.
- [x] Workflow de GitHub Actions completado correctamente en la última ejecución enlazada.
- [ ] Incorporar el APK como archivo binario permanente en este repositorio.
- [ ] Validación visual final en distintos dispositivos y resoluciones.

Una compilación correcta confirma que el APK se ha generado; no sustituye las pruebas de juego en un dispositivo real.

## ROM y derechos

Este repositorio no incluye la ROM original. El usuario debe proporcionar una copia obtenida legalmente. No se deben publicar ROMs, BIOS ni otros archivos protegidos por derechos de autor junto con el APK.

## Créditos

- GB Recompiled — proyecto de recompilación.
- SDL — capa multimedia.
- RetroTouch — biblioteca de controles táctiles.
- Autores y titulares de derechos de **Home Alone**.
