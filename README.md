#  Librería Municipal: Amado Nervo

Aplicación web interactiva, responsiva y accesible desarrollada para la **Librería Municipal: Amado Nervo** (ubicada en Playa Azul, Lázaro Cárdenas, Michoacán). El proyecto moderniza la experiencia de consulta bibliotecaria permitiendo explorar el catálogo literario, gestionar favoritos, registrar metas de lectura, preparar solicitudes de préstamo y consultar los servicios gratuitos de la institución sin depender de librerías externas.

---

##  Características y Funcionalidades

* ** Buscador en tiempo real y filtro por género:** Localiza libros al instante por título o autor (normalizando tildes y mayúsculas) y filtra por categorías (*Clásico*, *Ficción*, *Distopía*, *Fantasía* y *Aventura*).
* **♥ Sistema de favoritos persistente:** Guarda o quita libros favoritos desde cada tarjeta; las preferencias se almacenan localmente en el navegador mediante `localStorage` y pueden aislarse con el botón **Mis favoritos**.
* ** Asistente de solicitud directa:** Al pulsar **Pedir este libro** en cualquier obra, la vista se desplaza automáticamente al formulario de consulta, selecciona el título elegido y enfoca el campo de nombre.
* ** Formulario de consulta con validación:** Verifica en tiempo real la longitud del nombre, el formato del correo electrónico y la selección de libro, contabilizando las consultas preparadas durante la sesión.
* ** Contador de lecturas, meta y estadísticas en vivo:** Permite sumar o restar lecturas completadas (evitando valores negativos), fijar una meta personal (de 1 a 100 libros) con barra de progreso animada (`role="progressbar"`) y visualizar un tablero de actividad lectora en tiempo real.
* ** Vista «Mi cuenta» integrada (`#cuenta`):** Módulo independiente con navegación sincronizada mediante `History API` y pestañas accesibles por teclado para *Iniciar sesión* y *Crear cuenta* (demostración visual con validación de contraseñas).
* ** Modo noche y soporte bilingüe (`ES` / `EN`):** Alterna entre una paleta editorial cálida tipo papel y un tema oscuro de bajo deslumbramiento, además de traducir dinámicamente toda la interfaz, etiquetas `ARIA`, textos alternativos (`alt`) y alertas entre español e inglés.
* ** Accesibilidad y diseño responsivo:** Implementa atributos `WAI-ARIA`, indicadores de foco visibles (`:focus-visible`), soporte para `prefers-reduced-motion` y una retícula adaptable para escritorio, tableta y teléfono móvil.

---

##  Tecnologías Utilizadas

* **HTML5:** Estructura semántica (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<output>`, `<footer>`) y atributos `WAI-ARIA`.
* **CSS3:** Variables personalizadas (`:root` y `[data-theme="night"]`), maquetación con *CSS Grid* y *Flexbox*, `backdrop-filter` y consultas de medios (`@media`).
* **JavaScript (ES6+):** Manipulación dinámica del DOM, normalización Unicode (`String.prototype.normalize`), recorrido de nodos de texto con `TreeWalker`, `History API` y validación personalizada de formularios.
* **Web Storage API (`localStorage`):** Persistencia local para favoritos (`libreriaFavoritos`) e idioma seleccionado (`libreriaIdioma`).
* **SVG Inline:** Iconografía vectorial escalable integrada directamente en el documento.

---

## Estructura del Proyecto

```text
libreria-municipal-amado-nervo/
├── index.html      # Estructura semántica, secciones y lógica interactiva en JavaScript
├── style.css       # Estilos editoriales, variables de tema (claro/noche) y diseño responsivo
├── README.md       # Documentación general del repositorio
└── img/            # Portadas ilustradas de las obras del catálogo
    ├── 1984.webp
    ├── Cien_Anos_De_Soledad.png
    ├── Don_Quijote.webp
    ├── El_Principito.png
    ├── La_Vuelta_Al_Mundo_En_80_Dias.png
    ├── Moby_Dick.png
    ├── Robinson_Crosou.png
    └── image.png
```

---

##  Instalación y Ejecución Local

Este proyecto está construido con estándares web nativos y **no requiere compilación ni instalación de dependencias**.

1. Clona este repositorio en tu equipo local:
   ```bash
   git clone https://github.com/usuario/libreria-municipal-amado-nervo.git
   ```
2. Accede a la carpeta del proyecto:
   ```bash
   cd libreria-municipal-amado-nervo
   ```
3. Abre el archivo `index.html` directamente en tu navegador web favorito, o bien ejecútalo mediante una extensión de servidor local como **Live Server** en Visual Studio Code.

---

##  Información de la Biblioteca (Demostración)

* **Dirección:** 1461 Francisco I. Madero, Playa Azul, Michoacán, México.
* **Horarios:** Lunes a viernes de 09:00 a 20:00 h | Sábados de 10:00 a 14:00 h | Domingos cerrado.
* **Teléfono:** +52 753 137 91 98

---

##  Créditos Académicos

* **Autor:** Saúl Esquivel Aguilar
* **Carrera:** Ingeniería en Software
* **Institución:** Universidad Politécnica de Lázaro Cárdenas
* **Año:** 2026
