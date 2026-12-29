---
name: Informe de error
about: Avisa de algo que no funciona
title: "[BUG] Liferay no arranca con catalina.bat desde la carpeta WEB-TREN"
labels: bug
---

## Pasos para reproducirlo

1. Abre una terminal en la carpeta `WEB-TREN`, con Liferay ya descargado en `bundles`.
2. Ejecuta `.\bundles\tomcat\bin\catalina.bat run`.

## Resultado esperado

Liferay arranca y se abre en `http://localhost:8080`.

## Resultado obtenido

Liferay no arranca y la terminal muestra este mensaje:

```
The CATALINA_HOME environment variable is not defined correctly
This environment variable is needed to run this program
```

Sí funciona si antes entras en la carpeta de Tomcat, como indica el `README.md`:

```
cd bundles\tomcat\bin
.\catalina.bat run
```

## Navegador

Ninguno: el error sale en la terminal, antes de abrir el navegador. Sistema: Windows 11.

## Captura de pantalla

Sin captura: el mensaje completo está copiado en "Resultado obtenido".
