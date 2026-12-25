# SSH agent y cómo se trabaja con GitHub en la práctica
Fecha: 2026-12-25

## Qué es ssh-agent
Un programa de Windows que se queda corriendo en segundo plano.
Guarda mi llave privada ya desbloqueada y firma por mi cuando Git se conecta a GitHub.
Así escribo la contraseña de la llave una sola vez, no en cada `pull` o `push`.

## Los comandos y qué cambia cada uno
| Comando | Qué hace | Dónde queda el cambio |
|---|---|---|
| `Get-Service ssh-agent \| Set-Service -StartupType Automatic` | El agente arranca solo con Windows. | Configuración de servicios de Windows (necesita PowerShell como administrador). |
| `Start-Service ssh-agent` | Lo inicia ahora. | En memoria, hasta que se apague o reinicie. |
| `ssh-add <ruta de la llave>` | Le entrega mi llave privada al agente (pide la contraseña una vez). | Windows la guarda protegida para mi usuario. No crea un archivo que yo deba tocar. |
| `ssh-add -l` | Lista las llaves que el agente tiene cargadas. | No cambia nada. |
| `git config --global core.sshCommand "C:/Windows/System32/OpenSSH/ssh.exe"` | Le dice a Git que use el SSH de Windows (el que habla con el agente). | Escribe una línea en `C:\Users\diego\.gitconfig`. |

## Archivos que existen y para qué sirven
| Archivo | Qué es | ¿Se comparte? |
|---|---|---|
| `~/.ssh/id_ed25519` | Llave **privada**. | **Nunca.** |
| `~/.ssh/id_ed25519.pub` | Llave pública. | Sí, va a GitHub. |
| `~/.ssh/known_hosts` | Lista de servidores en los que ya confié (GitHub). | No hace falta. |
| `~/.gitconfig` | Mi configuración global de Git (nombre, correo, `core.sshCommand`). | No contiene secretos, pero tampoco se sube. |

## Cómo se trabaja en el campo (puede variar según la empresa)
- **SSH y HTTPS conviven.** Muchos desarrolladores usan SSH. Otros usan HTTPS con un administrador de credenciales o con la herramienta `gh` (GitHub CLI). Ambas son normales.
- **La contraseña casi siempre está automatizada.** Se usa ssh-agent, el llavero del sistema operativo o un administrador de contraseñas. Nadie la escribe en cada `pull`.
- **Cada persona tiene su propia llave por computadora.** La llave privada **nunca** se copia ni se comparte, ni con compañeros ni entre equipos.
- **En empresas** es común que el acceso pase por una cuenta corporativa (SSO), que haya políticas de seguridad (llaves aprobadas, protección de ramas, revisión de código) y, en equipos más estrictos, llaves en hardware (por ejemplo una llave FIDO2/YubiKey).
- **Los servidores y los procesos automáticos** (CI/CD) no usan la llave de una persona. Usan credenciales propias, como *deploy keys*, tokens de acceso limitados o aplicaciones de GitHub, que se pueden revocar sin afectar a nadie.
- **Si una llave se pierde o se filtra:** se elimina en GitHub (`Settings > SSH and GPG keys`) y se genera otra.

## Buenas prácticas
- Contraseña en la llave privada (*passphrase*).
- Una llave por equipo, con un nombre que lo identifique.
- No usar el agente en computadoras prestadas o públicas.
- Nunca subir `.ssh/` ni archivos `.pem`, `.key` o `.env` a un repositorio.

## Fuente
Conversación de estudio + GitHub Docs (SSH) y Missing Semester.