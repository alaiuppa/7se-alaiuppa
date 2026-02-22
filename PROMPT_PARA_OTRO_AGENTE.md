# Prompt para otro agente (copiar/pegar)

Quiero que construyas un **MVP funcional** de un generador de presentaciones para docentes usando **HTML, CSS y JavaScript**, orientado a crear diapositivas rápidamente con ayuda de IA.

## Objetivo de producto
Crear una app web local que permita:
1. Escribir una instrucción en lenguaje natural (tema, público, duración, estilo).
2. Generar una presentación estructurada en formato JSON.
3. Renderizarla automáticamente como diapositivas usando **Reveal.js**.
4. Aplicar plantillas visuales reutilizables (temas CSS).
5. Guardar/cargar presentaciones para reutilizarlas.

## Stack y librerías
- Frontend: HTML + CSS + JavaScript (vanilla).
- Motor de slides: **Reveal.js**.
- Sin backend obligatorio en esta versión (todo local).

## Entregables mínimos
Implementá estos archivos (o equivalentes):
- `index.html`
- `styles/base.css`
- `styles/themes/academico-claro.css`
- `styles/themes/academico-oscuro.css`
- `js/app.js`
- `js/slideRenderer.js`
- `js/templates.js`
- `data/sample-presentation.json`
- `README.md` con instrucciones de uso.

## Requisitos funcionales (MVP)
1. **UI básica** con:
   - Un textarea para pegar prompt o contenido.
   - Un selector de tema.
   - Botón “Generar desde JSON”.
   - Botón “Cargar ejemplo”.
2. **Modelo de datos JSON** para presentación con:
   - `title`, `theme`, `slides[]`.
   - Tipos de slide: `title`, `bullets`, `two-columns`, `quote`, `image-focus`.
3. **Render dinámico**:
   - Convertir JSON a secciones Reveal.js.
   - Reinicializar Reveal al regenerar.
4. **Plantillas visuales reutilizables**:
   - Al menos 2 temas CSS bien diferenciados.
5. **Validación básica**:
   - Mensajes de error si falta estructura mínima.

## Formato esperado del JSON
Usá este esquema orientativo:

```json
{
  "title": "Clase de ejemplo",
  "theme": "academico-claro",
  "slides": [
    { "type": "title", "title": "Regresión Lineal", "subtitle": "Introducción" },
    { "type": "bullets", "title": "Objetivos", "bullets": ["Entender el modelo", "Interpretar coeficientes"] },
    { "type": "two-columns", "title": "Supuestos", "left": ["Linealidad", "Independencia"], "right": ["Homoscedasticidad", "Normalidad"] },
    { "type": "quote", "quote": "Todos los modelos son incorrectos, pero algunos son útiles.", "author": "George Box" },
    { "type": "image-focus", "title": "Ejemplo visual", "imageUrl": "https://picsum.photos/1200/700", "caption": "Relación entre variables" }
  ]
}
```

## Criterios de calidad
- Código claro, modular y comentado donde haga falta.
- Evitar dependencias innecesarias.
- Diseño prolijo y legible para contexto académico.
- README con:
  - cómo abrir el proyecto,
  - cómo usar el JSON,
  - cómo agregar nuevos tipos de diapositiva,
  - cómo crear nuevos temas.

## Extras (si llegás)
- Botón “Exportar HTML”.
- Campo “notas del presentador” por diapositiva.
- Modo impresión PDF de Reveal.js.

## Importante
- Entregá primero una versión simple funcionando end-to-end.
- Luego iterá mejoras pequeñas.
- Si algo no está implementado, dejá TODOs explícitos y razonables.
