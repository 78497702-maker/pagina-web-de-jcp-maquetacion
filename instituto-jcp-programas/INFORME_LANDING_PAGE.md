# INFORME TÉCNICO - LANDING PAGE
## I.E.S.T.P. Jaime Cerrón Palomino

---

## 1. OBJETIVO DE LA LANDING PAGE

La landing page del Instituto de Educación Superior Tecnológico Público "Jaime Cerrón Palomino" tiene como objetivo principal:

**Presentar y promocionar los programas académicos del instituto** para atraer estudiantes potenciales y facilitar el proceso de admisión. Específicamente busca:

- Mostrar los dos programas de estudio: "Diseño y Programación Web" y "Producción Agropecuaria"
- Proporcionar información detallada sobre cada carrera técnica
- Facilitar el contacto directo con el instituto para consultas y admisiones
- Generar confianza mediante estadísticas de empleabilidad (95%) y formación práctica
- Crear una experiencia digital moderna que refleje la calidad educativa del instituto

---

## 2. JUSTIFICACIÓN DEL DISEÑO

### 2.1 Paleta de Colores
La paleta cromática fue seleccionada estratégicamente:

- **Azul Institucional (#1e3a8a)**: Color principal que transmite confianza, profesionalismo y estabilidad educativa
- **Azul Claro (#3b82f6)**: Para elementos interactivos y gradientes, manteniendo coherencia visual
- **Verde Agropecuario (#10b981)**: Representa el programa de Producción Agropecuaria, conectando con la naturaleza y sostenibilidad
- **Naranja Tecnológico (#f59e0b)**: Simboliza innovación y tecnología para el programa de Diseño Web
- **Grises Neutros**: Para texto y elementos secundarios, garantizando legibilidad

### 2.2 Tipografías
Se implementaron dos familias tipográficas complementarias:

- **Poppins**: Tipografía principal para títulos y elementos destacados
  - Moderna, legible y profesional
  - Transmite innovación y accesibilidad
- **Inter**: Tipografía secundaria para texto corrido
  - Excelente legibilidad en pantallas
  - Optimizada para lectura prolongada

### 2.3 Estilo Visual
- **Diseño moderno y limpio**: Espacios amplios, elementos bien definidos
- **Gradientes sutiles**: Aportan profundidad sin sobrecargar
- **Imágenes de fondo con overlay**: Las tarjetas de programas incluyen imágenes representativas con efectos de mezcla
- **Iconografía consistente**: Emojis y símbolos que facilitan la comprensión rápida
- **Sombras y efectos hover**: Mejoran la interactividad y feedback visual

---

## 3. ORGANIZACIÓN DE LA MAQUETACIÓN

### 3.1 Estructura Semántica HTML5
```
Header (Navegación fija)
├── Logo + Marca institucional
└── Menú de navegación

Hero Section (Pantalla completa)
├── Título principal
├── Estadísticas destacadas
└── Call-to-action

Programs Section
├── Grid de programas (2 columnas)
├── Tarjetas con imágenes de fondo
└── Modales informativos

Contact Section
├── Grid de información (2 columnas)
├── Datos de contacto
└── Formulario de consultas

Footer
└── Enlaces y derechos de autor
```

### 3.2 Sistema de Grid CSS
- **CSS Grid**: Para layouts principales (programas, contacto)
- **Flexbox**: Para alineación y distribución de elementos
- **Container centralizado**: Máximo 1200px con padding lateral
- **Espaciado consistente**: Sistema de márgenes y paddings uniformes

### 3.3 Arquitectura CSS
- **Variables CSS personalizadas**: Colores y fuentes centralizadas
- **Metodología modular**: Estilos organizados por componentes
- **Reset CSS**: Normalización cross-browser
- **Separación de responsabilidades**: CSS externo para mantenibilidad

---

## 4. IMPLEMENTACIÓN RESPONSIVE

### 4.1 Estrategia Mobile-First
El diseño responsive se implementó con tres breakpoints principales:

**Desktop (>768px)**
- Layout de 2 columnas para programas y contacto
- Navegación horizontal completa
- Tarjetas de programas con hover effects

**Tablet (≤768px)**
- Grid de una columna para mejor legibilidad
- Navegación oculta (se puede implementar menú hamburguesa)
- Ajuste de tipografías (H1: 2rem, H2: 1.5rem)
- Hero section reducido a 80vh

**Mobile (≤480px)**
- Padding reducido en contenedores
- Elementos apilados verticalmente
- Optimización de espacios para pantallas pequeñas

### 4.2 Técnicas Responsive Aplicadas
```css
/* Media queries específicas */
@media (max-width: 768px) {
    .programs-grid { grid-template-columns: 1fr; }
    .hero-stats { flex-direction: column; }
}

/* Grid adaptativo */
.programs-grid {
    grid-template-columns: repeat(auto-fit, minmax(500px, 1fr));
}

/* Imágenes responsivas */
.logo {
    width: 60px;
    height: 60px;
    object-fit: contain;
}
```

### 4.3 Optimizaciones Móviles
- **Viewport meta tag**: Configuración correcta para dispositivos móviles
- **Touch-friendly**: Botones y enlaces con área de toque adecuada (mínimo 44px)
- **Formularios optimizados**: Inputs con tipos específicos (email, tel)
- **Navegación suave**: Scroll animado entre secciones
- **Modal responsive**: Adaptación automática al tamaño de pantalla

---

## 5. FUNCIONALIDADES IMPLEMENTADAS

### 5.1 Interactividad JavaScript
- **Modales informativos**: Detalles completos de cada programa
- **Navegación suave**: Scroll animado entre secciones
- **Validación de formularios**: Verificación de campos obligatorios
- **Eventos de teclado**: Cerrar modal con tecla ESC
- **Gestión de estados**: Control de overflow del body en modales

### 5.2 Experiencia de Usuario
- **Loading states**: Transiciones suaves en hover
- **Feedback visual**: Cambios de color en elementos interactivos
- **Accesibilidad**: Alt text en imágenes, estructura semántica
- **Performance**: CSS y JS optimizados, imágenes comprimidas

---

## 6. TECNOLOGÍAS UTILIZADAS

- **HTML5**: Estructura semántica y accesible
- **CSS3**: Estilos modernos con Grid, Flexbox y variables
- **JavaScript Vanilla**: Funcionalidad sin dependencias externas
- **Google Fonts**: Tipografías web optimizadas
- **Responsive Design**: Adaptación multi-dispositivo

---

## 7. CONCLUSIONES

La landing page del I.E.S.T.P. Jaime Cerrón Palomino cumple exitosamente con los objetivos planteados:

✅ **Presentación efectiva** de los programas académicos
✅ **Diseño profesional** que refleja la calidad institucional  
✅ **Experiencia responsive** optimizada para todos los dispositivos
✅ **Funcionalidad completa** con formularios y navegación intuitiva
✅ **Código limpio y mantenible** siguiendo mejores prácticas

La implementación logra un equilibrio entre estética moderna y funcionalidad práctica, proporcionando una herramienta efectiva para la captación de estudiantes y la comunicación institucional.

---

**Desarrollado por:** [Tu nombre]  
**Fecha:** Diciembre 2025  
**Tecnologías:** HTML5, CSS3, JavaScript