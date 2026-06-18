---
name: falabella-marketplace-risk
description: Vendedores marketplace en Falabella a veces mal etiquetan SKUs (ej. AirPods Pro 2 listado como "Pro 3") para captar búsquedas
metadata:
  type: project
---

En Falabella.com.pe, cuando se busca un producto recién lanzado (ej. "AirPods Pro 3"), aparecen tanto el listado oficial de la tienda Falabella (vendedor "FALABELLA", precio más alto pero confiable) como múltiples vendedores marketplace de terceros con precios mucho más bajos.

Ejemplo observado (2026-06-16): búsqueda "airpods pro 3" devolvió:
- APPLE Airpods Pro 3 (vendedor FALABELLA) — S/ 1,099 — confiable, es el listado "oficial" de la tienda.
- APPLE Airpods Pro 3 Gen USB-C (vendedor "Technology Supplier") — S/ 699 — sospechoso: el texto "USB-C" sumado a un precio muy por debajo del resto sugiere que en realidad es un AirPods Pro **2** (que sí trae USB-C) mal titulado como "Pro 3" para aparecer en estas búsquedas. Mismo precio (S/ 699) que un listado separado explícitamente titulado "AirPods Pro 2 USB-C" del vendedor MAXICOMPRA.
- Listados de "AirPods Pro 1 reacondicionados" y "AirPods Pro 2 reacondicionados" de vendedor "MZ Shop" — relevantes solo si el usuario abre la posibilidad de productos reacondicionados/generación anterior.

**Por qué importa**: si se reporta el precio más bajo de marketplace sin advertir esto, el usuario puede comprar un producto de generación distinta a la solicitada, pensando que es un Pro 3.

**Cómo aplicar**: al reportar precios de marketplace en Falabella (o plataformas similares) que estén muy por debajo del precio de la tienda oficial, marcar explícitamente como "verificar con el vendedor antes de comprar — posible discrepancia de modelo/generación", especialmente cuando el título incluye términos que corresponden a otra generación (ej. "USB-C" para Pro 2 vs Pro 3 que ya viene con USB-C de fábrica). Recomendar al usuario revisar fotos, descripción completa y preguntar al vendedor el número de modelo (A-number de Apple) antes de pagar.
