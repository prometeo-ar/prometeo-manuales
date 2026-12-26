# Manuales Prometeo ERP

Instructivos para usar el sistema.

**Web:** https://manuales.prometeo.com.ar

## Punto de venta (caja)

| Manual | Para qué sirve |
|---|---|
| [Cómo abrir la caja](pos/abrir-caja.pdf) · [▶ video](pos/abrir-caja.mp4) | Empezar el turno: contar el efectivo inicial y abrir la caja |
| [Cómo vender en la caja](pos/vender.pdf) · [▶ video](pos/vender.mp4) | Cargar productos, cobrar y dar el vuelto |
| [Cómo ingresar o retirar efectivo](pos/ingresar-retirar-efectivo.pdf) · [▶ video](pos/ingresar-retirar-efectivo.mp4) | Registrar plata que entra o sale del cajón sin ser una venta |
| [Cómo cerrar la caja](pos/cerrar-caja.pdf) · [▶ video](pos/cerrar-caja.mp4) | Contar el efectivo, sacar el reporte de la sesión y cerrar el turno |
| [Cómo hacer un reembolso](pos/reembolso.pdf) · [▶ video](pos/reembolso.mp4) | Devolverle el dinero a un cliente (nota de crédito) desde la venta original |
| [Promociones en la caja](promociones/promociones-en-caja.pdf) · [▶ video](promociones/promociones-en-caja.mp4) | Cómo se aplican solas las promociones al cobrar |

## Facturación

| Manual | Para qué sirve |
|---|---|
| [Cómo facturar desde la caja](facturacion/facturar.pdf) · [▶ video](facturacion/facturar.mp4) | Datos del cliente para factura A o B, y facturar una venta ya cobrada |
| [Cómo hacer una nota de crédito](facturacion/nota-de-credito.pdf) · [▶ video](facturacion/nota-de-credito.mp4) | Anular una factura mal hecha desde Facturación |

## Promociones

| Manual | Para qué sirve |
|---|---|
| [Cómo crear una promoción](promociones/crear-promocion.pdf) · [▶ video](promociones/crear-promocion.mp4) | Cargar un combo u oferta: productos, precio, sucursales y fechas |
| [Promociones en grupo](promociones/promociones-en-grupo.pdf) · [▶ video](promociones/promociones-en-grupo.mp4) | Llevá varios productos a elección por un precio fijo |

## Inventario

| Manual | Para qué sirve |
|---|---|
| [Cómo crear un producto](productos/crear-producto.pdf) · [▶ video](productos/crear-producto.mp4) | Dar de alta un producto: nombre, precio, costo, categoría, código de barras y foto |
| [Control de vencimientos](stock/vencimientos.pdf) · [▶ video](stock/vencimientos.mp4) | Cargar la fecha de vencimiento al comprar y revisar la góndola |
| [Traslados entre sucursales](stock/traslados.pdf) · [▶ video](stock/traslados.mp4) | Mandar mercadería a otra sucursal y recibirla, con o sin diferencias |
| [Cómo cargar una compra e ingresar la mercadería](stock/cargar-compra.pdf) · [▶ video](stock/cargar-compra.mp4) | Cuando llega mercadería del proveedor: cargar la compra y sumar el stock |
| [Cómo usar el Escáner](stock/escaner.pdf) · [▶ video](stock/escaner.mp4) | Desde el celular: ver precio y stock escaneando, corregir stock, sacar foto o crear el producto |

## Cuenta corriente

| Manual | Para qué sirve |
|---|---|
| [Cuenta corriente de clientes](cuenta-corriente/retiros-y-pagos.pdf) · [▶ video](cuenta-corriente/retiros-y-pagos.mp4) | Entregar mercadería a cuenta en cuotas con recargo, imprimir el comprobante y cobrar las cuotas |

## Finanzas

| Manual | Para qué sirve |
|---|---|
| [Cómo cargar los gastos](finanzas/gastos.pdf) · [▶ video](finanzas/gastos.mp4) | Cargar luz, alquiler o sueldos, revisar los que se repiten cada mes y corregir o anular uno |
| [Cómo ver la rentabilidad](finanzas/rentabilidad.pdf) · [▶ video](finanzas/rentabilidad.mp4) | Para el dueño: cuánto ganó o perdió el negocio, mes a mes y por sucursal |

---

**Agregar un manual:**
1. Subí el PDF a la carpeta del área (`pos/`, `finanzas/`, `stock/`…) con un nombre corto en minúsculas y sin espacios (`cierre-de-caja.pdf`).
2. Agregá una línea en la lista `MANUALES` de `index.html` (la web). Opcional, portada: `pdftoppm -r 50 -png -f 1 -l 1 -singlefile pos/x.pdf pos/x` y poné `portada: "pos/x.png"`.
3. Agregá una fila en la tabla de arriba.
4. Opcional, video: subí el MP4 a la misma carpeta y agregá `video: "area/x.mp4"` y `duracion: "1:22"` a esa línea de `MANUALES`. La versión para celular va al lado como `x-vertical.mp4` y se agrega con `vertical: "area/x-vertical.mp4"`: la web la muestra sola en los teléfonos. Para compartir un video: `https://manuales.prometeo.com.ar/?video=area/x`.
