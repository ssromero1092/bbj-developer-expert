---
titulo: Resaltado de archivos BBj en VS Code: la asociacion a groovy anula la extension oficial de BASIS
fecha: 2026-12-03
estado: pendiente de revision
---

En el VS Code del usuario los archivos de BBj (bbj, bbjt, bbx, en minuscula y mayuscula) estan asociados al lenguaje groovy en files.associations del settings.json de usuario, con el tema Light+; las reglas de color propias para BBj no existen (tokenColorCustomizations vacio). Los colores que se ven son los de Groovy. La extension oficial de BASIS (basis-intl.bbj-lang) esta instalada y reconoce bbj, bbjt, src, bbx y bbl, pero la asociacion a groovy tiene prioridad y la extension nunca se aplica.
Donde buscar una configuracion de editor del usuario: settings.json de usuario (AppData Roaming Code User), directorio de extensiones instaladas (.vscode/extensions), y la carpeta .vscode de cada repositorio (aqui solo tenia la configuracion de subida por SFTP).
Advertencia sin verificar: la extension oficial esta pensada para BBj moderno (clases, use, declare); puede reconocer peor el estilo con numeros de linea de los programas de metacaracter que Groovy. Antes de quitar la asociacion probar con un archivo real. No modificar el settings.json del usuario sin que lo pida.
