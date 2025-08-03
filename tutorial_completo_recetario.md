# 📚 Tutorial Completo: Recetario Web con Firebase
## Aprende paso a paso cada línea de código

---

## 🎯 **¿Qué vamos a aprender?**

En este tutorial construiremos un recetario web completo desde cero, entendiendo:
- Cómo estructurar HTML semántico
- Cómo aplicar CSS moderno con Flexbox y Grid
- Cómo usar JavaScript ES6+ con módulos
- Cómo conectar con Firebase Firestore
- Cómo manejar eventos y DOM
- Cómo crear una aplicación web funcional

---

## 📋 **Requisitos previos**

- Conocimientos básicos de HTML, CSS y JavaScript
- Editor de código (VSCode recomendado)
- Cuenta de Google para Firebase
- Navegador web moderno

---

## 🚀 **Paso 1: Configurar Firebase**

### 1.1 Crear proyecto en Firebase
1. Ve a [https://console.firebase.google.com/](https://console.firebase.google.com/)
2. Haz clic en "Agregar proyecto"
3. Nombra tu proyecto (ej: "mi-recetario-web")
4. Omite Google Analytics por ahora
5. Crea el proyecto

### 1.2 Habilitar Firestore
1. En el menú izquierdo, selecciona "Firestore Database"
2. Haz clic en "Crear base de datos"
3. Selecciona "Comenzar en modo de prueba" (para desarrollo)
4. Elige una ubicación cercana a ti
5. Haz clic en "Listo"

### 1.3 Obtener configuración
1. Ve a "Configuración del proyecto" (ícono de engranaje)
2. En "Tus apps", haz clic en el ícono web (</>)
3. Registra tu app con un nombre
4. Copia la configuración que aparece (la necesitaremos después)

---

## 🏗️ **Paso 2: Estructura HTML - Entendiendo cada parte**

Crea un archivo `index.html` y vamos construyéndolo paso a paso:

### 2.1 Estructura básica del documento

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Recetario Web</title>
    <!-- Enlaces a CSS y fuentes -->
    <link rel="stylesheet" href="style.css">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
```

**¿Por qué esto?**
- `lang="es"`: Le dice al navegador que el contenido está en español
- `viewport`: Hace que la página sea responsive en móviles
- Font Awesome: Para usar iconos bonitos
- Google Fonts: Para una tipografía moderna

### 2.2 Header (Cabecera)

```html
<body>
    <!-- Header: La parte superior de nuestra app -->
    <header class="header">
        <div class="container">
            <div class="logo">
                <i class="fas fa-utensils"></i>
                <h1>Mi Recetario</h1>
            </div>
            <nav class="nav">
                <button class="btn-primary" id="btnAgregarReceta">
                    <i class="fas fa-plus"></i> Agregar Receta
                </button>
            </nav>
        </div>
    </header>
```

**¿Por qué esto?**
- `<header>`: Elemento semántico para la cabecera
- `container`: Clase para centrar y limitar el ancho del contenido
- `id="btnAgregarReceta"`: ID único para poder seleccionarlo con JavaScript
- Iconos de Font Awesome para hacer la interfaz más atractiva

### 2.3 Sección de búsqueda y filtros

```html
    <!-- Main: El contenido principal -->
    <main class="main">
        <div class="container">
            <!-- Sección de búsqueda -->
            <div class="search-section">
                <div class="search-box">
                    <i class="fas fa-search"></i>
                    <input type="text" id="searchInput" placeholder="Buscar recetas...">
                </div>
                <div class="filter-buttons">
                    <button class="filter-btn active" data-category="todas">Todas</button>
                    <button class="filter-btn" data-category="desayuno">Desayuno</button>
                    <button class="filter-btn" data-category="almuerzo">Almuerzo</button>
                    <button class="filter-btn" data-category="cena">Cena</button>
                    <button class="filter-btn" data-category="postre">Postre</button>
                </div>
            </div>
```

**¿Por qué esto?**
- `<main>`: Elemento semántico para el contenido principal
- `data-category`: Atributo personalizado para guardar la categoría de cada botón
- `class="active"`: Clase para marcar el filtro activo
- `id="searchInput"`: Para poder acceder al input desde JavaScript

### 2.4 Grid de recetas y estado vacío

```html
            <!-- Aquí se mostrarán las recetas -->
            <div class="recipes-grid" id="recipesGrid"></div>

            <!-- Mensaje cuando no hay recetas -->
            <div class="empty-state" id="emptyState" style="display: none;">
                <i class="fas fa-utensils"></i>
                <h3>No hay recetas aún</h3>
                <p>¡Comienza agregando tu primera receta!</p>
                <button class="btn-primary" onclick="openModal()">
                    <i class="fas fa-plus"></i> Agregar Primera Receta
                </button>
            </div>
        </div>
    </main>
```

**¿Por qué esto?**
- `recipes-grid`: Contenedor donde JavaScript insertará las recetas dinámicamente
- `empty-state`: Mensaje que se muestra cuando no hay recetas
- `style="display: none;"`: Lo ocultamos inicialmente
- `onclick="openModal()"`: Llamamos a una función de JavaScript al hacer clic

### 2.5 Modal para agregar/editar recetas

```html
    <!-- Modal: Ventana emergente para agregar/editar recetas -->
    <div class="modal" id="recipeModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2 id="modalTitle">Agregar Nueva Receta</h2>
                <button class="close-btn" onclick="closeModal()">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <form id="recipeForm" class="recipe-form">
                <div class="form-group">
                    <label for="recipeName">Nombre de la Receta *</label>
                    <input type="text" id="recipeName" required>
                </div>

                <div class="form-row">
                    <div class="form-group">
                        <label for="recipeCategory">Categoría *</label>
                        <select id="recipeCategory" required>
                            <option value="">Seleccionar categoría</option>
                            <option value="desayuno">Desayuno</option>
                            <option value="almuerzo">Almuerzo</option>
                            <option value="cena">Cena</option>
                            <option value="postre">Postre</option>
                        </select>
                    </div>
                    <div class="form-group">
                        <label for="recipeTime">Tiempo (minutos) *</label>
                        <input type="number" id="recipeTime" min="1" required>
                    </div>
                </div>

                <div class="form-group">
                    <label for="recipeImage">URL de la Imagen</label>
                    <input type="url" id="recipeImage" placeholder="https://ejemplo.com/imagen.jpg">
                </div>

                <div class="form-group">
                    <label for="recipeIngredients">Ingredientes *</label>
                    <textarea id="recipeIngredients" rows="4" placeholder="Escribe cada ingrediente en una línea nueva" required></textarea>
                </div>

                <div class="form-group">
                    <label for="recipeInstructions">Instrucciones *</label>
                    <textarea id="recipeInstructions" rows="6" placeholder="Describe paso a paso cómo preparar la receta" required></textarea>
                </div>

                <div class="form-actions">
                    <button type="button" class="btn-secondary" onclick="closeModal()">Cancelar</button>
                    <button type="submit" class="btn-primary">
                        <i class="fas fa-save"></i> Guardar Receta
                    </button>
                </div>
            </form>
        </div>
    </div>
```

**¿Por qué esto?**
- `<form>`: Para manejar el envío de datos correctamente
- `required`: Hace que los campos sean obligatorios
- `type="number"`: Solo permite números en el campo de tiempo
- `type="url"`: Valida que sea una URL válida
- `<textarea>`: Para textos largos como ingredientes e instrucciones
- `type="submit"`: El botón enviará el formulario

### 2.6 Modal de confirmación para eliminar

```html
    <!-- Modal de confirmación para eliminar -->
    <div class="modal" id="deleteModal">
        <div class="modal-content small">
            <div class="modal-header">
                <h2>Confirmar Eliminación</h2>
                <button class="close-btn" onclick="closeDeleteModal()">
                    <i class="fas fa-times"></i>
                </button>
            </div>
            <div class="modal-body">
                <p>¿Estás seguro de que quieres eliminar esta receta?</p>
                <p><strong>Esta acción no se puede deshacer.</strong></p>
            </div>
            <div class="form-actions">
                <button type="button" class="btn-secondary" onclick="closeDeleteModal()">Cancelar</button>
                <button type="button" class="btn-danger" id="confirmDeleteBtn">
                    <i class="fas fa-trash"></i> Eliminar
                </button>
            </div>
        </div>
    </div>
```

**¿Por qué esto?**
- Modal separado para confirmación de eliminación
- `class="small"`: Para hacer el modal más pequeño
- `btn-danger`: Clase especial para botones de acciones peligrosas

### 2.7 Elementos de feedback (loading y toast)

```html
    <!-- Spinner de carga -->
    <div class="loading" id="loading">
        <div class="spinner"></div>
        <p>Cargando...</p>
    </div>

    <!-- Notificaciones toast -->
    <div class="toast" id="toast">
        <div class="toast-content">
            <i class="fas fa-check-circle"></i>
            <span id="toastMessage">Mensaje</span>
        </div>
    </div>
```

**¿Por qué esto?**
- `loading`: Para mostrar cuando la app está cargando datos
- `toast`: Para mostrar mensajes de éxito o error al usuario

### 2.8 Scripts de Firebase y JavaScript

```html
    <!-- Scripts de Firebase -->
    <script type="module">
        // Importar funciones de Firebase
        import { initializeApp } from "https://www.gstatic.com/firebasejs/12.0.0/firebase-app.js";
        import { getFirestore } from "https://www.gstatic.com/firebasejs/12.0.0/firebase-firestore.js";

        // TU CONFIGURACIÓN DE FIREBASE AQUÍ
        const firebaseConfig = {
            apiKey: "TU_API_KEY",
            authDomain: "TU_AUTH_DOMAIN",
            projectId: "TU_PROJECT_ID",
            storageBucket: "TU_STORAGE_BUCKET",
            messagingSenderId: "TU_MESSAGING_SENDER_ID",
            appId: "TU_APP_ID"
        };

        // Inicializar Firebase
        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        // Hacer la base de datos disponible globalmente
        window.db = db;
    </script>
    <script type="module" src="script.js"></script>
</body>
</html>
```

**¿Por qué esto?**
- `type="module"`: Permite usar import/export de ES6
- Importamos solo las funciones de Firebase que necesitamos
- `window.db = db`: Hace que la base de datos esté disponible en todo el proyecto

---

## 🎨 **Paso 3: CSS - Entendiendo los estilos**

Crea un archivo `style.css`. Vamos construyéndolo por secciones:

### 3.1 Variables CSS y reset

```css
/* Variables CSS: Definimos colores y valores que usaremos en toda la app */
:root {
    --primary-color: #ff6b6b;
    --primary-dark: #ee5a52;
    --secondary-color: #4ecdc4;
    --background: #f8f9fa;
    --white: #ffffff;
    --text-dark: #2c3e50;
    --text-light: #7f8c8d;
    --border-color: #e9ecef;
    --shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    --border-radius: 8px;
    --transition: all 0.3s ease;
}

/* Reset básico: Quitamos márgenes y padding por defecto */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Estilos base del body */
body {
    font-family: 'Poppins', sans-serif;
    background-color: var(--background);
    color: var(--text-dark);
    line-height: 1.6;
}
```

**¿Por qué esto?**
- Variables CSS: Nos permiten cambiar colores fácilmente en toda la app
- `box-sizing: border-box`: Hace que el padding y border se incluyan en el ancho total
- `line-height: 1.6`: Mejora la legibilidad del texto

### 3.2 Contenedor y layout

```css
/* Contenedor: Centra el contenido y limita el ancho máximo */
.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Header: Barra superior */
.header {
    background: var(--white);
    box-shadow: var(--shadow);
    position: sticky;
    top: 0;
    z-index: 100;
}

.header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 20px;
}

