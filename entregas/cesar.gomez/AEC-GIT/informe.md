# AEC-GIT · César Gómez

## Pasos seguidos
- Sincronizar el fork con el repo del profesor desde GitHub
- Clonarlo en el ordenador con git clone (el Sprimer cd falló porque no estaba en el Escritorio)
- Crear la carpeta entregas/cesar.gomez/AEC-GIT y el archivo informe.md.
- Hacer el primer commit con el mensaje docs: nuevo archivo y subirlo con git push origin main.
- Comprobarlo con git log y crear la rama docs/modificaciones.
- Guardar las capturas en la carpeta capturas y añadirlas al informe.

## Capturas

![Sync fork](capturas/01-sync-fork.png)
![cd fallido](capturas/02-cd-fallido.png)
![git clone](capturas/03-git-clone.png)
![cd al repo](capturas/04-cd-repo.png)
![mkdir AEC-GIT](capturas/05-mkdir-aec-git.png)
![touch informe](capturas/06-touch-informe.png)
![git add](capturas/07-git-add.png)
![git commit](capturas/08-git-commit.png)
![git push](capturas/09-git-push.png)
![git log](capturas/10-git-log.png)
![rama nueva](capturas/11-checkout-rama.png)
![carpeta capturas](capturas/12-mkdir-capturas.png)
![rm de originales](capturas/13-rm.png)
![commit 1](capturas/14-commit1.png)
![commit 2](capturas/15-commit2.png)

## Conclusión
Con esta actividad he aprendido el flujo básico de trabajo con Git y GitHub. Trabajar en una rama aparte (docs/modificaciones) permite hacer cambios sin tocar la rama principal hasta que están listos, y hacer varios commits pequeños deja un historial claro de lo que se ha ido haciendo. Al final, con el merge se juntan los cambios en main y con la pull request se envían al repositorio del profesor.