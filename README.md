# Tasca Los Genetos · prototipo web

Prototipo de portada para una tasca. Incluye carta en la propia página, galería, servicios e información de contacto. El repositorio original arrastra una plantilla de workspace; no debe confundirse el código visible con una release comercial reproducible.

## Estado real · 8 de diciembre de 2026

- **GitHub:** código fuente público en la rama `main`. El nombre del documento está en español y menciona Tasca Los Genetos; el manifiesto conserva `@workspace/sabor-urbano`, referencia de plantilla.
- **Producto:** portada, carta estática en el código, galería con ampliación, testimonios, información de ubicación y botones de llamada. No hay un motor de reservas ni pedidos confirmados.
- **Contenido:** el ejemplo contiene platos como ceviche, tartar y risotto y etiquetas dietéticas. No tratar precios, alérgenos, testimonios ni contacto del prototipo como datos comprobados del negocio.
- **Build:** en el árbol revisado no está el workspace que resuelve `workspace:*` y `catalog:`, ni un lockfile. Una instalación autónoma desde la raíz con npm no está garantizada; literalmente se declara una dependencia interna y paquetes de catálogo. Este bloqueo es anterior a la documentación.
- **Producción:** hay `vercel.json`, pero no se confirmó un despliegue vigente del proyecto en el equipo revisado. La presencia del archivo no certifica que el build funcione.

## Mapa del proyecto

| Ruta | Responsabilidad |
|---|---|
| `src/pages/Home.tsx` | Ensamblaje: Navbar, Hero, About, Menu, Gallery, Reservations, Testimonials, Location y Footer. |
| `src/App.tsx` | Router con Wouter y base Vite; inicia QueryClient, tooltips y toaster. QueryClient en el shell no demuestra que la carta lea una API. |
| `src/components/sections/Menu.tsx` | Categorías y datos locales con nombre, descripción, precio y etiquetas; estado para navegar categorías. |
| `src/components/sections/Gallery.tsx` | Galería de desplazamiento lateral con visor de imagen a pantalla completa. |
| `src/components/sections/Reservations.tsx` | Contenido acerca de reservas, comer en local y servicios. La acción es un enlace `tel:`; no crea registro ni confirma mesa. |
| `src/components/sections/Location.tsx`, `Testimonials.tsx` | Información geográfica y testimonios del prototipo, a validar antes de venderlo o enlazarlo. |
| `public/` | Nueve fotos `dish1.png`…`dish9.png`, favicon, imagen Open Graph y robots. |
| `index.html`, `src/index.css` | Metadatos de la SPA, estilos y marca. El documento declara `lang="en"` pese a tener principalmente contenido en español. |
| `vite.config.ts`, `vercel.json` | Reglas de build y despliegue. Vite exige `PORT` positivo y `BASE_PATH`; salida `dist/public` y fallback de SPA en Vercel. |

Tecnologías declaradas: React/TypeScript, Tailwind, Vite, Framer Motion, Lucide y componentes de UI basados en Radix. No se incluye servidor de negocio ni almacenamiento de pedidos.

## Cómo recuperar y probar el entorno

1. Recuperar el workspace original de pnpm que proveía el catálogo y `@workspace/api-client-react`, **o** convertir este repositorio en autónomo: inventariar imports realmente activos, sustituir referencias de catálogo por versiones compatibles, retirar únicamente dependencias que se compruebe que no se usan y generar lockfile. No adivinar versiones ni afirmar que el problema queda resuelto cambiando de npm a pnpm.
2. Con dependencias completas, usar Node moderno compatible con Vite y ejecutar los scripts declarados. En un shell POSIX:

```bash
PORT=3000 BASE_PATH=/ npm run dev
PORT=3000 BASE_PATH=/ npm run build
PORT=3000 BASE_PATH=/ npm run preview
```

3. Validar que el preset de Vercel usa el directorio correcto, las variables existen en sus entornos y que una URL desconocida muestra el estado esperado. No autopublicar el prototipo en un dominio del negocio.

## QA y prioridades

- **P0: compilación reproducible.** Conseguir instalación limpia, fijar un lockfile y hacer build a partir de un clon nuevo. Revisar origen de nombres de plantilla y recursos de Replit; separar muestras de componentes activos.
- **P0: validación comercial.** Sustituir platos, etiquetas dietéticas, reseñas y datos de ejemplo por contenido autorizado. Confirmar contacto y servicios, y evitar prometer «reserva online» mientras solo exista el enlace de llamada.
- **P1: navegación y accesibilidad.** Probar carta a 320/360/414 px, galería con enfoque y Escape, contraste, reducir animación si se solicita y ajustar `lang`/zoom móvil.
- **P1: rendimiento y SEO.** Optimizar y dimensionar fotos, revisar texto alternativo y tarjeta social con dominio final confirmado. No confundir robots permisivo con indexación.
- **P2: carta editable o QR.** Si se necesitan, definir una URL estable y una fuente única; validar cambios desde otro móvil. No reutilizar como permanente un QR de un prototipo sin un dominio persistente.
