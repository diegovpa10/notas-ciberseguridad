# Learn Git Branching primera sesión
2026-25-12

## Comandos a usar
- commit, un snapshot o punto de guardado del repositorio
- branch, una rama referencia a un commit
- checkout
- cherry-pick <Commit1><Commit...>
- reset, es como regresar a un punto anterior
- revert, es generar un commit nuevo ' de un punto anterior para que trabajen ahi
- rebase, realiza igual un commit pero una copia del commit actual para que se ponga por delante de otro commit
- merge, crea un commit especial que tiene 2 padres, une ya sean commits o ramas
- switch, para cambiar entre ramas
- HEAD, donde me encuentro trabajando

## Comando y ejemplo
`comando` → qué hace
`git switch -C bugFix` -> cambia a otra rama y la crea en una misma linea de comando
`git switch --detach C4` -> Saca el head del 4to commit
`git switch --detach main^` -> Saca head del commit donde se encuentra main
`git switch --detach HEAD^; git switch --detach HEAD^` -> saca HEAD del 3r commit y retrocede por lo padres
`git switch --detach HEAD~4` -> Mover el HEAD a 4 generaciones antes del commit actual
`git branch -f main HEAD~3` -f forzamos a la rama main a retroceder 3 casillas en base a donde esta HEAD
`git branch -f main C6` -f forzamos a main a avanzar
`git reset HEAD~1`
`git revert HEAD~0`
`git cherry-pick C2 C4 C8`

## Error común
Qué me falló y cómo lo resolví.

## Fuente
Learn Git Branching Acelerado Niveles 1,2,3 