.logo {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: var(--primary-color);
}

.logo i {
    font-size: 1.5rem;
}

.logo h1 {
    font-size: 1.5rem;
    font-weight: 600;
}
```

**¿Por qué esto?**
- `max-width: 1200px`: Evita que el contenido se extienda demasiado en pantallas grandes
- `position: sticky`: Hace que el header se quede fijo al hacer scroll
- `display: flex`: Nos permite alinear elementos fácilmente
- `gap: 0.5rem`: Espacio entre el icono y el texto

### 3.3 Botones

```css
/* Botones: Estilos base para todos los botones */
.btn-primary, .btn-secondary, .btn-danger {
    padding: 0.75rem 1.5rem;
    border: none;
    border-radius: var(--border-radius);
    font-weight: 500;
    cursor: pointer;
    transition: var(--transition);
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    text-decoration: none;
    font-size: 0.9rem;
}

.btn-primary {
    background: var(--primary-color);
    color: var(--white);
}

.btn-primary:hover {
    background: var(--primary-dark);
    transform: translateY(-2px);
}

.btn-secondary {
    background: var(--border-color);
    color: var(--text-dark);
}

.btn-secondary:hover {
    background: #dee2e6;
}

.btn-danger {
    background: #dc3545;
    color: var(--white);
}

