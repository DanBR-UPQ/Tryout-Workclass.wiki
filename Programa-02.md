# Programa 02
* Se generó una llave SSH con los siguientes comandos:
```
ssh-keygen -t ed25519 -C "124051505@upq.edu.mx" -> Crear llave SSH
eval "$(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```