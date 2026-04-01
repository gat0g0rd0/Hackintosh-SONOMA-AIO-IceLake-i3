# Hackintosh-SONOMA-AIO-IceLake-i3
Hackintosh-SONOMA-AIO-IceLake-i3 (actualente macOS Sonoma Versión 14.5 (23F79)

# Hackintosh AIO iQual Q213 - macOS Sonoma 14.5

Este repositorio contiene la carpeta EFI pulida y optimizada ("Vanilla") para correr macOS Sonoma en una computadora All-in-One (AIO) iQual Q213. Está pensada para ser lo más estable posible, con administración de energía nativa y puertos USB mapeados a medida.

## 💻 Especificaciones del Hardware

* **Modelo:** AIO iQual Q213
* **Pantalla:** 21.5" LED (1920x1080)
* **Procesador:** Intel Core i3-1005G1 (Ice Lake - 10ma Generación)
* **Gráficos:** Intel UHD Graphics para procesadores de 10ma Gen (Ice Lake)
* **Audio:** Realtek ALC256 (Layout-id: 20 / 99)
* **Red Inalámbrica:** Wi-Fi 802.11ac/b/g/n + Bluetooth 4.2 (Intel)
* **Red Cableada:** Gigabit Ethernet (Realtek RTL8111)
* **Puertos:** 2x USB 3.0, 3x USB 2.0, 1x HDMI, Lector de tarjetas SD, Jack de Auriculares.
* **Cámara:** 2MP WebCam interna (Alcor Micro).

## ✅ Lo que funciona (Todo lo importante)
- [x] Aceleración gráfica completa (Metal / QE/CI).
- [x] Salida de audio por jack trasero y parlantes (Jack Sense automático).
- [x] Wi-Fi y Bluetooth (Continuity, AirDrop).
- [x] Reposo profundo (Sleep/Wake) perfecto sin kernel panics.
- [x] Todos los puertos USB mapeados correctamente a sus velocidades reales.
- [x] Cámara Web interna.
- [x] Wake on LAN (WOL).
- [x] Administración de energía nativa (CPU regula frecuencias correctamente).

## ❌ Lo que NO funciona (Limitación de Hardware)
- **Micrófono Interno:** El micrófono integrado en el marco de la pantalla utiliza la tecnología **Intel SST (Smart Sound Technology)**. Apple nunca escribió drivers para esta tecnología, por lo que macOS no puede detectarlo.
  * *Solución:* Conectar un micrófono por USB o usar el micrófono de una cámara web externa.

---

## ⚠️ ¡PASO CRÍTICO ANTES DE USAR ESTA EFI! (PlatformInfo)

**NO COPIES Y PEGUES ESTA EFI DIRECTAMENTE EN TU DISCO SIN HACER ESTO PRIMERO.**

Por razones de seguridad, he eliminado mis números de serie personales de esta EFI. Si usas la configuración tal como está (o si usas los seriales de otra persona), los servidores de Apple detectarán un equipo clonado y **banearán tu ID de Apple permanentemente** (adiós iMessage, FaceTime y App Store).

Debes generar tus propios números únicos. Es muy fácil:

1. Descarga y abre el programa **OCAT (OpenCore Auxiliary Tools)** o usa **GenSMBIOS**.
2. Abre el archivo `config.plist` de esta carpeta EFI.
3. Ve a la sección **PlatformInfo** -> **Generic**.
4. Selecciona el modelo de Mac adecuado (recomiendo `iMac20,1` o `MacBookAir9,1` dependiendo de tu preferencia para Ice Lake).
5. Presiona el botón para generar nuevos valores para:
   * **SystemSerialNumber**
   * **MLB** (Board Serial)
   * **SystemUUID**
6. Guarda los cambios. Ahora la EFI es tuya y es 100% segura para iniciar sesión con tu cuenta de Apple.

---

## ⚙️ Configuración recomendada de la BIOS

Para que macOS inicie sin problemas y el reposo funcione, asegúrate de tener esto configurado en tu BIOS:

* **CSM (Compatibility Support Module):** `Disabled` (Crucial para no tener glitches gráficos).
* **Secure Boot:** `Disabled`
* **SATA Mode:** `AHCI`
* **ErP Ready / Deep Sleep:** `Disabled` (Necesario para que funcione el Wake On LAN).
* **Wake On LAN:** `Enabled`

## 🛠️ Notas Técnicas (Para curiosos)
* **ACPI:** El sistema está purificado de parches genéricos (DSDTs monolíticos). Solo utiliza SSDTs específicos para la arquitectura Ice Lake (`SSDT-PLUG`, `SSDT-EC-USBX`, `SSDT-AWAC`, `SSDT-PNLF`), lo que garantiza temperaturas bajas y un turbo-boost estable.
* **Hibernación:** Se recomienda desactivar la hibernación en disco y usar solo la suspensión en RAM. Para ello, corre estos comandos en la Terminal de macOS:
  ```bash
  sudo pmset -a hibernatemode 0
  sudo rm /private/var/vm/sleepimage
  sudo touch /private/var/vm/sleepimage
  sudo chflags uchg /private/var/vm/sleepimage