.btn-danger:hover {
    background: #c82333;
}
```

**¿Por qué esto?**
- Definimos estilos base que se aplican a todos los botones
- `cursor: pointer`: Cambia el cursor al pasar sobre el botón
- `transition`: Hace que los cambios sean suaves
- `transform: translateY(-2px)`: Efecto de "elevación" al hacer hover

### 3.4 Sección de búsqueda

```css
/* Sección de búsqueda y filtros */
.search-section {
    margin: 2rem 0;
}

.search-box {
    position: relative;
    margin-bottom: 1rem;
}

.search-box i {
    position: absolute;
    left: 1rem;
    top: 50%;
    transform: translateY(-50%);
    color: var(--text-light);
}

.search-box input {
    width: 100%;
    padding: 0.75rem 1rem 0.75rem 3rem;
    border: 2px solid var(--border-color);
    border-radius: var(--border-radius);
    font-size: 1rem;
    transition: var(--transition);
}

.search-box input:focus {
    outline: none;
    border-color: var(--primary-color);
}

.filter-buttons {
    display: flex;
    gap: 0.5rem;
    flex-wrap: wrap;
}

.filter-btn {
    padding: 0.5rem 1rem;
    border: 2px solid var(--border-color);
    background: var(--white);
    border-radius: 20px;
    cursor: pointer;
    transition: var(--transition);
    font-size: 0.9rem;
}

