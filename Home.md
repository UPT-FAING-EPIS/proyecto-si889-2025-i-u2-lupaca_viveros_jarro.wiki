# 📘 Wiki de DocuCode-AI

**DocuCode-AI** es una herramienta automatizada basada en inteligencia artificial diseñada específicamente para facilitar la generación de diagramas UML de proyectos.
Está enfocada en el lenguaje **PHP y Python**, con soporte avanzado para análisis de calidad de código, detección de código duplicado, generación automática de comentarios y diagramas UML.

---

## 👥 Integrantes

- Farley Rodrigo Eduardo Viveros Blanco - *2020066896*  
- Ronal Daniel Lupaca Mamani - *202006146*  

---

## 1️⃣ Introducción

### 🎯 Propósito

**DocuCode-AI** busca optimizar el proceso de evaluación de proyectos de programación mediante el uso de inteligencia artificial, permitiendo a los docentes analizar código de forma rápida y precisa, y brindando retroalimentación inmediata a los estudiantes.

### 🔍 Alcance

La herramienta está dirigida principalmente a docentes universitarios que imparten cursos de programación. Sus principales funcionalidades incluyen:
- Creación de diagramas UML (diagrama de clases, de secuencia, de actividad, de casos de uso, de componentes, de paquetes).
- Evaluación de la calidad del código (Buenas practicas).
- Detección de código duplicado.

### 📚 Definiciones, Siglas y Abreviaturas

| Sigla | Definición |
|-------|------------|
| IA    | Inteligencia Artificial |
| UML   | Unified Modeling Language (Lenguaje Unificado de Modelado) |
| PHP   | Hypertext Preprocessor (lenguaje de programación) |

### 👁️ Visión General

**DocuCode-AI** permite transformar el proceso manual de corrección de código en uno semiautomático o totalmente automatizado, ahorrando tiempo y mejorando la calidad educativa mediante IA.

---

## 2️⃣ Posicionamiento

### 🧩 Oportunidad de negocio

Muchos docentes e incluso estudiantes dedican horas en crear los diagramas UML o revisar manualmente proyectos de programación. **DocuCode-AI** resuelve este problema ofreciendo una solución accesible, escalable y precisa que mejora la experiencia tanto para docentes como para estudiantes.

### ⚠️ Definición del problema

- La revisión manual de código consume mucho tiempo.
- Falta de documentación clara en proyectos estudiantiles.
- Perdida de tiempo al momento de crear diagramas UML.

---

## 3️⃣ Descripción de los Interesados y Usuarios

| **ROL**      | **NECESIDADES** |
|--------------|-----------------|
| **Docentes** | Requieren una herramienta que les permita generar diagramas UML para evaluar código de manera rápida y precisa y métricas de calidad. |
| **Estudiantes** | Buscan generar diagramas UML mas rápido, comprender sus errores, aprender buenas prácticas.|


### 🌐 Entorno del usuario

Plataforma web accesible desde cualquier dispositivo con conexión a Internet. Diseñada con interfaz intuitiva y amigable tanto para docentes como estudiantes.

---

## 4️⃣ Vista general del producto

### 🧠 Perspectiva del producto

**DocuCode-AI** es una plataforma web basada en PHP que utiliza:

- **OpenAI API** para generar comentarios inteligentes.
- **PlantUML** para diagramas UML.

Su objetivo es agilizar el proceso de creación de diagramas UML, revisión de codigo.


### ⚙️ Suposiciones y dependencias

#### Lenguaje soportado:

- PHP
- Python

#### Herramientas usadas:

- **API de OpenAI (GPT-4 Turbo)**: Generación de comentarios.
- **PlantUML + Graphviz**: Diagramas UML.

#### Infraestructura requerida:

- Conexión estable a Internet.
- Servidor en la nube (**Elastika**).
- Navegador compatible (**Chrome**, **Firefox**, **Edge**).

### 🔐 Licenciamiento e instalación

- **Servidor**: Debian 11 en un servidor de Elastika.
- **OpenAI API Key**: Necesaria para acceso a GPT-4.
- **PlantUML**: Usado bajo licencia gratuita.

---

## 5️⃣ Características del Producto

| **FUNCIONALIDAD**         | **DESCRIPCIÓN** |
|---------------------------|-----------------|
| Comentarios automáticos   | Explican errores y buenas prácticas usando IA. |
| Diagramas UML             | Generados automáticamente con PlantUML. |
| Evaluación de calidad     | Detecta buenas practicas, código duplicado. |
| Soporte multi-lenguaje    | PHP y python |


---

## 6️⃣ Restricciones

- Dependencia de Internet para acceder a OpenAI API y servidores remotos.
- Uso de APIs externas (OpenAI y PlantUML).
- Requiere navegador web (no disponible como aplicación de escritorio).

---

## 7️⃣ Próximas Mejoras

- Agregar mas lenguajes al sistema (java, javascript, c#)
- Agregar mas diagramas UML

---
## 8️⃣ Conclusiones

**DocuCode-AI** representa una solución innovadora para el ámbito académico, especialmente en la enseñanza de la programación.  
Mediante el uso de inteligencia artificial y herramientas de análisis estático, logra reducir significativamente el tiempo de revisión de proyectos y mejora la calidad de la retroalimentación entregada a los estudiantes.  

Además, al estar desarrollado exclusivamente en **PHP**, con apoyo de **OpenAI API**, **PlantUML**, y alojado en un servidor **DigitalOcean**, ofrece una base sólida y escalable para futuras mejoras y adaptaciones.

---

## 📚 Recursos y Referencias

- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [PlantUML Documentation](https://plantuml.com/)


---

