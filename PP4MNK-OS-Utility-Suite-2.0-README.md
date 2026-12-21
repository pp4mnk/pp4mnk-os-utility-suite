# PP4MNK OS Utility Suite 2.0 — Offline Edition

**Maintain. Optimize. Protect. Customize.**

[English](#english) | [Español](#español)

## English

### A control center for TRIXIE64_XFCE_FUSILLI

Version 2.0 combines the original bilingual GTK3 system diagnostic dashboard with a real offline installer. The main PET contains **14 independent PET installers**; installing the Suite itself does not install every utility or replace existing programs. Open the Offline Installer and select Install missing, or install an individual tool. Enable Include optional to include packages with startup/configuration integration. The native Puppy Package Manager (petget) handles operations serially, through its normal confirmation dialogs. No downloads are required for these embedded application packages.

| Embedded package | Version | Optional integration |
|---|---:|---|
| Smart Remaster | 1.4 | No |
| Remaster Cleaner + ISO/SFS Privacy Audit | 3.0 | No |
| FastMount Turbo | 1.1 | No |
| SSD Care | 1.2 | Yes: startup maintenance |
| SmartUninstaller | 3.2 | No |
| AppStarter | 5.8 | No |
| Conky Manager | 1.1 | No |
| Mouse Control | 1.0 | Yes: desktop startup |
| Thunar Extended Menu | 1.0 | Yes: context-menu configuration |
| Fusilli Settings Manager (fsm2) | 2.0 | Yes: compatibility link |
| ScreenControl Persistent | 1.0 | Yes: legacy F96CE-oriented package; needs X11/YAD, test carefully on Trixie |
| Storage Pool Manager | 1.0 | Yes: startup integration, mergerfs required |
| Puppy Rescue | 2.0 | No |
| AppImage Manager Lite | 1.0 | No: new fallback tool, import/run/remove trusted AppImages |

The existing Easy AppImage Manager PET was not available. The included AppImage Manager Lite is a new, independent minimal utility, not a purported copy of the previous application. If a recognized existing AppImage manager is installed, the suite skips the fallback package.

### Installation

1. Back up your Puppy save and close other package managers.
2. If version 1.0 is installed, uninstall **only the Suite 1.0** in PPM to avoid overlapping package registrations. Existing utilities are independent.
3. Double-click `pp4mnk-os-utility-suite-2.0.pet`.
4. Start from the System menu or run `pp4mnk-os-utility-suite`.
5. In Offline Installer click **Install missing**. Optionally select **Include optional** to also include the configuration/startup packages. Confirm the list and the PPM dialogs. You can install each PET from the list separately.

The suite validates the archive SHA-256 and PET MD5, checks native package registrations, known executables and every intended non-directory payload path, and skips existing programs or conflicting files, including dangling links. It copies installers to a temporary directory before passing them to petget. One package at a time; it verifies the registry and launchers afterward and shows partial/failure status instead of blindly claiming success. The safeguards cover inspected payload paths and known hook side effects, but external installers have their own behavior. The optional Thunar package changes context actions; SSD Care and Mouse Control add startup entries, Storage Pool Manager may add its startup integration, FSM installs a compatibility link, ScreenControl writes a launcher. These packages require explicit inclusion or individual confirmation. The Suite does not automatically invoke their maintenance functions.

### System prerequisites and external tools

Required base: x86-64 TrixiePup64, root for PPM operations, Python 3, PyGObject, GTK3 introspection. System libraries and command-line prerequisites (such as YAD, GTKdialog, smartmontools, squashfs-tools, xinput, xbindkeys, xdotool, mergerfs and AppImage FUSE where needed) are not bundled. The installer reports known missing command dependencies and blocks those operations until installed using the native package manager. Dependency checks are conservative and not exhaustive. The native Puppy PPM, SFS loader, Thunar, ConnMan and XFCE session configuration remain distro-supplied; use PPM to obtain any absent components. No apt/dpkg upgrade is forced. No nicOS PET is embedded: its supplied archive has copyright notices but no explicit redistribution license. Existing nicOS tools are detected, or the user may install their own original copy separately.

CLI:

```sh
pp4mnk-os-utility-suite --lang en
pp4mnk-os-utility-suite --diagnose --lang en
pp4mnk-os-utility-suite --list-bundles
```

System Health remains read-only. Report includes RAM, swap, filesystem capacity, recognized Puppy persistence layer, route availability, ConnMan, discard capability, SMART tool presence and dpkg audit. It does not assert Internet reachability, SMART health, privacy or completed TRIM. Review before publishing.

### Source, testing and redistribution

Source ZIP contains Suite source, manifest generator, AppImage Manager Lite source, original embedded PET binaries (the SmartUninstaller archive was repackaged solely to add missing pet.specs), tests and build scripts. To rebuild:

```sh
/usr/bin/python3 build_appimage_pet.py
/usr/bin/python3 generate_manifest.py
/usr/bin/python3 -m unittest discover -s tests -v
/usr/bin/python3 build_pet.py pp4mnk-os-utility-suite-2.0.pet
```

The embedded PETs have been structurally checked, including root names, MD5, manifest hashes and distinct file paths. No full Puppy installation, runtime compatibility, or desktop interactions have yet been verified on the user's actual system. Test on a disposable save before public ISO inclusion. Removing the suite removes only the suite and its embedded installers; independent installed packages can be uninstalled through PPM.

**Developed by PP4MNK. Teacher by profession. Developer by passion. Open source by conviction.**

Suite and new AppImage Manager Lite code: GPL-3.0-or-later. Embedded programs retain their original licenses and attribution; conceptual inspiration: nicOS-Utility-Suite © 2020 nic007, no nicOS assets redistributed. Preserve author credit and obtain each embedded application's corresponding source and applicable license notices when publishing the bundle (especially compiled components). Contact PP4MNK regarding commercial collaboration; this does not restrict GPL rights.

---

## Español

### El centro de control de TRIXIE64_XFCE_FUSILLI

La versión 2.0 reúne el diagnóstico bilingüe GTK3 original con un instalador offline real. El PET principal contiene **14 instaladores PET independientes**. Instalar la suite no instala indiscriminadamente todas las utilidades ni sobrescribe las existentes. Abre Instalador offline y pulsa Instalar las que faltan, o elige una utilidad individual. Marca Incluir opcionales si deseas también las herramientas que integran ajustes o inicio. Se utiliza el gestor nativo de Puppy (petget), de forma secuencial y con sus diálogos habituales. Los PET incluidos no requieren descarga.

| Paquete incluido | Versión | Integración opcional |
|---|---:|---|
| Smart Remaster | 1.4 | No |
| Remaster Cleaner + auditoría ISO/SFS | 3.0 | No |
| FastMount Turbo | 1.1 | No |
| SSD Care | 1.2 | Sí: mantenimiento al inicio |
| SmartUninstaller | 3.2 | No |
| AppStarter | 5.8 | No |
| Conky Manager | 1.1 | No |
| Mouse Control | 1.0 | Sí: inicio del escritorio |
| Thunar Extended Menu | 1.0 | Sí: configuración contextual |
| Fusilli Settings Manager (fsm2) | 2.0 | Sí: enlace de compatibilidad |
| ScreenControl Persistent | 1.0 | Sí: paquete antiguo para F96CE, necesita X11/YAD; probar en Trixie |
| Storage Pool Manager | 1.0 | Sí: integración de inicio, requiere mergerfs |
| Puppy Rescue | 2.0 | No |
| AppImage Manager Lite | 1.0 | No: nueva utilidad básica para importar, ejecutar y eliminar AppImages de confianza |

No he localizado el PET existente de Easy AppImage Manager. Se incluye un gestor Lite nuevo e independiente, que no pretende ser una copia del anterior. Si detecta un gestor AppImage conocido, no instala el sustituto.

### Instalación

1. Haz una copia del save y cierra otros gestores de paquetes.
2. Si tienes la versión 1.0 instalada, desinstala **solo la suite 1.0** desde PPM para evitar registros de paquetes solapados. Las utilidades son independientes.
3. Instala `pp4mnk-os-utility-suite-2.0.pet`.
4. Entra por el menú Sistema o ejecuta `pp4mnk-os-utility-suite`.
5. En Instalador offline pulsa **Instalar las que faltan**. Si quieres incluir también los paquetes con integración de configuración/inicio, marca **Incluir opcionales**. Confirma la lista y los diálogos de PPM. También puedes instalar cada paquete individualmente.

Comprueba SHA-256 y MD5, los registros nativos, ejecutables reconocidos y todos los archivos no directorio del contenido de cada PET, y omite programas existentes o archivos en conflicto (también enlaces rotos). Copia el PET a una carpeta temporal antes de invocar petget. Instala un paquete cada vez y verifica después el registro y sus lanzadores; muestra resultados parciales o fallidos cuando corresponda. Las comprobaciones cubren archivos inspeccionados y efectos conocidos de los scripts de instalación, pero los instaladores externos tienen su propio comportamiento. Thunar modifica acciones contextuales; SSD Care y Mouse Control añaden entradas de inicio; Storage Pool Manager puede añadir integración de arranque; FSM instala un enlace de compatibilidad y ScreenControl crea un lanzador. Para instalarlos se exige incluir opcionales o confirmar por separado. La suite no ejecuta automáticamente las funciones de mantenimiento.

### Dependencias de sistema y herramientas externas

Base requerida: TrixiePup64 x86-64, root para PPM, Python 3, PyGObject y GTK3 introspection. Las dependencias del sistema (YAD, GTKdialog, smartmontools, squashfs-tools, xinput, xbindkeys, xdotool, mergerfs, FUSE para ciertas AppImages, etc.) no se incluyen. Se indican los comandos ausentes conocidos y se bloquea la instalación afectada hasta resolverlos con el gestor nativo. La lista no es exhaustiva. Las herramientas de la distribución (PPM, SFS Load, Thunar, ConnMan y configuración de inicio XFCE) deben proceder de Puppy. No se fuerza ninguna actualización APT/dpkg. No se redistribuye nicOS, cuyo PET aportado no contiene una licencia explícita de redistribución; se detecta si está instalado, y el usuario puede instalar su copia original por separado.

```sh
pp4mnk-os-utility-suite --lang es
pp4mnk-os-utility-suite --diagnose --lang es
pp4mnk-os-utility-suite --list-bundles
```

System Health conserva el diagnóstico de solo lectura y exportación de informes: RAM, swap, capacidad de sistemas de archivos, persistencia Puppy reconocida, rutas, ConnMan, capacidad discard, herramienta SMART y auditoría dpkg. No afirma acceso a Internet, salud SMART, privacidad ni ejecución de TRIM. Revisa los informes antes de compartirlos.

### Código fuente, pruebas y distribución

El ZIP contiene el código de la suite y del gestor AppImage Lite, generador del manifiesto, los PET internos (SmartUninstaller se reempaquetó únicamente para añadir pet.specs), pruebas y compilación:

```sh
/usr/bin/python3 build_appimage_pet.py
/usr/bin/python3 generate_manifest.py
/usr/bin/python3 -m unittest discover -s tests -v
/usr/bin/python3 build_pet.py pp4mnk-os-utility-suite-2.0.pet
```

Los PET internos se han comprobado estructuralmente: nombre raíz, MD5, SHA-256 y ausencia de solapamiento entre rutas. La instalación real, las aplicaciones y las ventanas aún necesitan una prueba en TRIXIE64_XFCE_FUSILLI. Prueba primero en un save desechable antes de integrar la suite en una ISO. Desinstalar la suite elimina solo el centro de control y los PET internos; los paquetes instalados por separado siguen registrados en PPM.

**Developed by PP4MNK. Teacher by profession. Developer by passion. Open source by conviction.**

Código de la suite y AppImage Manager Lite: GPL-3.0-or-later. Cada aplicación incluida conserva su licencia y autoría original. Inspiración conceptual: nicOS-Utility-Suite © 2020 nic007, sin redistribución de sus archivos. Conserva los créditos y reúne el código fuente correspondiente y avisos de licencia de cada componente al publicar (en particular los binarios). Para usos comerciales contacta con PP4MNK para explorar una colaboración, sin limitar las libertades de la GPL.
