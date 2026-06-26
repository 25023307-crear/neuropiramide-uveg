# Neuropirámide - Análisis Interactivo

Análisis interactivo de la Neuropirámide aplicada a casos de estudio de marcas líderes como Vans y Starbucks.

## 📋 Descripción

Este proyecto es una página web interactiva que explora los seis niveles de procesamiento cerebral de la Neuropirámide en el neuromarketing. Incluye:

- **Línea de tiempo horizontal jerárquica** de los 6 niveles
- **Análisis detallado** de Vans y Starbucks
- **Fondo interactivo** con partículas neurales
- **Descarga en PDF** de toda la información
- **Diseño completamente responsive** para todos los dispositivos

## 🚀 Características

✨ Interfaz moderna y minimalista
✨ Animaciones suaves y fluidas
✨ Línea de tiempo interactiva
✨ Tarjetas con efectos hover
✨ Navegación intuitiva
✨ Barra de progreso de scroll
✨ Descarga de contenido en PDF
✨ Totalmente responsive (mobile, tablet, desktop)

## 📁 Estructura del Proyecto

```
neuropiramide-uveg/
├── index.html              # Archivo principal
├── logo-uveg.svg          # Logo de la Universidad Virtual
├── README.md              # Este archivo
├── LICENSE                # Licencia del proyecto
└── .gitignore            # Archivos a ignorar en Git
```

## 🛠️ Instalación

### Opción 1: Clonar el repositorio

```bash
git clone https://github.com/tuusuario/neuropiramide-uveg.git
cd neuropiramide-uveg
```

### Opción 2: Descargar el ZIP

1. Descarga el archivo ZIP del repositorio
2. Extrae el contenido en tu carpeta deseada
3. Abre `index.html` en tu navegador

## 🌐 Uso Local

1. Abre el archivo `index.html` directamente en tu navegador
2. O usa un servidor local:

```bash
# Con Python 3
python3 -m http.server 8000

# Con Node.js (si tienes http-server instalado)
npx http-server

# Con PHP
php -S localhost:8000
```

Luego accede a `http://localhost:8000` en tu navegador.

## 🚀 Publicación en GitHub Pages

### Paso 1: Crear un repositorio en GitHub

1. Ve a [GitHub](https://github.com/new)
2. Crea un nuevo repositorio llamado `neuropiramide-uveg`
3. No inicialices con README (ya lo tenemos)

### Paso 2: Subir los archivos

```bash
# Inicializa Git (si no lo has hecho)
git init

# Agrega los archivos
git add .

# Realiza el primer commit
git commit -m "Inicial: Proyecto Neuropirámide UVEG"

# Agrega el repositorio remoto
git remote add origin https://github.com/tuusuario/neuropiramide-uveg.git

# Sube a la rama main
git branch -M main
git push -u origin main
```

### Paso 3: Habilitar GitHub Pages

1. Ve a **Settings** en tu repositorio
2. Selecciona **Pages** en el menú lateral
3. En "Source", selecciona **main** y **/ (root)**
4. Haz clic en **Save**

Tu sitio estará disponible en: `https://tuusuario.github.io/neuropiramide-uveg`

## 📱 Responsividad

El proyecto se adapta perfectamente a:

- **Desktop** (1024px+): Línea de tiempo completa horizontal
- **Tablet** (768px-1023px): Scroll horizontal suave
- **Móvil** (480px-767px): Elementos optimizados
- **Pequeños dispositivos** (<480px): Máxima compresión

## 🎨 Personalización

### Cambiar colores

Edita las variables CSS en `index.html`:

```css
:root { 
    --maze-bg: #050505;
    --text-primary: #D1D1D1;
    --text-bright: #FFFFFF;
    /* ... más variables */
}
```

### Cambiar contenido

Edita el HTML directamente en `index.html`:

```html
<section id="portada" class="section">
    <!-- Tu contenido aquí -->
</section>
```

### Cambiar logo

Reemplaza `logo-uveg.svg` con tu propio logo SVG.

## 📄 Contenido

### Secciones

1. **Portada**: Línea de tiempo de los 6 niveles de la Neuropirámide
2. **Introducción**: Contexto sobre neuromarketing
3. **Vans**: Análisis del caso "Off the Wall"
4. **Starbucks**: Análisis del caso "Conexión Humana"
5. **Cita Bibliográfica**: Reflexión sobre neuromarketing
6. **Conclusión**: Síntesis del análisis
7. **Referencias**: Bibliografía completa

## 🔧 Tecnologías Utilizadas

- **HTML5**: Estructura semántica
- **CSS3**: Estilos avanzados con variables y media queries
- **JavaScript**: Interactividad y animaciones
- **Canvas**: Efecto de partículas neurales
- **GSAP**: Animaciones suaves
- **html2pdf.js**: Generación de PDF
- **Lucide Icons**: Iconografía moderna

## 📦 Dependencias Externas

- GSAP 3.12.5 (CDN)
- ScrollTrigger (CDN)
- Lucide Icons (CDN)
- html2pdf.js (CDN)

Todas las dependencias se cargan desde CDN, no requiere instalación local.

## 📝 Licencia

Este proyecto está bajo licencia MIT. Consulta el archivo `LICENSE` para más detalles.

## 👤 Autor

**José Antonio Lorenzo Mora**
- Matrícula: 25 02 330 7
- Revisado por: Eva María Alonso Zaragoza
- Institución: Universidad Virtual del Estado de Guanajuato (UVEG)

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Para cambios importantes:

1. Fork el repositorio
2. Crea una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📞 Soporte

Si encuentras problemas o tienes sugerencias, abre un issue en el repositorio.

## 🎯 Roadmap

- [ ] Agregar más casos de estudio
- [ ] Implementar modo oscuro/claro
- [ ] Agregar traducciones (EN, PT, FR)
- [ ] Mejorar animaciones en mobile
- [ ] Agregar comentarios interactivos

## 📊 Estadísticas

- **Líneas de código**: ~1,200
- **Archivos**: 4
- **Tamaño total**: ~150KB
- **Tiempo de carga**: <2s (optimizado)

---

**Última actualización**: 25 de Junio de 2026

Hecho con ❤️ para UVEG
