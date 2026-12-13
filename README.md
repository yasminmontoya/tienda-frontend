# Tienda: frontend

Frontend en Angular de una tienda de papelería con lista de deseos. Consume la API REST de [tienda-backend](https://github.com/yasminmontoya/tienda-backend), hecha en Spring Boot.

## Funcionalidades

- **Productos:** catálogo con imagen, precio y cantidad disponible; avisa cuando un producto no tiene stock.
- **Lista de deseos:** agregar y quitar productos, con confirmación (SweetAlert2).
- **Histórico:** registro con fecha de cada producto agregado o quitado de la lista de deseos.

## Tecnologías

Angular 16 · TypeScript · RxJS · SweetAlert2

## Estructura

```
src/app/
├── components/   lista-productos, lista-deseos y lista-historico
├── models/       Producto, Deseo e Histórico
└── services/     Servicios que llaman a la API
```

## Cómo ejecutarlo

1. Ten corriendo el backend [tienda-backend](https://github.com/yasminmontoya/tienda-backend) en `http://localhost:8080`.
2. Ejecuta:
   ```bash
   npm install
   npx ng serve
   ```
3. Abre `http://localhost:4200/`.

## Autora

Yasmin Montoya · [GitHub](https://github.com/yasminmontoya)
