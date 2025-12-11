# 📚 Libro de Contabilidad v0.4+

Aplicación web progresiva (PWA) para gestionar gastos e ingresos personales 
y empresariales con múltiples libros personalizados, análisis financiero 
y funcionalidad offline.

## ✨ Características principales

- 📖 **Libros personalizados**: Crea varios libros (personal, negocio, proyectos)
- 💰 **Gastos e Ingresos**: Registra con categorías y tipos personalizables
- 📊 **Dashboard financiero**: Visualiza totales, balance y análisis en tiempo real
- 🎨 **6 Temas de color**: Personaliza cada libro con tu estilo
- 📱 **Funciona offline**: IndexedDB + Service Worker
- 🔒 **Protección de código**: Anti-robo, watermark digital
- 🌍 **Multidivisa**: COP, USD, EUR, MXN, ARS, BRL

## 🚀 Acceso rápido

- [Instalación](installation)
- [Guía de usuario](user-guide)
- [Arquitectura técnica](architecture)
- [Roadmap](roadmap)
- [FAQ](faq)

# 🔧 Instalación

## Opción 1: Ejecutar localmente

1. Abre `index.html` en tu navegador
2. ¡Listo! (No requiere servidor)

## Opción 2: Como PWA

1. Entra a la app desde el navegador
2. Chrome: Menú → "Instalar Libro de Contabilidad"
3. Safari: Compartir → "Agregar a Pantalla de inicio"
4. Ahora funciona como app nativa + offline

## Opción 3: Desplegar en servidor

- Netlify, Vercel, GitHub Pages (gratis)

# 📖 Guía de usuario

## Crear un libro

1. Pestaña "Mis Libros"
2. Nombre: "Mi Negocio 2025"
3. Tema: Selecciona color
4. Clic "Crear Libro"

## Registrar un gasto

1. Pestaña "Mis Finanzas"
2. Completa:
   - Fecha
   - Categoría (Alimentación, Transporte, etc.)
   - Descripción
   - Monto
   - Tipo (Gasto, Gastos Hormiga, Ingreso, Inversión)
3. Clic "Agregar Gasto"

## Tipos de gastos explicados

| Tipo | Descripción |
|------|-------------|
| **Gasto** | Gasto normal (dinero que sale) |
| **Gastos Hormiga** | Pequeños gastos sin planificar |
| **Ingreso** | Dinero que entra |
| **Inversión** | Dinero invertido en negocios |

## Límite diario

1. "Mi Límite Diario" → Editar
2. Ingresa el monto máximo para gastar hoy
3. La barra te muestra cuánto has gastado
4. ⚠️ Alerta si lo superas

# 🏗️ Arquitectura técnica

## Stack tecnológico

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Storage**: IndexedDB (principal), localStorage (respaldo)
- **Offline**: Service Worker + manifest.json
- **UI**: Diseño responsivo con clamp() y CSS Grid

## Estructura de datos

### Books (Libros)


# ❓ Preguntas frecuentes

**¿Mi información está segura?**
Sí, todo se guarda localmente en tu dispositivo (IndexedDB). 
Nada se envía a servidores.

**¿Funciona sin internet?**
Totalmente. Después de la primera carga, funciona offline.

**¿Cómo cambio de moneda?**
Dashboard → Desplegable "Moneda" → Selecciona tu divisa.

**¿Puedo usar en múltiples dispositivos?**
No (por ahora). Los datos están locales. v1.0 incluirá sincronización.

**¿Cómo elimino un libro?**
Mis Libros → Tarjeta del libro → Botón 🗑️ → Confirmar.

**¿Se pierden datos si borro la app?**
Sí (en móvil). Descarga tus datos como CSV antes de desinstalar.




