# Conflictos

Cómo provocar un conflicto y resolverlo:

1. En `main` edita `recursos/enlaces.md` y commitea.
2. Crea una rama `feature-conflict` y edita la misma línea en `recursos/enlaces.md` de forma distinta. Commita.
3. Volver a `main` y editar la misma línea de `recursos/enlaces.md`. Commita.
4. `git merge feature-conflict` -> Aparecerá un conflicto. Edita el archivo, elige la versión correcta, guarda.
5. `git add recursos/enlaces.md` y `git commit` para completar el merge.
