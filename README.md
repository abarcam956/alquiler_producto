Alquiler Producto - Módulo Odoo
Módulo personalizado para Odoo que gestiona el alquiler de productos, permitiendo configurar reglas de precios por tiempo y controlar disponibilidades en inventario.
​

✨ Características Principales
✅ Configuración de productos como "alquilables" con precios por hora, día o semana

✅ Integración completa con ventas, inventario y órdenes de alquiler

✅ Soporte para periodos mínimos de alquiler y seguimiento de stock disponible

✅ Gestión automática de entregas, devoluciones y facturación recurrente

📦 Instalación
bash
1. Copia la carpeta `alquiler_producto` en `/path/to/odoo/addons/`
2. Reinicia Odoo server
3. Actualiza lista de apps: Apps → Update Apps List
4. Busca "Alquiler Producto" e instala
Dependencias: Sales, Inventory (incluido en Odoo Community)
​

⚙️ Configuración
Productos → Productos → Crear/Editar producto

Marcar "Puede alquilarse"

Pestaña Alquiler:

text
- Precio por hora: 10€
- Precio por día: 80€
- Duración mínima: 1 día
🚀 Uso Rápido
text
Alquiler → Órdenes de Alquiler → Crear
→ Seleccionar productos alquilables
→ Definir fechas inicio/fin
→ Confirmar → Odoo gestiona todo
🗂️ Estructura del Módulo
text
alquiler_producto/
├── __manifest__.py      # Metadatos del módulo
├── __init__.py         # Inicialización
├── models/             # Modelos (producto.alquiler, etc.)
├── views/              # Vistas XML
├── data/               # Datos iniciales
└── security/           # Permisos
🤝 Contribuir
Fork del repositorio

Crear feature branch (git checkout -b feature/nueva-funcionalidad)

Commit cambios (git commit -m 'Add nueva funcionalidad')

Push al branch (git push origin feature/nueva-funcionalidad)

Abrir Pull Request

📄 Licencia
text
MIT License
Copyright (c) 2026 Sergi235-SN

Puedes usar, modificar y distribuir libremente.