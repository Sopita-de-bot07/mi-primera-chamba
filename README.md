# SAIF — Portafolio interactivo

## Ejecutar
1. Descomprime `portafolio_saif.zip`.
2. Abre la carpeta `portafolio_saif`.
3. Recomendado: inicia un servidor local en esa carpeta:
   - VS Code: instala Live Server y pulsa **Go Live**.
   - Python: `python -m http.server 8000` y abre `http://localhost:8000`.
4. No abras `index.html` directamente con `file://` si quieres importar archivos; IndexedDB y los iframes funcionan mejor desde localhost.

## Estructura
- `index.html`: estructura y contenido del portafolio.
- `styles.css`: diseño adaptable, temas y componentes.
- `app.js`: visor, búsqueda, personalización, laboratorio y persistencia.
- `projects/formulario.html`: archivo original `formulario`.
- `projects/formulario 2.html`: archivo original `formulario 2`.
- `documents/CV SAIF.docx`: documento original adjuntado.
- `documents/CV SAIF.html`: vista previa HTML creada a partir del texto del DOCX.

## Archivos incluidos
- `formulario.html`: diagnóstico interactivo de PC; permite seleccionar problemas, añadir síntomas y generar reporte.
- `formulario 2.html`: formulario compacto de diagnóstico técnico con estilos de impresión y botón para imprimir.
- `CV SAIF`: se muestra en el visor desde `documents/CV SAIF.html`; también se puede descargar el DOCX original.

## Agregar más HTML
Pulsa **Añadir HTML** en la sección Proyectos y selecciona uno o varios `.html`. Los archivos se guardan en IndexedDB del navegador; los nombres y preferencias se guardan en `localStorage`. El visor usa un iframe con `sandbox` para aislar el proyecto. Si el HTML depende de imágenes, CSS o JS externos, conserva esos recursos junto al archivo y adapta la importación para empaquetar la carpeta completa; esta versión importa archivos HTML individuales.

## Laboratorio reservado
El acceso `•••` del pie abre el Laboratorio:
- Apariencia: color, tipografía, estilo de tarjetas y espaciado.
- Botones: crea accesos rápidos a acciones disponibles.
- Datos: exporta/importa JSON o restaura preferencias.

## Personalización adicional
En `app.js`, `initialProjects` define los archivos precargados. Para añadir un HTML fijo, cópialo en `projects/` y añade un objeto con `id`, `originalName`, `name`, `file`, `kind`, `description`, `glyph` y `source:'bundled'`. Añade nuevas acciones en `runAction()` y su opción correspondiente en el selector `#actionType` de `index.html`.

## Notas
- La configuración se guarda por navegador y dispositivo; no se sincroniza automáticamente entre equipos.
- Los HTML importados se conservan en IndexedDB del navegador, no se copian automáticamente al ZIP ni a otro dispositivo. Exportar JSON no incluye los bytes de los HTML; exporta nombres, botones y preferencias.
- Los HTML se ejecutan en un iframe sandbox. Esto mejora el aislamiento, pero algunas funciones que requieren permisos especiales o acceso al origen pueden no estar disponibles.
- La vista previa del CV es HTML para poder mostrarlo dentro del visor; se conserva también el DOCX original.
