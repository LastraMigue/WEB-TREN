## Qué cambia

- Añade `docs/team-workflow.md`, la guía de trabajo en equipo: ramas, `git pull` diario, commits, Pull Requests, conflictos, lo que no subimos nunca, cómo exportar los cambios de Liferay y el tablero.
- Añade la plantilla de Pull Request y la plantilla para informar de errores, que pone la etiqueta `bug`.

## Issues relacionadas

#31

## Cómo probarlo

1. Abre `docs/team-workflow.md` y comprueba que coincide con el apartado "Cómo trabajamos" del `README.md`.
2. Prueba los comandos de Git de la guía en una copia del repositorio.
3. Comprueba en Liferay que los menús para exportar se llaman como dice la guía.
4. Cuando las plantillas estén en `main`, abre una issue nueva y elige "Informe de error". Debe aparecer con la etiqueta `bug`.
5. Abre un Pull Request y comprueba que aparece esta plantilla.

## Lista de comprobación

- [ ] El Pull Request va a `develop`.
- [ ] He hecho `git pull` y no hay conflictos.
- [ ] Lo he probado en mi Liferay o, si es documentación, la he releído.
- [ ] No hay claves, contraseñas, tokens ni tarjetas reales.
- [ ] Los cambios hechos desde Liferay están en `liferay-exports/`.
- [ ] Si hay datos de Renfe, aparece "Origen de los datos: Renfe Operadora".
- [ ] He pedido la revisión a un compañero.
