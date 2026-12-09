---
title: "Översättning av Dwarf Fortress till svenska"
description: "Lokalisering för Dwarf Fortress 50.* och senare versioner"
lang: "sv" # replace it with your language code
permalink: /sv/
layout: download_page
downloads:
    windows_description: "Windows-version:"
    linux_description: "Linux-version:"
---

Lokaliseringsinstallationsprogrammet installerar och uppdaterar översättningar för Dwarf Fortress. Det hämtar filerna för det valda språket och lägger till eller ersätter de filer som behövs i spelmappen.

El instalador es compatible con Dwarf Fortress a partir de la versión 50.10, incluidas las versiones 51, 52 y 53.
Es compatible con las ediciones de Steam, itch.io y Classic para Windows y Linux.

Instrucciones breves para instalar la traducción:

- Descargue el paquete, descomprímalo, ejecute el archivo `dfint-installer`.
- Seleccione ("Abrir") el archivo ejecutable del juego (`Dwarf Fortress.exe` o `dwarfort`). También se puede colocar el archivo `dfint-installer` en la carpeta del juego, así no sera necesario especificar la ruta al archivo ejecutable cuando se ejecute por primera vez.
- Elige un idioma y pulsa el botón **Instalar** (Install) o **Actualizar** (Update).
- Starta spelet.
- Para actualizar la traducción o su configuración después de actualizar el juego, cierra el juego, vuelve a abrir el instalador y aplica de nuevo la localización.

If you have some troubles with the installer (e.g. you are useing Windows 7 or 8), you can use the [package-builder](https://dfint-package-build.streamlit.app){:target="_blank"} instead.

![screenshot](screenshot.png){:.centered}

### Enlaces

- [Översättningsprojektet på Transifex](https://app.transifex.com/dwarf-fortress-translation/dwarf-fortress-steam) - här kan du bidra till översättningen av spelet till ditt språk
- [Proyecto en github](https://github.com/dfint) - aquí se están desarrollando las herramientas de localización.
- [Dwarf Fortress officiella webbplats](https://bay12games.com/dwarves/), [Steam](https://store.steampowered.com/app/975370/Dwarf_Fortress/), [itch.io](https://kitfoxgames.itch.io/dwarf-fortress)
{% if site.data.additional_links_enabled[page.lang] %}{% include_relative _additional_links.md %}{% endif %}
