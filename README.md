# Ardek Browser — Releases Oficiales

Repositorio oficial de binarios firmados y paquetes compilados de **Ardek Browser** (Windows 10/11 y Linux x64).

- **Web oficial:** https://ardek-browser.pages.dev/
- **Política de privacidad:** https://ardek-browser.pages.dev/privacidad.html
- **Términos de uso:** https://ardek-browser.pages.dev/terminos.html
- **Licencias de terceros:** https://ardek-browser.pages.dev/licencias.html
- **Contacto:** `ardekgameplays@gmail.com`

> **Nota sobre código fuente y licencia:** este repositorio aloja únicamente las
> versiones compiladas oficiales (`releases`). Ardek Browser es software gratuito
> con todos los derechos reservados (ver [LICENSE](LICENSE)). En Linux, **GTK 4** y
> **WebKitGTK 6.0** están licenciados bajo **LGPL-2.1-or-later** y se enlazan
> dinámicamente con las bibliotecas del sistema.

---

## Descargas actuales

### Windows 10 y 11 (`v5.6.0` — `latest`)
- [ArdekBrowser-win-Setup.exe](https://github.com/Ardek-Things/ardek-browser-releases/releases/latest/download/ArdekBrowser-win-Setup.exe) (instalador con auto-actualización delta firmada ECDSA P-256)
- [ArdekBrowser-win-Portable.zip](https://github.com/Ardek-Things/ardek-browser-releases/releases/latest/download/ArdekBrowser-win-Portable.zip)

### Linux x64 (`linux-v1.1.0`)
- **Debian / Ubuntu:** [ardek-browser_1.1.0_amd64.deb](https://github.com/Ardek-Things/ardek-browser-releases/releases/download/linux-v1.1.0/ardek-browser_1.1.0_amd64.deb)
  ```bash
  sudo apt install ./ardek-browser_1.1.0_amd64.deb
  ```
- **Portable (cualquier distro x86_64):** [ardek-browser-linux-x64.tar.gz](https://github.com/Ardek-Things/ardek-browser-releases/releases/download/linux-v1.1.0/ardek-browser-linux-x64.tar.gz)
  ```bash
  tar -xzf ardek-browser-linux-x64.tar.gz
  ./ardek-browser/ardek-browser
  ```
- **Arch Linux (`PKGBUILD`):** [PKGBUILD](https://github.com/Ardek-Things/ardek-browser-releases/releases/download/linux-v1.1.0/PKGBUILD) · [.SRCINFO](https://github.com/Ardek-Things/ardek-browser-releases/releases/download/linux-v1.1.0/default.SRCINFO)
  ```bash
  mkdir -p ardek-browser-bin && cd ardek-browser-bin
  curl -LO https://github.com/Ardek-Things/ardek-browser-releases/releases/download/linux-v1.1.0/PKGBUILD
  makepkg -si
  ```
- **Integridad:** `SHA256SUMS.txt` adjunto en cada release.
- **Dependencias en Linux:** `gtk4`, `webkitgtk-6.0`, `curl`.

---

## Notas de seguridad y privacidad

- **Sin telemetría propia.** El renderizado web y la pila TLS dependen del motor nativo del sistema (WebView2 Evergreen en Windows, WebKitGTK 6.0 en Linux).
- Todos los paquetes de Linux están compilados en GitHub Actions (`ubuntu-24.04` + verificación `ldd` en `archlinux:latest`) con `opt-level = 3`, `lto = "fat"`, `panic = "abort"`, `strip = "symbols"` y `--remap-path-prefix`.
