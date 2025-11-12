# Ramas (branches)

Crear y cambiar ramas:

- `git branch nombre-rama` - crear rama
- `git switch nombre-rama` - cambiar a rama (o `git checkout` en versiones antiguas)
- `git merge nombre-rama` - fusionar una rama en la actual

Ejercicio:

1. `git switch -c feature-x`
2. Edita `README.md` y agrega una línea en la sección de objetivos.
3. `git add README.md && git commit -m "feature: actualiza objetivos"`
4. `git switch main` y `git merge feature-x`
