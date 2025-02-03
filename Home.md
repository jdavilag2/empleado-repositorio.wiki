# 🚀 Pasos para actualizar `master` y trabajar en una rama en Git

Cada vez que abras tu proyecto, sigue estos pasos para asegurarte de estar actualizado antes de comenzar a trabajar en una nueva funcionalidad o corrección.

## 1️⃣ Abrir la terminal y verificar que estás en `master`

git branch

## 2️⃣ Cambiar a la rama master (si no estás en ella)

git checkout master

## 3️⃣ Obtener los últimos cambios de master

git pull origin master

## 4️⃣ Crear o cambiar a la rama en la que trabajarás
Si la rama ya existe, cámbiate a ella:

git checkout nombre-de-la-rama

Si la rama no existe, créala y cámbiate a ella:

git checkout -b nombre-de-la-rama

## 5️⃣ Trabajar en los cambios de código
Realiza las modificaciones necesarias en tu código.

## 6️⃣ Verificar los cambios realizados
Para ver qué archivos fueron modificados:

git status

## 7️⃣ Agregar los cambios al área de preparación (staging)

git add .

Si quieres agregar solo un archivo específico:

git add nombre-del-archivo

## 8️⃣ Hacer un commit con un mensaje descriptivo

git commit -m "Descripción breve de los cambios"

## 9️⃣ Enviar la rama al repositorio remoto

git push origin nombre-de-la-rama

