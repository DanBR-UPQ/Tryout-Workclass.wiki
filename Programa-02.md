* Se generó una llave SSH con los siguientes comandos:
```
ssh-keygen -t ed25519 -C "(correo institucional)" -> Crear llave SSH
eval "$(ssh-agent -s)
ssh-add ~/.ssh/id_ed25519.pub
ssh -T git@github.com
```
* Se conectó git local con github usando los siguientes comandos:
```
git remote add origin git@github.com:DanBR-UPQ/Tryout-Workclass.git
ssh -T git@github.com
```
* Se creó una carpeta llamada Programa02 con un archivo en word
* Se guardaron los cambios a github
```
git status -s
git add .
git status -s
git commit -m "Descripción del cambio"
git push
git pull
```