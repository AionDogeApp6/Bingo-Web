# Bingo-Web
Entretenimiento, comunidad y la posibilidad de ingresos en bs; todo en un solo lugar.

# Bingo Web — Plataforma de Bingo Multijugador 8×5 (1–120) en Tiempo Real

**Bingo Web** es una aplicación web interactiva desarrollada en HTML5, CSS3 y JavaScript integrando **Firebase Realtime Database** para sincronización multi-nodo y **Tesseract.js** para lectura óptica de comprobantes (OCR) en el flujo de recargas.

## Características Principales

- **Tablero 8×5 y sorteo de 1 a 120 bolas:** Cartones de 8 columnas (`B`, `I`, `N`, `G`, `O`, `W`, `E`, `B`) por 5 filas con **2 espacios centrales libres**, distribuidos en rangos de 15 números (`1–120`) y un **tubo colector vertical transparente** a la derecha con las bolas sorteadas.
- **Bono especial 106–120:** Acreditación automática de **0,50 Bs** por cada número sorteado entre `106` y `120` presente en los cartones activos del jugador.
- **Figuras de victoria verificadas:** Validación automática de **línea horizontal faltando una** (`7/8`), **línea vertical llena** (`5/5`), **cruz de 5 espacios** y **cuadrado o rectángulo (abierto o cerrado) mínimo de 3×3**.
- **100 Salas, Salas VIP y Comunidades:** Incluye sala gratuita, salas clásicas, salas de mayor valor y **Salas VIP**, contador de jugadores en tiempo real, invitación por WhatsApp/correo/enlace, chat multimedia con reacciones y **5% de descuento** en el valor del cartón para el usuario que crea la comunidad.
- **Recargas con OCR, respaldo administrativo y retiros:** Lectura OCR de comprobantes con autocompletado y validación anti-duplicados, respaldo ampliable de capturas en el panel administrativo y gestión de retiros (solicitudes disponibles a cualquier hora; pagos procesados de **6:00 AM a 8:00 AM** y de **7:00 PM a 9:00 PM**).

## Arquitectura y Tecnologías

- **Frontend:** HTML5, CSS3 responsivo y JavaScript puro (sin dependencias de compilación).
- **Tiempo real y persistencia:** Firebase Realtime Database (`presence`, `channels`, `comm_chats`, `admin_inbox`, `users`) con respaldo local en `localStorage`.
- **OCR y voz:** Tesseract.js v5 para extracción de texto en comprobantes y Web Speech API (`speechSynthesis`) para locución de bolas.
