# Sección 1 · Fundamentos

¿Cómo podemos estudiar las prácticas de integración continua de los equipos para entender qué dificultades encuentran y cómo apoyarlos?

## 7 · Pregunta de investigación — The Foundation

**Composición**  
El número 1 abre la sección. El título identifica las prácticas de integración continua como objeto de estudio. La pregunta se formula en voz alta.

**En pantalla**

- Section 1
- **The Foundation**
- Studying Continuous Integration Practices

**Guion oral**

¿Cómo podemos estudiar las prácticas de integración continua tal como las llevan a cabo los equipos en sus proyectos?

En la introducción vimos por qué importa integrar los cambios con frecuencia y detectar problemas cuanto antes. Ahora me interesa el trabajo que hace posible esa respuesta. Al incorporar un cambio, ¿qué decide verificar el equipo? Si algo falla, ¿de qué información dispone para explicarlo? ¿Cómo decide qué componentes externos utilizar para realizar esas verificaciones?

Para poder apoyar a quienes toman esas decisiones, primero necesitamos entender cómo trabajan y qué dificultades encuentran.

Tesis, capítulo 1, problema de investigación y objetivos. Capítulo 3, p. 53, pregunta central.

## 8 · Necesidad de investigación — Why Study CI Practices?

**Composición**  
Dos preguntas en paralelo distinguen la adopción de la práctica cotidiana. Abajo aparece el motivo para investigarla. Los detalles de las herramientas se reservan para la siguiente lámina.

**En pantalla**

- **Adoption**
- Does the project use continuous integration?
- **Practice**
- How do developers verify changes and act on the results?
- **Why Study CI Practices?**
- Two teams can both use CI and still give developers very different feedback on the same kind of change.
- To support developers, we need to understand how they work and where they encounter difficulties.

**Guion oral**

Imaginemos que dos equipos nos dicen que practican integración continua. Ambos integran código varias veces al día. El primero ejecuta las pruebas de compatibilidad con cada cambio. El segundo las ejecuta por la noche, cuando ya se acumularon varias modificaciones. Si una de esas pruebas falla, ¿cuántos cambios tendrá que investigar cada equipo?

Ambos respondieron lo mismo sobre la adopción de la integración continua. Sin embargo, la frecuencia de esas pruebas cambia el trabajo que supone localizar el problema. Para diseñar una ayuda útil, necesitamos saber cuándo verifican los cambios, qué verifican y cómo usan los resultados.

¿Qué evidencia nos permitiría distinguir cómo trabaja cada equipo?

Tesis, capítulo 1, Research Gap y Problem Statement. La comparación entre equipos es hipotética.

## 9 · Instrumento de investigación — EGAD

**Composición**  
A la izquierda, el papel de EGAD en la investigación. A la derecha, las tres capacidades que permiten investigar cómo los desarrolladores configuran y revisan sus verificaciones.

**En pantalla**

- **EGAD**
- A Research Workbench for Studying CI Practices
- **Domain model**
- Identify which checks a team configured in each version of its pipeline.
- **Custom views**
- Inspect who changed a check, when they changed it and what they edited.
- **Live narratives**
- Let another researcher revisit the question, run the analysis and inspect the evidence.

**Guion oral**

Una primera forma de acercarnos a estas prácticas fue estudiar las decisiones que los equipos dejan registradas al configurar sus verificaciones. En un estudio exploratorio examinamos manualmente 222 commits de diez repositorios y distinguimos once tipos de cambios. Para interpretar cada uno tuvimos que reconstruir su contexto. Una instrucción nueva podía añadir una comprobación o ayudar a investigar por qué fallaba otra.

Desarrollamos EGAD para facilitar esa reconstrucción. Si quiero saber cómo un equipo fue ajustando sus verificaciones, puedo relacionar cada versión del pipeline con el commit correspondiente y examinar las instrucciones que cambiaron. Puedo además dejar ese recorrido en un cuaderno que otro investigador puede ejecutar y explorar.

Esto nos permite estudiar cómo se configuró la automatización. ¿Qué otras evidencias hacen falta para entender su uso?

