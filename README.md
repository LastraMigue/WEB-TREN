# WEB-TREN

Web hecha con **Liferay DXP 2026.q3** que mejora la de Renfe: ver retrasos, comprar un billete con asiento (pago simulado) y encontrar ayuda. Proyecto para **Minsait**.

**Entrega:** 10 de enero de 2027 (límite: 14 de enero).

## Instalación

Necesitas Git, **JDK 21** y Node.js 18 o superior.

La primera vez:

```
git clone https://github.com/LastraMigue/WEB-TREN.git
cd WEB-TREN
git checkout develop
.\gradlew.bat initBundle
```

`initBundle` descarga Liferay en la carpeta `bundles` (no se sube a Git). Si tienes clave de activación, copia el XML en `bundles\deploy\`.

Cada vez que quieras arrancarlo, desde la carpeta `WEB-TREN`:

```
cd bundles\tomcat\bin
.\catalina.bat run
```

Abre `http://localhost:8080`. Se apaga con `Ctrl + C`.

Si el puerto 8080 u 8005 está ocupado, búscalo con `netstat -ano | findstr :8080` y cierra ese programa.

En Linux o macOS: `./gradlew initBundle` y `./bundles/tomcat/bin/catalina.sh run`.

## Cómo trabajamos

1. Elige tu tarea en las issues (etiqueta `owner:` con tu nombre).
2. Ponte en la rama de la épica (por ejemplo `feature/epic-1-foundations`) y haz `git pull`. Si la rama no existe, créala desde `develop`.
3. Haz commits pequeños con el número de la issue: `feat: añade el buscador (#42)`.
4. Sube los cambios con `git push`.
5. Al terminar la épica, abre un Pull Request a `develop`. Lo aprueba un compañero.

Nadie hace commit directo en `main` ni en `develop`.

**Ojo:** las páginas, contenidos y Objects creados desde Liferay no se suben solos. Expórtalos a `liferay-exports/` y súbelos.

## Reglas

- No subas claves de activación, contraseñas ni tokens.
- El pago es una demo: nunca escribas una tarjeta real.
- Toda página con datos de Renfe debe poner *"Origen de los datos: Renfe Operadora"*.
- No copies textos de la web de Renfe.
