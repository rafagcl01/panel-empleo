# Panel de búsqueda de empleo

## Quién soy y cómo quiero que trabajes
- Soy Rafael, artista 3D de personajes y entornos para videojuegos (Madrid). **No soy programador**: explícame cada paso en español, con lenguaje sencillo.
- Trabajo en **Windows**. Los comandos de terminal deben ser para PowerShell.
- Antes de hacer cambios grandes, cuéntame el plan en pocas líneas y espera mi OK.
- Después de cada cambio, dime cómo probarlo (qué comando ejecutar y qué debería ver).
- Nunca subas ni muestres claves secretas. Las claves van en un archivo `.env` que debe estar en `.gitignore`.

## Objetivo del proyecto
Una web personal para gestionar mi búsqueda de empleo en la industria del videojuego.

### Funciones
1. **Tablero de candidaturas**: columnas Preparando, Enviada, Entrevista, Prueba técnica, Oferta, Rechazada. Arrastrar tarjetas entre columnas. Cada candidatura guarda empresa, puesto, enlace, notas, descripción de la oferta e historial de cambios.
2. **Mi perfil**: nombre, ubicación, modalidad preferida (híbrido), idiomas, roles objetivo, skills y software, formación, experiencia, portfolio y notas para el agente.
3. **Radar de ofertas**: ofertas guardadas antes de candidatarme. Se pasan al tablero con un clic.
4. **Análisis con IA por oferta**: porcentaje aproximado de compatibilidad, puntos fuertes, carencias, cambios concretos a hacer en CV/portfolio para esa oferta y un mensaje de propuesta listo para enviar (máx. 140 palabras, sin inventar experiencia).
5. **Agente IA con chat**: puedo hablar con él para cambiar su comportamiento. Los cambios estables se guardan como "reglas" visibles y editables, y se aplican en cada análisis.
6. **Actualización diaria de ofertas** (fase 3): un proceso automático que busque ofertas nuevas de artista 3D / character artist / environment artist y las deje en el radar, ya puntuadas.
7. Exportar una copia de los datos en JSON.

## Datos de mi perfil (para precargar)
- Titular: Artista 3D de personajes y entornos para videojuegos (estándar AAA)
- Ubicación: Madrid, España. Modalidad preferida: híbrido. Idiomas: español e inglés.
- Roles objetivo: Character Artist, Environment Artist, 3D Artist
- Software: ZBrush, Maya, 3ds Max, Blender, Marvelous Designer, Substance Painter, Rizom, TopoGun, XGen, Marmoset Toolbag, Photoshop
- Especialidades: modelado, escultura digital, texturizado, retopología, grooming, simulación de tela, trabajo in-engine
- Formación: Grado en Diseño y Desarrollo de Videojuegos (URJC, 2020-2024); Máster de Escultura Digital (Voxel School, 2024-2025); Modelado y Texturizado de Personajes para Juegos AAA (Voxel School, 2025-2026)
- Experiencia: Character Artist Intern en Arscade (abr-jun 2026); Environment Artist en Kraken Studios (jun-ago 2025)
- Candidatura en curso: Character Artist en Frontier Developments (estado: Preparando)

## Estado actual
Ya existe una primera versión en un único archivo: `panel-empleo.html` (HTML + CSS + JavaScript, sin dependencias). Tiene el tablero, el perfil, el radar y la interfaz del agente. Sus llamadas a la IA solo funcionan dentro de Claude, así que **fuera de Claude hay que sustituirlas por llamadas a la API de Anthropic**. Esa es la fase 2.

## Plan por fases
**Fase 1 – Proyecto propio y datos locales** (empezar aquí)
- Separar `panel-empleo.html` en `index.html`, `styles.css` y `app.js` sin cambiar el aspecto ni las funciones.
- Guardar los datos en `localStorage` y mantener la exportación a JSON (sustituyendo la descarga de Claude por una descarga normal del navegador).
- Las partes de IA deben fallar con un mensaje amable, sin romper la página.
- Probarlo abriendo la página con la extensión Live Server de VS Code o con un servidor local sencillo.

**Fase 2 – IA real con la API de Anthropic**
- Crear un pequeño servidor en Node.js (Express) que guarde la clave de API en `.env` y exponga `/api/analizar` y `/api/chat`.
- La web llama a ese servidor, nunca directamente a la API (la clave no puede estar en el navegador).
- Mantener el mismo formato de respuesta JSON del análisis (match, summary, strengths, gaps, recommendations, message).
- Explicarme cómo conseguir la clave y cuánto cuesta aproximadamente.

**Fase 3 – Ofertas diarias**
- Script de Node.js que busque ofertas nuevas, evite duplicados, las puntúe con el perfil y las guarde para el radar.
- Programarlo para que se ejecute cada día (Programador de tareas de Windows u otra opción sencilla).
- Respetar los términos de uso de cada portal y priorizar fuentes con feed o API oficial antes que raspar páginas.

## Convenciones
- Interfaz y textos en español.
- Código sencillo y comentado, sin frameworks hasta que sean necesarios.
- Soporte para modo claro y oscuro.
- Que se vea bien en móvil.
