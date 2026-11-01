<p align="center">
  <img src="assets/banner/agua-castellano.svg" alt="Fatal Frame: Maiden of Black Water — Las aguas, en castellano" width="100%">
</p>

<h1 align="center">Fatal Frame: Maiden of Black Water · Castellano</h1>

<p align="center">
  <img src="https://img.shields.io/badge/versi%C3%B3n-v0.1.0-9dbfba?style=flat-square" alt="Versión v0.1.0">
  <img src="https://img.shields.io/badge/estado-beta%20%C2%B7%20revisi%C3%B3n%20pendiente-324955?style=flat-square" alt="Beta · revisión pendiente">
  <img src="https://img.shields.io/badge/PC-Windows-324955?style=flat-square" alt="PC · Windows">
  <img src="https://img.shields.io/badge/instalaci%C3%B3n-arrastrar%20y%20soltar-9dbfba?style=flat-square" alt="Instalación manual">
</p>

<p align="center">
  <a href="https://github.com/rubocopter/fatal-frame-mobw-es-release/releases/download/v0.1.0/FATAL-FRAME-MOBW-ES-v0.1.0.zip"><strong>⬇ Descargar traducción v0.1.0 (.zip)</strong></a>
  · <a href="https://github.com/rubocopter/fatal-frame-mobw-es-release/releases/tag/v0.1.0">Ver la versión</a>
  · <a href="https://github.com/rubocopter/fatal-frame-mobw-es-release/issues/new/choose">Avisar de un problema</a>
</p>

<p align="center"><a href="https://ko-fi.com/onitaku"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apoya el proyecto en Ko-fi"></a></p>

Traducción **no oficial al castellano de España** de **FATAL FRAME / PROJECT ZERO: Maiden of Black Water** para PC. Incluye menús, documentos, diálogos, subtítulos y gráficos localizados a partir de los recursos en inglés. Traducción independiente, sin usar parches de terceros como base.

Este repositorio es la **página de descarga y soporte** de la traducción. No contiene las herramientas ni el código del proceso de desarrollo. Las versiones descargables se publican en **GitHub Releases**.

> **v0.1.0 · Beta.** La cobertura de texto extraído está cerrada, pero sigue pendiente revisar una partida completa y buscar posibles textos en inglés dentro de otras imágenes. La compatibilidad solo se ha comprobado estructuralmente con una instalación local de PC **1.0.0.5**; no se garantiza que funcione con todas las versiones. La instalación manual sobrescribe archivos del juego y **no crea copias de seguridad automáticas**.

## Instalar en tres pasos

1. **Cierra el juego** y descarga [FATAL-FRAME-MOBW-ES-v0.1.0.zip](https://github.com/rubocopter/fatal-frame-mobw-es-release/releases/download/v0.1.0/FATAL-FRAME-MOBW-ES-v0.1.0.zip).
2. **Haz una copia de seguridad** de los archivos que vas a sustituir (o conserva una copia de tu carpeta `binary` si tienes espacio), especialmente si usas otros mods.
3. **Abre el ZIP**, arrastra la carpeta **`binary`** a la carpeta principal del juego (la que contiene `FATAL_FRAME_MOBW.exe`) y acepta **combinar carpetas y reemplazar archivos**. Después inicia el juego normalmente.

La estructura debe quedar así:

```text
FATAL FRAME - PROJECT ZERO Maiden of Black Water/
├── FATAL_FRAME_MOBW.exe
└── binary/
    ├── text/USen/...
    ├── layout/...
    └── font/JP/...
```

**Importante:** extrae el contenido del ZIP en la **raíz del juego**, sin crear una carpeta intermedia con el nombre del archivo descargado. El ZIP solo contiene los **182 recursos modificados** con sus rutas de destino; no lleva instalador, scripts, ejecutables del juego ni carpetas de desarrollo.

## ¿Cómo quitarlo o actualizarlo?

Para desinstalar, **restaura tu copia de seguridad** de los archivos sobrescritos. Si tienes el juego en Steam y no conservaste respaldo, puedes utilizar **Verificar integridad de los archivos**, teniendo en cuenta que esto puede restablecer también archivos modificados por otros mods. Para actualizar, cierra el juego y sustituye los archivos con la versión más reciente, guardando antes tu respaldo.

La traducción sustituye recursos del juego. **Otros mods que modifiquen esos mismos archivos pueden entrar en conflicto**; el orden de copia decidirá cuál queda activo. Las partidas guardadas no forman parte del paquete.

## Contenido de v0.1.0

| Área | Alcance |
| :--- | :--- |
| Texto | **7.082 entradas traducidas**, y **1.254 conservadas justificadamente** (nombres, identificadores, controles, etc.), de **8.336 entradas FMSG no vacías**. Sin entradas extraídas pendientes de clasificación. |
| Gráficos | **1.129 ediciones** en **77 archivos gráficos**, incluidos títulos, opciones, inventario, extras, capítulos, transiciones y teclas. |
| Tipografía | Fuente ampliada con **14 glifos** necesarios para el castellano y nombres propios. |
| Archivos del parche | **182** recursos modificados: 104 FMSG, 75 KSCL, dos KSLT y una fuente. |

Estas cifras representan unidades distintas y no deben sumarse. El inventario técnico identifica **6.491 texturas** en el juego, pero su revisión visual aún **no es exhaustiva**. Que el texto FMSG esté clasificado no significa que todos los gráficos o todos los textos en pantalla estén validados.

## Compatibilidad y problemas conocidos

- **Plataforma:** versión PC para Windows, estructura observada en **1.0.0.5**. No se ha certificado una instalación limpia de otra procedencia o revisión.
- **Pruebas:** 108 verificaciones automatizadas superadas; auditoría de los 1.129 gráficos editados sin cambios fuera de las regiones autorizadas. El paquete se instaló y contrastó correctamente en la instalación de desarrollo (182/182 archivos). **La beta todavía no tiene validación completa jugando.**
- **Texto:** queda una revisión editorial y contextual de los diálogos, subtítulos y documentos, y de posibles recortes en pantalla.
- **Gráficos:** puede quedar inglés en imágenes todavía no inspeccionadas. Los nuevos rótulos necesitan confirmación visual dentro del juego.
- **Instalación:** sin asistente, sin comprobador de versión y sin copia de seguridad automática. Se recomienda mantener una copia de los archivos sustituidos.

Comunica incidencias mediante [Issues](https://github.com/rubocopter/fatal-frame-mobw-es-release/issues/new/choose). Indica la versión del juego, la pantalla y, si es posible, una captura. Para errores de texto, incluye el fragmento y el contexto **evitando spoilers en el título**.

## Créditos y derechos

Proyecto de **Onitaku**. Traducción y adaptación original propia a partir de los recursos en inglés del juego.

El juego FATAL FRAME / PROJECT ZERO, sus marcas, textos, imágenes y demás materiales originales pertenecen a sus respectivos titulares. Esta traducción es un proyecto de aficionados, **no oficial y sin vinculación con los propietarios de la franquicia**. Necesitas disponer de tu propia copia del juego.

Las aportaciones originales del autor se ofrecen para usar esta distribución con el juego, **sin licencia general de redistribución**. Consulta [Derechos y reutilización](DERECHOS_Y_REUTILIZACION.md) y el [historial](CHANGELOG.md).
