# Calculadora de Financiamiento 24 Meses

Esta aplicación es una calculadora de financiamiento premium para equipos médicos, diseñada para la venta a plazos de **INNOMED**.

## Características
- **Plazos**: Entre 6 y 24 meses (Cualquier mes en el rango).
- **Interés**: 3.5% mensual (**Sistema Francés / Amortización**).
- **Sin Comisión Flat**: Esta versión no incluye cargos por comisión flat.
- **Botón de WhatsApp**: Envío directo del resumen de cotización.
- **Plan de Venta**: Formulario detallado que se envía vía Webhook a Make.com.
- **Diseño Premium**: Interfaz moderna con Outfit font y Phosphor Icons.

## Configuración
La lógica está centralizada en `script.js` y los parámetros iniciales se controlan mediante atributos `data-` en el `body` de `index.html`:
- `data-min-inicial`: Porcentaje de inicial mínima (ej. 10).
- `data-max-plazo`: Plazo máximo (ej. 24).

## Tecnologías
- HTML5 / CSS3 (Vanilla)
- Vanilla Javascript
- Google Fonts (Outfit)
- Phosphor Icons
