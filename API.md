La cabine photo expose une API web simple permettant de réaliser la plupart des actions à distance (prendre une photo, imprimer, faire un test de template, etc). On se sert pour cela d'une fonctionnalité de Resin.io qui permet d'exposer le port 80 de chaque device connecté sur une url dédié. 

Pour que ce soit plus simple d'utilisation et transparent, on proxy chaque device au niveau de l'API Figure. On aura donc accès aux endpoints suivants:
```
**POST api.figuredevices.com/photobooths/{resin_uuid}/trigger **
Déclenche une prise de vue et l'impression de la photo.
```

```
POST api.figuredevices.com/photobooths/{resin_uuid}/print
Imprime l'image uploadée. 
``` 
* POST api.figuredevices.com/photobooths/{resin_uuid}/test_template. Imprime la photo uploadée avec le template courant. 
* POST api.figuredevices.com/photobooths/{resin_uuid}/door_open. Ouvre la porte
* GET api.figuredevices.com/photobooths/{resin_uuid}/logs. Télécharge les logs.
* GET api.figuredevices.com/photobooths/{resin_uuid}/info. Fournit quelques infos intéressantes, notamment la valeur du compteur pour les variables séquentielles
* GET api.figuredevices.com/photobooths/{resin_uuid}/system. Fournit quelques infos système, notamment l'espace disque disponible.

