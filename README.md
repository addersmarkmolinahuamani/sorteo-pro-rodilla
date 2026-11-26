# Gran Sorteo Solidario — Pro-Operación de Rodilla

Landing page interactiva para gestionar y difundir el **Gran Sorteo Solidario Pro-Operación de Rodilla**, optimizada para dispositivos móviles y lista para desplegar en **GitHub Pages**.

## Características

- **Contador regresivo en vivo** hasta la fecha y hora del sorteo (hora de Lima, UTC-5).
- **Barra de progreso de recaudación** con cantidad de tickets vendidos, monto recaudado y tickets disponibles.
- **Tablero interactivo de tickets** con paginación por bloques de 100, filtros (`Todos`, `Disponibles`, `Vendidos`), buscador rápido por número y selección aleatoria (`+1 al azar` / `+3 al azar`).
- **Persistencia local** de la selección del usuario en `localStorage`.
- **Reserva directa por WhatsApp** con modal nativo accesible (`<dialog>`), datos de Yape/Plin con botón de copiado rápido y mensaje prellenado editable.
- **Botón de compartir** (Web Share API con respaldo de copiado de enlace) y metadatos Open Graph para vistas previas en WhatsApp y redes sociales.
- **Sección de transparencia médica y preguntas frecuentes (FAQ)**.

## Cómo personalizar antes de iniciar ventas reales

Abre [index.html](index.html) y edita el objeto `RAFFLE_CONFIG` al inicio de la etiqueta `<script>`:

```js
const RAFFLE_CONFIG = {
  organizerName: 'Adders Mark Molina Huamani',
  yapePhone: '927000936',                     // Número de Yape/Plin (9 dígitos)
  whatsappPhone: '51927000936',               // 51 + número de WhatsApp
  goalAmount: 15000,                          // Meta en soles
  ticketPrice: 20,                            // Precio por ticket: S/ 20
  promoBundleQty: 3,                          // Promo: 3 tickets
  promoBundlePrice: 50,                       // por S/ 50
  targetDateISO: '2026-12-12T20:00:00-05:00', // Fecha del sorteo
  useDemoSoldTickets: false,                  // Desactiva los 210 tickets simulados
  manualSoldTickets: [1, 5, 14]               // Agrega aquí los números confirmados
};
```

## Estructura del proyecto

- `index.html`: Aplicación completa autocontenida (HTML + Tailwind CDN + JS vanilla).
- `README.md`: Guía de uso y configuración.
