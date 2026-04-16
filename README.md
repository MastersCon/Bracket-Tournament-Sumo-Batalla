# Sumo Batalla Bracket 🏆

Un visor de torneos cinemático en tiempo real (Modo Arena), diseñado para eventos y competiciones de robótica, e-sports o cualquier tipo de batalla 1v1.
Desarrollado y diseñado originalmente por **ArcadigHub**.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Vue/Alpine](https://img.shields.io/badge/Alpine.js-3.x-lightgrey)
![Tailwind](https://img.shields.io/badge/TailwindCSS-CDN-teal)

## 📸 Galería

Aquí tienes un vistazo de cómo se ve el bracket de Batalla en todo su esplendor:

<div align="center">
  <img src="screenshots/bracket_final.png" width="80%" alt="Vista Completa">
  <br>
  <em>Vista Global Mode Oscuro/Neón</em>
  <br><br>
  <img src="screenshots/bracket_champion.png" width="80%" alt="Campeón">
  <br>
  <em>Detalle de la Batalla Final y Corona</em>
</div>

## ✨ Características

- **Diseño Simétrico Inmersivo (Red Bull Style)**: Una estética de estilo "Arena" que resalta los enfrentamientos del Grupo A frente al Grupo B.
- **Glassmorphism y Efectos Neón**: Uso intensivo de CSS moderno, desenfoques y gradientes de vidrio oscuro.
- **Inteligencia De Fases**: 
  - **Fase de Grupos**: 2 Paneles divididos que listan todos los combates y actualizan a los ganadores en vivo.
  - **Batalla Final**: Los grupos desaparecen y la arena de combate muestra las Llaves Principales (A y B) acercándose al centro, resueltas con una majestuosa corona real dorada.
- **Auto-Sincronización (Polling)**: Configurado internamente con `Alpine.js` y `Axios` para re-obtener datos periódicamente, ideal para ser proyectado sin necesidad de tocar el navegador.
- **Modo Proyector**: Pulsa la tecla `F` en el navegador para activar la pantalla completa instantáneamente.

## 🧪 Generador para Usuarios No-Técnicos (NUEVO)

¿No sabes cómo editar JSON o conectar bases de datos? ¡No hay problema! 

Hemos incluido el archivo **`generador.html`**. 
Si lo abres en tu navegador (solo dándole doble clic), verás un panel de control interactivo donde puedes escribir los nombres de tus equipos, elegir en qué fase del torneo te encuentras, e ir pasando a los ganadores hasta coronar al campeón.

Al terminar, simplemente dale al botón **"Descargar data.json"** y reemplaza el archivo descargado en esta misma carpeta. Tu `index.html` leerá inmediatamente tus campeones.

## 🚀 Instalación y Uso Rápido

El visor ha sido extraído a su forma más cruda y universal. No se necesitan compiladores (Webpack/Vite) ni frameworks backend.
Usa **TailwindCSS por CDN** y **Alpine.JS por CDN**.

1. Clona o descarga este repositorio.
2. Abre tu terminal en esta carpeta y corre un servidor local básico:
   ```bash
   npx serve
   # O si usas PHP:
   php -S localhost:8000
   ```
3. Navega a `http://localhost:8000` (o donde apunte tu servidor local) y verás el Bracket funcionando de manera automática utilizando los datos falsos proveídos en `data.json`.

*(Nota: Aunque es HTML puro, debes correrlo a través de un localhost/servidor web debido a que los navegadores bloquean las peticiones XMLHttpRequest/Axios mediante el protocolo `file://`)*

## 🔗 Integración con tu propia API

Para usar este bracket con tu base de datos real, edita la línea 240 del archivo `index.html`:

```javascript
// Cambia esto:
axios.get('data.json')

// Por la URL de tu API:
axios.get('https://tu-dominio.com/api/tournament-data')
```

### Estructura de Respuesta API (Ejemplo)

Tu servidor solo debe responder con una estructura JSON similar a la de `data.json`:

```json
{
    "success": true,
    "current_phase": "groups | semifinals | final | completed",
    "tournament": {
        "id": 1,
        "name": "Título de tu Evento",
        "status": "active | completed",
        "structure_data": {
            "groups": { ... },
            "semifinals": [ ... ],
            "final": { ... }
        }
    }
}
```

## 📜 Licencia

Este proyecto está bajo la licencia MIT. Eres libre de usarlo, modificarlo y desplegarlo en tus propios proyectos, incluso comerciales, dando siempre crédito a la versión original.

**Desarrollado con pasión visual por [ArcadigHub](https://github.com/ArcadigHub).**
