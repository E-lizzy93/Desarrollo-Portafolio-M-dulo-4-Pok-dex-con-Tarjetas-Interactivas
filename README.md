Pokédex Interactiva — Portafolio Módulo 4
Este proyecto consiste en una aplicación web que consume la PokeAPI para mostrar información de los primeros 9 Pokémon. Se enfoca en el manejo de asincronía, manipulación del DOM y diseño responsivo utilizando Bootstrap 5.

🚀 Funcionalidades y Requisitos
La aplicación cumple con todos los objetivos del módulo:

Consumo de API: Uso de fetch con async/await para obtener datos de https://pokeapi.co/.

Carga en Paralelo: Implementación de Promise.all para optimizar la velocidad de respuesta al cargar los 9 Pokémon simultáneamente.

Visualización en Grilla: Diseño responsivo en una cuadrícula de 3×3 utilizando el sistema de columnas de Bootstrap (row y col-md-4).

Tarjetas Informativas: Cada card muestra el nombre capitalizado, imagen oficial , ID formateado y badges con los tipos.

Buscador en Tiempo Real: Filtro dinámico que busca por nombre dentro de la lista cargada en caché, mejorando la experiencia de usuario sin nuevas peticiones a la red.

🎨 Estados de la Interfaz (UX)

Siguiendo las mejores prácticas de desarrollo, la aplicación maneja tres estados visuales definidos en los mockups de referencia:

Carga (Skeleton Screen): Mientras se obtienen los datos, se muestra una estructura de carga animada que imita la posición de las tarjetas.

Éxito (Grid & Modal): Renderizado de la información. Al presionar "Ver más", se despliega un Modal con detalles adicionales como altura, peso y una descripción breve obtenida de pokemon-species.

Error (Alert): Si ocurre un fallo en la conexión o en la API, se presenta un mensaje de error claro mediante un alert estilizado de Bootstrap.

🛠️ Tecnologías Utilizadas
HTML5: Estructura semántica.

CSS3: Estilos personalizados para animaciones shimmer y efectos de tarjetas.

Bootstrap 5 (CDN): Framework para el diseño responsivo y componentes (Cards, Modals, Alerts).

JavaScript ES6+: Lógica de programación, manejo de promesas y manipulación del DOM

📂 Estructura del Proyecto

Desarrollo portafolio módulo 4 pokédex con tarjetas interactivas/
├── assets/        
|    └── css/styles.css
│    | __img
     |── js/      
|      └── app.js
|     
|____ index.html  
|_____README.md
   

   📸 Capturas de Evidencia

### Grilla Principal (3x3)
![Vista de la Grilla](./evidencias/grid.png)

### Detalle de Pokémon (Modal)
![Vista del Modal](./evidencias/modal.png)

### Estados de Carga y Error
![Vista del Skeleton](./evidencias/error.png)