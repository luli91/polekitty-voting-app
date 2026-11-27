# 🐾 PoleKitty - Sistema de Votación Oficial

Sistema web interactivo desarrollado para la votación en vivo de competencias y muestras de pole dance, con estética brutalista en blanco y negro, panel de administración en tiempo real y efectos de celebración.

## 🚀 Tecnologías Utilizadas
- **Next.js** (App Router)
- **Supabase** (Base de datos PostgreSQL y suscripciones Realtime)
- **Tailwind CSS** & **Shadcn UI**
- **Canvas Confetti** para celebraciones en vivo

## ✨ Características Principales
- **Votación de Top 3:** Selección ordenada de las competidoras con restricción de un voto por dispositivo.
- **Sincronización en Tiempo Real:** Actualización automática de la tabla de posiciones en el panel de administración a medida que ingresan los votos.
- **Panel de Resultados (`/resultados`):** Visualización de resultados en vivo, diseño adaptado para proyectores y botón de anuncios con pantalla gigante de campeona.
- **Identidad Visual Personalizada:** Fondos estilizados y soporte para fotografías individuales de las participantes.

## ⚙️ Configuración y Despliegue
1. Clonar el repositorio.
2. Instalar dependencias con `npm install`.
3. Configurar las variables de entorno en un archivo `.env.local`:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=tu_url_de_supabase
   NEXT_PUBLIC_SUPABASE_ANON_KEY=tu_clave_anonima