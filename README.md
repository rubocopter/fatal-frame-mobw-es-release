<p align="center">
  <img src="assets/banner/fatal-frame-mobw-es.jpg" alt="Fatal Frame: La doncella del agua negra — Traducción al castellano" width="100%">
</p>

# Fatal Frame: La doncella del agua negra — Traducción al castellano

<p align="center">
  <img src="https://img.shields.io/badge/versi%C3%B3n-v0.1.0-c4a66a?style=flat-square" alt="Versión v0.1.0">
  <img src="https://img.shields.io/badge/estado-beta%20%C2%B7%20revisi%C3%B3n%20pendiente-656b75?style=flat-square" alt="Beta · revisión pendiente">
  <img src="https://img.shields.io/badge/plataforma-Windows-0078D6?style=flat-square" alt="Windows">
</p>

<p align="center">
  <a href="https://github.com/rubocopter/fatal-frame-mobw-es-release/releases/download/v0.1.0/FATAL-FRAME-MOBW-ES-v0.1.0.zip"><strong>Descargar traducción v0.1.0 (.zip)</strong></a>
  · <a href="https://github.com/rubocopter/fatal-frame-mobw-es-release/issues/new/choose">Informar de un problema</a>
  · <a href="CHANGELOG.md">Historial de cambios</a>
</p>

<p align="center">
  <a href="https://ko-fi.com/onitaku"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Apoya el proyecto en Ko-fi"></a>
</p>

Traducción no oficial al castellano de **Fatal Frame / Project Zero: Maiden of Black Water** para PC, con textos, subtítulos y elementos gráficos adaptados a partir de la versión inglesa del juego.

Esta es la página de **descarga y soporte** del parche; las versiones se publican en [GitHub Releases](https://github.com/rubocopter/fatal-frame-mobw-es-release/releases). La **v0.1.0 es una beta**: los recursos extraídos están traducidos o clasificados, pero todavía falta revisar una partida completa, la redacción en contexto y posibles textos en inglés dentro de otras imágenes. Puedes comunicar erratas desde [Issues](https://github.com/rubocopter/fatal-frame-mobw-es-release/issues).

## Instalación rápida

Necesitas una copia del juego para **PC (Windows)**. La instalación es **manual**; no incluye instalador ni requiere Python o herramientas adicionales.

1. Cierra el juego y descarga `FATAL-FRAME-MOBW-ES-v0.1.0.zip` desde la [release v0.1.0](https://github.com/rubocopter/fatal-frame-mobw-es-release/releases/tag/v0.1.0).
2. **Haz una copia de seguridad** de los archivos que vayas a sustituir, especialmente si utilizas otros mods. El parche no crea copias automáticamente.
3. Abre el ZIP y copia la carpeta **`binary`** a la carpeta principal del juego, la que contiene `FATAL_FRAME_MOBW.exe`.
4. Acepta **combinar carpetas y reemplazar archivos**. Después, inicia el juego normalmente.

La estructura debe quedar así:

```text
FATAL FRAME - PROJECT ZERO Maiden of Black Water/
├── FATAL_FRAME_MOBW.exe
└── binary/
    ├── text/USen/...
    ├── layout/...
    └── font/JP/...
```

No copies una carpeta adicional con el nombre del ZIP: **`binary` debe quedar directamente en la raíz del juego**.

> **Importante:** el parche sobrescribe recursos del juego, incluidos los cambios de otros mods que utilicen esos mismos archivos. No guarda una copia de seguridad automática ni incorpora un sistema de restauración.

## Qué incluye

- Traducción de diálogos, subtítulos, menús y documentos del juego al castellano.
- Adaptación de elementos gráficos, títulos, opciones, tutoriales y teclas de PC.
- Ampliación de la tipografía con los glifos necesarios para el castellano.

| Área | Alcance en v0.1.0 |
| :--- | :--- |
| Textos | **7.082 entradas traducidas** y 1.254 conservadas justificadamente, de 8.336 entradas FMSG no vacías; sin pendientes técnicos de clasificación. |
| Gráficos | **1.129 ediciones** en 77 archivos gráficos. |
| Tipografía | **14 glifos** añadidos. |
| Parche | **182 recursos modificados**: 104 FMSG, 75 KSCL, dos KSLT y una fuente. |

Estas cifras corresponden a unidades distintas y no deben sumarse. La revisión visual de las **6.491 texturas** inventariadas todavía no es exhaustiva. El ZIP solo contiene los recursos modificados, con sus rutas de destino; no incluye el juego, su ejecutable ni herramientas de desarrollo.

## Restaurar la instalación anterior

Para quitar el parche, cierra el juego y **restaura los archivos de tu copia de seguridad**. Si no conservaste una y utilizas Steam, puedes recurrir a **Verificar integridad de los archivos**, teniendo en cuenta que también puede reemplazar recursos de otros mods.

Para actualizar a otra versión de la traducción, conserva primero tu respaldo y después copia los nuevos recursos siguiendo las instrucciones de esa versión. Las partidas guardadas no forman parte del parche.

## Compatibilidad y problemas

- **Plataforma:** versión de PC para Windows. La estructura se comprobó en una instalación local identificada como **1.0.0.5**; no se ha certificado la compatibilidad con todas las revisiones o distribuciones.
- **Pruebas:** 108 verificaciones automatizadas superadas, auditoría de los gráficos editados y contraste de los **182/182 archivos** instalados en el entorno de desarrollo. **Todavía no se ha validado una partida completa.**
- **Textos y gráficos:** quedan revisiones editoriales y en contexto; pueden aparecer textos recortados o imágenes sin localizar.
- **Otros mods:** si modifican los mismos archivos, la última copia prevalece. Tampoco se garantiza la compatibilidad tras futuras actualizaciones del juego.

Si encuentras un problema, [abre una incidencia](https://github.com/rubocopter/fatal-frame-mobw-es-release/issues/new/choose) e indica la versión del juego, dónde ocurre y, si puedes, una captura. Evita spoilers en el título y no adjuntes archivos del juego ni datos personales.

Consulta también las [notas completas de la beta](docs/releases/v0.1.0.md), con la descarga y las instrucciones para verificar su integridad.

## Créditos y derechos

Traducción y adaptación al castellano realizadas por **Onitaku**, a partir del contenido original en inglés del juego.

Proyecto fan no oficial, sin afiliación ni respaldo de los titulares de *Fatal Frame / Project Zero*. El juego, sus personajes, imágenes y marcas pertenecen a sus respectivos propietarios. Necesitas tu propia copia del juego para utilizar la traducción.

Las aportaciones propias se publican con todos los derechos reservados; consulta [Derechos y reutilización](DERECHOS_Y_REUTILIZACION.md). La disponibilidad del parche no concede permiso general para redistribuirlo.
