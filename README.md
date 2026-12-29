# Llave de PRESIONLAB

Página para el celular con la que PRESIONLAB entra al área de servicio de sus programas (PartPOS, TClock, PowerPASS y
Amplitud).

**Página:** <https://presionlab-code.github.io/presionlab-llave/>

*In English: a phone page that reads a QR code from a PRESIONLAB program and shows the code that opens its service area.
It only works for whoever holds the PRESIONLAB private key.*

## Cómo se usa

1. En el programa, abre el área de PRESIONLAB. Sale un código QR.
2. Con el celular, abre la página, escanea el QR y pon la llave privada de PRESIONLAB.
3. Escribe en el programa los 8 números que muestra el celular. A los dos minutos se borran de la pantalla.

## Seguridad

- Aquí no hay ningún secreto: la llave privada solo la tiene PRESIONLAB, y nunca se guarda en este repositorio.
- Todo se calcula en el celular. La página no manda nada a ningún servidor.
- Que el código sea público no ayuda a entrar: sin la llave privada no sale ningún código válido.

## Revisar los cálculos

```bash
node prueba.mjs
```

© 2026 PRESIONLAB. Todos los derechos reservados.
