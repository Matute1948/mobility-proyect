# Git - Comandos Básicos para el Proyecto ViajaYa

Este documento contiene los comandos básicos de Git utilizados durante el desarrollo del proyecto **ViajaYa**.

---

# 1. Clonar el repositorio

```bash
git clone <URL_DEL_REPOSITORIO>
```

Ejemplo:

```bash
git clone https://github.com/usuario/ViajaYa.git
```

Entrar al proyecto:

```bash
cd ViajaYa
```

---

# 2. Verificar el estado del proyecto

```bash
git status
```

Muestra los archivos modificados, nuevos o pendientes de confirmar.

---

# 3. Obtener los últimos cambios

```bash
git pull origin main
```

Antes de comenzar a trabajar, siempre actualiza tu rama.

---

# 4. Crear una nueva rama

```bash
git checkout -b nombre-rama
```

Ejemplo:

```bash
git checkout -b feature/login
```

---

# 5. Cambiar de rama

```bash
git checkout main
```

o

```bash
git checkout feature/login
```

---

# 6. Ver todas las ramas

```bash
git branch
```

Remotas:

```bash
git branch -r
```

Todas:

```bash
git branch -a
```

---

# 7. Agregar archivos al área de preparación

Agregar un archivo:

```bash
git add archivo
```

Agregar todos los archivos:

```bash
git add .
```

---

# 8. Guardar cambios (Commit)

```bash
git commit -m "Descripción del cambio"
```

Ejemplo:

```bash
git commit -m "Se agrega la pantalla de login"
```

---

# 9. Subir cambios al repositorio

Primera vez que se sube una rama:

```bash
git push -u origin nombre-rama
```

Después:

```bash
git push
```

---

# 10. Descargar cambios del repositorio

```bash
git pull
```

o

```bash
git pull origin main
```

---

# 11. Ver el historial de commits

```bash
git log
```

Versión resumida:

```bash
git log --oneline
```

---

# 12. Ver diferencias entre archivos

```bash
git diff
```

---

# 13. Eliminar una rama local

```bash
git branch -d nombre-rama
```

---

# 14. Eliminar una rama remota

```bash
git push origin --delete nombre-rama
```

---

# 15. Restaurar un archivo

Descartar cambios:

```bash
git restore archivo
```

Descartar todos los cambios:

```bash
git restore .
```

---

# 16. Ver el repositorio remoto

```bash
git remote -v
```

---

# Flujo de trabajo recomendado

Actualizar el proyecto:

```bash
git pull origin main
```

Crear una rama:

```bash
git checkout -b feature/nueva-funcionalidad
```

Realizar cambios.

Agregar archivos:

```bash
git add .
```

Guardar cambios:

```bash
git commit -m "Descripción del cambio"
```

Subir la rama:

```bash
git push -u origin feature/nueva-funcionalidad
```

Crear un Pull Request hacia la rama `main`.

---

# Convención de nombres para ramas

* `feature/login`
* `feature/registro`
* `feature/compra-boletos`
* `feature/pagos`
* `fix/error-login`
* `fix/menu`
* `docs/readme`
* `docs/documentacion`
* `refactor/menu-principal`

---

# Buenas prácticas

* Realizar un `git pull` antes de comenzar a trabajar.
* Trabajar siempre en una rama distinta de `main`.
* Escribir mensajes de commit claros y descriptivos.
* Realizar commits pequeños y frecuentes.
* Verificar que el proyecto funcione antes de subir cambios.
