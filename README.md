<div align="center">

# 🖥️ LittleShortcut

**Suite ligera y nativa para Windows diseñada para gestionar, personalizar y reparar los iconos y accesos directos del sistema.**


![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)
![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Open Source](https://img.shields.io/badge/Open%20Source-MIT-green?style=flat-square)
![Version](https://img.shields.io/badge/Versi%C3%B3n-1.6.5-red?style=flat-square)

<p align="center">
  <a href="https://square-union-8bc2.littleldemon420.workers.dev/" target="_blank">
    <img src="https://raw.githubusercontent.com/LittleDemon420/LittleDemon420/main/assets/little-suite-btn.svg" alt="Visitar Little Suite - Web Oficial" width="460" />
  </a>
</p>

</div>

---

## 📸 Capturas de pantalla

| Vista Principal y Overlays | Mantenimiento y Auto-reparación | Ajustes e Información del Entorno |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/2a270620-f55d-4906-8b0a-009f6362c8ce" width="260" alt="Vista Principal y Overlays" /> | <img src="https://github.com/user-attachments/assets/e85ec8c0-bd0b-42cf-a780-02907f5804d2" width="260" alt="Mantenimiento y Auto-reparación" /> | <img src="https://github.com/user-attachments/assets/318b8f18-ae51-45b9-9509-cd0d45ab84b2" width="260" alt="Ajustes e Información del Entorno" /> |
| *Vista previa en vivo y Modo Limpio* | *Purga de caché y control de flechas* | *Configuración de inicio y sistema* |

---

## ✨ Características principales

* 🎨 **Personalización de Overlays:** Modifica, estiliza u oculta por completo la flecha clásica de los accesos directos (**Modo Limpio**) con vista previa en vivo.
* 🛡️ **Auto-reparación de cuadros negros:** Detecta y purga automáticamente la caché de iconos dañada (`iconcache*.db`) al iniciar Windows para evitar iconos corruptos o en negro.
* ⚡ **Mantenimiento rápido:** Reinicia el Explorador de Windows o refresca la pantalla con un clic para aplicar los cambios visuales al instante, con opción de restauración 100% reversible.
* 📊 **Panel de diagnóstico:** Consulta en tiempo real el estado de los permisos de administrador, versión del sistema operativo y directorios activos.
* 🚀 **Nativo, portable y sin dependencias pesadas:** Desarrollado en C# (.NET) con bajo consumo de recursos y manifiesto de permisos integrado.

---

## 📂 Contenido del paquete

El archivo **`LittleShortcut_v1.6.5.zip`** incluye tanto el ejecutable listo para usar como el código fuente abierto:

| Archivo | Descripción |
| :--- | :--- |
| `GestorAccesosDirectos.exe` | Ejecutable principal de **LittleShortcut**. |
| `Program.cs` | Código fuente completo en C#. |
| `app.manifest` | Manifiesto de configuración y elevación de permisos en Windows. |
| `icon.ico` | Icono oficial de la aplicación. |
| `LEEME.txt` | Guía rápida y notas técnicas de la versión. |

---

## 🚀 Instalación y uso

2. Descomprime el archivo `.zip` en una carpeta de tu equipo.
3. Ejecuta **`GestorAccesosDirectos.exe`**.

> [!IMPORTANT]
> **Permisos de Administrador:** Para modificar el registro de iconos del sistema y purgar la caché de Windows, la aplicación requiere ejecutarse con privilegios de administrador (configurado automáticamente mediante `app.manifest`).

---

## 🛠️ Requisitos del sistema

* **Sistema Operativo:** Windows 10 / Windows 11 (64 bits recomendado).
* **Permisos:** Cuenta con privilegios de administrador.

## 📄 Licencia

Este proyecto es de código abierto y se distribuye bajo la licencia [MIT](LICENSE).
