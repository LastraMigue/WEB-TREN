# Guía de trabajo en equipo

Cómo trabajamos los cuatro en el mismo repositorio sin pisarnos. Amplía el apartado "Cómo trabajamos" del [README](../README.md).

## Ramas

| Rama | Para qué sirve |
|---|---|
| `main` | Solo versiones terminadas. |
| `develop` | Donde se junta el trabajo de todos. |
| `feature/epic-...` | Una por epic. Aquí hacemos los commits. |

Nadie hace commit directo en `main` ni en `develop`.

Para ponerte en la rama de la epic:

```
git fetch
git checkout feature/epic-1-foundations
```

Si la rama todavía no existe, créala desde `develop`:

```
git checkout develop
git pull
git checkout -b feature/epic-2-train-status
git push -u origin feature/epic-2-train-status
```

## Cada día

Antes de empezar, trae lo que han subido los demás:

```
git checkout feature/epic-1-foundations
git pull
```

Al terminar cada parte pequeña, súbela:

```
git status
git add docs/team-workflow.md
git commit -m "docs: añade la guía de trabajo (#31)"
git pull
git push
```

Añade los archivos por su nombre y revisa `git status` antes del commit, así no subes nada por error.

## Commits

Formato: `tipo: qué hace el cambio (#issue)`. Por ejemplo, `feat: añade el buscador (#42)`.

| Tipo | Cuándo |
|---|---|
| `feat` | Algo nuevo |
| `fix` | Corrige un error |
| `docs` | Documentación |
| `style` | Formato, sin cambiar lo que hace |
| `refactor` | Reordena código, sin cambiar lo que hace |
| `test` | Pruebas |
| `chore` | Configuración y mantenimiento |

## Pull Requests

1. Al terminar la epic, abre en GitHub un Pull Request de su rama a `develop`.
2. Rellena la plantilla: qué cambia, issues, cómo probarlo y lista de comprobación.
3. Pide la revisión a un compañero. Quien lo abre no lo aprueba.
4. Si te piden cambios, haz más commits en la misma rama: el Pull Request se actualiza solo.
5. Con la aprobación, haz el merge.

## Conflictos

Aparecen cuando dos personas cambian las mismas líneas. Si `git pull` avisa de un conflicto:

1. Mira qué archivos están afectados con `git status`.
2. Abre cada uno y busca las marcas `<<<<<<<`, `=======` y `>>>>>>>`.
3. Deja el texto correcto y borra las tres marcas. Si el cambio es de otra persona, pregúntale antes de borrarlo.
4. Guarda y termina:

```
git add README.md
git commit -m "chore: resuelve el conflicto del README (#31)"
git push
```

Si te lías, `git merge --abort` te deja como estabas antes del `git pull`. No uses `git push --force`: puede borrar el trabajo de los demás.

## Qué no subimos nunca

- Claves de activación de Liferay, contraseñas, tokens y archivos `.env`.
- Las carpetas `bundles/`, `build/` y `node_modules/`.
- Tarjetas reales, tampoco en capturas o datos de prueba.
- Textos copiados de la web de Renfe.

El `.gitignore` bloquea los sitios habituales, pero no todos. Para saber si un archivo está ignorado:

```
git check-ignore -v bundles/deploy/clave.xml
```

Si no responde nada, Git sí lo subiría.

Si subes una clave por error, avisa al equipo y cámbiala. Borrarla en otro commit no basta, porque sigue en el historial.

## Exportar los cambios de Liferay

Lo que creas desde Liferay se queda en tu ordenador hasta que lo exportas a `liferay-exports/`:

| Qué | Dónde se exporta en Liferay | Archivo | Carpeta |
|---|---|---|---|
| Fragments | Menú del sitio > Diseño > Fragmentos > acciones del conjunto > Exportar | `.zip` | `liferay-exports/fragments/` |
| Objects | Panel de control > Objetos > acciones del objeto > Exportar la definición de objeto | `.json` | `liferay-exports/objects/` |
| Páginas | Menú del sitio > Publicación > Exportar | `.lar` | `liferay-exports/pages/` |
| Contenidos | Menú del sitio > Publicación > Exportar | `.lar` | `liferay-exports/content/` |

Los menús aparecen con estos nombres si tienes Liferay en español.

Después, súbelo como cualquier otro cambio:

```
git add liferay-exports/objects
git commit -m "feat: exporta el Object Booking (#55)"
git pull
git push
```

Avisa al equipo para que lo importen. Si dos personas tocan la misma página o el mismo Object, poneos de acuerdo antes: estos archivos no se pueden mezclar a mano.

## Tablero

| Columna | Cuándo mueves la tarjeta |
|---|---|
| Backlog | Está pendiente y aún no toca. |
| Todo | Toca en este sprint. |
| In progress | Has empezado. Intenta tener solo una a la vez. |
| In review | Está subida y un compañero la está revisando. |
| Done | Cumple su "Definition of Done" y la issue está cerrada. |

Cada uno mueve sus tarjetas, arrastrándolas o cambiando el estado dentro de la issue. Si te bloqueas, deja un comentario en la issue y avisa.
