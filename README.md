<div align="center">

# PP4MNK OS Utility Suite 2.0

### Offline Edition · System Control Center

**Maintain. Optimize. Protect. Customize.**

One lightweight control center. Fourteen embedded PET installers. No unnecessary duplication.

Un centro de control ligero. Catorce instaladores PET incorporados. Sin duplicaciones innecesarias.

**TRIXIE64_XFCE_FUSILLI · Puppy Linux · x86-64 · Python 3 · GTK3**

[English](#english) · [Español](#español)

</div>

---

## English

### Overview

**PP4MNK OS Utility Suite 2.0 — Offline Edition** is a modular system management and maintenance center designed primarily for **TRIXIE64_XFCE_FUSILLI**, a Puppy Linux environment based on TrixiePup64 and tailored to the XFCE/Fusilli desktop.

Linux users often rely on a collection of separate utilities to mount disks, manage software, maintain SSDs, back up persistent storage, customize their desktop and create distributable operating system images. The Suite brings these tools into a common bilingual interface while keeping them independently installable and maintainable.

The first version was mainly a launcher and diagnostic center. Version 2.0 introduces a more powerful concept: an integrated offline software installer containing **14 genuine PET packages**, covering 15 utilities including the separate ISO/SFS privacy audit.

Instead of asking users to search online for each supported application, the Suite detects known existing installations, identifies missing utilities and makes the embedded installers available in one place. Installed versions are preserved rather than upgraded or overwritten automatically.

### Highlights

- Bilingual English/Spanish GTK3 interface, with language selection without restarting.
- Integrated offline installer and a searchable catalog of maintenance, backup, storage and desktop utilities.
- **14 PET installers** stored inside the main PET, occupying approximately 510 KB in total (main compressed package).
- Individual installation or installation of missing eligible packages in a single workflow.
- Optional inclusion of packages that integrate with startup or desktop configuration.
- Native Puppy Package Manager integration through `petget`, not a custom package manager that bypasses Puppy.
- Detection of existing desktop launchers, known executables and Puppy package registrations.
- SHA-256 and PET MD5 integrity checks before installation.
- File conflict detection, including dangling symbolic links.
- Sequential installation with native confirmation dialogs and post-installation detection.
- System Health: read-only local diagnostics, text report export and clipboard support.
- Command-line diagnostics and listing of embedded package status.
- Lightweight design without background services started by the Suite itself.
- Separate source code, reproducible build scripts, manifest and automated tests.

### What's new in version 2.0?

| Feature | Version 1.0 | Version 2.0 |
|---|---|---|
| Bilingual interface | Yes | Yes |
| System diagnostics and reports | Yes | Yes |
| Detect existing applications | Yes | Yes |
| Embedded application installers | No | 14 PET packages |
| Install missing applications | No | Integrated offline workflow |
| Native package registration | External | Installation delegated to Puppy PPM |
| Verify installer integrity | Not applicable | SHA-256 and PET MD5 |
| Protect existing package files | Launcher only | Detection, skip and conflict checks |
| Optional startup integrations | Launcher only | Explicit inclusion or individual confirmation |
| Command-line package inventory | No | `--list-bundles` |

### Applications included in the offline edition

The following installers are physically included in the main PET. They are **not downloaded at runtime**.

| Application | Version | Purpose | Optional integration |
|---|---|---|---|
| PP4MNK Smart Remaster | 1.4 | Create customized Puppy Linux ISO images | No |
| PP4MNK Remaster Cleaner + Privacy Audit | 3.0 | Prepare remaster staging copies and inspect ISO/SFS privacy | No |
| PP4MNK FastMount Turbo | 1.1 | Mount partitions and open them in the file manager | No |
| PP4MNK SSD Care | 1.2 | SSD maintenance, TRIM and SMART-related tools | Startup maintenance |
| PP4MNK SmartUninstaller | 3.2 | Inspect and remove installed software | No |
| PP4MNK AppStarter | 5.8 | Launch frequently used applications | No |
| PP4MNK Conky Manager | 1.1 | Configure the desktop system monitor | No |
| PP4MNK Mouse Control | 1.0 | Configure X11 mouse buttons | Startup integration |
| PP4MNK Thunar Extended Menu | 1.0 | Configure useful context-menu actions | Thunar configuration |
| PP4MNK Fusilli Settings Manager (fsm2) | 2.0 | Configure Fusilli desktop effects | Compatibility link |
| PP4MNK ScreenControl Persistent | 1.0 | Adjust screen brightness and colour temperature | Legacy launcher integration |
| PP4MNK Storage Pool Manager | 1.0 | Combine folders from mounted partitions using mergerfs | Startup integration |
| PP4MNK Puppy Rescue | 2.0 | Puppy save backups and boot rescue | No |
| PP4MNK AppImage Manager Lite | 1.0 | Import, run and remove trusted portable AppImages | No |

**ScreenControl Persistent** was originally packaged for F96CE; it needs X11/YAD and must be tested carefully on TrixiePup64. The Suite does not claim that every optional application's runtime compatibility is already verified.

**AppImage Manager Lite** is a newly written, basic fallback. It is not the previous Easy AppImage Manager. If a recognized AppImage manager is already installed, its fallback installer is skipped. Imported AppImages should come only from trusted sources; their FUSE and other runtime requirements remain separate.

SmartUninstaller 3.2 was repackaged to add the missing `pet.specs` metadata. Its application files were retained unchanged.

### Other utilities detected, but not embedded

If already installed, the Suite can launch Puppy Package Manager, the native SFS loader, Thunar, ConnMan network configuration and XFCE startup/session settings. They remain supplied by the distribution and are not duplicate copies inside the Suite.

An optional legacy category also recognizes independent installations of nicOS MakeSave, Save2SFS, Savefolder2Savefile, SFS Editor (Loaded), Package Extractor, Classic Remaster and Alternative Remaster.

The supplied nicOS archive includes copyright notices but no explicit redistribution license was identified. Therefore, its code, PET, documents and artwork are **not distributed in this release**. Users can use an independently obtained original installation. Credit for the conceptual inspiration belongs to nic007.

### Requirements and compatibility

| Component | Requirement |
|---|---|
| Operating system | TRIXIE64_XFCE_FUSILLI / TrixiePup64 |
| CPU architecture | x86-64 (amd64) |
| Graphical runtime | Python 3, PyGObject, GTK3 introspection |
| Display | XFCE/X11 environment recommended; individual tools may need X11 |
| Package installation | Native Puppy `petget` and root privileges |
| Puppy persistence | A working savefile/savefolder where appropriate; save the session if required |

On Debian-based Puppy distributions, the graphical prerequisites normally correspond to `python3`, `python3-gi` and `gir1.2-gtk-3.0`.

The application PETs are included offline, **not an entire operating system or dependency repository**. Tools may require dependencies such as YAD, GTKdialog, smartmontools, squashfs-tools, genisoimage, rsync, xinput, xbindkeys, xdotool, Conky, mergerfs or AppImage FUSE support. The installer reports known missing command dependencies and blocks the relevant installation until resolved using the native package manager. Checks are not exhaustive.

Installation is deliberately restricted to recognized x86-64 TrixiePup64 environments with root privileges. Other Puppies and Debian-based distributions may be useful for source-level experimentation or text diagnostics, but are not supported installation targets in this release. No automatic APT/dpkg upgrades, repository changes or forced dependency downloads are performed.

### Installation

1. Download `pp4mnk-os-utility-suite-2.0.pet` from the project's published release assets, once available.
2. Back up your Puppy savefile/savefolder. Close other package managers.
3. If upgrading from version 1.0, uninstall **the Suite 1.0 package only** in Puppy Package Manager. Existing independently installed utilities remain installed.
4. Double-click the 2.0 PET in your file manager and confirm installation in Puppy Package Manager.
5. Find **PP4MNK OS Utility Suite** in the System/Utility menu. Alternatively, open a terminal:

```bash
pp4mnk-os-utility-suite
```

Choose English explicitly:

```bash
pp4mnk-os-utility-suite --lang en
```

Installing the main PET installs the control center and its bundled installers. It does not silently install all fourteen applications at once.

### Using the offline installer

1. Open **Offline Installer**.
2. Review the installed and available packages.
3. Press **Install missing** to install eligible missing non-optional packages, or select an individual application.
4. Select **Include optional** to also include the packages that integrate with startup or desktop configuration.
5. Review the proposed list and confirm the native Puppy installation dialogs.
6. Wait for the installation and post-install checks. Open the appropriate tool from its category once recognized.

If an application is already detected by its launcher or package registration, it is retained, even if the embedded PET is newer. If an inspected destination file exists, the installation is blocked instead of replacing that file; this includes broken symbolic links. Resolve conflicts through the appropriate package manager or by reviewing the existing installation, rather than deleting files blindly.

If a dependency is missing, install the reported prerequisite with the native package manager and retry. The Suite does not provide an offline copy of every system library or utility.

### Safety and how installation works

The installer uses the embedded manifest to identify each PET, its expected SHA-256, native package identifier, associated launcher keys, known dependencies and payload/known hook paths. It performs the following process:

1. Verify the supported Puppy target and root privileges.
2. Prevent concurrent installation from two Suite instances using a lock.
3. Recheck existing package registrations and recognized launchers.
4. Check for conflicting destination paths and known missing commands.
5. Verify the SHA-256 and PET MD5 integrity.
6. Copy the original bundled installer to a temporary directory.
7. Invoke the native `petget` command for that package, preserving normal Puppy dialogs.
8. Check the package registration and expected launchers; report verified, partial, skipped, blocked or failed results as appropriate.

The original embedded PET is preserved if Puppy moves or deletes the temporary installer. Packages remain independent in Puppy Package Manager. Integrity hashes help detect altered files, but are not a digital signature or proof of authenticity.

The Suite's safeguards cover the inspected payload and known hook paths. External applications and their installer scripts retain their own behavior. Optional packages can modify startup entries, Thunar actions, compatibility links or desktop launchers, and must be selected explicitly. The control center does not automatically execute remastering, TRIM, mounting, removal, rescue or other maintenance operations. These actions belong to their respective applications.

**Back up your persistence layer before testing installation or performing potentially destructive maintenance.**

### System Health

System Health provides a read-only overview:

| Diagnostic | What it reports |
|---|---|
| Operating system | Distribution name, kernel, architecture and desktop |
| Persistence | PUPMODE, recognized mounted persistence layer and save-host partition |
| Memory | MemAvailable, total RAM and free/total swap |
| Storage | Capacity of root filesystem and shared-memory filesystem; recognized save-layer capacity |
| Connectivity | Local default route and ConnMan state when available |
| Disk capabilities | Disk rotation/discard capability and SMART utility availability |
| Packaging | Output status of `dpkg --audit` when available |

Missing interfaces or unavailable measurements are reported as N/A where appropriate. In PUPMODE 13 the RAM writable layer is not treated as the savefile. Filesystem capacity is not the same as the size of an individual savefolder.

The report does not prove Internet connectivity, successful TRIM execution, SMART health, package integrity or privacy safety. The privacy audit application is separate. Review an exported report before sharing it publicly.

### Command-line usage

```bash
# Version
pp4mnk-os-utility-suite --version

# Graphical interface
pp4mnk-os-utility-suite --lang en

# Read-only report, without starting GTK
pp4mnk-os-utility-suite --diagnose --lang en

# List embedded installers and detected status
pp4mnk-os-utility-suite --list-bundles

# Export the text report to a file
pp4mnk-os-utility-suite --diagnose --lang en > PP4MNK-System-Report.txt
```

The list command is observational; it does not install anything.

### Source tree and rebuilding

The source archive includes the Suite's Python code, the original AppImage Manager Lite implementation, manifests, the embedded PET binaries, packaging scripts and tests.

```text
PP4MNK-OS-Utility-Suite-2.0/
├── pp4mnk_suite/
│   ├── __init__.py
│   ├── __main__.py
│   ├── catalog.py
│   ├── diagnostics.py
│   ├── gui.py
│   └── installer.py
├── bundles/
│   ├── manifest.json
│   └── fourteen PET packages
├── extras/
│   └── appimage-manager.py
├── packaging/
├── tests/
├── build_appimage_pet.py
├── generate_manifest.py
├── build_pet.py
├── COPYING
├── NOTICE
└── README.md
```

From the extracted source directory:

```bash
/usr/bin/python3 build_appimage_pet.py
/usr/bin/python3 generate_manifest.py
/usr/bin/python3 -m unittest discover -s tests -v
/usr/bin/python3 build_pet.py pp4mnk-os-utility-suite-2.0.pet
```

See the manifest for the exact internal package names, checksums and inspected paths. The source archive includes embedded binaries; it is not a replacement for the individual upstream projects' own corresponding source distributions.

### Validation status

| Test | Result |
|---|---|
| Automated Python tests | 23/23 passed |
| Embedded PET checks | 14/14 passed |
| Outer PET archive, root name and metadata | Passed |
| SHA-256 and MD5 consistency | Passed |
| Package mapping and existing-file protection | Passed |
| Non-target installation rejection | Passed |
| Python and shell syntax | Passed |
| GTK3 import and CSS parsing | Passed |
| CLI diagnosis and bundle listing on Debian 13 | Passed |
| Real Puppy PET installation and graphical interaction | Pending on target system |

Testing was performed in a Debian 13 Trixie environment without a graphical session. The actual installation sequence, individual tool compatibility and GTK interaction still need to be verified on TRIXIE64_XFCE_FUSILLI.

**Published package SHA-256:**

```text
ad3febbe6caf1e55ed1bfdc141ff95c6c144bb0ba2695b526b6af0567b56fe37
```

Use a spare or disposable save before integrating this release into a publicly distributed ISO. This is a technical release awaiting target-system validation, not a guarantee of compatibility for every Puppy derivative.

### Troubleshooting and removal

- **Application does not appear:** try starting the terminal command directly. Check that Python, PyGObject and GTK3 are installed.
- **Installer is blocked:** check the missing dependency or file conflict shown by the Suite. Do not remove system files simply to bypass the check.
- **Already installed but missing launcher:** verify its real executable or desktop entry and report the path for catalog refinement.
- **Native installer fails or is cancelled:** review Puppy Package Manager's dialogs and package registration; retry only after resolving the cause.
- **Need to remove the Suite:** uninstall only its PET from Puppy Package Manager. Separately installed utility packages remain installed and can be individually removed through PPM.

When reporting an issue, include the Suite version, Puppy base, kernel, PUPMODE, package name, error message and a reviewed diagnostic report. Do not include passwords, private data or unredacted personal configuration.

### Author, acknowledgements and license

**Developed by PP4MNK (Ibáñez Hinojosa).**

Teacher by profession. Developer by passion. Open source by conviction.

The Suite's original code and AppImage Manager Lite are licensed under **GNU GPL-3.0-or-later**. Every embedded application retains its own applicable licenses, author notices and attribution. Before public redistribution, include or provide the corresponding source and license notices required for each embedded component, particularly compiled packages.

Special acknowledgement to **nic007**, author of nicOS-Utility-Suite (© 2020), for the conceptual inspiration; no nicOS package files are redistributed. AppStarter also retains the original notices for puppymartin (© 2010) and Trapster. Thanks to Barry Kauler, Puppy Linux contributors, Woof-CE, Debian, XFCE and the broader free-software community for the ecosystem on which these tools rely.

Please acknowledge PP4MNK in derivative works and clearly indicate your modifications. For commercial collaboration, integration or support, please contact PP4MNK via the project or GitHub profile. This is a request for collaboration, not an additional condition that restricts GPL-granted freedoms.

---

## Español

### Presentación

**PP4MNK OS Utility Suite 2.0 — Offline Edition** es un centro modular de gestión y mantenimiento del sistema, diseñado especialmente para **TRIXIE64_XFCE_FUSILLI**, un entorno Puppy Linux basado en TrixiePup64 y adaptado al escritorio XFCE/Fusilli.

Los usuarios de Linux suelen utilizar numerosas herramientas independientes para montar discos, administrar programas, mantener las unidades SSD, proteger el guardado persistente, personalizar el escritorio o generar imágenes de su sistema. La suite reúne estas utilidades en una interfaz bilingüe común, sin eliminar su independencia como aplicaciones y paquetes.

La primera versión era principalmente un lanzador y centro de diagnóstico. La versión 2.0 incorpora un concepto más ambicioso: un instalador offline integrado que contiene **14 paquetes PET reales**, correspondientes a 15 utilidades, incluida la auditoría ISO/SFS independiente.

En lugar de obligar al usuario a buscar cada aplicación en Internet, el centro detecta las instalaciones conocidas existentes, identifica las herramientas ausentes y ofrece sus instaladores desde una misma ventana. Las versiones ya instaladas se conservan; no se actualizan ni sobrescriben automáticamente.

### Características principales

- Interfaz GTK3 bilingüe inglés/español, con cambio de idioma sin reiniciar.
- Instalador offline integrado y catálogo con buscador de utilidades del sistema, copias, almacenamiento y escritorio.
- **14 instaladores PET** incorporados al PET principal, cuyo tamaño comprimido ronda los 510 KB.
- Instalación individual o de varias aplicaciones ausentes aptas desde un único flujo.
- Inclusión opcional de paquetes con efectos en el inicio o la configuración del escritorio.
- Integración con Puppy Package Manager mediante `petget`, sin saltarse su gestión nativa.
- Detección de lanzadores desktop, ejecutables conocidos y registros de Puppy.
- Comprobación de integridad SHA-256 y MD5 antes de instalar.
- Detección de archivos en conflicto, incluidos enlaces simbólicos rotos.
- Instalación secuencial con confirmaciones nativas y verificación posterior.
- System Health: diagnóstico local de solo lectura y exportación de informes al portapapeles o a un archivo.
- Diagnóstico y consulta del estado de los instaladores desde la terminal.
- Diseño ligero, sin servicios residentes iniciados por la suite.
- Código fuente, scripts de construcción reproducibles, manifiesto y pruebas automatizadas.

### Novedades respecto a la versión 1.0

| Característica | Versión 1.0 | Versión 2.0 |
|---|---|---|
| Interfaz bilingüe | Sí | Sí |
| Diagnóstico e informes | Sí | Sí |
| Detección de aplicaciones existentes | Sí | Sí |
| Instaladores internos | No | 14 paquetes PET |
| Instalación de herramientas ausentes | No | Flujo offline integrado |
| Registro nativo de aplicaciones | Externo | Instalación delegada a PPM |
| Verificación de integridad | No aplicable | SHA-256 y MD5 |
| Protección de programas existentes | Solo lanzador | Detección, omisión y conflictos |
| Integración opcional de inicio | Solo lanzador | Inclusión o confirmación expresa |
| Inventario desde la terminal | No | `--list-bundles` |

### Aplicaciones incluidas en la edición offline

Estos instaladores están físicamente dentro del PET principal. **No se descargan en el momento de utilizarlos.**

| Aplicación | Versión | Funcionalidad | Integración opcional |
|---|---|---|---|
| PP4MNK Smart Remaster | 1.4 | Crear imágenes ISO personalizadas de Puppy | No |
| PP4MNK Remaster Cleaner + Privacy Audit | 3.0 | Preparar copias de remaster y auditar privacidad ISO/SFS | No |
| PP4MNK FastMount Turbo | 1.1 | Montar particiones y abrirlas en el gestor de archivos | No |
| PP4MNK SSD Care | 1.2 | Mantenimiento SSD, TRIM y utilidades SMART | Mantenimiento al inicio |
| PP4MNK SmartUninstaller | 3.2 | Consultar y desinstalar programas | No |
| PP4MNK AppStarter | 5.8 | Acceder a aplicaciones favoritas | No |
| PP4MNK Conky Manager | 1.1 | Configurar el monitor del escritorio | No |
| PP4MNK Mouse Control | 1.0 | Configurar botones del ratón en X11 | Integración de inicio |
| PP4MNK Thunar Extended Menu | 1.0 | Configurar opciones útiles del menú contextual | Configuración de Thunar |
| PP4MNK Fusilli Settings Manager (fsm2) | 2.0 | Configurar efectos gráficos de Fusilli | Enlace de compatibilidad |
| PP4MNK ScreenControl Persistent | 1.0 | Ajustar brillo y temperatura de color | Integración de lanzador antiguo |
| PP4MNK Storage Pool Manager | 1.0 | Unificar carpetas de particiones montadas mediante mergerfs | Integración de inicio |
| PP4MNK Puppy Rescue | 2.0 | Copias del guardado de Puppy y rescate del arranque | No |
| PP4MNK AppImage Manager Lite | 1.0 | Importar, ejecutar y eliminar AppImages de confianza | No |

**ScreenControl Persistent** se empaquetó originalmente para F96CE; necesita X11/YAD y debe probarse con especial cuidado en TrixiePup64. No se afirma que todas las aplicaciones opcionales hayan superado ya una prueba real de funcionamiento.

**AppImage Manager Lite** es un nuevo gestor básico, desarrollado como alternativa independiente. No es el anterior Easy AppImage Manager. Si se detecta un gestor AppImage reconocido, se omite su instalación. Solo deben importarse AppImages de confianza; sus requisitos FUSE y otras dependencias son independientes.

SmartUninstaller 3.2 se ha reempaquetado para añadir los metadatos `pet.specs` que faltaban. Se han conservado sin cambios los archivos de la aplicación.

### Otras herramientas detectadas, pero no incluidas

Si están instalados, el centro también permite acceder a Puppy Package Manager, cargador nativo SFS, Thunar, configuración de red ConnMan y configuración de sesión e inicio XFCE. Son componentes suministrados por la distribución y no se duplican dentro de la suite.

La categoría opcional de herramientas históricas reconoce instalaciones independientes de nicOS MakeSave, Save2SFS, Savefolder2Savefile, SFS Editor (Loaded), Package Extractor, Classic Remaster y Alternative Remaster.

El archivo nicOS examinado incluye avisos de copyright, pero no se identificó un permiso explícito de redistribución. Por ello, su código, PET, documentación e imágenes **no se distribuyen en esta versión**. Se pueden utilizar instalaciones originales obtenidas por separado. El reconocimiento por la inspiración conceptual corresponde a nic007.

### Requisitos y compatibilidad

| Componente | Requisito |
|---|---|
| Sistema operativo | TRIXIE64_XFCE_FUSILLI / TrixiePup64 |
| Arquitectura | x86-64 (amd64) |
| Entorno gráfico | Python 3, PyGObject e introspección GTK3 |
| Pantalla | XFCE/X11 recomendado; algunas utilidades necesitan X11 |
| Instalación de paquetes | `petget` nativo de Puppy y permisos root |
| Persistencia de Puppy | Savefile/savefolder operativo cuando corresponda; guardar sesión si es necesario |

En Puppy basado en Debian, los requisitos del entorno gráfico corresponden habitualmente a `python3`, `python3-gi` y `gir1.2-gtk-3.0`.

Se incluyen los PET de las aplicaciones, **no un sistema operativo completo ni un repositorio offline de dependencias**. Según la herramienta, pueden hacer falta YAD, GTKdialog, smartmontools, squashfs-tools, genisoimage, rsync, xinput, xbindkeys, xdotool, Conky, mergerfs o compatibilidad FUSE para algunas AppImages. El instalador identifica los comandos requeridos conocidos que faltan y bloquea la instalación afectada hasta resolverlos con el gestor nativo. Las comprobaciones no son exhaustivas.

La instalación está limitada intencionadamente a entornos reconocidos TrixiePup64 de 64 bits con permisos root. Otros Puppy o sistemas derivados de Debian pueden servir para experimentar con el código o ejecutar diagnósticos de texto, pero no son objetivos de instalación soportados en esta versión. No se fuerzan actualizaciones APT/dpkg, cambios de repositorio ni descargas automáticas de dependencias.

### Instalación

1. Descarga `pp4mnk-os-utility-suite-2.0.pet` desde los archivos publicados de la versión del proyecto, cuando estén disponibles.
2. Haz una copia de tu savefile/savefolder y cierra otros gestores de paquetes.
3. Si tienes instalada la versión 1.0, desinstala **únicamente el paquete de la suite 1.0** desde Puppy Package Manager. Las utilidades instaladas independientemente permanecen en el sistema.
4. Haz doble clic sobre el PET de la versión 2.0 y confirma su instalación.
5. Busca **PP4MNK OS Utility Suite** en el menú Sistema/Utilidades. También puedes ejecutarla desde la terminal:

```bash
pp4mnk-os-utility-suite
```

Para iniciar expresamente en español:

```bash
pp4mnk-os-utility-suite --lang es
```

Instalar el PET principal incorpora el centro de control y los instaladores internos. No instala silenciosamente las catorce aplicaciones a la vez.

### Cómo utilizar el instalador offline

1. Abre **Instalador offline**.
2. Examina los paquetes instalados y disponibles.
3. Pulsa **Instalar las que faltan** para instalar los paquetes no opcionales aptos que falten, o elige una aplicación individual.
4. Marca **Incluir opcionales** si deseas incorporar también los paquetes que integran ajustes de inicio o configuración del escritorio.
5. Revisa la lista propuesta y confirma los diálogos nativos de Puppy.
6. Espera al fin de las operaciones y las comprobaciones posteriores. Una vez reconocida, accede a cada utilidad desde su categoría.

Si una aplicación ya se detecta por sus lanzadores o registros, se conserva aunque el PET incorporado sea más reciente. Si existe un archivo de destino inspeccionado, la instalación se bloquea, incluidos los enlaces simbólicos rotos. Resuelve los conflictos con el gestor de paquetes o revisando la instalación previa; no elimines archivos a ciegas.

Si falta una dependencia, instala el requisito indicado mediante el gestor nativo y vuelve a intentarlo. El centro no ofrece una copia offline de todas las bibliotecas y utilidades del sistema.

### Seguridad y funcionamiento interno

El instalador utiliza el manifiesto de paquetes para identificar cada PET, su SHA-256 esperado, el identificador de registro, las herramientas asociadas, dependencias conocidas y rutas de contenido y acciones conocidas de instalación. El procedimiento es:

1. Comprobar la compatibilidad del entorno Puppy y los permisos root.
2. Impedir instalaciones simultáneas desde dos instancias de la suite con un bloqueo.
3. Volver a comprobar registros de paquetes y lanzadores reconocidos.
4. Examinar archivos de destino en conflicto y comandos conocidos que falten.
5. Verificar SHA-256 y MD5 del PET.
6. Copiar el instalador a un directorio temporal.
7. Invocar `petget` para ese paquete, conservando los diálogos habituales de Puppy.
8. Verificar el registro y los lanzadores esperados, comunicando resultado verificado, parcial, omitido, bloqueado o fallido según corresponda.

El PET incorporado original se conserva aunque Puppy mueva o elimine el instalador temporal. Los paquetes instalados se mantienen independientes en Puppy Package Manager. Las sumas de integridad permiten detectar cambios en los bytes, pero no equivalen a una firma digital ni garantizan autenticidad.

Las protecciones cubren el contenido inspeccionado y los efectos conocidos de los scripts de instalación. Las aplicaciones y sus instaladores externos conservan su propio comportamiento. Algunos paquetes opcionales configuran entradas de inicio, acciones de Thunar, enlaces de compatibilidad o lanzadores del escritorio y requieren inclusión explícita. La suite no ejecuta automáticamente remasterización, TRIM, montaje, desinstalación, rescate ni otras operaciones de mantenimiento; se realizan desde las correspondientes herramientas.

**Realiza una copia de tu capa de persistencia antes de probar la instalación o llevar a cabo operaciones de mantenimiento potencialmente destructivas.**

### System Health — Estado del sistema

El centro conserva el diagnóstico de solo lectura:

| Diagnóstico | Información proporcionada |
|---|---|
| Sistema operativo | Distribución, kernel, arquitectura y escritorio |
| Persistencia | PUPMODE, capa de guardado montada reconocida y partición que alberga el save |
| Memoria | MemAvailable, RAM total y swap libre/total |
| Almacenamiento | Capacidad del sistema raíz, memoria compartida y capa de persistencia reconocida |
| Conectividad | Ruta local por defecto y estado ConnMan cuando está disponible |
| Discos | Rotación/capacidad discard y disponibilidad de la herramienta SMART |
| Paquetes | Estado de salida de `dpkg --audit` cuando está disponible |

Las interfaces ausentes o las mediciones no disponibles se indican como N/A cuando corresponde. En PUPMODE 13 no se interpreta la capa de escritura RAM como el archivo de guardado. La capacidad del sistema de archivos tampoco equivale al tamaño de una carpeta savefolder concreta.

El informe no garantiza conexión a Internet, ejecución satisfactoria de TRIM, salud SMART, integridad total de paquetes ni privacidad. La auditoría de privacidad es una herramienta independiente. Revisa los informes antes de compartirlos públicamente.

### Uso desde la terminal

```bash
# Consultar versión
pp4mnk-os-utility-suite --version

# Interfaz gráfica en español
pp4mnk-os-utility-suite --lang es

# Diagnóstico en modo texto, sin iniciar GTK
pp4mnk-os-utility-suite --diagnose --lang es

# Listado de instaladores internos y estado detectado
pp4mnk-os-utility-suite --list-bundles

# Exportar informe de texto a un archivo
pp4mnk-os-utility-suite --diagnose --lang es > PP4MNK-Informe-Sistema.txt
```

El listado de paquetes es informativo: no instala nada.

### Estructura del código fuente y reconstrucción

El archivo de código contiene Python, el nuevo gestor AppImage Manager Lite, el manifiesto, los PET internos, los scripts de empaquetado y las pruebas.

```text
PP4MNK-OS-Utility-Suite-2.0/
├── pp4mnk_suite/
│   ├── __init__.py
│   ├── __main__.py
│   ├── catalog.py
│   ├── diagnostics.py
│   ├── gui.py
│   └── installer.py
├── bundles/
│   ├── manifest.json
│   └── catorce paquetes PET
├── extras/
│   └── appimage-manager.py
├── packaging/
├── tests/
├── build_appimage_pet.py
├── generate_manifest.py
├── build_pet.py
├── COPYING
├── NOTICE
└── README.md
```

Desde la carpeta del código fuente extraído:

```bash
/usr/bin/python3 build_appimage_pet.py
/usr/bin/python3 generate_manifest.py
/usr/bin/python3 -m unittest discover -s tests -v
/usr/bin/python3 build_pet.py pp4mnk-os-utility-suite-2.0.pet
```

El manifiesto contiene los nombres internos exactos, sumas de comprobación y rutas inspeccionadas. El ZIP de la suite contiene instaladores binarios; no sustituye al código fuente correspondiente de cada proyecto independiente.

### Estado de la validación

| Prueba | Resultado |
|---|---|
| Pruebas automatizadas Python | 23/23 superadas |
| Integridad de los PET internos | 14/14 superadas |
| Contenido, estructura y nombre raíz del PET principal | Correcto |
| Consistencia SHA-256 y MD5 | Correcta |
| Mapeo de paquetes y protección de archivos previos | Correctos |
| Rechazo de instalación en entorno no admitido | Correcto |
| Sintaxis Python y shell | Correcta |
| Importación GTK3 y análisis CSS | Correctos |
| Diagnóstico CLI y listado offline en Debian 13 | Correctos |
| Instalación real e interacción GTK en Puppy | Pendiente en el sistema objetivo |

Las pruebas se realizaron en Debian 13 Trixie, sin sesión gráfica. La secuencia de instalación real, las aplicaciones individuales y la interacción GTK necesitan todavía validación en TRIXIE64_XFCE_FUSILLI.

**SHA-256 del PET de la versión 2.0:**

```text
ad3febbe6caf1e55ed1bfdc141ff95c6c144bb0ba2695b526b6af0567b56fe37
```

Se recomienda probar en un save desechable antes de integrar la versión en una ISO destinada a distribución pública. Es una versión técnica pendiente de comprobación en el sistema objetivo, no una garantía de compatibilidad con todos los derivados de Puppy.

### Solución de incidencias y desinstalación

- **No aparece en el menú:** prueba el comando desde la terminal y comprueba Python, PyGObject y GTK3.
- **Instalación bloqueada:** revisa la dependencia o conflicto de archivos indicado. No elimines archivos del sistema únicamente para evitar la comprobación.
- **Aplicación instalada, pero no detectada:** verifica la ruta de su ejecutable o lanzador desktop y comunícala para mejorar el catálogo.
- **Fallo o cancelación de PPM:** revisa los diálogos del instalador y el registro de paquetes; vuelve a intentarlo tras resolver la causa.
- **Desinstalar la suite:** elimina su PET mediante Puppy Package Manager. Los programas instalados por separado permanecen en el sistema y se pueden desinstalar individualmente mediante PPM.

Al comunicar incidencias, indica la versión de la suite, base Puppy, kernel, PUPMODE, paquete afectado, mensaje de error y un informe técnico previamente revisado. No incluyas contraseñas, datos privados ni configuraciones personales sin revisar.

### Autoría, agradecimientos y licencia

**Developed by PP4MNK — Ibáñez Hinojosa.**

Profesor por profesión. Desarrollador por pasión. Código abierto por convicción.

El código original del centro y AppImage Manager Lite se distribuyen bajo **GNU GPL-3.0-or-later**. Cada aplicación incorporada conserva su licencia aplicable, los créditos y los avisos de autoría. Antes de redistribuir públicamente, incluye o proporciona el código fuente correspondiente y los avisos de licencia exigidos para cada componente, especialmente los paquetes compilados.

Reconocimiento especial a **nic007**, autor de nicOS-Utility-Suite (© 2020), por la inspiración conceptual; no se redistribuyen archivos de nicOS. AppStarter mantiene también los avisos originales de puppymartin (© 2010) y Trapster. Agradecimiento a Barry Kauler, los colaboradores de Puppy Linux, Woof-CE, Debian, XFCE y la comunidad de software libre.

Se solicita mantener el reconocimiento de autoría de PP4MNK en trabajos derivados e identificar las modificaciones efectuadas. Para colaboraciones, integraciones o soporte comercial, contacta con PP4MNK a través del proyecto o su perfil de GitHub. Esta petición de contacto no constituye una restricción adicional de los derechos concedidos por la GPL.

---

<div align="center">

**PP4MNK OS Utility Suite 2.0 — Offline Edition**

**Teacher by profession. Developer by passion. Open source by conviction.**

[English](#english) · [Español](#español)

</div>
