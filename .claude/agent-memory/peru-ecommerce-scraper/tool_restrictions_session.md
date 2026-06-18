---
name: tool-restrictions-session
description: WebSearch y algunos WebFetch a dominios específicos (apple.com, google.com) fueron denegados por política del entorno, no por el sitio
metadata:
  type: project
---

En la sesión del 2026-06-16, la herramienta WebSearch fue denegada por completo ("Permission for this tool use was denied") en cada intento. Algunos WebFetch a dominios específicos (apple.com/pe, google.com/search) también fueron denegados con el mismo mensaje, mientras que otros WebFetch a tiendas (falabella.com.pe, oechsle.pe, etc.) sí se ejecutaron con normalidad (aunque algunos sitios respondieron 403 Forbidden desde el propio servidor, lo cual es un error distinto al de permisos).

**Por qué importa**: distinguir entre "la herramienta fue bloqueada por política/permiso del entorno" (mensaje: "Permission for this tool use was denied") vs "el sitio bloqueó la petición" (mensaje: "HTTP 403 Forbidden" o "ECONNREFUSED"). El primero no tiene solución reintentando; el segundo tampoco suele resolverse reintentando pero es un problema del sitio, no de permisos.

**Cómo aplicar**: si WebSearch o WebFetch a un dominio es denegado por permisos, no insistir repetidamente — usar las fuentes que sí están disponibles (en este caso Falabella) y ser transparente con el usuario sobre la limitación, en vez de inventar o asumir datos de las tiendas no accesibles. Ver [[site-access-patterns]] para el detalle de qué tiendas específicas tuvieron qué tipo de falla.
