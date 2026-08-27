# Hoja de Vida - Andy Burgoa

## Nombre del estudiante
Andy Jorge Burgoa Callejas

## Carrera
Ingeniería de Sistemas — Universidad Católica Boliviana "San Pablo"

## Descripción de la hoja de vida
Página web de currículum vitae (CV) desarrollada en HTML5 semántico. Presenta el perfil profesional del estudiante, su formación académica, experiencia profesional (ayudantía de cátedra y proyectos académicos), habilidades técnicas con niveles de dominio, certificaciones planificadas, idiomas, proyectos destacados con enlaces a GitHub, un portafolio multimedia (imágenes y video embebido) y un formulario de contacto con validación nativa de HTML5.

## Etiquetas HTML5 utilizadas

| Categoría | Etiquetas |
|---|---|
| Estructura semántica | `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>` |
| Contenido de texto | `<h1>`–`<h3>`, `<p>`, `<ul>`, `<li>`, `<strong>`, `<em>`, `<mark>`, `<small>` |
| Datos y tiempo | `<address>`, `<time>` |
| Contenido interactivo | `<details>`, `<summary>` |
| Medición y progreso | `<progress>`, `<meter>` |
| Tablas | `<table>`, `<caption>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` |
| Multimedia | `<picture>`, `<img>`, `<figure>`, `<figcaption>`, `<iframe>` |
| Formularios | `<form>`, `<fieldset>`, `<legend>`, `<label>`, `<input>` (text, email, tel, checkbox), `<select>`, `<option>`, `<textarea>`, `<button>` |
| Enlaces | `<a>` |

## Elementos de accesibilidad implementados
- Atributo `lang="es"` en la etiqueta `<html>` para declarar el idioma del documento.
- `alt` descriptivo en todas las imágenes (`<img>`).
- `aria-label="Navegación principal"` en el elemento `<nav>`.
- Uso de `scope="col"` en los encabezados de tabla (`<th>`) para asociar columnas con sus datos.
- Etiquetas `<label for="...">` vinculadas correctamente a cada campo del formulario mediante `id`.
- Agrupación semántica del formulario con `<fieldset>` y `<legend>`.
- Atributos de validación nativa (`required`, `minlength`, `pattern`, `placeholder`) que ayudan a comunicar errores sin depender solo del color.
- Texto de ayuda (`<small>`) que explica el propósito del consentimiento de datos en el formulario.
- Uso de `<figcaption>` para dar contexto textual a las imágenes y al video del portafolio.
- Meta etiqueta `viewport` para adaptabilidad y accesibilidad en distintos tamaños de pantalla.

## Instrucciones para visualizar el proyecto
1. Descargar o clonar la carpeta del proyecto, asegurando que la estructura de carpetas `assets/Images/` y `assets/documents/` se mantenga junto al archivo HTML.
2. Abrir el archivo `index.html` con cualquier navegador web moderno (Chrome, Firefox, Edge), haciendo doble clic o arrastrándolo a la ventana del navegador.
3. No requiere instalación de dependencias ni servidor local, ya que es una página estática.
4. Para probar el formulario de contacto, completar los campos requeridos; al enviar, el navegador validará los datos según las reglas HTML5 definidas (correo, teléfono, longitud mínima, etc.).
5. El enlace "Descargar CV en PDF" requiere que el archivo `Informe.pdf` exista dentro de `assets/documents/`.
