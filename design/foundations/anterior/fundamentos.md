# Sección 1 · Fundamentos

¿Cómo podemos estudiar las prácticas de integración continua a partir de los pipelines de un proyecto?

## 7 · Apertura — The Foundation

**Composición**  
Separador con el número 1 arriba a la izquierda. Dos líneas al pie, con el tema de la sección en la segunda. La pregunta se formula en voz alta.

**En pantalla**

- Section 1
- **The Foundation**
- CI Pipeline Analysis

**Guion oral**

¿Cómo podemos estudiar las prácticas de integración continua de un equipo a partir de lo que deja registrado en su repositorio?

Pensemos en una decisión concreta. Cada vez que alguien comparte un cambio de código, ¿qué quiere comprobar el equipo antes de integrarlo? La parte de esa decisión que el equipo automatiza queda escrita en un pipeline. Y como esa especificación se guarda junto al código, podemos recuperar distintas versiones y reconstruir cómo cambió la decisión.

Tesis, capítulo 3, p. 53. Pregunta central.

## 8 · Necesidad — The Need for Pipeline Analysis

**Composición**  
Mitad superior dividida en dos. Primero se lee el dato de Git y después la pregunta de investigación. Debajo, el título queda a la izquierda y el estudio exploratorio a la derecha.

**En pantalla**

- **What Git records**
- One line changed.
- **What we want to know**
- Did that change affect what the team checks?
- **The Need for Pipeline Analysis**
- We manually examined 222 commits across 10 repositories and identified 11 types of pipeline changes.
- To interpret each edit, we needed to see where it fit in the pipeline.

**Guion oral**

¿Qué nos dice saber que alguien modificó una línea? En nuestro primer estudio revisamos 222 commits de diez repositorios. Para cada uno escribimos una ficha con el cambio, su ubicación y el contexto que nos permitía interpretarlo. Imprimimos las fichas y las agrupamos hasta distinguir once tipos de modificaciones.

Añadir una instrucción podía introducir una comprobación nueva o servir para averiguar por qué fallaba otra. Al contar líneas, ambas operaciones parecían iguales. ¿Cómo podíamos conservar ese contexto al pasar de una pregunta de investigación a otra?

Tesis, §2.2.3–2.2.4, pp. 42–47. Clasificación manual y tabla 2.5. [SANER 2022](https://bergel.eu/MyPapers/Vale22a-GitHubActionWorkflows.pdf)

## 9 · Herramienta — EGAD

**Composición**  
A la izquierda, nombre y propósito de EGAD. A la derecha, tres filas. Cada componente se presenta junto con la acción que permite realizar al investigador.

**En pantalla**

- **EGAD**
- A Research Workbench for CI Pipelines
- **Domain model**
- Connect each pipeline version to the commit that introduced it.
- **Custom views**
- Group edits by author and inspect the lines that changed.
- **Live narratives**
- Keep the research question, runnable code and results together.

**Guion oral**

Desarrollamos EGAD para poder recorrer la historia de un proyecto y llegar hasta la instrucción que nos interesa. El modelo conecta cada versión del pipeline con el commit que la introdujo. Sobre ese modelo podemos construir una vista para la pregunta que queremos responder.

Si me interesa saber cuándo una misma persona hizo varios ajustes seguidos, puedo agrupar sus commits y abrir las diferencias entre versiones. En el mismo cuaderno puedo dejar la pregunta, el código que utilicé y los objetos que inspeccioné. Otro investigador puede retomar el análisis desde ahí.

Tesis, §3.1.2 y §3.2.4. Arquitectura en la figura 3.1 y narrativa ejecutable en la figura 3.9. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf) · [IWST 2023](https://ceur-ws.org/Vol-3627/paper02.pdf)

## 10 · Objeto de estudio — Anatomy of a CI Pipeline

**Composición**  
Cuatro filas de ancho completo, como en la descripción del test de tu colega. Cada fila vincula un concepto con una pregunta y su respuesta en el mismo pipeline de Rich. La última línea prepara la comparación siguiente.

**En pantalla**

- **Anatomy of a CI Pipeline**
- Rich / pythonpackage.yml

| Component | Question | Rich |
| --- | --- | --- |
| Trigger | What starts the pipeline? | A push to the repository |
| Job | Which job runs the checks? | build on Ubuntu |
| Step | What is the check called? | Typecheck with mypy |
| Command | What invokes the check? | make typecheck |

**Guion oral**

Tomemos una versión del pipeline de Rich, un proyecto de Python. Cuando alguien envía código al repositorio, se activa un trabajo llamado build. Ese trabajo agrupa varios pasos. Uno de ellos comprueba que el código utilice los tipos de datos de la manera prevista.

Un paso puede usar un componente reutilizable o ejecutar comandos. Aquí conviene distinguir dos cosas. El nombre del paso dice «Typecheck with mypy». La instrucción que pide hacer la comprobación es «make typecheck». Si quisiéramos saber en qué versiones estaba activa, ¿bastaría con buscar el nombre del paso?

Tesis, figuras 3.2 y 3.6. La configuración corresponde a la versión previa al cambio de Rich. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)