.filter-btn.active,
.filter-btn:hover {
    background: var(--primary-color);
    color: var(--white);
    border-color: var(--primary-color);
}
```

**¿Por qué esto?**
- `position: relative/absolute`: Para posicionar el icono dentro del input
- `transform: translateY(-50%)`: Centra verticalmente el icono
- `flex-wrap: wrap`: Permite que los botones se envuelvan en pantallas pequeñas
- `:focus`: Estilos cuando el input está seleccionado

### 3.5 Grid de recetas

```css
/* Grid de recetas: Layout responsivo */
.recipes-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
    gap: 1.5rem;
    margin-bottom: 2rem;
}

/* Tarjeta de receta */
.recipe-card {
    background: var(--white);
    border-radius: var(--border-radius);
    box-shadow: var(--shadow);
    overflow: hidden;
    transition: var(--transition);
    cursor: pointer;
}

.recipe-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.15);
}

.recipe-image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.recipe-content {
    padding: 1rem;
}

.recipe-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    margin-bottom: 0.5rem;
}

.recipe-title {
    font-size: 1.1rem;
    font-weight: 600;
    margin: 0;
    flex: 1;
}

.recipe-category {
    background: var(--secondary-color);
    color: var(--white);
    padding: 0.25rem 0.5rem;
    border-radius: 12px;
    font-size: 0.8rem;
    font-weight: 500;
}
```

**¿Por qué esto?**
- `grid-template-columns: repeat(auto-fill, minmax(300px, 1fr))`: Crea columnas automáticamente según el espacio disponible
- `object-fit: cover`: Hace que las imágenes mantengan su proporción
- `overflow: hidden`: Evita que el contenido se salga de la tarjeta
- `flex: 1`: Hace que el título ocupe todo el espacio disponible

---

## 💻 **Paso 4: JavaScript - Entendiendo la lógica**

Crea un archivo `script.js`. Vamos construyéndolo función por función:

### 4.1 Importaciones y variables globales

```javascript
// Importar funciones de Firestore que necesitamos
import {
    collection,    // Para referenciar una colección
    addDoc,       // Para agregar documentos
    getDocs,      // Para obtener documentos
    doc,          // Para referenciar un documento específico
    updateDoc,    // Para actualizar documentos
    deleteDoc,    // Para eliminar documentos
    query,        // Para hacer consultas
    orderBy       // Para ordenar resultados
} from "https://www.gstatic.com/firebasejs/12.0.0/firebase-firestore.js";

