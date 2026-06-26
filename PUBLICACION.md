# Guía de Publicación en GitHub

Esta guía te ayudará a publicar el proyecto en GitHub y habilitarlo en GitHub Pages.

## 📋 Requisitos Previos

- Cuenta de GitHub (crea una en [github.com](https://github.com) si no tienes)
- Git instalado en tu computadora ([descargar Git](https://git-scm.com/download))
- Terminal o Command Prompt

## 🚀 Pasos para Publicar

### Paso 1: Crear un Repositorio en GitHub

1. Inicia sesión en [GitHub](https://github.com)
2. Haz clic en el **+** en la esquina superior derecha
3. Selecciona **New repository**
4. Completa los datos:
   - **Repository name**: `neuropiramide-uveg`
   - **Description**: "Análisis interactivo de la Neuropirámide - UVEG"
   - **Public**: Selecciona esta opción para que sea visible
   - **Initialize this repository with**: Déjalo vacío
5. Haz clic en **Create repository**

### Paso 2: Configurar Git Localmente

Abre tu terminal/Command Prompt en la carpeta del proyecto y ejecuta:

```bash
# Inicializa el repositorio Git
git init

# Configura tu usuario (hazlo una sola vez)
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@ejemplo.com"

# Agrega todos los archivos
git add .

# Realiza el primer commit
git commit -m "Inicial: Proyecto Neuropirámide UVEG"

# Agrega el repositorio remoto (reemplaza TU_USUARIO)
git remote add origin https://github.com/TU_USUARIO/neuropiramide-uveg.git

# Cambia el nombre de la rama a 'main' (si es necesario)
git branch -M main

# Sube los archivos a GitHub
git push -u origin main
```

### Paso 3: Habilitar GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** (Configuración)
3. En el menú lateral, selecciona **Pages**
4. En la sección "Build and deployment":
   - **Source**: Selecciona **Deploy from a branch**
   - **Branch**: Selecciona **main** y **/ (root)**
5. Haz clic en **Save**

**¡Listo!** Tu sitio estará disponible en:
```
https://TU_USUARIO.github.io/neuropiramide-uveg
```

Espera 1-2 minutos para que GitHub publique el sitio.

## 📝 Comandos Útiles para Futuras Actualizaciones

Cuando hagas cambios en los archivos:

```bash
# Ver el estado de los cambios
git status

# Agregar cambios específicos
git add nombre-del-archivo.html

# O agregar todos los cambios
git add .

# Crear un commit con los cambios
git commit -m "Descripción del cambio"

# Subir los cambios a GitHub
git push
```

## 🔄 Flujo de Trabajo Típico

```bash
# 1. Haz cambios en tus archivos locales

# 2. Verifica qué cambió
git status

# 3. Agrega los cambios
git add .

# 4. Crea un commit descriptivo
git commit -m "Agregué nueva sección de análisis"

# 5. Sube a GitHub
git push
```

## 🆘 Solución de Problemas

### Error: "fatal: not a git repository"

Asegúrate de estar en la carpeta correcta y ejecuta:
```bash
git init
```

### Error: "fatal: could not read Username"

Configura tu usuario:
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu.email@ejemplo.com"
```

### GitHub Pages no se actualiza

1. Verifica que la rama sea **main** en Settings > Pages
2. Espera 1-2 minutos después de hacer push
3. Limpia el caché del navegador (Ctrl+Shift+Delete)

### Error de autenticación

Si GitHub pide contraseña, usa un **Personal Access Token**:

1. Ve a GitHub > Settings > Developer settings > Personal access tokens
2. Genera un nuevo token con permisos de `repo`
3. Usa el token como contraseña cuando Git lo pida

## 📊 Verificar la Publicación

1. Abre tu navegador
2. Ve a: `https://TU_USUARIO.github.io/neuropiramide-uveg`
3. ¡Deberías ver tu página en vivo!

## 🎨 Personalizar la Página

Puedes editar cualquier archivo directamente en GitHub:

1. Ve a tu repositorio
2. Haz clic en el archivo que quieras editar
3. Haz clic en el lápiz (✏️) para editar
4. Haz cambios
5. Haz clic en **Commit changes**

## 📱 Compartir tu Página

Comparte el enlace:
```
https://TU_USUARIO.github.io/neuropiramide-uveg
```

O crea un QR con herramientas como:
- [QR Code Generator](https://www.qr-code-generator.com/)
- [QR Code Monkey](https://www.qrcode-monkey.com/)

## 🔐 Hacer el Repositorio Privado

Si quieres que solo ciertos usuarios vean el código:

1. Ve a Settings
2. Desplázate hasta "Danger Zone"
3. Haz clic en "Change repository visibility"
4. Selecciona **Private**
5. Confirma

**Nota**: GitHub Pages sigue siendo público incluso si el repositorio es privado.

## 📚 Recursos Adicionales

- [Documentación de GitHub Pages](https://docs.github.com/es/pages)
- [Guía de Git](https://git-scm.com/book/es/v2)
- [GitHub Guides](https://guides.github.com/)

---

¡Felicidades! Tu proyecto está listo para compartir con el mundo. 🎉
