# Trivia · Búsqueda Sistemática en Ciencias de la Salud

Trivia interactiva por clases del **Doctorado en Ciencias de la Salud (UNAC)**, creada para que el estudiantado autoevalúe los contenidos del curso de búsqueda sistemática.

**Autor:** Dr. Joshuan J. Barboza Meca · Investigador Distinguido RENACYT · Miembro Cochrane
ORCID: 0000-0002-2896-1407 · SCOPUS ID: 57204457871

## Qué hace

- Una pestaña por clase: **Clase 1 (Fundamentos y PICO)**, **Clase 2 (Fuentes de información)**, **Clase 3 (Vocabulario controlado)** y **Clase 4 (Sintaxis y traducción)**.
- Banco de **80 preguntas** (20 por clase) con niveles **básico / intermedio / avanzado**.
- En cada ronda la trivia **baraja el banco y escoge 6, 10 o todas** las preguntas al azar, así que casi nunca se repiten.
- Al responder, muestra un **fundamento extenso (≈200–230 palabras)** del porqué de la respuesta, con la **fuente o guía** de referencia.
- Filtro por nivel de dificultad y resumen final con puntaje.

## Archivos

| Archivo | Función |
|---|---|
| `index.html` | Interfaz y motor de la trivia (diseño, lógica, feedback). |
| `preguntas.js` | Banco de preguntas (`window.PREGUNTAS`). **Edita aquí para ampliar el repertorio.** |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll. |
| `README.md` | Este archivo. |

## Publicar en GitHub Pages (subir tal cual)

1. Crea un repositorio nuevo en GitHub (p. ej. `trivia-busqueda-sistematica`).
2. Sube **los cuatro archivos** de esta carpeta tal cual (`index.html`, `preguntas.js`, `.nojekyll`, `README.md`).
3. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
4. Espera ~1 minuto. Tu trivia quedará disponible en
   `https://<tu-usuario>.github.io/<nombre-del-repo>/`

> Importante: mantén `index.html` y `preguntas.js` en la **misma carpeta**, porque el HTML carga el banco con `<script src="preguntas.js">`.

## Ampliar el repertorio (para que nunca se repitan)

Abre `preguntas.js` y agrega objetos al arreglo. Cada pregunta tiene esta forma:

```js
{
  "sec": "c1",                 // c1, c2, c3 o c4 (clase)
  "lvl": "intermedio",         // basico | intermedio | avanzado
  "q": "Enunciado de la pregunta…",
  "opts": ["Opción A","Opción B","Opción C","Opción D"],
  "correct": 1,                 // índice 0–3 de la opción correcta
  "why": "Fundamento extenso de 200–300 palabras…",
  "src": "Clase X · referencia o guía"
}
```

Cuantas más preguntas agregues por clase, menor será la probabilidad de repetición al escoger 6 o 10. No hay que tocar `index.html`.

## Probar en local

Abre `index.html` directamente en el navegador (doble clic). Si tu navegador bloquea el `script src` por seguridad al abrir como archivo, sirve la carpeta con un servidor simple:

```bash
python3 -m http.server 8000
# luego visita http://localhost:8000
```
