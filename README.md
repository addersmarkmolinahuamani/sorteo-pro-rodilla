# Gran Sorteo Solidario — Pro-Operación de Rodilla

Landing page interactiva para gestionar y difundir el **Gran Sorteo Solidario Pro-Operación de Rodilla**, desplegada en **GitHub Pages** y conectada a **Google Sheets** para actualizar los tickets vendidos en tiempo real desde tu celular.

## Características

- **Precio oficial y promoción automática:** S/ 20 por ticket y **3 tickets por S/ 50** (ahorro de S/ 10 por cada pack de 3).
- **Sincronización en vivo con Google Sheets:** Marca tickets como vendidos solo después de verificar el Yape/Plin real en tu cuenta; nadie puede saturar ni bloquear números desde la web.
- **Contador regresivo en vivo** hasta la fecha y hora del sorteo (hora de Lima, UTC-5).
- **Barra de progreso de recaudación** con cantidad de tickets vendidos, monto recaudado y tickets disponibles.
- **Tablero interactivo de tickets** con paginación por bloques de 100, filtros (`Todos`, `Disponibles`, `Vendidos`), buscador rápido, selección aleatoria (`+1 al azar` / `+3 al azar`) y tope de 30 tickets por pedido.
- **Reserva directa por WhatsApp** con datos de Yape/Plin, copiado rápido y mensaje prellenado con desglose de promoción.

## Conectar tu Google Sheet en 3 pasos

1. Crea una hoja en **Google Sheets** con estos encabezados en la **Fila 1**:
   | A: `Ticket` | B: `Estado` | C: `Participante` | D: `Monto` |
   | :--- | :--- | :--- | :--- |
   | `014` | `Vendido` | `Carlos Pérez` | `20` |
   | `021, 022, 023` | `Vendido` | `María López` | `50` |

   - Puedes escribir **un número por fila** (`14` o `014`) o **varios separados por coma** (`21, 22, 23`) cuando alguien compra un pack de 3 × S/ 50.
   - La columna `Monto` es opcional: si la llenas, la barra de progreso muestra el total real recaudado en soles; si la dejas vacía, calcula automáticamente `tickets × S/ 20`.
   - Tanto el estado `Vendido` como `Pendiente` (separado mientras llega el pago) bloquean los números en la grilla pública para evitar ventas duplicadas.

2. En Google Sheets ve a **Archivo → Compartir → Publicar en la web**:
   - Elige tu hoja (ej. `Hoja 1`), selecciona formato **Valores separados por comas (.csv)** y haz clic en **Publicar**.
   - Copia el enlace generado (`https://docs.google.com/spreadsheets/d/e/.../pub?output=csv`).

3. Abre [index.html](index.html), busca `RAFFLE_CONFIG` y pega tu enlace en `googleSheetCsvUrl`:

```js
const RAFFLE_CONFIG = {
  organizerName: 'Adders Mark Molina Huamani',
  yapePhone: '927000936',
  whatsappPhone: '51927000936',
  goalAmount: 15000,
  ticketPrice: 20,
  promoBundleQty: 3,
  promoBundlePrice: 50,
  maxTicketsPerOrder: 30,
  targetDateISO: '2026-12-26T20:00:00-05:00',
  googleSheetCsvUrl: 'https://docs.google.com/spreadsheets/d/e/TU-ENLACE/pub?output=csv',
  manualSoldTickets: []
};
```

Guarda y sube el cambio a GitHub (`main`). A partir de ese momento, **solo editas tu Google Sheet desde el celular** cada vez que confirmas un Yape/Plin y la grilla se actualiza sola.
