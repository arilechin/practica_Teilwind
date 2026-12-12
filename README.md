# 📊 Dashboard de Influencer

Un **dashboard profesional, moderno y completamente responsive** para analizar el rendimiento de influencers en redes sociales. Visualiza KPIs, ingresos, tasas de conversión y engagement en tiempo real.

> **Hecho con:** HTML5 semántico | Tailwind CSS v4 | Chart.css | Diseño mobile-first

---

## ✨ Características Principales

### 📈 KPIs en Tiempo Real
- **Total Revenue:** Ingresos brutos totales
- **My Earnings:** Ganancias personales (con porcentaje aplicado)
- **Avg. Conversion:** Tasa de conversión promedio por plataforma
- **Avg. Engagement:** Tasa de engagement promedio

Tarjetas interactivas con colores personalizados, hover effects y animaciones suaves.

### 📊 Gráficos de Rendimiento
- **Pie Chart:** Distribución de alcance de contenido por plataforma (Instagram, TikTok, YouTube)
- **Bar Chart:** Engagement por plataforma con datos comparativos
- Integración completa con **Chart.css** para visualizaciones profesionales

### 💼 Análisis de Productos Afiliados
- Tabla de productos afiliados con ingresos generados
- Filtros visuales tipo "pill" para categorización
- Tarjetas de producto con badges de estado
- Responsive scroll en móvil, full display en desktop

### 📱 Tablas Interactivas
- **Tabla de Productos:** Listado completo de afiliaciones con filtros
- **Tabla de Plataformas:** Métricas por canal social
- Filtros activos/inactivos con transiciones suaves
- Badges de estado (Activo, Pendiente, Completado)

### 🤝 Colaboraciones Recientes
- Colaboraciones de marca (Brand Collaborations)
- Colaboraciones de contenido (Content Collaborations)
- Grid responsive que se adapta a todos los tamaños
- Tarjetas con hover effects profesionales

### 📱 Diseño 100% Responsive
- **Mobile:** Optimizado para pantallas pequeñas con navegación simplificada
- **Tablet:** Distribución equilibrada con grids de 2 columnas
- **Desktop:** Experiencia full con grids de 4 columnas
- Media queries claras para 3 breakpoints principales

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Propósito | Versión |
|-----------|----------|---------|
| **HTML5** | Estructura semántica y accesible | Estándar actual |
| **Tailwind CSS** | Utilidades de estilo moderno y responsivo | v4 (CDN) |
| **Chart.css** | Gráficos CSS puros sin JavaScript | v3.0.0 |
| **Google Fonts** | Tipografía profesional (Inter) | Última |
| **CSS Personalizado** | Estilos avanzados, animaciones y micro-interacciones | - |

### Stack de Desarrollo
- **Frontend:** HTML + CSS + Tailwind
- **Servidor Local:** Python Flask
- **Sin dependencias externas** de JavaScript

---

## 🚀 Cómo Ejecutar

### Requisitos Previos
- Python 3.x instalado
- pip (gestor de paquetes de Python)

### Instalación

1. **Clona o descarga el proyecto:**
```bash
git clone <tu-repo>
cd practica_Teilwind
```

2. **Instala Flask:**
```bash
pip3 install flask
```

3. **Inicia el servidor local:**
```bash
python3 server.py
```

4. **Abre en tu navegador:**
```
http://localhost:3000
```

✅ El dashboard se abrirá automáticamente en `index.html`

### Desarrollo
El servidor incluye **auto-reload**: cualquier cambio en los archivos se refleja instantáneamente en el navegador.

---

## 📂 Estructura de Archivos

```
practica_Teilwind/
├── index.html              # Archivo principal - Dashboard completo (488 líneas)
├── styles.css              # Estilos personalizados - Comportamiento visual (1,085 líneas)
├── server.py               # Servidor Flask local para desarrollo
├── README.md               # Este archivo
├── learn.json              # Metadatos de aprendizaje
└── .git/                   # Control de versión
```

### Detalles de Archivos Principales

**`index.html`** (488 líneas, 29 KB)
- HTML5 semántico con meta tags y viewport responsivo
- Integración de Tailwind CSS v4 (CDN) + Google Fonts
- 50+ clases de Tailwind CSS aplicadas
- 7 secciones principales: header, KPIs, gráficos, tablas, colaboraciones, footer

**`styles.css`** (1,085 líneas, 20 KB)
- 39 clases personalizadas únicas
- 22 media queries para 3 breakpoints (mobile, tablet, desktop)
- Pseudo-elementos avanzados (::before, ::after, ::selection)
- Animaciones, transiciones y hover effects profesionales
- Estilos para impresión (print styles)

---

## 🎨 Diseño y Responsividad

### Breakpoints
| Dispositivo | Rango | Grid KPIs | Grid Charts |
|-----------|-------|-----------|-------------|
| 📱 Móvil | < 640px | 1 columna | 1 columna |
| 📱 Tablet | 640–1023px | 2 columnas | 1 columna |
| 🖥️ Desktop | ≥ 1024px | 4 columnas | 3 columnas |

### Media Queries
- Font sizes escalables: 14px (móvil) → 15px (tablet) → 16px (desktop)
- Padding responsivo: 0.75rem (móvil) → 1rem (desktop)
- Componentes reordenados automáticamente según pantalla
- Tablas con scroll horizontal en dispositivos pequeños

---

## 🎯 Estrategia de Estilos

Este proyecto usa una **estrategia híbrida de CSS**:

- **Tailwind CSS:** Proporciona utilidades base (grid, spacing, colores, tipografía)
- **Custom CSS (styles.css):** Añade comportamiento avanzado (animaciones, hover effects, media queries refinadas, pseudo-elementos)

✅ **Sin conflictos de especificidad** | ✅ **Código limpio y mantenible** | ✅ **Fácil de escalar**

---

## 📖 Documentación Incluida

El proyecto incluye documentación técnica completa:

- **`TECHNICAL_SUMMARY.md`** – Resumen de integración y ubicación de estilos
- **`INTEGRATION_REPORT.md`** – Análisis técnico exhaustivo
- **`FINAL_REVIEW.txt`** – Verificación visual y checklists

---

## 🎓 Aprendizaje

Este proyecto demuestra:
- ✅ Estructura semántica HTML5
- ✅ Responsive design con Tailwind CSS v4
- ✅ Integración de librerías CSS (Chart.css)
- ✅ Estrategia hybrid CSS (Tailwind + Custom)
- ✅ Media queries y mobile-first approach
- ✅ Accesibilidad (focus states, semantic HTML)
- ✅ Mejores prácticas en frontend

Perfecto para aprender **desarrollo web moderno** o como base para proyectos reales.

---

## 🤝 Créditos

**Proyecto:** Dashboard de Influencer  
**Institución:** 4Geeks Academy  
**Basado en:** Plantilla HTML Hello de [4Geeks Academy](https://github.com/4GeeksAcademy/html-hello)

Contribuidores originales de la plantilla:
- [Alejandro Sanchez](https://twitter.com/alesanchezr)
- [Comunidad 4Geeks Academy](https://github.com/4GeeksAcademy/html-hello/graphs/contributors)

---

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

## 🚦 Estado del Proyecto

✅ **Completado y verificado**
- Todos los KPIs, gráficos y tablas funcionales
- Responsive en mobile, tablet y desktop
- Documentación técnica completa
- Listo para producción

---

**¿Preguntas o sugerencias?** Abre un issue o contacta con el equipo de 4Geeks Academy.

🌐 Visita [4Geeks Academy](https://4geeksacademy.com) para más proyectos y recursos de aprendizaje.
