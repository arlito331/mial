# MIRXANDER — tienda de impresión 3D

Tienda en línea + panel de administración en una sola página.

- **Tienda**: `/` — productos, colores, carrito y pedido por WhatsApp.
- **Panel**: `/#/admin` — clave privada; agrega productos, sube fotos, cambia
  precios y colores, lleva pedidos y personalizaciones.

## Cómo se guardan los datos

| Archivo | Qué guarda |
|---|---|
| `data/catalog.json` | productos, categorías, colores y los textos de la tienda |
| `data/orders.json` | pedidos y solicitudes de personalización |
| `photos/<producto>/` | las fotos de cada producto |

El panel escribe directo en este repositorio con la API de contenidos de
GitHub. La llave (fine-grained token con **Contents: Read and write** solo en
este repositorio) se guarda únicamente en el navegador del administrador
(`localStorage`, clave `mx_gh_token`) — nunca se publica en la página.
Cada cambio guardado lo publica GitHub Pages en menos de un minuto.

La clave del panel se guarda como hash SHA-256 en `data/catalog.json`
(`settings.adminPassHash`) y se cambia desde **Ajustes**. Esa clave solo
esconde el panel: lo que de verdad protege la tienda es que sin la llave de
GitHub no se puede escribir nada.

## Probar en local

```
python3 -m http.server 8140 --directory .
```
