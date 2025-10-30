Huella de Carbono - Proyecto React
Descripción

Esta página web educativa permite aprender sobre la huella de carbono, cómo reducirla, datos curiosos sobre el impacto ambiental y ofrece una calculadora interactiva para medir la huella personal. Además, incluye una sección de juego que simula un recolector de basura enfrentando desafíos y promoviendo la conciencia ambiental.

El diseño es moderno, atractivo y responsivo, con iconos, animaciones y secciones organizadas de forma profesional.

Tecnologías utilizadas

React (v18+)

React Router DOM (para navegación)

React Icons (iconos educativos)

CSS3 moderno (flexbox, grid, animaciones)

Vite (entorno de desarrollo rápido)

Instalación

Clona el repositorio:

git clone <URL_DEL_REPOSITORIO>
cd <NOMBRE_DEL_PROYECTO>


Instala las dependencias:

npm install


Instala react-icons (si no se instaló automáticamente):

npm install react-icons


Inicia el servidor de desarrollo:

npm run dev


Abre tu navegador en http://localhost:5173 (o la URL que indique Vite).

Estructura del proyecto
src/
├─ components/
│  ├─ Home.jsx          # Página principal con toda la información
│  ├─ Navbar.jsx        # Barra de navegación
│  ├─ Footer.jsx        # Pie de página
│  ├─ Calculadora.jsx   # Componente de calculadora de huella de carbono
├─ App.jsx              # Configuración de rutas y layout principal
├─ main.jsx             # Punto de entrada
├─ styles.css           # Estilos globales

Navegación

Inicio (/): Información sobre la huella de carbono, tips para reducirla, datos curiosos y la sección de juego.

Calculadora (/calculadora): Permite calcular tu huella personal y ver recomendaciones para reducirla.

La navegación se realiza desde el Navbar, y el botón en la sección Hero también redirige a la calculadora.

Uso

Explora la página principal para aprender sobre la huella de carbono.

Haz clic en "Calcula tu huella" para acceder a la calculadora y obtener tu impacto personal.

Revisa la sección de juego para interactuar con el contenido educativo de manera divertida.

Personalización

Puedes agregar tu juego interactivo en la sección game-section dentro de Home.jsx.

La calculadora se puede ampliar agregando más categorías de consumo (transporte, alimentación, energía, etc.).

Los estilos están en styles.css y se pueden modificar para cambiar colores, animaciones y layout.

Notas importantes

Asegúrate de tener Node.js y npm instalados.

El proyecto usa React Router DOM, por lo que las rutas deben coincidir exactamente (/calculadora).

Si usas iconos, instala react-icons para evitar errores de importación.

Contribuciones

Puedes contribuir mejorando estilos, agregando nuevas secciones, animaciones o expandiendo la calculadora de huella de carbono.
