# Estrategia de Branching: GitHub Flow

GitHub Flow es un flujo de trabajo simple y efectivo que sigue estos pasos:

1. La rama `main` siempre está en un estado estable y desplegable.
2. Se crea una nueva rama a partir de `main` para cada nueva funcionalidad o corrección de errores.
3. Se hacen commits en la nueva rama con los cambios requeridos.
4. Se abre un pull request cuando la funcionalidad está lista para revisión.
5. Una vez aprobado, se hace merge de la rama en `main`.
6. La nueva versión en `main` se despliega en producción.

Este enfoque es ideal para proyectos con despliegues continuos y equipos pequeños.

---

# Comando de Git: `git rebase`

El comando `git rebase` permite reestructurar el historial de commits aplicando los cambios de una rama sobre otra. Es útil para mantener un historial más limpio y evitar los commits de merge innecesarios.

### 📌 Ejemplo de uso

Paso 1: Cambiar a la rama donde quieres hacer rebase y actualizar cambios:

git checkout feature-branch
git pull

Paso 2: Aplicar el rebase sobre `main`:

git rebase main

Paso 3: Si hay conflictos, resolverlos y continuar:

git add .
git rebase --continue

Paso 4: En caso de error y si prefieres abortar el proceso:

git rebase --abort

Usar `rebase` es recomendable cuando se quiere mantener un historial de commits más ordenado.

### 📌 ¿Cuándo usar git rebase?

* Cuando se quiere mantener un historial de commits más limpio y lineal.
* Cuando se trabaja en una rama de características (feature-branch) y se necesita actualizarla con los últimos cambios de main antes de hacer un merge.
* Para evitar los múltiples commits de merge que genera git merge, especialmente en proyectos con muchos colaboradores.

_**Sin embargo, es importante no hacer rebase en ramas compartidas con otros desarrolladores, ya que puede reescribir el historial de commits y causar conflictos.**_

