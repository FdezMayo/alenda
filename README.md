# alenda · prototipo para pruebas de usuario

Prototipo navegable de la app **alenda** ("diseñada para cuidar de quienes cuidan"), construido a partir del diseño en Figma/PDF.
Es una web estática sin dependencias ni paso de build: HTML, CSS y JavaScript en `index.html` más las imágenes y vídeos de `assets/`.

## Qué incluye

- Intro animada (vídeo del abrazo) → acceso → registro en 3 pasos (tú, a quién cuidas, datos de registro)
- **Test de autorreflexión** de 8 ítems en positivo, respuestas 2/1/0, puntuación 0–16 y tres mensajes:
  - 11–16: "Estás cuidando sin dejar de cuidarte"
  - 6–10: "El cuidado te está pidiendo mucho"
  - 0–5: "Estás soportando mucha carga. Es momento de pedir ayuda"
- Diseño responsivo: una columna con barra inferior en móvil y barra lateral a partir de 900 px
- Inicio con calendario de hoy y próximas citas, píldoras en carrusel horizontal (flechas, arrastre y rueda) y "Gente que te puede ayudar" al final
- Calendario con vistas Semana / Mes / Agenda, navegación entre semanas y meses, citas por tipo, color personalizable y visibilidad privada o compartida con quienes cuidan
- Canal de apoyo con teléfonos (Teléfono de la Esperanza, Cruz Roja Te Escucha, 024 y 112) y secciones "Próximamente"
- Visita guiada por pantalla (botón ⓘ): resalta cada parte y oscurece el resto
- Píldoras informativas: «Para cuidarte» es la pestaña principal, con Hazle partícipe, Cuida tu espalda y Transferencias cama‑silla. Cada tarjeta de la píldora tiene su animación (enfermera, paciente y mobiliario articulados en SVG); el resto de temas aparece como "Próximamente"
- Calendario filtrable por persona: todos los calendarios, solo mis citas o el de cada persona a cargo
- Perfil, persona dependiente y Ayudas para ti
- Edad y género se recogen en el registro y se guardan junto a cada resultado del test

Los datos (registro, resultados, favoritas, citas) se guardan **solo en el navegador** (`localStorage`). El menú ⋮ → "Reiniciar el prototipo" lo borra todo.
Para acceder sin registrarse vale cualquier correo y contraseña (usuario de ejemplo: Paula).

## Probar en local

```bash
npx serve .
# o
python3 -m http.server 8000
```

## Subir a git y desplegar en Vercel

```bash
git init
git add .
git commit -m "Prototipo alenda v0.1"
git branch -M main
git remote add origin git@github.com:<tu-org>/alenda-prototipo.git
git push -u origin main
```

En Vercel: **Add New → Project → Import** el repositorio. Framework preset: **Other**, sin build command y con output directory vacío (raíz). Cada push a `main` publica una versión nueva; cada rama o PR genera su propia URL de preview para revisión.

Con la CLI también vale:

```bash
npm i -g vercel
vercel        # preview
vercel --prod # producción
```

## Animaciones de las píldoras

Cada tarjeta de las píldoras tiene una animación, y la portada de cada píldora es un fotograma de una de ellas.

- `fuentes/figuras/`: figuras originales (enfermera, paciente, paciente sentado y elementos).
- `fuentes/extraer_figuras.py`: divide las figuras en piezas articuladas (brazo/antebrazo, muslo/pierna/pie, torso, cabeza) y genera el bloque `<defs>` del sprite de `index.html`.
- `fuentes/motor-animacion.js`: motor propio con cinemática inversa (los pies se quedan fijos al agacharse o sentarse), ciclo de paso ligado a la distancia, respiración y parpadeo.
- `fuentes/escenas.js`: las 17 escenas como fotogramas clave, y la portada de cada píldora (`COVER`).

Ambos scripts van ya copiados dentro de `index.html`. Si cambias una figura:

```bash
python3 fuentes/extraer_figuras.py fuentes/figuras defs.svgfrag
```

y sustituye el bloque `<defs>` del sprite de `index.html`; si cambias el motor o las escenas, sustituye el bloque `<script>` que los contiene.

## Estructura

```
index.html      la app completa (vistas, estilos y lógica)
assets/         fotos, degradado del perfil y vídeos del logo
vercel.json     cabeceras y caché de assets
.vercelignore   deja fuera del despliegue fuentes/ y este README
fuentes/        figuras SVG originales, escenas y script de extracción
```

Rutas con hash: `#acceso`, `#registro-1`, `#test-intro`, `#test`, `#resultado`, `#inicio`, `#pildoras`, `#pildora-hazle-participe`, `#calendario`, `#perfil`, `#apoyo` (canal de apoyo), `#ayudas`.

## Contenido del test

Herramienta de autorreflexión inspirada en las dimensiones habituales de la sobrecarga (tiempo propio, salud física, salud emocional, relaciones sociales, economía, sensación de control). **No es un instrumento validado** y así se indica en la app.
