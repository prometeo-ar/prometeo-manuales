# Manuales Prometeo ERP

Instructivos para usar el sistema.

**Web:** https://prometeo-ar.github.io/prometeo-manuales/

## Punto de venta (caja)

| Manual | Para qué sirve |
|---|---|
| [Cómo hacer un reembolso](pos/reembolso.pdf) | Devolverle el dinero a un cliente (nota de crédito) desde la venta original |
| [Promociones en la caja](promociones/promociones-en-caja.pdf) | Cómo se aplican solas las promociones al cobrar |

## Promociones

| Manual | Para qué sirve |
|---|---|
| [Cómo crear una promoción](promociones/crear-promocion.pdf) | Cargar un combo u oferta: productos, precio, sucursales y fechas |

## Stock

| Manual | Para qué sirve |
|---|---|
| [Control de vencimientos](stock/vencimientos.pdf) | Cargar la fecha de vencimiento al comprar y revisar la góndola |

---

**Agregar un manual:**
1. Subí el PDF a la carpeta del área (`pos/`, `finanzas/`, `stock/`…) con un nombre corto en minúsculas y sin espacios (`cierre-de-caja.pdf`).
2. Agregá una línea en la lista `MANUALES` de `index.html` (la web). Opcional, portada: `pdftoppm -r 50 -png -f 1 -l 1 -singlefile pos/x.pdf pos/x` y poné `portada: "pos/x.png"`.
3. Agregá una fila en la tabla de arriba.
