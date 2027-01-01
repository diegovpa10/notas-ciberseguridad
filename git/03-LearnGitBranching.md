# Learn Git Branching primera sesión
Fecha: 2026-25-12
Fecha: 2026-30-12 Repaso

## Comandos o conceptops a entender
- commit, un snapshot o punto de guardado del repositorio
- branch, una rama referencia a un commit
- checkout, verificar o seleccionar otra rama
- Se pueden poner varios comandos git en una sola linea separando por ;
- cherry-pick <Commit1><Commit...>, seleccionamos los commits que querramos copiar y colocar en otra rama, nosotros estando colocados en la rama receptora
- reset, es regresar a un commit anterior, siendo ese el nuevo commit mas actual, no funciona en ramas remotas que otros usan, solo locales
- revert, es generar una copia de un antiguo commit ' para que se posicione por delante de la rama revirtiendo los cambios de los commits posteriores al commit que se copia, usando push los cambios se ven reflejados en los demas
- rebase, genera una copia ' de un commit para que arrebase un commit de otra rama y junte los cambios de ambas ramas en la rama que arrebaso
- merge, crea un commit especial que tiene 2 padres, une ya sean commits o ramas
- switch, para cambiar entre ramas o posicionarlas
- HEAD, es el commit donde se esta trabajando o hacemos checkout * y siempre apunta al mas reciente
- rebase interactivo, lleva una -i, genera un cuadro de texto con 3 opciones, drag & drop (reordenar los commits por UI), pick (al no hacer pick en un commit se le ignora) y squashear (combinar commits en uno solo)

## Comando y explicación
- `git commit`→ genera un commit despues de otro
- `git branch <nuevarama>`→ se genera una rama dentro del commit donde se encuentre HEAD
- `git switch <rama>`→ cambiar a otra rama, no se puede cambiar si no existe
- `git switch -c <nuevarama>`→ crea y cambia el HEAD a la rama creada
- `git merge <rama>`→ une en un solo commit 2 ramas
- `git rebase <rama>`→ colocamos en el comando la rama que queremos arrebasar y obtener sus cambios hasta ese commit, la copia anterior se elimina pero mantenemos los cambios del commit que arrebaso y del que arrebasa
- `git switch --detach <commit>`→ Saca el HEAD de la rama y lo vincula al ultimo commit
- `git switch --detach <commit>^`→ Saca HEAD un commit hacia atras
- `git switch --detach HEAD^; git switch --detach HEAD^`→ saca HEAD del ultimo commit y retrocede 1 por 1 en los padres
- `git switch --detach HEAD~4`→ Mover el HEAD a 4 generaciones antes del commit actual
- `git branch -f <rama> HEAD~3`→ -f forzamos a una rama a retroceder 3 casillas en base a donde esta HEAD, no mueve HEAD
- `git branch -f <rama> <commit>`→ -f forzamos a una rama a avanzar a cierto commit, sin mover HEAD
- `git reset HEAD~1`→ Regresa al commit anterior junto con su rama
- `git revert HEAD~0`→ Genera una copia por delante del mismo commit
- `git cherry-pick <Commit> <Commit...>`→ Estando en la rama receptora, seleccionamos los commits con cambios que nos interesen para generar sus copias y ponerlas por delante
- `git rebase -i HEAD~<numCommits>`→ rebase interactivo que despliega un UI para reacomodar, ignorar o implementar los commits que hayas seleccionado contando el HEAD entre sus padres

## Error común
En un punto, se siente que switch, branch y reset sirven para generar nuevos commits pero son solo para navegacion de punteros o ramas y reset para regresar a un commit, los que generan commits o copias son commit, merge, rebase, revert, cherry-pick y rebase

## Fuente
- Learn Git Branching Introduction Sequence (Secuencia Introductoria) Niveles 1,2,3,4
- Learn Git Branching Ramping Up (Acelerado) Niveles 1,2,3,4
- Learn Git Branching (Moviendo el trabajo por ahi) Niveles 1,2