Tesis, §2.2.3–2.2.4, tabla 2.5, §3.1.2 y §3.2.4. Las cifras corresponden al estudio manual previo a EGAD. [SANER 2022](https://bergel.eu/MyPapers/Vale22a-GitHubActionWorkflows.pdf) · [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf) · [IWST 2023](https://ceur-ws.org/Vol-3627/paper02.pdf)

## 10 · De las prácticas a la evidencia — What Can We Learn About CI Practices?

**Composición**  
Cada fila se lee de izquierda a derecha. Primero, una actividad del equipo. Después, una pregunta concreta. Al final, la evidencia necesaria para responderla. El alcance de la tabla es el de la tesis completa.

**En pantalla**

- **What Can We Learn About CI Practices?**

| Activity | Research question | Evidence |
| --- | --- | --- |
| Verification | Which checks should a change trigger? | Pipeline triggers and commands |
| Maintenance | Who changed those checks, and when? | Commit history and code changes |
| Diagnosis | What information did a failed check produce? | Run results, error messages and logs |
| Component reuse | What risks might a component introduce? | Component dependencies and known vulnerabilities |

**Guion oral**

La pregunta que queremos responder determina qué evidencia necesitamos. Para saber qué debería comprobarse cuando llega un cambio, podemos leer las reglas y los comandos que el equipo configuró. Si queremos saber quién los modificó y cuándo, necesitamos comparar versiones y consultar el historial.

Para reconstruir un fallo concreto necesitamos los resultados y los registros de esa ejecución. Y si un equipo está evaluando un componente externo, podemos examinar sus dependencias para identificar riesgos antes de incorporarlo.

Hay una distinción importante. Los registros muestran la información que el equipo tenía disponible. Para saber cómo la interpretó un desarrollador, también necesitamos conocer su perspectiva. Veamos hasta dónde podemos llegar con una especificación y su historial.

Tesis, capítulo 1, Thesis Statement y Thesis Overview. EGAD aborda las especificaciones y su historial. La ejecución y el riesgo de los componentes se estudian en los capítulos 4 y 5.

## 11 · Interpretación de la evidencia — Was the Type Check Enabled?

**Composición**  
Dos versiones de Rich, con el mismo nombre de paso y el comando alineado. Se destaca el signo #. La pregunta dirige la atención a la comprobación que el equipo tenía habilitada.

**En pantalla**

- Rich / pythonpackage.yml · 25 Dec 2019
- 12:37:28
- Typecheck with mypy
- `make typecheck`
- 12:39:21
- Typecheck with mypy
- `# make typecheck`
- **Was the Type Check Enabled?**
- Counting step names would classify both versions alike. Only the first instructs this step to check types.
- To establish whether the check ran on a specific change, we would need the run log.

**Guion oral**

Supongamos que queremos saber si el equipo de Rich verificaba automáticamente los tipos de datos al recibir un cambio. ¿Qué contaríamos como evidencia?

Con EGAD podemos recuperar dos versiones consecutivas. En ambas aparece un paso llamado «Typecheck with mypy». Si buscáramos ese nombre, concluiríamos que la comprobación seguía habilitada. Pero en la segunda versión el desarrollador añadió el símbolo «#» delante del comando. El paso sigue instalando la herramienta y deja de pedirle que compruebe los tipos.

Podemos afirmar que el desarrollador desactivó esa comprobación en ese paso. Para determinar si llegó a ejecutarse en un cambio concreto tendríamos que consultar el registro de la ejecución. Esta distinción importa aún más cuando comparamos proyectos.

Tesis, §3.1.3, figuras 3.5 y 3.6, pp. 60–61. Grupo 1, commits 3 y 4 de Rich. La pregunta sobre la medición es una lectura metodológica del caso. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)

## 12 · Comparación entre proyectos — Comparing CI Practices Across Projects

**Composición**  
A la izquierda, el criterio común de exploración. A la derecha, dos decisiones distintas sobre qué verificar. La pregunta final abre el bloque de mantenimiento.

**En pantalla**

- **Comparing CI Practices Across Projects**
- How do developers adjust what they check?
- Across 50 repositories, we looked for successive edits by the same developer, then inspected what changed.
- **Disabling a check**
- In Rich, a developer commented out the command that checked types.
- **Adjusting a check’s scope**
- In OpenBBTerminal, a developer changed which words the spell checker ignored.

**Guion oral**

Para estudiar cómo ajustan los equipos sus verificaciones, extendimos la exploración a los historiales de cincuenta repositorios. Las ediciones consecutivas de una misma persona nos ayudaron a localizar casos que merecían una revisión más detenida.

En Rich vimos que se desactivó una comprobación. En OpenBBTerminal, el corrector ortográfico siguió habilitado y se modificó la lista de palabras que debía ignorar. Un mismo patrón de edición nos llevó a dos decisiones distintas. Para compararlas, necesitamos identificar qué efecto tuvo cada cambio sobre la verificación configurada.

Esto nos lleva a la primera pregunta sobre el trabajo que exige sostener estas prácticas. Cuando evoluciona el software, ¿con qué frecuencia tienen que adaptar los equipos sus verificaciones y qué tareas de mantenimiento explican esos cambios?

Tesis, §3.1.3, figuras 3.5–3.7. Los casos ilustran el método de exploración. La muestra de 50 repositorios no proporciona una estimación de frecuencia. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)