## 11 · Demostración — From 70 Commits to One Line

**Composición**  
Arriba, dos versiones consecutivas alineadas por nombre de paso y comando. La única diferencia destacada es el signo #. Abajo, el título a la izquierda y la interpretación a la derecha. Deja que el público observe la diferencia antes de explicarla.

**En pantalla**

- Rich / pythonpackage.yml · 25 Dec 2019
- 12:37:28
- Typecheck with mypy
- `make typecheck`
- 12:39:21
- Typecheck with mypy
- `# make typecheck`
- **From 70 Commits to One Line**
- The same developer edited the pipeline again 1 minute and 53 seconds later.
- The step kept its name, but the developer commented out the command.

**Guion oral**

En el historial de este archivo encontramos setenta commits. Con EGAD agrupamos los cambios consecutivos del mismo autor y abrimos dos versiones separadas por un minuto y cincuenta y tres segundos. En ambas sigue apareciendo el paso «Typecheck with mypy».

Fíjense en el signo que aparece delante del comando. Lo convierte en un comentario. El paso sigue instalando la herramienta, pero deja de pedirle que compruebe los tipos. Si hubiéramos contado cuántas versiones contenían ese nombre, habríamos contado las dos. ¿Cómo buscamos otros casos de ediciones sucesivas sin perder ese nivel de detalle?

Tesis, figuras 3.5–3.6, pp. 60–61. Grupo 1, commits 3 y 4. Se muestran extractos de la configuración, no resultados de ejecución. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)

## 12 · Escala — Exploring CI Pipelines Across Projects

**Composición**  
A la izquierda, alcance y criterio de búsqueda. A la derecha, dos casos que se leen del mismo modo. La pregunta sobre mantenimiento se reserva para el cierre oral.

**En pantalla**

- **Exploring CI Pipelines Across Projects**
- We searched pipeline histories from 50 repositories for consecutive edits by the same developer.
- Short intervals helped us choose which changes to inspect.
- **Rich**
- `pythonpackage.yml`
- A developer disabled a type check.
- **OpenBBTerminal**
- `test.yml`
- A developer changed which words the spell checker ignored.

**Guion oral**

Extendimos la búsqueda a los historiales de pipelines de cincuenta repositorios. Buscamos cambios consecutivos de una misma persona y usamos el tiempo entre ellos para decidir qué secuencias revisar. En OpenBBTerminal, al abrir una de esas secuencias, encontramos un ajuste en la lista de palabras que el corrector ortográfico debía ignorar.

En los dos proyectos observamos ediciones muy próximas. Para saber qué se había modificado tuvimos que volver al código. El intervalo por sí solo tampoco nos dice cuánto trabajo exigió el cambio.

Con esa base podemos pasar a la siguiente pregunta. Una vez que un equipo automatiza sus comprobaciones, ¿con qué frecuencia tiene que modificar el pipeline y quién se ocupa de mantenerlo?

Tesis, §3.1.3, pp. 57–62 y figura 3.7. Los 50 repositorios delimitan la exploración. Los dos casos ilustran el método. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)
