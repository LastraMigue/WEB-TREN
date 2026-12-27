# WEB-TREN

Una web hecha con **Liferay DXP** que mejora la web actual de Renfe. Es un proyecto que nos ha pedido **Minsait**.

El objetivo es sencillo: que el viajero pueda **ver si un tren va con retraso**, **buscar un tren, elegir asiento y comprar el billete** (con pago simulado) y **encontrar ayuda** sin perderse entre muchas páginas. Todo tiene que ser fácil de leer, fácil de usar y accesible.

## Qué tiene la web

| Página | Qué hace |
| :--- | :--- |
| Inicio | Búsqueda rápida de tren, consulta rápida de retraso, rutas populares, cómo funciona |
| Comprar billete (6 pasos) | Búsqueda, resultados, tarifa y pasajeros, asiento, pago, confirmación con billete electrónico |
| Estado del tren | Larga y media distancia: escribes el número de tren y ves el retraso y por dónde va. Cercanías: eliges estación o línea y ves los próximos trenes con su retraso |
| Iniciar sesión | Entrar, crear cuenta, contraseña olvidada |
| Mis viajes | Tus billetes, próximos y pasados |
| Ayuda e información | Preguntas frecuentes por temas (al menos 12) e información para viajar |
| Legal | Privacidad, cookies, condiciones y declaración de accesibilidad |

Pocas páginas y sin submenús. Todas deben cumplir **WCAG 2.2 AA**.

## Cómo funciona

- **Liferay DXP 2026.q3** (workspace en este repositorio): sitio, páginas, fragmentos, Liferay Objects (`Booking`, `Passenger`, `SeatReservation`), usuarios y permisos.
- **Servicio de datos de Renfe** (Node.js, carpeta `services/renfe-data`, puerto 3001): lee los datos públicos de Renfe, calcula los retrasos y responde a la web con JSON y CORS. También simula la pasarela de pago.
- **Atribución de los datos:** toda página que muestre datos de Renfe debe poner *"Origen de los datos: Renfe Operadora"*.

### Decisiones ya tomadas

- En larga y media distancia cada tren es concreto, así que se consulta por **número de tren** y se puede **reservar asiento**.
- Los billetes de Cercanías son para un trayecto, no para un tren concreto. Por eso Cercanías es **solo consulta**, sin compra.
- Renfe **no tiene API pública para vender billetes**. Tarifas, asientos y pago son una **simulación en modo demo**. Nadie escribe nunca una tarjeta real.
- La web está en **español**. Las issues y la documentación técnica, en inglés.
- Para comprar hay que iniciar sesión (así funciona "Mis viajes").

## Equipo

| Miembro | Rol propuesto | GitHub |
| :--- | :--- | :--- |
| Miguel Ángel Lastra (Migue) | Desarrollador principal, control de versiones, Scrum Master, responsable de releases | `LastraMigue` |
| Miguel | Diseño UX/UI y front-end | pendiente |
| Baku | Desarrollador | pendiente |
| Juanma | Desarrollador | pendiente |

Cada issue tiene una etiqueta `owner:` con quién la hace. Cuando estén los usuarios de GitHub, se les asignan.

## Plan (14 días)

Trabajamos del **lunes 28 de diciembre de 2026 al domingo 10 de enero de 2027**. Del **11 al 14 de enero** son días de margen: solo corrección de errores y comprobaciones. La fecha límite es el **jueves 14 de enero de 2027**.

| Sprint | Fechas | Objetivo |
| :--- | :--- | :--- |
| Sprint 1 | 28 dic - 1 ene | Repositorio y workspace, sistema de diseño, servicio de datos, estado del tren por número, modelo de datos, inicio de sesión |
| Sprint 2 | 2 - 6 ene | Estado de Cercanías, Inicio, búsqueda, tarifas y pasajeros, asientos, pago, ayuda |
| Sprint 3 | 7 - 10 ene | Confirmación y Mis viajes, auditoría de accesibilidad, pruebas, documentación, demo y release `v1.0.0` |

**Congelación de funcionalidades: viernes 8 de enero a las 20:00.** Después solo se corrigen errores. La entrega debe estar lista el **10 de enero**.

Festivos dentro del plan: 1 y 6 de enero.

### Qué se ha recortado para llegar en 14 días

Estas tareas están cerradas como *not planned* con la etiqueta `out-of-scope`. Se pueden reabrir si sobra tiempo.

