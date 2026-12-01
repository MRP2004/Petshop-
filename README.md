# Petshop · tienda y gestión de ventas

Aplicación web grupal desarrollada para Desarrollo de Software (UTN FRRo). Permite explorar un catálogo de productos para mascotas, registrar compras y gestionar inventario, promociones y ventas desde un panel interno.

## Funciones principales

- Catálogo con búsqueda, filtros y detalle de productos; carrito y checkout con **pago simulado**.
- Cuentas de cliente, vendedor y administrador, con rutas protegidas.
- Gestión interna de productos, stock, clientes, proveedores, promociones y pedidos.
- Comprobantes PDF, solicitudes de cancelación y seguimiento de estados de venta.

**Tecnologías:** React + Vite en el frontend; Node.js + Express, Sequelize y MySQL en el backend. Incluye pruebas unitarias, de integración y recorridos E2E con Playwright. El estado y alcance de las verificaciones se documentan en [Estado del proyecto](docs/estado-proyecto.md).

## Puesta en marcha

Requisitos: Node.js 24.x, npm y MySQL con una base de desarrollo creada. El frontend y el backend se instalan y ejecutan por separado:

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Completá `backend/.env` con las credenciales de **tu propia base de desarrollo**, la URL del frontend y un `JWT_SECRET` de prueba. En otra terminal:

```bash
cd frontend
npm install
cp .env.example .env
npm run dev
```

Abrí `http://localhost:5173`. Si querés cargar productos y usuarios de demostración, desde `backend/` ejecutá `npm run sembrar:demo`. Las instrucciones detalladas, variables y bases aisladas para pruebas están en [Instalación backend](docs/backend-instalacion.md) e [Instalación frontend](docs/frontend-instalacion.md).

## Mi aporte

Soy Mauro Pérez. Mi caso de uso (CU-04) cubre el flujo de compra y venta: cotización, pago simulado, registro seguro de la operación, comprobante y gestión de cancelaciones. Los detalles técnicos y límites están en [CU-04: checkout y pago](docs/cu04-checkout-pago.md) y [CU-04: cierre](docs/cu04-informe-cierre.md). El proyecto es **grupal**; esta presentación no atribuye el trabajo de mis compañeros a una sola persona.

## Documentación

- [Mapa de pantallas, API y servicios](docs/mapa-del-sistema.md)
- [Casos de uso](docs/casos-de-uso.md)
- [Diseño de la base de datos](docs/backend-base-de-datos.md)
- [Pruebas backend](docs/backend-pruebas.md) y [pruebas frontend](docs/frontend-pruebas.md)
- [Consigna original de la materia](docs/consigna-original.md)

> Proyecto académico. Los pagos son simulados; no hay pasarela de cobro real.
