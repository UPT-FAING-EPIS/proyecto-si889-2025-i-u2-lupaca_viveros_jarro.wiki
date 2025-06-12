# 📘 Wiki de DocuCode-AI

**DocuCode-AI** es una herramienta automatizada basada en inteligencia artificial diseñada específicamente para facilitar la revisión, evaluación y documentación del código fuente en entornos académicos.  
Está enfocada en el lenguaje **PHP**, con soporte avanzado para análisis de calidad, detección de código duplicado, generación automática de comentarios y diagramas UML.

---

## 👥 Integrantes

- José Luis Jarro Cachi - *2020067148*  
- Farley Rodrigo Eduardo Viveros Blanco - *2020066896*  
- Ronal Daniel Lupaca Mamani - *202006146*  

---

## 1️⃣ Introducción

### 🎯 Propósito

**DocuCode-AI** busca optimizar el proceso de evaluación de proyectos de programación mediante el uso de inteligencia artificial, permitiendo a los docentes analizar grandes volúmenes de código de forma rápida y precisa, y brindando retroalimentación inmediata a los estudiantes.

### 🔍 Alcance

La herramienta está dirigida principalmente a docentes universitarios que imparten cursos de programación. Sus principales funcionalidades incluyen:

- Generación automática de comentarios explicativos sobre errores y buenas prácticas.
- Creación de diagramas UML (clases, secuencia).
- Evaluación de la calidad del código.
- Detección de código duplicado o mal estructurado.

### 📚 Definiciones, Siglas y Abreviaturas

| Sigla | Definición |
|-------|------------|
| IA    | Inteligencia Artificial |
| UML   | Unified Modeling Language (Lenguaje Unificado de Modelado) |
| AST   | Abstract Syntax Tree (Árbol Sintáctico Abstracto) |
| PMD   | Herramienta de análisis estático para PHP |
| PHP   | Hypertext Preprocessor (lenguaje de programación) |

### 📚 Referencias

- Documentos académicos sobre análisis de código.
- Estándares **PSR** (*PHP Standards Recommendations*).
- Guías de buenas prácticas en desarrollo de software.

### 👁️ Visión General

**DocuCode-AI** permite transformar el proceso manual de corrección de código en uno semiautomático o totalmente automatizado, ahorrando tiempo y mejorando la calidad educativa mediante IA.

---

## 2️⃣ Posicionamiento

### 🧩 Oportunidad de negocio

Muchos docentes dedican horas a revisar manualmente proyectos de programación. **DocuCode-AI** resuelve este problema ofreciendo una solución accesible, escalable y precisa que mejora la experiencia tanto para docentes como para estudiantes.

### ⚠️ Definición del problema

- La revisión manual de código consume mucho tiempo.
- Falta de documentación clara en proyectos estudiantiles.
- Poca disponibilidad de herramientas automatizadas para este propósito.

---

## 3️⃣ Descripción de los Interesados y Usuarios

![Interesados](https://github.com/user-attachments/assets/43d37288-10e2-478a-bbd2-e68090030264)

### 🌐 Entorno del usuario

Plataforma web accesible desde cualquier dispositivo con conexión a Internet. Diseñada con interfaz intuitiva y amigable tanto para docentes como estudiantes.

---

## 4️⃣ Vista general del producto

### 🧠 Perspectiva del producto

**DocuCode-AI** es una plataforma web basada en PHP que utiliza:

- **OpenAI API** para generar comentarios inteligentes.
- **PlantUML** para diagramas UML.
- **PMD/PHPMD** para análisis de calidad.

Su objetivo es agilizar el proceso de revisión y enseñanza de programación.

### ✨ Resumen de capacidades

- Análisis de código con técnicas de IA.
- Generación automática de comentarios y sugerencias.
- Creación de diagramas UML (clases, secuencia).
- Evaluación de calidad: detección de código duplicado, complejidad ciclomática, estilo y legibilidad.

### ⚙️ Suposiciones y dependencias

#### Lenguaje soportado:

- PHP

#### Herramientas usadas:

- **PMD/PHPMD**: Análisis de código.
- **API de OpenAI (GPT-4 Turbo)**: Generación de comentarios.
- **PlantUML + Graphviz**: Diagramas UML.

#### Infraestructura requerida:

- Conexión estable a Internet.
- Servidor en la nube (**DigitalOcean**).
- Navegador compatible (**Chrome**, **Firefox**, **Edge**).

### 💰 Costos estimados

![Costos](https://github.com/user-attachments/assets/95b199d7-c98a-492d-b348-f76d6ccd8eb2)

### 🔐 Licenciamiento e instalación

- **Servidor**: Ubuntu en Droplet de DigitalOcean.
- **OpenAI API Key**: Necesaria para acceso a GPT-4.
- **PlantUML**: Usado bajo licencia gratuita.

---

## 5️⃣ Características del Producto

![Características](https://github.com/user-attachments/assets/ac9577f3-f09a-415a-b3ab-11c1ff882af1)

---

## 6️⃣ Restricciones

- Dependencia de Internet para acceder a OpenAI API y servidores remotos.
- Uso de APIs externas (OpenAI y PlantUML).
- Requiere navegador web (no disponible como aplicación de escritorio).

---

## 7️⃣ Rangos de Calidad

![Rangos de Calidad](https://github.com/user-attachments/assets/ba573af0-16b3-4042-863d-6c802c396cb6)

---

## 8️⃣ Precedencia y prioridad

1. Desarrollo del motor de análisis de código.
2. Optimización de generación de comentarios y diagramas.
3. Implementación de seguridad y privacidad.
4. Pruebas de usabilidad y ajustes finales.

---

## 9️⃣ Otros requisitos del producto

- **Seguridad**: Protección de datos personales y código subido por usuarios.
- **Cumplimiento normativo**: Seguir buenas prácticas de desarrollo y documentación.
- **Interfaz accesible**: Compatible con dispositivos móviles y navegadores modernos.

---

## 🔟 Conclusiones

**DocuCode-AI** representa una solución innovadora para el ámbito académico, especialmente en la enseñanza de la programación.  
Mediante el uso de inteligencia artificial y herramientas de análisis estático, logra reducir significativamente el tiempo de revisión de proyectos y mejora la calidad de la retroalimentación entregada a los estudiantes.  

Además, al estar desarrollado exclusivamente en **PHP**, con apoyo de **OpenAI API**, **PlantUML**, y alojado en un servidor **DigitalOcean**, ofrece una base sólida y escalable para futuras mejoras y adaptaciones.

---

## 📚 Recursos y Referencias

- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [PHPMD (PHP Mess Detector)](https://phpmd.org/)
- [PlantUML Documentation](https://plantuml.com/)
- [DigitalOcean Droplets](https://www.digitalocean.com/products/droplets)
- [PSR Standards for PHP](https://www.php-fig.org/psr/)

---

