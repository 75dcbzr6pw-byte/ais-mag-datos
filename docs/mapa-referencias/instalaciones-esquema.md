# Instalaciones de acuicultura y desembarque

Recurso público auxiliar de SINAMAR: `mapa-referencias/instalaciones.gz`.
Contiene JSON UTF-8 comprimido con gzip, con SHA-256 en `catalogo.json`, clave `files["instalaciones.gz"]`.
Solo se publica este catálogo auxiliar; los HTML del mapa y los datos productivos no se publican aquí.

## Fuentes iniciales

- Desembarque de recursos hidrobiológicos: resolución Sernapesca 2501/2021, 24-12-2021, páginas 9 a 13; 250 registros en Los Lagos, Aysén y Magallanes. Corresponde al listado de esa resolución, sin afirmar vigencia posterior.
- Bioseguros: listado Sernapesca 27-11-2024; 48 registros, filas 6 a 53. Se conservan por separado los permisos de embarque y desembarque.
- Referencias comunales provisionales: `felipesanma/chile-utils`, `territorio/comunas-con-coordenadas.json`, normalizado desde DPA Gobierno Digital según el README de ese repositorio. Estas referencias no son coordenadas de los muelles.

## Contrato para el publicador automático

Objeto raíz: `version: 1`, `tipo: "instalaciones"`, `fecha_actualizacion`, `fuentes`, `puntos`.
Cada punto tiene `id` estable, `categoria` (`bio` o `desembarque`), `nombre`, `region` (`Los Lagos`, `Aysén` o `Magallanes`), `comuna`, `comuna_registro`, `codigo_comuna`, `coordenadas` y `referencia_comunal`.
`coordenadas` contiene `[latitud, longitud]` únicamente para una ubicación proporcionada y guardada. Para los pendientes es `null`; `referencia_comunal.coordenadas` contiene el ancla comunal usada para su representación provisional.
Se conservan fuente, resolución/página o archivo/hoja/fila, y para bioseguros solicitante, dirección, fecha de fuente y booleanos `embarque`/`desembarque`.
No unir registros solo porque sus nombres sean parecidos. La coincidencia de coordenadas guardadas permite representar un sitio compartido con ambas habilitaciones.
No borrar una ubicación guardada al actualizar una fuente sin coordenadas. Para corregir una ubicación, entregar nuevas coordenadas explícitas manteniendo el mismo `id`.
La fila 49 del listado bioseguro (Skorpios) consigna Punta Arenas, mientras nombre y dirección indican Puerto Natales: conservar la advertencia y su posición guardada.

Para publicar: generar el gzip, calcular SHA-256 sobre sus bytes y publicar gzip y `catalogo.json` en el mismo commit. Preservar todas las demás claves del catálogo; no reemplazar FAN, logística o clima con datos de esta fuente.
Los identificadores existentes se conservan entre actualizaciones: las posiciones de etiquetas se guardan por sitio/ID, no por número de orden del listado.

## Consumo

Completo y Lite conservan una base embebida para uso sin conexión. Al activar Instalaciones se consulta Git/Pages en segundo plano y se verifica el hash antes de aplicar una actualización. La Lite usa su lector público `liteRead` y el completo el mismo catálogo publicado. No se bloquea el landing ni la cartografía inicial.
Se aceptan actualizaciones posteriores también en `operacionalGitV39.detail.instalaciones` usando este mismo contrato.
Los selectores de Instalaciones y el filtro regional determinan puntos y etiquetas visibles; solo se crean elementos Leaflet para el área visible. No hay listado adicional por comuna en el filtro.