// Variables globales: Datos que necesitamos en toda la aplicación
let recipes = [];           // Array para guardar todas las recetas
let editingRecipeId = null; // ID de la receta que estamos editando (null si es nueva)
let recipeToDelete = null;  // ID de la receta que queremos eliminar

// Referencias a elementos del DOM que usaremos frecuentemente
const recipesGrid = document.getElementById('recipesGrid');
const recipeModal = document.getElementById('recipeModal');
const deleteModal = document.getElementById('deleteModal');
const recipeForm = document.getElementById('recipeForm');
const searchInput = document.getElementById('searchInput');
const filterButtons = document.querySelectorAll('.filter-btn');
const btnAgregarReceta = document.getElementById('btnAgregarReceta');
const loading = document.getElementById('loading');
const toast = document.getElementById('toast');
const emptyState = document.getElementById('emptyState');
```

**¿Por qué esto?**
- Importamos solo las funciones que necesitamos de Firebase
- Variables globales nos permiten compartir datos entre funciones
- Guardamos referencias a elementos DOM para no buscarlos cada vez

### 4.2 Inicialización y event listeners

```javascript
// Cuando el DOM esté completamente cargado, ejecutar esta función
document.addEventListener('DOMContentLoaded', function() {
    loadRecipes();        // Cargar recetas desde Firebase
    setupEventListeners(); // Configurar todos los event listeners
});

function setupEventListeners() {
    // Botón para agregar nueva receta
    btnAgregarReceta.addEventListener('click', openModal);

    // Cuando se envía el formulario de receta
    recipeForm.addEventListener('submit', handleFormSubmit);

    // Cuando el usuario escribe en el buscador
    searchInput.addEventListener('input', handleSearch);

    // Event listeners para los botones de filtro
    filterButtons.forEach(btn => {
        btn.addEventListener('click', handleFilter);
    });

    // Cerrar modal al hacer click fuera de él
    recipeModal.addEventListener('click', function(e) {
        if (e.target === recipeModal) {
            closeModal();
        }
    });

    deleteModal.addEventListener('click', function(e) {
        if (e.target === deleteModal) {
            closeDeleteModal();
        }
    });

    // Confirmar eliminación
    document.getElementById('confirmDeleteBtn').addEventListener('click', confirmDelete);
}
```

**¿Por qué esto?**
- `DOMContentLoaded`: Se ejecuta cuando el HTML está listo, antes que las imágenes
- `addEventListener`: Forma moderna y limpia de manejar eventos
- `forEach`: Iteramos sobre todos los botones de filtro para agregar el mismo evento

### 4.3 Funciones de Firebase

```javascript
// Cargar todas las recetas desde Firebase
async function loadRecipes() {
    try {
        showLoading(true); // Mostrar spinner de carga

        // Crear consulta ordenada por fecha de creación (más recientes primero)
        const q = query(collection(window.db, 'recipes'), orderBy('createdAt', 'desc'));
        const querySnapshot = await getDocs(q);

        // Limpiar array de recetas
        recipes = [];

        // Iterar sobre cada documento y agregarlo al array
        querySnapshot.forEach((doc) => {
            recipes.push({
                id: doc.id,        // ID único del documento
                ...doc.data()      // Todos los datos del documento
            });
        });

        displayRecipes(recipes); // Mostrar las recetas en la interfaz
        showLoading(false);      // Ocultar spinner de carga
    } catch (error) {
        console.error('Error loading recipes:', error);
        showToast('Error al cargar las recetas', 'error');
        showLoading(false);
    }
}

// Guardar una receta (nueva o editada)
async function saveRecipe(recipeData) {
    try {
        showLoading(true);

        if (editingRecipeId) {
            // Estamos editando una receta existente
            console.log('Updating recipe with ID:', editingRecipeId);

            const recipeRef = doc(window.db, 'recipes', editingRecipeId);
            await updateDoc(recipeRef, {
                ...recipeData,
                updatedAt: new Date() // Agregar fecha de actualización
            });
            showToast('Receta actualizada exitosamente', 'success');
        } else {
            // Estamos creando una nueva receta
            console.log('Creating new recipe');

            await addDoc(collection(window.db, 'recipes'), {
                ...recipeData,
                createdAt: new Date(), // Fecha de creación
                updatedAt: new Date()  // Fecha de actualización
            });
            showToast('Receta guardada exitosamente', 'success');
        }

        await loadRecipes(); // Recargar las recetas
        closeModal();        // Cerrar el modal
        showLoading(false);
    } catch (error) {
        console.error('Error saving recipe:', error);
        showToast('Error al guardar la receta: ' + error.message, 'error');
        showLoading(false);
    }
}

