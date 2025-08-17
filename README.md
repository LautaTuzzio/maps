# 🗺️ Rastreo en Tiempo Real + Mashup 🎵

Este proyecto es una aplicación web que combina la funcionalidad de Google Maps con elementos multimedia para crear una experiencia interactiva de seguimiento en tiempo real. La aplicación permite a los usuarios ver su ubicación actual en un mapa, obtener direcciones y disfrutar de efectos de sonido personalizados.

## 🌟 Características

- Mapa interactivo de Google Maps con seguimiento en tiempo real
- Visualización de coordenadas y dirección actual
- Botón para obtener la ubicación actual del usuario
- Efectos de sonido al actualizar la ubicación
- Diseño responsive que funciona en dispositivos móviles
- Modo de simulación para pruebas sin GPS
- Interfaz de usuario intuitiva y atractiva

## 🚀 Cómo usar

1. **Obtener una API Key de Google Maps**
   - Ve a la [Google Cloud Console](https://console.cloud.google.com/)
   - Crea un nuevo proyecto o selecciona uno existente
   - Habilita la API de Maps JavaScript y la API de Geocodificación
   - Crea una clave de API y reemplázala en el archivo `index.html`

2. **Preparar el archivo de audio**
   - Coloca tu archivo de sonido en la carpeta `assets/`
   - Asegúrate de que el nombre del archivo coincida con el especificado en `index.html` (por defecto: `sonido_mashup.mp3`)

3. **Abrir la aplicación**
   - Abre el archivo `index.html` en tu navegador web
   - Haz clic en "Obtener Mi Ubicación" para comenzar el seguimiento
   - Usa el botón "Reproducir Sonido" para probar los efectos de audio

## 🛠️ Tecnologías utilizadas

- HTML5
- CSS3 (con variables CSS y diseño responsive)
- JavaScript (ES6+)
- Google Maps JavaScript API
- Geolocation API del navegador
- Web Audio API

## 📂 Estructura del proyecto

```
maps/
├── assets/
│   └── sonido_mashup.mp3    # Archivo de audio para efectos de sonido
├── index.html               # Archivo principal HTML
├── styles.css               # Estilos CSS
└── README.md                # Este archivo
```

## 🔧 Personalización

### Cambiar el sonido
1. Reemplaza el archivo `assets/sonido_mashup.mp3` con tu propio archivo de audio
2. Asegúrate de que el nombre del archivo coincida en el atributo `src` del elemento `<audio>` en `index.html`

### Modificar estilos
Los estilos principales están definidos en `styles.css` usando variables CSS para facilitar la personalización. Puedes modificar los colores, fuentes y tamaños editando las variables en la sección `:root`.

## 🌐 Despliegue

Para desplegar la aplicación en un servidor web:

1. Sube todos los archivos a tu servidor web
2. Asegúrate de que la API Key de Google Maps esté configurada correctamente
3. Verifica que las rutas a los archivos sean correctas

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.
