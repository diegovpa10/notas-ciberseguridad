# Learn Git Branching 2da sesion
Fecha: 2026-29-12

## Qué es
Working Directory: donde uno trabaja y genera los cambios
Staging Area: al momento de hacer un git add los archivos pasan a un estado preparacion para el commit, solo se subiran los archivos que esten en Staging antes del commit

## Comando y explicación
- `git status`→ Muestra los cambios realizados, tanto en Working Directory como en Staging Area, nuevos archivos, modificados, eliminados, archivos listos para commit (changes to be committed) o no listos para commit (changes not staged for commit)
- `git add .`→ Agregar todos los cambios al Staging Area
- `git add <archivo>`→ Agregar al Staging Area archivos o cambios
- `git commit -m "mensaje"`→ Realizar un commit el cual se sube a GitHub junto a un mensaje explicativo
- `git restore --staged <archivo>`→ Quita los archivos del Staging Area, manteniendo los cambios, en materia, similar a git reset HEAD <archivo>
- `git restore <archivo>`→ Revierte todos los cambios en un archivo hasta el ultimo commit, en materia, similar a git checkout -- <archivo>

## Error común
Qué me falló y cómo lo resolví.

## Fuente
- Learn Git Branching (Moviendo el trabajo por ahi) Niveles 3,4
- Learn Git Branching (Un poco de todo) Niveles
