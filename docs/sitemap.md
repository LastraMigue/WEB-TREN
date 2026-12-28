# Mapa del sitio

| Página | URL | Propósito | Inicio de sesión | Menú |
|---|---|---|---|---|
| Inicio | `/home` | Presentar el sitio y sus accesos principales. | No | Menú principal: Inicio |
| Reservar billete | `/book` | Iniciar la búsqueda y reserva de un billete. | No | Menú principal: Reservar billete |
| Datos de pasajeros | `/book/passengers` | Introducir los datos de las personas viajeras. | Sí | Flujo de Reservar billete |
| Selección de asiento | `/book/seats` | Elegir asiento para el viaje. | Sí | Flujo de Reservar billete |
| Pago | `/book/payment` | Completar el pago simulado de la reserva. | Sí | Flujo de Reservar billete |
| Confirmación | `/book/confirmation` | Mostrar el resultado y los detalles de la reserva. | Sí | Flujo de Reservar billete |
| Estado de trenes | `/train-status` | Consultar el estado y los posibles retrasos de los trenes. | No | Menú principal: Estado de trenes |
| Iniciar sesión | `/sign-in` | Permitir que el usuario acceda a su cuenta. | No | Menú de cuenta: Iniciar sesión |
| Mis viajes | `/my-trips` | Consultar las reservas del usuario. | Sí | Menú de cuenta: Mis viajes |
| Ayuda | `/help` | Consultar información de ayuda y soporte. | No | Menú principal y footer: Ayuda |
| Aviso legal | `/legal` | Consultar la información legal del sitio. | No | Footer: Aviso legal |

## Menús

- **Menú principal:** Inicio (`/home`), Reservar billete (`/book`), Estado de trenes (`/train-status`) y Ayuda (`/help`).
- **Menú de cuenta:** si el usuario no ha iniciado sesión, Iniciar sesión (`/sign-in`); si ha iniciado sesión, Mis viajes (`/my-trips`) y Cerrar sesión.
- **Footer:** Ayuda (`/help`), Aviso legal (`/legal`) y los créditos de los datos.
