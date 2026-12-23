md todo y otros simbolos

---

En Markdown (.md), las tareas pendientes se escriben con listas de casillas (- [ ] y - [x]) y, si necesitás flechas u otros símbolos, podés usar la guía de flechas y símbolos en Markdown de Mac MD Viewer para revisar entidades y compatibilidad. [1] (https://www.youtube.com/watch?v=X3Y2WyNcJ54&t=164), [2] (https://translate.google.com/translate?u=https://macmdviewer.com/blog/markdown-arrows&hl=es&sl=en&tl=es&client=sge)

TODO / Task lists (GitHub Flavored Markdown)

• Pendiente: - [ ] Tarea por hacer
• Completada: - [x] Tarea terminada
• Anidada: [1] (https://www.youtube.com/watch?v=X3Y2WyNcJ54&t=164)
markdown
- [ ] Módulo principal
  - [x] Endpoint GET
  - [ ] Tests
Usa el código con precaución.

Énfasis y formato rápido

• Negrita: **texto** o __texto__
• Cursiva: *texto* o _texto_
• Negrita + cursiva: ***texto***
• Tachado: ~~texto~~
• Código en línea: `código`
• Bloque de código: ```js ... ``` [1] (https://www.youtube.com/watch?v=pxpJnqbRRAU&t=113), [2] (https://www.youtube.com/watch?v=eaKFOC8lfjU&t=110)

Encabezados, citas y separadores

• Títulos: # H1, ## H2, ### H3
• Cita: > Nota o cita
• Separador horizontal: --- o *** [1] (https://www.youtube.com/watch?v=X3Y2WyNcJ54&t=164)

Flechas y símbolos útiles

• Unicode directo (más portable): →, ←, ↔, ⇒, ✓, ✗, ⚠, •, —
• Entidades HTML (útiles si querés evitar problemas de encoding): &rarr;, &larr;, &harr;, &mdash;, &copy;, &reg;
• Emojis (según soporte del visor/plataforma): :white_check_mark:, :warning:, :rocket: [1] (https://translate.google.com/translate?u=https://macmdviewer.com/blog/markdown-arrows&hl=es&sl=en&tl=es&client=sge), [2] (https://www.youtube.com/watch?v=rkdD1W0-zmo&t=1)

Escapar símbolos de Markdown

Si querés que el símbolo se vea literal y no active formato, anteponé \: \*, \#, \[ \], \`.

---

NO, ME REFIERO POR EJEMPLO, PARA FORMATEAR UN QUOTE, SI MAL NO RECUERSO SI PONIAS todo, LE PONIA UN ICONO Y UN COLOR. CREO QUE TAMBIEN SOPORTABA WARNING, INFO Y ERROR, Y NO RECUERDO QUE MAS

---

¡Ah! Te referís a los Callouts (también llamados Admonitions o Alerts), que usan la sintaxis > [!TIPO].
Lo que recordás con [!todo] es la sintaxis de Obsidian (que soporta muchísimos tipos), aunque GitHub también soporta una versión más corta de esto.

1. Los 5 que soporta GitHub (y casi todos los visores)

En GitHub Markdown funcionan oficialmente estos cinco:
markdown
> [!NOTE]
> Información útil que el usuario debería tener en cuenta.

> [!TIP]
> Consejo opcional para hacer las cosas mejor o más fácil.

> [!IMPORTANT]
> Información clave necesaria para lograr el objetivo.

> [!WARNING]
> Contenido urgente que requiere atención inmediata para evitar problemas.

> [!CAUTION]
> Advierte sobre riesgos o consecuencias negativas de una acción.
Usa el código con precaución.

2. Los extras que soporta Obsidian (y editores como VS Code con extensiones)

Si usás Obsidian, ahí es donde existe [!todo] y varios alias más (no distinguen mayúsculas/minúsculas):
• Tareas / Resumen: [!todo], [!abstract], [!summary], [!tldr]
• Información: [!info]
• Éxito / Hecho: [!success], [!check], [!done]
• Preguntas / Dudas: [!question], [!help], [!faq]
• Advertencias: [!warning], [!caution], [!attention]
• Errores / Peligro: [!failure], [!fail], [!missing], [!danger], [!error], [!bug]
• Ejemplos y Citas: [!example], [!quote], [!cite]

Trucos extra en Obsidian

• Título personalizado: Podés cambiar el texto del encabezado escribiéndolo al lado:markdown
> [!todo] Pendientes del sprint
> - Revisar endpoints
> - Actualizar README
Usa el código con precaución.
• Desplegables (plegables): Si agregás un + o - justo después del corchete, se vuelve colapsable:
	• > [!info]+ Título (empieza abierto)
	• > [!info]- Título (empieza cerrado)
¿En qué entorno los vas a usar (GitHub, Obsidian, VS Code u otro) para confirmarte exactamente cuáles te va a renderizar con color e ícono?

---

VSCODE

---

VS Code no renderiza callouts de forma nativa en su vista previa de Markdown porque sigue el estándar CommonMark puro. Si antes los veías con color e ícono (incluyendo [!todo], [!info] y [!error]), tenías instalada una extensión estilo Obsidian. [1] (https://github.com/microsoft/vscode/issues/245064), [2] (https://marketplace.visualstudio.com/items?itemName=fdscend.vscode-markdown-obsidian-alert)

1. Extensión para tener [!todo] y todos los de Obsidian

Para recuperar exactamente esa lista completa en la vista previa (Ctrl + Shift + V), instalá la extensión vscode-markdown-obsidian-alert (ID: fdscend.vscode-markdown-obsidian-alert). [1] (https://marketplace.visualstudio.com/items?itemName=fdscend.vscode-markdown-obsidian-alert), [2] (https://vueschool.io/lessons/markdown-in-vs-code)
Soporta todas estas palabras clave (en mayúsculas o minúsculas):
• Tareas: TODO
• Notas / Info: NOTE, INFO, ABSTRACT, SUMMARY
• Consejos / Éxito: TIP, HINT, IMPORTANT, SUCCESS, CHECK, DONE
• Preguntas: QUESTION, HELP, FAQ
• Advertencias: WARNING, CAUTION, ATTENTION
• Errores / Fallos: ERROR, DANGER, FAILURE, FAIL, MISSING, BUG
• Otros: EXAMPLE, QUOTE, CITE

2. Extensión si solo querés compatibilidad con GitHub

Si el .md va a ir a un repositorio (como un README.md), conviene usar Markdown Preview for Github Alerts (yahyabatulu.vscode-markdown-alert), porque te muestra únicamente los 5 que GitHub soporta oficialmente (NOTE, TIP, IMPORTANT, WARNING, CAUTION) y evita que uses [!todo] o [!error] que después en GitHub se ven como un quote normal. [1] (https://marketplace.visualstudio.com/items?itemName=yahyabatulu.vscode-markdown-alert), [2] (https://github.com/microsoft/vscode/issues/245064), [3] (https://markdowneditoronline.com/blog/markdown-callout)

3. ¿Y los TODO: en comentarios de código?

Si además te referías a resaltar TODO, FIXME, WARNING o BUG con colores e íconos dentro del editor (en .md o en código), la extensión estándar es Todo Tree (Gruntfuggly.todo-tree).
¿Querés que te pase la configuración de Todo Tree para resaltar etiquetas en el editor, o algún ejemplo de cómo combinar callouts con checkboxes en el .md?

---

y con git funciona igual?

---

Git (como herramienta de control de versiones) guarda el archivo .md como texto plano sin modificar nada, así que el contenido se sube y versiona exactamente igual. Lo que cambia es cómo lo dibuja la plataforma web donde alojás el repositorio (GitHub, GitLab, etc.).
Así se comporta cada plataforma al abrir el archivo desde el navegador:

Sintaxis en el .md	Git (local)	GitHub	GitLab
[!NOTE], [!TIP], [!IMPORTANT], [!WARNING], [!CAUTION]
	Texto plano	Sí (con color e ícono)	Sí (con color e ícono)
[!todo], [!info], [!error], [!bug], [!question], etc.
	Texto plano	No (se ve como cita gris común)	No (se ve como cita gris común)
Títulos personalizados (> [!NOTE] Mi título)
	Texto plano	No (ignora el título o rompe el alerta)	No
Desplegables (> [!NOTE]+ o -)
	Texto plano	No	No


Recomendación práctica

• Si el archivo es para un repo público o compartido (como un README.md o documentación de proyecto), limitate a los 5 oficiales ([!NOTE], [!TIP], [!IMPORTANT], [!WARNING], [!CAUTION]) y sin títulos personalizados. Así se ve bien tanto en VS Code (con la extensión de GitHub Alerts) como en GitHub/GitLab.
• Si el archivo es solo para tus notas personales (aunque lo respaldes en un repo privado de Git), podés usar [!todo], [!info] y [!error] sin problema; en Git no se rompe nada, simplemente en la web de GitHub se va a ver como un bloque > normal con el texto literal [!todo].
Si querés, decime qué plataforma usás (GitHub, GitLab, Bitbucket u otra) o si necesitás armar una plantilla de README.md usando estas alertas.
