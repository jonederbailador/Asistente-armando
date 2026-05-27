<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Asistente PEA — Documentación técnica

Breve descripción
- Proyecto frontend construido con React + Vite (TypeScript). Provee una interfaz para asistentes virtuales (Gemini Live) y carga contenido académico desde archivos Markdown.

Requisitos
- Node.js 18+ (recomendado)
- npm

Instalación (desarrollo)
1. Clona el repositorio y entra al directorio del proyecto:

    `cd Asistente-armando`

2. Instala dependencias:

    `npm install`

3. Crea un archivo de entorno (opcional) y añade claves necesarias:

    - `GEMINI_API_KEY` — clave de API para Gemini (si la usas para features de voz/IA).

    Ejemplo: crea `.env.local` con:

    `GEMINI_API_KEY=tu_api_key_aqui`

Ejecución en desarrollo
- Ejecuta el servidor Vite:

   `npm run dev`

- Si el puerto 3000 está en uso, Vite puede probar otro puerto automáticamente. Para forzar un puerto concreto:

   `npm run dev -- --port 3002`

Compilación y vista previa (producción)
- Generar build optimizado:

   `npm run build`

- Servir la build localmente (preview):

   `npm run preview`

Archivos importantes y estructura
- `App.tsx` — componente raíz de la aplicación.
- `vite.config.ts` — configuración de Vite y alias.
- `tsconfig.json` — configuración de TypeScript.
- `vite-PEA.d.ts` — declaraciones para importar archivos Markdown (`*.md?raw`).
- `PensamientosPEA/` — carpeta con los documentos Markdown usados como base de conocimiento.

Librerías principales
- `react`, `react-dom`: UI.
- `vite`: bundler y dev server.
- `@vitejs/plugin-react`: soporte React en Vite.
- `lucide-react`: iconos.
- `pdf-parse`: parsing de PDFs (si aplicable).
- `@google/genai`: integración con APIs de Google GenAI (si se usa).

Tipos y configuraciones de TypeScript
- Instalar definiciones para React si el editor muestra errores:

   `npm install -D @types/react @types/react-dom`

- El proyecto incluye `vite-PEA.d.ts` para permitir `import archivo.md?raw` como `string`.

Variables de entorno
- `GEMINI_API_KEY` — (opcional) para conectar con servicios de voz/IA.

Problemas comunes y soluciones rápidas
- Error "puerto en uso": especifica otro puerto o mata el proceso que ocupa el puerto (Windows):

   - Buscar proceso que escucha en un puerto:

      `netstat -ano | findstr ":3000"`

   - Ver procesos Node activos:

      `tasklist /fi "imagename eq node.exe"`

   - Iniciar Vite en otro puerto:

      `npm run dev -- --port 3002`

- Error de tipos React/JSX en editor: instala `@types/react` y `@types/react-dom` (ver arriba).
- Importación de `*.md?raw` marcada: se declara en `vite-PEA.d.ts` — asegúrate de que el archivo existe y está incluido por TypeScript.

Comandos útiles resumen
- `npm install` — instalar dependencias
- `npm run dev` — iniciar servidor de desarrollo
- `npm run dev -- --port 3002` — forzar puerto
- `npm run build` — compilar producción
- `npm run preview` — servir la build localmente

Despliegue
- Para desplegar en un host estático (Netlify, Vercel, Surge): compila con `npm run build` y sube el contenido de `dist/`.
- Para servicios que usan contenedores, crea una imagen que instale dependencias y ejecute `npm run build` y sirva `dist/` con un servidor estático.

Contacto y notas
- Si usas claves de API, no las subas al repositorio. Añádelas a variables de entorno del host de despliegue.

---

Archivo actualizado automáticamente por el asistente.