// Eliminar una receta
async function deleteRecipe(recipeId) {
    try {
        showLoading(true);

        // Eliminar el documento de Firebase
        await deleteDoc(doc(window.db, 'recipes', recipeId));
        showToast('Receta eliminada exitosamente', 'success');

        await loadRecipes(); // Recargar las recetas
        showLoading(false);
    } catch (error) {
        console.error('Error deleting recipe:', error);
        showToast('Error al eliminar la receta: ' + error.message, 'error');
        showLoading(false);
    }
}
```

**¿Por qué esto?**
- `async/await`: Manejo moderno de operaciones asíncronas
- `try/catch`: Manejo de errores
- `...doc.data()`: Spread operator para copiar todas las propiedades
- Agregamos fechas de creación y actualización para poder ordenar

### 4.4 Funciones de interfaz de usuario

```javascript
// Mostrar las recetas en la interfaz
function displayRecipes(recipesToShow) {
    // Si no hay recetas, mostrar mensaje vacío
    if (recipesToShow.length === 0) {
        recipesGrid.style.display = 'none';
        emptyState.style.display = 'block';
        return;
    }

    // Mostrar grid y ocultar mensaje vacío
    recipesGrid.style.display = 'grid';
    emptyState.style.display = 'none';

    // Generar HTML para cada receta
    recipesGrid.innerHTML = recipesToShow.map(recipe => `
        <div class="recipe-card" onclick="viewRecipe('${String(recipe.id)}')">
            <img src="${recipe.image || 'https://via.placeholder.com/320x200/f8f9fa/6c757d?text=Sin+Imagen'}"
                 alt="${recipe.name}"
                 class="recipe-image"
                 onerror="this.src='https://via.placeholder.com/320x200/f8f9fa/6c757d?text=Sin+Imagen'">
            <div class="recipe-content">
                <div class="recipe-header">
                    <h3 class="recipe-title">${recipe.name}</h3>
                    <span class="recipe-category">${recipe.category}</span>
                </div>
                <div class="recipe-time">
                    <i class="fas fa-clock"></i>
                    ${recipe.time} min
                </div>
                <div class="recipe-ingredients">
                    ${recipe.ingredients.split('\n').slice(0, 3).join(', ')}${recipe.ingredients.split('\n').length > 3 ? '...' : ''}
                </div>
                <div class="recipe-actions" onclick="event.stopPropagation()">
                    <button class="action-btn edit-btn" data-id="${String(recipe.id)}" title="Editar">
                        <i class="fas fa-edit"></i>
                    </button>
                    <button class="action-btn delete-btn" data-id="${String(recipe.id)}" title="Eliminar">
                        <i class="fas fa-trash"></i>
                    </button>
                </div>
            </div>
        </div>
    `).join('');

    // Agregar event listeners a los botones de editar y eliminar
    recipesGrid.querySelectorAll('.edit-btn').forEach(btn => {
        btn.addEventListener('click', function(e) {
            e.stopPropagation(); // Evitar que se active el click de la tarjeta
            const id = btn.getAttribute('data-id');
            editRecipe(id);
        });
    });

    recipesGrid.querySelectorAll('.delete-btn').forEach(btn => {
        btn.addEventListener('click', function(e) {
            e.stopPropagation();
            const id = btn.getAttribute('data-id');
            openDeleteModal(id);
        });
    });
}
```

**¿Por qué esto?**
- `map()`: Transforma cada receta en HTML
- `join('')`: Une todos los elementos del array en un string
- `slice(0, 3)`: Toma solo los primeros 3 ingredientes para la vista previa
- `data-id`: Guardamos el ID de la receta en el botón
- `stopPropagation()`: Evita que el click del botón active el click de la tarjeta

### 4.5 Funciones de modal

```javascript
// Abrir modal para agregar o editar receta
function openModal(recipeId = null) {
    // Solo asignar ID si es string, si no, null (nueva receta)
    editingRecipeId = (typeof recipeId === 'string') ? recipeId : null;
    const modalTitle = document.getElementById('modalTitle');

    if (editingRecipeId) {
        // Estamos editando: buscar la receta y llenar el formulario
        const recipe = recipes.find(r => String(r.id) === editingRecipeId);
        if (recipe) {
            modalTitle.textContent = 'Editar Receta';
            fillForm(recipe);
        }
    } else {
        // Estamos creando: limpiar formulario
        modalTitle.textContent = 'Agregar Nueva Receta';
        recipeForm.reset();
    }

    // Mostrar modal y bloquear scroll del body
    recipeModal.classList.add('show');
    document.body.style.overflow = 'hidden';
}

