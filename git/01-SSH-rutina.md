# Git: conectar mi PC con GitHub por SSH
fecha: 2026-12-24

## Qué es y para que sirve
Cuando hago `git push`, GitHub necesita saber quien soy yo
- **HTTPS:** me pide usuario y token.
- **SSH:** creo una "llave" en mi PC. GitHub la reconoce y ya no me pide nada.

La llave son 2 archivos
- **Pública** (`id_ed25519.pub`): la "cerradura". Se la doy a GitHub.
- **Privada** (`id_ed25519`, sin extensión): la "llave". Se queda en mi PC. Nunca se sube ni se comparte.

## Los comandos de SSH, uno por uno
| Comando | Qué hace |
|---|---|
| `dir $env:USERPROFILE\.ssh` | Muestra qué llaves tengo ya. |
| `ssh-keygen -t ed25519 -C "mi-correo"` | Crea el par de llaves (tipo ed25519). Presiono Enter en la ruta y pongo una contraseña. |
| `type $env:USERPROFILE\.ssh\id_ed25519.pub` | Muestra la llave **pública** para copiarla a GitHub. |
| `ssh -T git@github.com` | Prueba la conexión. Debe responder "Hi mi-usuario!". |
| `git remote -v` | Muestra a qué dirección envía mi repositorio. |
| `git remote set-url origin git@github.com:USUARIO/repo.git` | Cambia la dirección de HTTPS a SSH. |

## Pasos, en orden (solo una vez)
1. Crear la llave: `ssh-keygen -t ed25519 -C "mi-correo"` (Enter en la ruta, contraseña propia).
2. Copiar la pública con `type ...id_ed25519.pub`.
3. GitHub: Settings > SSH and GPG keys > New SSH key > pegar.
4. git clone git@github.com:diegovpa10/notas-ciberseguridad.git
5. Probar: `ssh -T git@github.com`.
6. En el repositorio: `git remote set-url origin git@github.com:USUARIO/notas-ciberseguridad.git`.

## Error común
Puse una ruta propia al crear la llave, apuntando a una carpeta que ya existía, y falló.
Solución: en la pregunta de la ruta, solo presionar Enter.
Y nunca guardar la llave privada en OneDrive.

## Rutina de cada sesión
```bash
cd notas-ciberseguridad
git pull                  # traigo cambios
# ... escribo mis notas ...
git status                # qué cambió
git diff                  # reviso el contenido, usa q para salir y b para subir una pagina y flechas para bajar
git add .                 # preparo todo
git commit -m "git: notas de ramas"   # guardo con mensaje claro
git push                  # subo a GitHub
```

## Costumbres
- Un commit por sesión o por tema, no uno por archivo.
- Mensajes que digan qué cambió: `linux: notas de permisos`.
- Antes del commit, revisar `git status` y `git diff`: que no haya contraseñas, llaves, IPs privadas, flags ni soluciones.
- `git pull` al empezar.

## Fuente
Missing Semester (clase de Git), GitHub Docs.