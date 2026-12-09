# GitHub activity accelerated through 2026

La figura para la defensa doctoral muestra la evolución mensual de cuatro métricas de GitHub entre septiembre de 2025 y septiembre de 2026. Esta versión de la figura de *Octoverse 2026* centra el gráfico y su leyenda en un lienzo de 1920 × 1080 píxeles. Las etiquetas conservan el inglés de la publicación. [Archivo de trabajo en Figma](https://www.figma.com/design/OgAGCoyC2bLbghKJU6K8oL?node-id=4-2)

## Archivos

El SVG y el PNG locales contienen el encuadre corregido. El archivo de Figma enlazado conserva la composición anterior porque el plan Starter alcanzó su límite de llamadas MCP.

| Archivo | Contenido |
| --- | --- |
| [octoverse_actividad_2026.svg](octoverse_actividad_2026.svg) | Gráfico vectorial de 1920 × 1080 píxeles con rótulos editables. |
| [octoverse_actividad_2026.png](octoverse_actividad_2026.png) | Versión para insertar en la presentación, renderizada a doble resolución (3840 × 2160 píxeles). |
| [octoverse_datos_publicados.csv](octoverse_datos_publicados.csv) | Ocho registros con los multiplicadores iniciales y finales y su grado de precisión. |
| [octoverse_geometria.json](octoverse_geometria.json) | Posiciones medidas sobre la imagen y geometría utilizada para reconstruir los trazos. Las unidades son píxeles del original. |

## Variante compacta

La variante 4:3 se distribuye como [SVG editable de 1440 × 1080](octoverse_actividad_2026_compacta.svg) y [PNG de 2880 × 2160](octoverse_actividad_2026_compacta.png). Adopta la leyenda horizontal superior con círculos de color de la figura *AI reaches every industry*, del mismo informe. Usa rótulos de leyenda de 34 px, trazos de 8,5 px y marcadores completos de 16,6 px de diámetro para facilitar la lectura en proyección. El eje vertical abarca de 1× a 7×. Las cuatro series reutilizan la geometría documentada en este directorio. Para reproducir el encuadre compacto, los límites del área de trazado del original (x = 104–1485, y ≈ 429,0–959,9) se proyectan linealmente a x = 98–1364 e y = 113–931. La variante está disponible como archivo local editable. El límite del plan impidió añadirla a Figma. [Informe Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) · [Recursos gráficos del informe](https://sbs-comms.github.io/press-kit/clients/github/assets/visuals/octoverse-2026-visuals.zip)

## Procedencia de las cifras

GitHub Staff publicó el informe el 28 de octubre de 2026. El gráfico compara la actividad mensual de cuatro métricas, cada una dividida por su propia actividad en septiembre de 2025. Un índice de 6× representa seis veces la actividad de ese mes base. La metodología de GitHub abarca repositorios públicos y privados y cuenta *jobs* de Actions. [Informe y metodología de Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)

| Métrica | Septiembre de 2025 | Septiembre de 2026, según el texto alternativo de GitHub |
| --- | ---: | ---: |
| Commits | 1× | 6× |
| Actions jobs | 1× | ≈ 4,8× |
| Pushes | 1× | ≈ 4,5× |
| Merged PRs | 1× | ≈ 3,9× |

No se localizó una tabla pública con las 44 observaciones de octubre de 2025 a agosto de 2026. El artículo presenta el gráfico como un JPG. El PDF de prensa reproduce el informe y el paquete de recursos gráficos contiene 18 JPG. El CSV conserva la precisión del texto alternativo para los valores finales. [Gráfico original](https://blog.github.com/wp-content/uploads/2026/10/Octoverse2026_BlogSpotlight_2.jpg) · [PDF de prensa](https://sbs-comms.github.io/press-kit/clients/github/assets/report/github-octoverse-2026.pdf) · [Paquete de gráficos](https://sbs-comms.github.io/press-kit/clients/github/assets/visuals/octoverse-2026-visuals.zip)

El JSON documenta cómo se digitalizó la figura. Para cada una de las 52 combinaciones de mes y serie, `markers` indica la visibilidad y, cuando pudo medirse, el centro gráfico. Se pudieron localizar 27 centros con precisión aproximada de un píxel. Los otros 25 se conservan como `null`. En los cruces y superposiciones, `series` reproduce la parte visible mediante trazos y contornos parciales. Los vértices están expresados en píxeles, con origen arriba a la izquierda. Para citar cifras de actividad, utiliza el CSV y el texto publicado por GitHub.

## Encuadre y lectura del gráfico

El encuadre incluye la rejilla, los dos ejes, las cuatro series y la leyenda a la derecha. El conjunto se reescala de forma uniforme y se centra en el lienzo. Junio aparece como un mes más en el eje horizontal.

Las coordenadas del JSON corresponden al JPG de GitHub, antes del reencuadre. En esa referencia, la rejilla se extiende aproximadamente de x = 104 a 1485 y de y = 341 a 960. Un mes equivale a unos 115 px en horizontal y una unidad de actividad relativa a unos 88,5 px en vertical.

La leyenda identifica *Commits* en naranja (`#FF9900`), *Actions jobs* en menta (`#8CF2A6`), *Pushes* en azul (`#0527FB`) y *Merged PRs* en lila (`#AE85FF`). Los colores se midieron sobre el JPG y están sujetos a su compresión. Los rótulos usan IBM Plex Mono como aproximación a la tipografía monoespaciada de la referencia. [Guía tipográfica de GitHub](https://brand.github.com/foundations/typography)

## Cómo citar la figura

GitHub Staff (2026). *GitHub activity accelerated through 2026*. En *Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents*. Reconstrucción vectorial a partir de la figura publicada por GitHub. [Publicación original](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