// Cerrar modal
function closeModal() {
    recipeModal.classList.remove('show');
    document.body.style.overflow = 'auto';
    recipeForm.reset();
    editingRecipeId = null;
}

// Llenar formulario con datos de una receta
function fillForm(recipe) {
    document.getElementById('recipeName').value = recipe.name;
    document.getElementById('recipeCategory').value = recipe.category;
    document.getElementById('recipeTime').value = recipe.time;
    document.getElementById('recipeImage').value = recipe.image || '';
    document.getElementById('recipeIngredients').value = recipe.ingredients;
    document.getElementById('recipeInstructions').value = recipe.instructions;
}
```

**¿Por qué esto?**
- Parámetro por defecto `recipeId = null`: Si no se pasa ID, es una receta nueva
- `find()`: Busca la receta en el array por ID
- `reset()`: Limpia todos los campos del formulario
- Bloqueamos el scroll del body cuando el modal está abierto

### 4.6 Manejo de formularios

```javascript
// Manejar envío del formulario
function handleFormSubmit(e) {
    e.preventDefault(); // Evitar que la página se recargue

    // Recopilar datos del formulario
    const recipeData = {
        name: document.getElementById('recipeName').value.trim(),
        category: document.getElementById('recipeCategory').value,
        time: parseInt(document.getElementById('recipeTime').value),
        image: document.getElementById('recipeImage').value.trim(),
        ingredients: document.getElementById('recipeIngredients').value.trim(),
        instructions: document.getElementById('recipeInstructions').value.trim()
    };

    // Validaciones básicas
    if (!recipeData.name || !recipeData.category || !recipeData.time ||
        !recipeData.ingredients || !recipeData.instructions) {
        showToast('Por favor completa todos los campos obligatorios', 'error');
        return;
    }

    if (recipeData.time <= 0) {
        showToast('El tiempo debe ser mayor a 0 minutos', 'error');
        return;
    }

    console.log('Form submitted with data:', recipeData);
    console.log('Editing recipe ID:', editingRecipeId);

    saveRecipe(recipeData); // Guardar la receta
}
```

**¿Por qué esto?**
- `preventDefault()`: Evita el comportamiento por defecto del formulario
- `trim()`: Elimina espacios en blanco al inicio y final
- `parseInt()`: Convierte el string a número entero
- Validamos que los campos obligatorios no estén vacíos

### 4.7 Funciones de búsqueda y filtrado

```javascript
// Manejar búsqueda
function handleSearch() {
    const searchTerm = searchInput.value.toLowerCase().trim();
    const activeFilter = document.querySelector('.filter-btn.active').dataset.category;

    let filteredRecipes = recipes;

    // Aplicar filtro de categoría
    if (activeFilter !== 'todas') {
        filteredRecipes = filteredRecipes.filter(recipe =>
            recipe.category === activeFilter
        );
    }

    // Aplicar búsqueda por texto
    if (searchTerm) {
        filteredRecipes = filteredRecipes.filter(recipe =>
            recipe.name.toLowerCase().includes(searchTerm) ||
            recipe.ingredients.toLowerCase().includes(searchTerm) ||
            recipe.instructions.toLowerCase().includes(searchTerm)
        );
    }

    displayRecipes(filteredRecipes);
}

