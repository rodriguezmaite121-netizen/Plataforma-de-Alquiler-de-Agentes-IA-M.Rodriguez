# 📄 Especificación Técnica: Prototipo Panel de Administración AgentHub

Este documento establece el contrato de diseño, estructura y comportamiento para el prototipo HTML/Tailwind de AgentHub. Toda la información mostrada es estática (hardcodeada) y la interactividad se resuelve mediante Vanilla JavaScript en el cliente.

---

## 🛠️ 1. Sistema de Diseño y Arquitectura Base

### 🌓 Mecanismo de Modo Oscuro (Tailwind CSS)
- **Control:** Un botón tipo Toggle en el Header añade/remueve la clase `.dark` en la etiqueta `<html>`.
- **Paleta de Colores Adaptativa:**
  - Fondo de pantalla: `bg-slate-50` / `dark:bg-slate-900`
  - Tarjetas, Tablas y Modales: `bg-white border-slate-200` / `dark:bg-slate-800 dark:border-slate-700`
  - Texto Principal: `text-slate-900` / `dark:text-slate-100`
  - Texto Secundario: `text-slate-500` / `dark:text-slate-400`
  - Color de Acento (Botones/Enlaces activos): Indigo (`bg-indigo-600` / `dark:bg-indigo-500`)

### 📱 Layout General (Estructura de la Pantalla)
- **Contenedor Principal:** `flex min-h-screen w-full overflow-hidden`.
- **Navegación Lateral (<aside>):** Ancho fijo de `w-64`. Persistente. Fondo oscuro unificado `bg-slate-950 text-slate-200` para mantener estética premium. Contiene el logotipo y la lista vertical de las 6 secciones.
- **Área de Contenido:** Un contenedor flexible de columna (`flex-1 flex flex-col h-screen overflow-hidden`).
- **Barra Superior (<header>):** Altura fija `h-16`, borde inferior. Contiene el título dinámico de la sección y el Toggle de modo oscuro.
- **Espacio de Trabajo (<main>):** `flex-1 overflow-y-auto p-6 space-y-6`.

---

## 🗂️ 2. Especificación Detallada de las 6 Secciones

### Seccion 1: Dashboard
- **Fila de Métricas (Grid de 4 columnas):**
  - *Ingresos Totales (Este Mes):* Texto verde (`text-emerald-600`), valor `$45,280.00`. Icono de billete.
  - *Pérdida Total por Descuentos:* Texto rojo (`text-rose-600`), valor `$3,150.00`. Icono de cupón de descuento.
  - *Agentes Activos:* Texto azul (`text-blue-600`), valor `1,420`. Icono de servidor o chip.
  - *Agentes Fallando:* Texto naranja (`text-amber-600`), valor `12` con un punto parpadeante (`animate-pulse`). Icono de advertencia.
- **Gráfico de Actividad Semanal:** Un contenedor rectangular con bordes discontinuos (`border-dashed border-slate-300 dark:border-slate-700`). Muestra una simulación de gráfico de barras verticales usando puros bloques div coloreados de Tailwind.

### Sección 2: Gestión de Usuarios
- **Tabla de Datos:** Columnas para Nombre, Email, Plan y Estado.
- **Datos de prueba (Hardcodeados):**
  - "Carlos Mendoza", "carlos@acme.com", Plan: `Enterprise` (Badge violeta), Estado: `Activo` (Badge verde).
  - "Ana Gómez", "ana@startup.io", Plan: `Startup` (Badge azul), Estado: `Inactivo` (Badge gris).
- **Menú de Acciones (Dropdown):** Al pulsar el botón `⋮` en la fila, flota un menú absoluto con las opciones "Ver detalle" y "Eliminar".
- **Modal de Detalle:** Un overlay a pantalla completa (`fixed inset-0 bg-slate-950/50 backdrop-blur-sm`). Muestra el perfil completo expandido del usuario. Posee un botón "X" de cierre y se cierra también al hacer clic fuera del recuadro (backdrop).

### Sección 3: Gestión de Agentes
- **Estructura del Listado:** Filas horizontales que muestran: Nombre del Agente, Nombre del Propietario (Cliente), Estado Actual (Badges: Activo/Inactivo/Fallando) y un botón de flecha (`chevron-down`).
- **Control Expandible de Skills:** Por defecto, las habilidades están ocultas. Al hacer clic en la flecha de la fila, se despliega hacia abajo una caja contenedora con transiciones suaves (`transition-all`) que muestra las habilidades en formato de etiquetas pequeñas (ej: `Web Scraping`, `PDF Reader`).
- **Dropdown de Acciones (⋮):** Opciones "Configurar" y "Eliminar".
- **Modal de Configuración:** Al elegir "Configurar", abre una ventana emergente que contiene un cuadro de texto largo (`<textarea>`) precargado con el "System Prompt" del agente (las instrucciones de comportamiento base de la IA).

### Sección 4: Catálogo de Skills
- **Banner Informativo Superior:** Caja de texto fija con fondo tenue (`bg-indigo-50 dark:bg-indigo-950/40 text-indigo-900 dark:text-indigo-200 p-4 rounded-lg`) que explica textualmente el concepto de una "Skill" en AgentHub como bloques modulares de funciones.
- **Listado de Habilidades:** Una cuadrícula de tarjetas. Cada tarjeta detalla: Nombre de la habilidad, descripción breve (ej: "Permite al agente programar y leer eventos de Google Calendar") y un contador que indica "X agentes usándola actualmente".
- **Dropdown de Acciones (⋮):** Opciones "Ver detalle" y "Eliminar".

### Sección 5: Contrataciones de Agentes
- **Tabla de Historial:** Columnas para Empresa Cliente, Agente Rentado, Skills Contratadas, Fechas del periodo contractual e Importe Bruto Pagado.
- **Dropdown de Acciones (⋮):** Opción única "Ver detalle".
- **Modal de Factura:** Abre un desglose financiero claro que muestra: el costo base del agente por hora, una lista de precios individuales por cada habilidad añadida y el total matemático final sumado abajo.

### Sección 6: Log de Errores
- **Tabla Cronológica de Eventos:** Columnas para Marca de Tiempo (Timestamp), Nombre del Agente, Tipo de Error y Descripción Breve.
- **Categorización Visual (Severidad):**
  - Errores críticos (ej: "API_TIMEOUT_CRITICAL") usan Badges de fondo rojo brillante.
  - Advertencias menores (ej: "RATE_LIMIT_WARNING") usan Badges amarillos.
- **Dropdown de Acciones (⋮):** Opciones "Ver detalle" (abre un modal de código oscuro `<pre>` que emula la traza de error técnica del servidor) y "Marcar como resuelto".

---

## ⚡ 3. Lógica de Control de Interacciones (Vanilla JS)

Para que el prototipo funcione sin un backend, el archivo único `index.html` tendrá una etiqueta de script al final con tres mecanismos lógicos en JavaScript puro:

1. **Navegación SPA:** Un escuchador de clics en los enlaces del menú lateral. Agrega la clase `hidden` a todas las secciones de la interfaz y remueve la clase `hidden` únicamente de la sección seleccionada.
2. **Controladores de Modales y Dropdowns:** Funciones simples para cambiar clases visuales (ej: de `hidden` a `flex` para mostrar modales, o alternar `hidden` en los menús flotantes `⋮`).
3. **Manejador del Backdrop:** Un detector de clics global que verifica si el usuario hizo clic en el fondo translúcido de un modal para cerrarlo de inmediato.
