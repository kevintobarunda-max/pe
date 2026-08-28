# Formularios SRCeI — Posesión Efectiva Intestada

**`posesion-efectiva.html`** — archivo único, sin librerías ni internet. Se abre con doble clic en Chrome o Edge.

Pantalla dividida: **a la izquierda los campos a llenar**, **a la derecha la vista previa del documento**
tal como se imprimirá. Lo que escribe a la izquierda aparece de inmediato en el recuadro correspondiente
del formulario. La vista previa no se edita: si hace clic en un recuadro, la app lo lleva al campo de la izquierda.

| Pestaña | Documento | Hojas | Orientación al imprimir |
|---|---|---|---|
| 1 | Solicitud de Posesión Efectiva ante el SRCeI | 4 | A4 horizontal (automático) |
| 2 | Formulario de Modificación de Posesiones Efectivas Intestadas | 3 | A4 vertical (automático) |

Los formularios son réplica de los originales: mismo orden de campos, mismas etiquetas, mismas tablas y
la misma cantidad de filas y hojas. Los 816 recuadros de ambos documentos tienen su campo en el panel izquierdo.

## Exportar el PDF

1. Botón **🖨️ Exportar PDF**.
2. En el diálogo: destino **Guardar como PDF**, tamaño **A4**, márgenes **Ninguno**, activar **Gráficos de fondo**.
3. Sale solo el documento de la pestaña activa, con la orientación ya fijada. El panel izquierdo nunca se imprime.

Ejemplos generados con datos de prueba: `ejemplo_solicitud_posesion_efectiva.pdf` (4 páginas A4 horizontal)
y `ejemplo_formulario_modificacion.pdf` (3 páginas A4 vertical).

## Menús desplegables

- **Región**: las 16 regiones. Viene preseleccionada **DEL MAULE** en el domicilio del causante, del solicitante y del representante.
- **Comuna**: se filtra según la región elegida (con Maule quedan sus 30 comunas: Talca, Curicó, Linares, Cauquenes, San Clemente, Parral…). En los campos sin región asociada aparecen las 346 comunas agrupadas por región.
- **Códigos del formulario** (Estado civil, Nacionalidad, Medio de contacto, Tipo de representante, Cesionario, Documento fundante, Régimen patrimonial, Subinscripciones, Beneficio de inventario, Presunción 20 %): el desplegable muestra la leyenda impresa del propio formulario y en el recuadro solo se escribe el número.
- **Casillas** (R.U.N. / R.U.T., alternativas de la declaración de impuesto): desplegable «marcar / no marcar»; escribe una **X** y las tres alternativas de la declaración son excluyentes entre sí.
- Las columnas Comuna y Región de las tablas (herederos, bienes raíces) también son desplegables.

## Ayudas al llenar

- **R.U.N.**: se puntea al salir del campo y el dígito verificador se calcula solo en su cuadro.
- **Fechas**: solo números, quedan `dd/mm/aaaa`; en la Solicitud los cuadros D D / M M / A A A A van por separado, como en el original.
- **Montos**: separador de miles automático.
- **Inventario (hoja 3)**: TOTAL 1 a TOTAL 7 y las exenciones se suman solos.
- **Arancel (hoja 4)**: con el **Valor U.T.M.** que escriba calcula total activos, total pasivos, masa hereditaria y el arancel según el tramo (hasta 15 U.T.A. exento · más de 15 a 45 U.T.A. = 1,6 U.T.M. · más de 45 U.T.A. = 2,5 U.T.M.).
- **💾 Guardar datos / 📂 Cargar datos**: exporta e importa un `.json` con todo lo escrito (incluido el logotipo cargado). Además queda un borrador automático en el navegador.
- **Zoom**: solo afecta la vista previa en pantalla, nunca el PDF.

## Logotipo

El logotipo oficial (`logo-registro-civil-300-jpg.jpg`) está **incrustado en el propio HTML en base64**,
así que aparece en las dos hojas del Formulario de Modificación que lo llevan y se imprime sin depender
de ningún archivo externo. Si alguna vez necesita otra versión, el botón **🖼️ Logo** permite reemplazarlo
y queda guardado junto con los datos.