// Manejar filtros de categoría
function handleFilter(e) {
    // Remover clase active de todos los botones
    filterButtons.forEach(btn => btn.classList.remove('active'));

    // Agregar clase active al botón clickeado
    e.target.classList.add('active');

    // Aplicar filtro
    handleSearch();
}
```

**¿Por qué esto?**
- `toLowerCase()`: Hace la búsqueda insensible a mayúsculas/minúsculas
- `includes()`: Verifica si un string contiene otro
- `filter()`: Crea un nuevo array con elementos que cumplen la condición
- Reutilizamos `handleSearch()` para aplicar tanto búsqueda como filtros

### 4.8 Funciones de utilidad

```javascript
// Mostrar/ocultar spinner de carga
function showLoading(show) {
    if (show) {
        loading.classList.add('show');
    } else {
        loading.classList.remove('show');
    }
}

// Mostrar notificaciones toast
function showToast(message, type = 'success') {
    const toastMessage = document.getElementById('toastMessage');
    toastMessage.textContent = message;

    toast.className = `toast ${type}`;
    toast.classList.add('show');

    // Ocultar después de 3 segundos
    setTimeout(() => {
        toast.classList.remove('show');
    }, 3000);
}

// Exponer funciones al scope global para usar en HTML
window.openModal = openModal;
window.closeModal = closeModal;
window.editRecipe = editRecipe;
window.openDeleteModal = openDeleteModal;
window.closeDeleteModal = closeDeleteModal;
window.viewRecipe = viewRecipe;

console.log('🍳 Recetario Web cargado exitosamente!');
```

**¿Por qué esto?**
- Funciones de utilidad para feedback visual al usuario
- `setTimeout()`: Ejecuta una función después de un tiempo determinado
- `window.functionName`: Hace que las funciones estén disponibles globalmente para usar en HTML

---

## 🧪 **Paso 5: Pruebas y depuración**

### 5.1 Abrir las herramientas de desarrollador
1. Presiona F12 o clic derecho → "Inspeccionar elemento"
2. Ve a la pestaña "Console" para ver mensajes de error o logs
3. Ve a la pestaña "Network" para ver las peticiones a Firebase

### 5.2 Probar funcionalidades
1. **Agregar receta**: Llena todos los campos y guarda
2. **Editar receta**: Haz clic en el botón de editar
3. **Eliminar receta**: Haz clic en el botón de eliminar y confirma
4. **Buscar**: Escribe en el campo de búsqueda
5. **Filtrar**: Haz clic en los botones de categoría

### 5.3 Errores comunes y soluciones
- **"Firebase not defined"**: Verifica que la configuración de Firebase esté correcta
- **"Cannot read property"**: Verifica que los IDs de los elementos HTML coincidan
- **CORS errors**: Usa un servidor local (Live Server en VSCode)

---

## 🚀 **Paso 6: Mejoras y extensiones**

### Ideas para expandir el proyecto:
1. **Autenticación**: Permitir que cada usuario tenga sus propias recetas
2. **Imágenes**: Subir imágenes a Firebase Storage
3. **Favoritos**: Marcar recetas como favoritas
4. **Compartir**: Generar enlaces para compartir recetas
5. **Responsive**: Mejorar la experiencia en móviles
6. **PWA**: Convertir en Progressive Web App

---

## 📚 **Conceptos aprendidos**

### HTML:
- Estructura semántica
- Formularios y validación
- Atributos data-*
- Modales

### CSS:
- Variables CSS
- Flexbox y Grid
- Transiciones y animaciones
- Responsive design

### JavaScript:
- ES6+ (import/export, async/await, arrow functions)
- Manipulación del DOM
- Event listeners
- Arrays y métodos (map, filter, find)
- Manejo de errores (try/catch)

### Firebase:
- Firestore (NoSQL database)
- CRUD operations
- Consultas y ordenamiento
- Configuración de proyecto

---

## 🎯 **Conclusión**

¡Felicidades! Has construido una aplicación web completa que:
- Tiene una interfaz moderna y responsive
- Se conecta a una base de datos en la nube
- Maneja datos en tiempo real
- Incluye búsqueda y filtrado
- Tiene validaciones y manejo de errores
- Proporciona feedback visual al usuario

Este proyecto te ha enseñado los fundamentos del desarrollo web moderno y cómo integrar servicios en la nube. ¡Ahora puedes expandirlo con tus propias ideas!

---

## 📖 **Recursos adicionales**

- [Documentación de Firebase](https://firebase.google.com/docs)
- [MDN Web Docs](https://developer.mozilla.org/)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [JavaScript ES6+ Features](https://es6-features.org/)
