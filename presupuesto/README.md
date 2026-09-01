# Panel de Presupuesto de Caja

Página HTML de un solo archivo que convierte un presupuesto de caja mensual —el típico
bloque de filas y columnas de una planilla— en algo que un comité sin formación financiera
puede leer en un minuto.

Pensada para condominios y comunidades, pero sirve para cualquier presupuesto con
categorías de egreso, un ingreso mensual y un saldo de banco.

> **Este archivo trae datos de ejemplo.** Las cifras, proveedores y textos son inventados.
> Reemplaza el bloque `DATOS` por los de tu comunidad (ver más abajo).

## Qué muestra

| Bloque | Para qué sirve |
|---|---|
| Saldo proyectado a fin de período | El número con el que se abre la reunión |
| Tres indicadores | Saldo de hoy, gasto promedio mensual y resultado del período |
| Línea del saldo del banco | Lo real de la cartola y lo proyectado, en un solo eje |
| Columnas de resultado mensual | Cuánto falta o sobra cada mes contra el ingreso fijo |
| Torta por categoría, con selector de mes | En qué se reparte el gasto del mes elegido |
| Explicativo del mes | Un párrafo en castellano simple que dice por qué ese mes cuesta lo que cuesta |
| Los gastos más grandes del mes | Línea por línea, con su origen: confirmado, estimado u holgura |
| Barras apiladas de los cuatro meses | Comparación directa: se ve encogerse el gasto estacional |
| Tabla completa | Los mismos números, para quien quiera revisarlos uno a uno |

Un interruptor arriba enciende y apaga la **holgura** —la plata reservada para reparaciones
que todavía no existen— y recalcula todo. Es la diferencia entre "cuánto podría costar"
y "cuánto está comprometido de verdad".

## Cómo cargar tus datos

Todo vive en el objeto `DATOS`, al principio del `<script>`. No hay que tocar nada más.

```js
const DATOS = {
  meses:  ["Septiembre","Octubre","Noviembre","Diciembre"],  // los nombres largos
  cortos: ["Sep","Oct","Nov","Dic"],                          // para el eje de la línea
  ingresoMensual: 12000000,       // lo que entra cada mes
  saldoInicial:   15900000,       // saldo del banco al empezar el período
  categorias: ["Personal","Servicios básicos", ...],          // máximo 6, en este orden

  historico: [["Ene", 22000000], ...],   // saldo real de cierre de cada mes anterior

  lineas: [
    { cat:"Personal",              // una de las categorías de arriba
      det:"Sueldos líquidos",      // cómo se llama la línea en el panel
      org:"Estimado",              // "Confirmado" | "Estimado" | "Holgura"
      montos:[3200000, 3200000, 3200000, 3200000] }  // un monto por mes
  ],

  explicativos: [ { titulo, cuerpo:[...], nota } ],   // uno por mes, en el mismo orden
  notas: [ "..." ]                                     // los supuestos, al pie
};
```

Reglas que conviene respetar:

- **`categorias` acepta hasta 6.** Los colores están elegidos y validados para que se
  distingan entre sí, incluso para daltonismo. Con más de seis empiezan a confundirse.
- **`montos` siempre trae un valor por mes**, aunque sea `0`. Una línea que solo existe en
  septiembre va `[977145, 0, 0, 0]`.
- **`org: "Holgura"`** es lo único que apaga el interruptor. Úsalo solo en las líneas que
  no correspondan a una factura, contrato o cheque emitido.
- El orden de `explicativos` tiene que coincidir con el de `meses`.

## Cómo se usa

Es un archivo suelto: se abre con doble clic, se manda por correo o se sube a cualquier
hosting estático. No necesita servidor ni conexión, salvo para las tipografías (si no
cargan, cae a la del sistema y se ve igual de bien).

Se imprime en limpio: los controles y el botón de la tabla desaparecen y cada sección
evita partirse entre páginas.

Funciona en tema claro y oscuro según la preferencia del sistema.

## Notas de implementación

- Sin librerías. Los gráficos son SVG dibujado a mano contra una escala común.
- Los textos que vienen de `DATOS` se insertan con `textContent`, nunca con `innerHTML`.
- Toda cifra visible en un gráfico está también en la tabla, para que nada dependa
  de pasar el mouse por encima.