- Auditoría de la web de Renfe (T-02.3) y estaciones con el mismo nombre (T-06.3)
- Línea de paradas de un tren (T-05.2), filtros y orden de resultados (T-08.3)
- Tarea aparte de mensajes de asientos (T-11.4) y estilos propios del inicio de sesión (T-12.2)
- QR, estilos de impresión y archivo de calendario del billete (T-14.3, T-14.4)
- Cancelación y detalle del viaje en Mis viajes (T-15.2, T-15.3)
- Avisos del servicio, SEO y Lighthouse en Inicio (T-16.3, T-16.4)
- Buscador de preguntas frecuentes (T-17.3)
- Formulario de contacto, aviso de cookies, páginas 404 y de error (T-18.1, T-18.3, T-18.4)
- Recorrido con NVDA y comprobaciones visuales de accesibilidad (T-19.3, T-19.4)
- Documento con el diagrama completo del modelo de datos (T-07.4)

Si vamos tarde, se recorta en este orden (propuesta, el equipo la confirma la primera semana): 1) el asistente "Qué billete elegir" de Ayuda, 2) el "Asígnamelo tú" de asientos, 3) el filtro por línea en Cercanías (se mantiene la búsqueda por estación), 4) "Cómo funciona" y rutas populares de Inicio, 5) las capturas de la guía de usuario.

## Cómo trabajamos

El backlog tiene tres niveles, enlazados como sub-issues:

1. **Épica** `[EPIC-n]`: un objetivo grande. Una rama por épica.
2. **Historia de usuario** `[US-nn]`: algo que puede hacer el viajero. La mayoría tiene una tarea por miembro.
3. **Tarea** `[T-nn.m]`: un trabajo pequeño, explicado paso a paso.

El plan tiene 7 épicas, 21 historias y 64 tareas (unas 16 por persona).

Etiquetas: `epic`, `user-story`, `task`, `area:*`, `sprint1` / `sprint2` / `sprint3`, `owner:*`, `out-of-scope`.

Reglas de Git:

- En `main` solo hay versiones terminadas. En `develop` se junta el trabajo. Nadie hace commit directo en ellas.
- Una rama por épica: `feature/epic-1-foundations`, `feature/epic-2-train-status`, etc. Todo el equipo hace commit en ella.
- Mensajes de commit: `feat: add the status badge (#42)`. Usa `feat`, `fix`, `docs`, `style`, `refactor`, `test` o `chore` y el número de la issue.
- Todo llega a `develop` mediante un Pull Request aprobado por un compañero.
- Haz pull antes de empezar. Sube commits pequeños y a menudo.

## Cómo arrancar el proyecto

1. Instala Git, JDK 21 y Node.js 18 o superior (Blade CLI es opcional).
2. Clona el repositorio:
   ```
   git clone https://github.com/LastraMigue/WEB-TREN.git
   cd WEB-TREN
   git checkout develop
   ```
3. Descarga Liferay (tarda bastante la primera vez). En Windows:
   ```
   .\gradlew.bat initBundle
   ```
   En Linux o macOS: `./gradlew initBundle`
4. Si tienes clave de activación, copia el archivo XML en `bundles/deploy/`. **No se sube a Git.**
5. Arranca Liferay:
   ```
   cd bundles\tomcat\bin
   .\catalina.bat run
   ```
   En Linux o macOS: `./bundles/tomcat/bin/catalina.sh run`
6. Abre `http://localhost:8080`.

Si el puerto 8080 u 8005 está ocupado, cierra el otro Liferay o servidor que lo esté usando.

## Qué se comparte por Git y qué no

Git solo comparte archivos. Lo que se crea desde la interfaz de Liferay (páginas, contenidos, Objects) se guarda en la base de datos de cada uno. Hay que **exportarlo a `liferay-exports/`** y subirlo para que los demás lo importen.

## Reglas que nos protegen

- **Nunca subas** una clave de activación, contraseña, token o secreto.
- **Nunca escribas una tarjeta real.** El pago es una demo.
- No copies textos de la web de Renfe. Léelos, entiéndelos, escríbelos con tus palabras y guarda el enlace a la fuente.

## Estructura del repositorio (objetivo)

```
WEB-TREN/
  README.md
  docs/                  planes, wireframes, arquitectura, guía de usuario, informes
  services/renfe-data/   servicio Node: datos de Renfe y pago simulado (puerto 3001)
  client-extensions/     CSS del tema y JS global
  liferay-exports/       fragmentos, objects, páginas y contenidos exportados
  configs/ modules/ themes/ gradle...   workspace de Liferay
```

## Preguntas para Minsait

- ¿Podemos usar el JSON no oficial que carga el visor público de trenes de larga distancia de Renfe?
- ¿Qué clave de licencia usamos en el proyecto real (Free Tier o de desarrollador)?
- ¿Vale un pago simulado, ya que Renfe no tiene API pública de venta?
