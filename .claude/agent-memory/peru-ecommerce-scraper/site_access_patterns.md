---
name: site-access-patterns
description: Qué tiendas peruanas responden bien a WebFetch y cuáles bloquean con 403 Forbidden
metadata:
  type: project
---

Patrones de acceso observados al usar WebFetch contra ecommerce peruano (sesión 2026-06-16):

- **Ripley (ripley.com.pe, simple.ripley.com.pe)**: bloquea consistentemente con HTTP 403 Forbidden, tanto en búsquedas (`/search`) como en endpoints de API (`/api/catalog_system/pub/products/search`) y páginas de producto directas. No se pudo obtener ningún dato de Ripley en esta sesión a través de WebFetch.
- **MercadoLibre Perú (mercadolibre.com.pe, listado.mercadolibre.com.pe)**: bloquea con 403 Forbidden en listados de búsqueda.
- **Falabella (falabella.com.pe)**: responde bien a WebFetch en URLs de búsqueda tipo `https://www.falabella.com.pe/falabella-pe/search?Ntt={query}`. Devuelve nombre, precio, descuento %, y a veces stock/cuotas. Es la fuente más confiable de las probadas hasta ahora.
- **Oechsle (oechsle.pe)**: responde sin bloqueo, pero el buscador `/busqueda?ft={query}` puede no encontrar resultados relevantes aunque el producto exista en el catálogo (posible problema de indexación o de que el contenido se carga vía JS no capturado por el fetch).
- **Plaza Vea (plazavea.com.pe)**: la página de búsqueda requiere que el usuario ingrese una dirección/ubicación antes de mostrar productos; WebFetch no logra pasar ese paso, por lo que no se obtienen listados de productos.
- **Promart (promart.pe) y Sodimac (sodimac.com.pe)**: responden sin bloqueo pero no tienen catálogo de electrónica tipo AirPods (son tiendas de mejoramiento del hogar/ferretería). Confirmado vacío para búsquedas de audífonos premium.
- **iShop Perú (ishop.pe)**: ECONNREFUSED — el dominio no respondió en absoluto en esta sesión.
- **Apple Perú (apple.com/pe)**: intento de WebFetch fue denegado por política de la sesión (no es un bloqueo del sitio, sino restricción de la herramienta en esa conversación).

**Cómo aplicar**: para consultas futuras de productos en Perú, priorizar Falabella como fuente primaria vía WebFetch directo a `/search?Ntt=`. Para Ripley y MercadoLibre, asumir que WebFetch fallará con 403 y considerar mencionar al usuario que esos sitios no pudieron verificarse, en lugar de reintentar repetidamente (perder tiempo). Ver también [[tool-restrictions-session]].

**Confirmado de nuevo en sesión posterior (2026-06-16, búsqueda TV QLED)**: Ripley y MercadoLibre Perú siguen bloqueando con 403 incluso en intentos separados dentro de la misma sesión original. Plaza Vea confirmó el problema de "Cargando productos" (contenido vía JS, WebFetch no lo captura) — coincide con el bloqueo por geolocalización ya documentado. Wong devolvió 404 en URL de categoría (estructura de URL probablemente cambió o requiere otra ruta) y Tottus devolvió 503 (Service Unavailable, posible rate-limit o caída temporal) — ambos distintos de un bloqueo intencional, vale la pena reintentar con otras URLs en el futuro. Oechsle devolvió 403 esta vez (antes respondía sin bloqueo pero sin resultados relevantes) — su comportamiento parece inconsistente entre sesiones. Dato interesante: Falabella mostró listados de vendedor "SODIMAC" y "TOTTUS" como marketplace dentro de su propio buscador, es decir Falabella puede servir como ventana indirecta a inventario de Sodimac/Tottus aunque esos sitios fallen directamente.
