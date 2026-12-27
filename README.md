# Escriptor

**English** · [Español](#español) · [Català](#català)

Escriptor is a minimalist Markdown editor for distraction-free writing. Your texts are plain `.md` files on your own computer: no cloud, no accounts.

Website: [escriptor.com](https://escriptor.com) · Contact: author@escriptor.com

## Status

The **0.9.0 beta** is in preparation. It will be free, need no key, and work until **15 April 2027**. After that you will still be able to open, read and copy your texts.

## Download and install (Linux, 64-bit)

Installers will be published under [Releases](../../releases).

**AppImage** (any distribution):

    chmod +x Escriptor-*.AppImage
    ./Escriptor-*.AppImage

**Fedora and derivatives:**

    sudo dnf install ./escriptor-*.rpm

**Debian, Ubuntu and derivatives:**

    sudo apt install ./escriptor_*.deb

To verify your download, put `SHA512SUMS` in the same folder and run:

    sha512sum -c SHA512SUMS --ignore-missing

## Download and install (macOS)

Choose the file for your Mac (Apple menu  > About This Mac):

- **Apple chip** (M1 or later): `Escriptor-mac-arm64-*.zip`
- **Intel processor**: `Escriptor-mac-x64-*.zip`

Unzip it and move **Escriptor.app** to your Applications folder.

This beta is not notarized by Apple, so macOS blocks it the first time:

1. Open Escriptor. macOS warns that it cannot verify it; close the warning (do not move it to the Trash).
2. Go to **System Settings > Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** (the button stays for about an hour) and enter your password.

This is needed only once. If macOS says the app is damaged instead, run this in Terminal:

    xattr -cr /Applications/Escriptor.app

To verify your download, put `SHA512SUMS` in the same folder and run:

    shasum -a 512 -c SHA512SUMS --ignore-missing

## Documentation

- User manual: [English](manuales/manual-en.md) · [Español](manuales/manual-es.md) · [Català](manuales/manual-ca.md) · [Français](manuales/manual-fr.md)
- License agreement: [English](LICENSE.md) · [Español](LICENSE.es.md)

Escriptor is proprietary software. This repository only distributes releases; it does not contain the source code.

---

## Español

Escriptor es un editor de texto en Markdown, minimalista, para escribir sin distracciones. Tus textos son archivos `.md` normales en tu ordenador: sin nube y sin cuentas.

**Estado:** la **beta 0.9.0** está en preparación. Será gratuita, sin clave, y funcionará hasta el **15 de abril de 2027**. Después podrás seguir abriendo, leyendo y copiando tus textos.

**Descarga para Linux (64 bits):** los instaladores se publicarán en [Releases](../../releases). Usa la AppImage en cualquier distribución, el `.rpm` en Fedora o el `.deb` en Debian y Ubuntu, con las órdenes de arriba.

**Descarga para macOS:** `Escriptor-mac-arm64-*.zip` para chip Apple (M1 o posterior) o `Escriptor-mac-x64-*.zip` para procesador Intel. Descomprímelo y mueve **Escriptor.app** a Aplicaciones.

La beta no está certificada por Apple, así que macOS la bloquea la primera vez:

1. Abre Escriptor. macOS avisa de que no puede verificarlo; cierra el aviso (no lo muevas a la Papelera).
2. Ve a **Ajustes del Sistema > Privacidad y seguridad** y baja hasta **Seguridad**.
3. Pulsa **Abrir igualmente** (el botón dura alrededor de una hora) y escribe tu contraseña.

Solo hace falta una vez. Si en cambio macOS dice que la aplicación está dañada, ejecuta en Terminal: `xattr -cr /Applications/Escriptor.app`

**Documentación:** [Manual de usuario](manuales/manual-es.md) · [Licencia de uso](LICENSE.es.md)

Escriptor es software propietario. Este repositorio solo distribuye las versiones; no contiene el código fuente.

---

## Català

Escriptor és un editor de text en Markdown, minimalista, per escriure sense distraccions. Els teus textos són fitxers `.md` normals al teu ordinador: sense núvol i sense comptes.

**Estat:** la **beta 0.9.0** està en preparació. Serà gratuïta, sense clau, i funcionarà fins al **15 d'abril de 2027**. Després podràs continuar obrint, llegint i copiant els teus textos.

**Descàrrega per a Linux (64 bits):** els instal·ladors es publicaran a [Releases](../../releases). Fes servir l'AppImage a qualsevol distribució, el `.rpm` a Fedora o el `.deb` a Debian i Ubuntu, amb les ordres de més amunt.

**Descàrrega per a macOS:** `Escriptor-mac-arm64-*.zip` per a xip Apple (M1 o posterior) o `Escriptor-mac-x64-*.zip` per a processador Intel. Descomprimeix-lo i mou **Escriptor.app** a Aplicacions.

La beta no està certificada per Apple, de manera que macOS la bloqueja la primera vegada:

1. Obre Escriptor. macOS avisa que no el pot verificar; tanca l'avís (no el moguis a la Paperera).
2. Vés a **Configuració del Sistema > Privacitat i seguretat** i baixa fins a **Seguretat**.
3. Prem **Obre igualment** (el botó dura aproximadament una hora) i escriu la contrasenya.

Només cal fer-ho una vegada. Si en canvi macOS diu que l'aplicació està malmesa, executa al Terminal: `xattr -cr /Applications/Escriptor.app`

**Documentació:** [Manual d'usuari](manuales/manual-ca.md) · [Llicència d'ús (en anglès)](LICENSE.md)

Escriptor és programari propietari. Aquest repositori només distribueix les versions; no conté el codi font.
