# Sección 1 · Fundamentos

Cuando la integración continua da luz verde, ¿qué puede dar por comprobado el equipo?

## 7 · La decisión de integrar — The Foundation

**Composición**  
Abrir la sección con una decisión que el público pueda tomar. Hacer una pausa después de la pregunta, antes de mostrar el resultado del caso.

**En pantalla**

- Section 1
- **The Foundation**
- Understanding Continuous Integration Practices

**Guion oral**

Pensemos en el ritmo al que cambia el software. Ahora, detengámonos en uno solo de esos cambios.

Imaginemos que somos el equipo que debe decidir si lo incorpora. Ya revisamos el código y acaba de llegar el resultado de las comprobaciones automáticas. En la pantalla aparece una palabra en verde, «Passed».

Antes de aceptar ese cambio, ¿qué daríamos por comprobado?

Pregunta para la audiencia. El caso que sigue procede de la literatura. La motivación de la tesis se desarrolla en el capítulo 1, Research Gap y Problem Statement.

## 8 · Qué significa el resultado — What Does “Passed” Mean?

**Composición**  
Primero aparece el resultado general. Tras la pausa, se revela cuántas tareas fallaron. La explicación de la regla se reserva para el final. Los números corresponden a una única ejecución.

**En pantalla**

- **RubyCAS · Overall build result**
- Passed
- **Individual jobs**
- 33 of 38 failed
- **What Does “Passed” Mean?**
- While adding support for more versions of Ruby and Rails, the team allowed those jobs to fail.
- Once those jobs passed, the team made them mandatory.

**Guion oral**

Esto ocurrió en un proyecto real, RubyCAS. El sistema ejecutó 38 tareas y dio luz verde al conjunto.

De esas 38 tareas, fallaron 33. ¿Aceptarían el cambio?

La pregunta clave es qué versiones se había comprometido a soportar el equipo. En ese momento estaba probando nuevas combinaciones de Ruby y Rails. Le interesaba saber cuáles fallaban, así que ejecutaba esas pruebas y permitía que fallaran sin afectar al resultado general. Cuando consiguió que pasaran, retiró la excepción.

¿Por qué importa el momento en que se retira esa excepción? Si el equipo exige la compatibilidad demasiado pronto, puede frenar cambios que funcionan para sus usuarios actuales. Si espera demasiado, podría dar luz verde a un cambio que falla en una versión que ya se comprometió a soportar.

Con el tiempo, el mismo resultado en verde puede significar cosas distintas. Para ayudar a los equipos a mantener verificaciones en las que puedan confiar, necesitamos entender cómo fijan esas reglas, cómo interpretan los resultados y cuándo revisan sus decisiones.

Gallaba et al., §3.1, observación 1. Es un caso extremo de rubycas/rubycas-client. La excepción se retiró. La consecuencia de mantenerla es hipotética. [Gallaba et al. · ASE 2018](https://keheliya.github.io/papers/ase2018_gallaba.pdf#page=4)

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

¿Cómo podemos reconstruir esas decisiones en proyectos reales? En RubyCAS, los registros nos dicen qué falló. Para averiguar qué fallos estaba dispuesto a aceptar el equipo en cada momento, necesitamos volver a las reglas que dejó escritas en su pipeline y seguir su evolución.

En nuestro primer estudio examinamos manualmente 222 commits de diez repositorios. Identificamos once tipos de modificaciones. Una misma operación, como añadir una instrucción, podía servir para incorporar una comprobación nueva o para investigar un fallo. Distinguir esas actividades exigía recuperar el contexto de cada cambio.

Por eso desarrollamos EGAD. Podemos partir de una pregunta sobre el trabajo del equipo, recorrer las versiones del pipeline hasta encontrar la decisión que nos interesa y dejar ese recorrido en un cuaderno que otro investigador puede ejecutar. ¿Hasta dónde nos permite llegar esa evidencia?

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

En RubyCAS, el historial nos permite saber cuándo el equipo cambió la regla. La configuración nos dice qué tareas eran obligatorias en ese momento. Y el registro de la ejecución nos dice cuáles fallaron. Cada fuente responde a una pregunta distinta sobre la misma decisión.

Esa distinción guía mi tesis. Para ayudar a mantener las verificaciones hay que entender cómo cambian junto con el software. Para facilitar el diagnóstico hay que saber qué información aporta una ejecución fallida. Y para ayudar a decidir si conviene incorporar una herramienta externa necesitamos examinar los riesgos que introducen sus dependencias.

Incluso con estos datos queda una pregunta abierta. ¿Cómo interpreta esa información quien toma la decisión? Ahí también necesitamos la perspectiva de los desarrolladores.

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

Volvamos a la pregunta inicial, ahora con un caso de nuestro trabajo. En el proyecto Rich queremos saber si el equipo había configurado una comprobación automática de los tipos de datos. ¿Qué contaríamos como evidencia?

Con EGAD recuperamos dos versiones consecutivas. En ambas aparece el mismo paso, «Typecheck with mypy». Fíjense en el símbolo «#» que el desarrollador añadió delante del comando. Lo convierte en un comentario. El paso sigue instalando la herramienta, pero ya no le pide que compruebe los tipos.

En RubyCAS, la tarea se ejecutaba y el equipo permitía que fallara. En esta versión de Rich, el paso dejó de pedir que se hiciera la comprobación. Un resultado general en verde sería compatible con ambas situaciones. La ayuda que necesitaría el equipo en cada caso sería distinta.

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

Empezamos con una palabra en verde. Detrás de ese resultado hay personas que definen qué se comprueba, qué cubre cada prueba y qué fallos impiden seguir adelante. Cuando el software evoluciona, ¿con qué frecuencia deben los equipos revisar esas decisiones y qué trabajo exige mantenerlas al día?

Tesis, §3.1.3, figuras 3.5–3.7. Los casos ilustran el método de exploración. La muestra de 50 repositorios no proporciona una estimación de frecuencia. [MSR 2023](https://pavt.github.io/assets/pdfs/EGAD-A-Moldable-Tool-for-GitHub-Action-Analysis-MSR-2023.pdf)
