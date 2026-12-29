# Comparador de precios

¿Dónde sale más barato? MarkComp busca un producto en Jumbo, Éxito y Carulla al mismo tiempo y ordena los resultados por precio.

[Ver demo](https://contador-front.onrender.com) (la primera búsqueda puede tardar cerca de un minuto mientras el servidor despierta)

![Resultados de buscar pan, con el mejor precio destacado](docs/vista.jpg)

## Qué hace

- Destaca el producto más barato entre todas las tiendas.
- Busca por tamaño exacto en mililitros, para comparar productos iguales.
- Filtra por rango de precio y unidad de medida.
- Enlaza a la página del producto en cada tienda.

La consulta a las tiendas la hace la API, que está en [contador-back](https://github.com/Colibri33/contador-back).

## Tecnologías

React 19, Vite y CSS.

## Ejecutarlo

```bash
npm install
npm run dev
```

Por defecto usa la API publicada. Para usar una local, cambia `BACKEND_URL` en `src/App.jsx`.
