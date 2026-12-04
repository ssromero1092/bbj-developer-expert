---
titulo: Reglas de color de VS Code: el scope debe terminar en el lenguaje con que se abre el archivo, no en el de la sintaxis
fecha: 2026-12-03
estado: pendiente de revision
---

El usuario agrego reglas de color (textMateRules) para archivos BBj con scopes terminados en .bbj (comment.line.bbj, string.quoted.double.bbj, keyword.control.bbj) y no se veia ningun cambio. Causa: los archivos BBj se abren como groovy por la asociacion de archivos, y la gramatica de Groovy genera scopes que terminan en .groovy; un scope que no existe en la gramatica activa no aplica nada y VS Code no avisa. El JSON estaba bien formado.
Metodo para no adivinar el nombre: abrir la gramatica del lenguaje activo (en la carpeta de la instalacion de VS Code, extensions/groovy/syntaxes) y listar los name existentes con grep; o usar la orden Developer: Inspect Editor Tokens and Scopes sobre la palabra. En la gramatica de Groovy existen comment.block.groovy, comment.line.hashbang.groovy, string.quoted.double.groovy y constant.numeric.groovy; el nombre exacto del comentario // no aparece como name (sin verificar), y keyword.control.groovy solo cubre palabras de Groovy.
Limite: con la gramatica de Groovy no hay regla posible para REM, LET, READ, GOSUB, numeros de linea ni variables con signo de dolar o exclamacion; para eso hay que quitar la asociacion a groovy y usar la extension oficial de BASIS, e inspeccionar sus scopes. Antes de editar el settings.json del usuario hacer una copia de seguridad y mostrar el diff de las lineas cambiadas.
