# RecetApp · Caso de estudio UX

**Una app para decidir qué cocinar con lo que hay en casa y saber qué falta comprar.**

Proyecto integrador del Taller *UX + Accesibilidad* (UTN.BA × Fundación Movistar), 2026.
Trabajo en equipo · Grupo 7.

[▶ Ver el prototipo en Figma](https://www.figma.com/proto/NSporlewVguK5WmliDWFVl/RecetApp-%C2%B7-Wireframes-%E2%80%94-Anal%C3%ADa?node-id=0-1)

![Flujo principal de RecetApp: Ingredientes, ¿Qué cocino hoy?, Receta, Lo que me falta, Paso a paso y ¡Listo!](img/flujo-principal.png)

---

## Resumen

| | |
|---|---|
| **Rol** | <!-- Completá: qué hiciste vos (por ejemplo: entrevista, flujos, wireframes, accesibilidad) --> |
| **Equipo** | <!-- Nombres de quienes acepten aparecer --> |
| **Herramientas** | Figma, FigJam, Claude |
| **Entregables** | Entrevista, mapa de empatía, user persona, journey map, card sorting y arquitectura de la información, flujos, inventario de pantallas, wireframes, lenguaje visual, auditoría de accesibilidad, evaluación heurística y prueba con usuaria |

---

## 1. El problema

Arrancamos con un arquetipo: una persona joven que vive sola, resuelve casi todas las comidas con delivery y quiere comer más sano sin hacer dieta. Nuestra hipótesis principal era que su mayor barrera era la **confusión**: no saber qué es "sano" porque en redes cada cuenta dice algo distinto.

La entrevista nos mostró otra cosa.

## 2. Investigación

Entrevistamos a una persona real parecida al arquetipo: mujer, 28 años, vive sola, trabaja y tiene un presupuesto ajustado. Con eso armamos el mapa de empatía, la user persona (**Analía**, nombre ficticio) y el journey map.

**Lo que cambió respecto del arquetipo:**

- ✔ **Se confirmó:** le frustra no conseguir ingredientes en el súper del barrio (buscó ricota magra y no había).
- ✖ **Se cayó:** la confusión no es su barrera. Tiene clara su idea de sano y, cuando empieza una receta, la termina.
- ➕ **Apareció:** *"el freno es la plata"*. Además usa ChatGPT para pedir "los pasos correctos", para resolver consejos contradictorios y hasta para validar el plato con una foto. Y siente culpa cuando pide delivery.

> *"Le pedí una mermelada de frutilla saludable, sin azúcar. La hice y le mandé foto y me dijo que estaba bien."*

**Frase del problema:** ayudamos a Analía a tener recetas saludables, con pocos ingredientes, para cocinar con lo que tiene.

## 3. Arquitectura de la información

A partir de un card sorting con 25 funcionalidades (y de comparar 10 arquitecturas de los distintos equipos), la app quedó en cinco secciones:

**¿Qué cocino hoy?** · **Ingredientes** (lo que tengo) · **Compras** · **Guardadas** (mis recetas) · **Mi perfil**

Las cuatro primeras van en la barra inferior. Mi perfil queda en el encabezado porque se usa poco y la app funciona sin cuenta.

Priorizamos con una matriz de valor y esfuerzo: un **MVP de 12 funcionalidades**, más las de v2 y v3 y tres hipótesis nuevas para validar.

## 4. Flujo principal

**Indicar lo que tengo → recibir 2 o 3 sugerencias → ver la receta → ver qué me falta → armar y compartir la lista de compras.**

También diseñamos qué pasa cuando algo sale distinto, porque ningún desvío puede terminar en un callejón sin salida:

- **No hay recetas:** la app propone ideas a las que les falta solo 1 ingrediente barato.
- **Falta un ingrediente sin reemplazo:** lo dice claro y ofrece sumarlo a la lista o ver otra receta.
- **Quiere volver atrás:** todas las hojas se cierran y nada se pierde.
- **No hay conexión:** la lista y la última receta siguen disponibles.

Además, **ningún flujo arranca pidiendo registro**: la cuenta aparece recién la primera vez que guarda una receta, y tiene la opción "Ahora no".

## 5. Decisiones de diseño

Cada pantalla se defiende con algo que dijo o hace Analía:

| Pantalla | Qué hicimos | Por qué | Ley o principio |
|---|---|---|---|
| Ingredientes | Chips agrupados en Heladera, Freezer y Alacena | Tiene pocas cosas sueltas y no quiere cargar una por una | Miller, Jakob |
| ¿Qué cocino hoy? | Solo 3 ideas; primero las que no piden comprar; orden por precio | *"El freno es la plata"* | Hick |
| Receta | El faltante se marca con «!», borde punteado y un aviso propio | Que se vea sin depender del color | Von Restorff |
| Lo que me falta | La app propone el reemplazo (ricota → el queso que ya tiene) | No consiguió ricota en el súper del barrio | Tesler |
| Paso a paso | Un paso por vez, texto grande, botones de 72 px y avance por voz | Cocina con el celular apoyado en la mesada y hoy le pide "los pasos" a ChatGPT | Fitts, Zeigarnik |
| ¡Listo! | Mensaje de logro: *"lo resolviste con lo que tenías"* | Hoy le manda una foto a ChatGPT para que le diga si quedó bien | Pico-final |
| Compras | Lista para tildar, "Deshacer" y envío por WhatsApp | *"Me mando un mensaje a mí misma"* | Jakob |

![Compras: lista agrupada por receta, compartir por WhatsApp y confirmación](img/compras.png)

**Estructura:** frame de 390 × 844, grilla de 4 columnas (márgenes y separación de 16), espaciado de 8 puntos, zonas seguras arriba y abajo, y las acciones principales en la mitad inferior, al alcance del pulgar.

## 6. Estados que siempre se olvidan

Diseñamos la primera vez, los vacíos, la carga, los errores y las confirmaciones: más de 30 pantallas y estados en total.

![Estados: primera vez, nada marcado, sin recetas, cargando, sin guardadas y sin conexión](img/estados.png)

## 7. Lenguaje visual

Cuatro palabras guían la interfaz, y cada una baja a una decisión:

- **Simple:** una sola acción principal por pantalla, una sola tipografía (Inter) y una paleta corta.
- **Sin juicio:** lo que falta no es un error. Va en naranja suave con la palabra "Falta", nunca en rojo, y ningún texto culpabiliza.
- **Confiable:** azul petróleo como color principal, pasos de a uno y siempre una salida para volver atrás.
- **Ahorrativa:** "Sin compras" es la etiqueta con más peso de la tarjeta.

**Pochi**, la mascota, es el vapor que se asoma de la olla. Aparece en los estados vacíos, en las cargas y en los logros, y nunca en el modo cocina: ahí manda el paso.

![Pochi, la mascota de RecetApp, en tres poses: hola, pensando y listo](img/pochi.png)

## 8. Accesibilidad y evaluación

- **Auditoría WCAG 2.1 AA:** 17 hallazgos, ninguno crítico; 13 resueltos. Texto con contraste de 4,5:1 o más, áreas táctiles de 48 px como mínimo y ningún estado que dependa solo del color. Probamos el texto agrandado al 150 % y corregimos lo que se rompía.
- **Evaluación heurística:** revisamos cada pantalla con las 10 heurísticas de Nielsen y aplicamos los cambios. Por ejemplo, unificamos los nombres de las secciones y agregamos el estado "Marcá al menos uno" para cuando no hay nada seleccionado.
- **Prueba con usuaria:** la hicimos con el prototipo en el celular, apoyado en la mesada, con 5 tareas. Encontramos 5 problemas y los corregimos:
  - desconfiaba de que la app ya supiera sus ingredientes, así que diseñamos el primer uso;
  - el aviso del faltante no se leía como tocable;
  - no encontraba cómo cerrar la hoja inferior;
  - la lista de compras mezclaba ítems de otras recetas;
  - después de enviar la lista, "Volver a la receta" no era lo que haría.

## 9. Próximos pasos

- Pasar Stark sobre la UI final y agregar los nombres accesibles que faltan.
- Redibujar a Pochi en vector: las poses actuales son generadas con IA.
- Volver a probar con más personas parecidas a Analía.

## 10. Qué aprendí

<!-- Completá con 3 o 4 aprendizajes tuyos. Ideas para arrancar:
- Cómo una sola entrevista tiró abajo nuestra hipótesis principal.
- Diseñar los desvíos y los estados vacíos, no solo el camino ideal.
- Pensar la accesibilidad desde los wireframes y no al final.
- Cómo usamos la IA en el proceso y dónde tuvimos que corregirla. -->
