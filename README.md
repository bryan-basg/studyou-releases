# studyou — descargas

Acá viven **solo los instaladores** de [studyou](https://github.com/bryan-basg/studyou): una app de
escritorio y de Android para estudiar los cursos CS50 de Harvard doblados al español, con resumen y
examen generados por IA.

El código fuente vive en un repositorio **privado**. Este repo existe únicamente para que la app pueda
descargar sus propias actualizaciones sin necesitar una cuenta ni un token.

## Descargas

Todas las versiones están en la pestaña **[Releases](../../releases)**. Elegí el archivo según tu sistema:

| Archivo | Para qué sistema | Cómo se instala |
| --- | --- | --- |
| `studyou_X.Y.Z_amd64.deb` | Linux (Ubuntu, Pop!\_OS, Debian, Mint…) | Doble clic, o `sudo dpkg -i studyou_*.deb` |
| `studyou-Setup-X.Y.Z.exe` | Windows 10 y 11 | Doble clic. Windows puede avisar que no reconoce al editor: **Más información → Ejecutar de todas formas** |
| `studyou-X.Y.Z.apk` | Android 7 o superior | Descargalo desde el teléfono y abrilo. Android va a pedirte permiso para *instalar apps de fuentes desconocidas*: aceptá |

## Actualizaciones

Una vez instalada, **la app se actualiza sola**:

- **Escritorio (Windows y Linux):** revisa si hay una versión nueva al abrirse, la descarga en segundo
  plano y te avisa para reiniciar. En Linux, instalar pide tu contraseña de administrador (es cómo
  funcionan los paquetes `.deb` en el sistema, no algo de la app).
- **Android:** te avisa dentro de la app cuando hay una versión nueva y te lleva a descargar el APK.
  La instalación la confirmás vos, como la primera vez.

## Se necesita una invitación

La app se conecta a un servidor privado y **el registro exige un código de invitación**. Descargar el
instalador no alcanza para usarla: pedile el código a Bryan.
