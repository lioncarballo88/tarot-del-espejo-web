# Tarot del Espejo — versión web

Página web de prueba del Tarot del Espejo (Black Pixel). Reutiliza el mismo
backend de la app Android: Supabase (proyecto tarotjung), función
`generate-reading`, con inicio de sesión anónimo (1 lectura gratuita por
visitante, igual que en la app).

## Contenido
- `index.html` — toda la app (diseño dorado sobre negro, flujo pregunta →
  tirada El Espejo / El Viaje → mazo completo → revelado animado → lectura).
- `cartas/` — los 22 arcanos mayores (Conver 1760, WebP) + `reverso.webp`.

## Publicar en Vercel (gratis)
1. Crea un repo nuevo en GitHub, p. ej. `tarot-del-espejo-web`.
2. Sube `index.html` y la carpeta `cartas/` a la raíz del repo
   (github.com → repo → Add file → Upload files; se puede arrastrar la carpeta).
3. En vercel.com → Add New → Project → importa el repo → Deploy
   (sin configuración: es HTML estático).
4. Vercel te da la URL pública, p. ej. `https://tarot-del-espejo-web.vercel.app`.

## Después
- Agregar en la página del proyecto en Black Pixel
  (bpmkt.netlify.app/proyectos/tarot-del-espejo/) un botón
  «Probar la app web» que apunte a la URL de Vercel.

## Notas
- La clave publishable de Supabase va dentro de `index.html`: es pública por
  diseño (la misma clase de clave que lleva la app Android).
- La pregunta del usuario se muestra en pantalla pero aún NO viaja al
  servidor (igual que en la app hoy); la lectura se genera con tirada + cartas.
- Internamente el servidor usa las claves LA_CRUZ (El Espejo) y
  LA_CRUZ_CELTA (El Viaje); en pantalla solo se ven los nombres nuevos.
