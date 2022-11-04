Welcome to the InfoPollutionQc wiki!

Le projet est basé sur les méthodes ELT : Extract, Load, transform.

Via PBI services, une connexion est effectuée aux données, et ensuite entreposées par le service dans Azure Data lake gen2.

Une transformation des données est effectuée (voir le code pour transformation) via PowerQuery, et un flux de données est créé.

Via PBI desktop une modélisation des données et un nettoyage + formatage est fait, pour finir avec la conception graphique.

Des mesures pour des calculs sont codées en DAX.

Un fichier PBIX est généré (voir fichier joint,nommé test.pbix).

Le fichier contient aussi le modèle de données : 

![image](https://user-images.githubusercontent.com/18043248/199887688-0cb72de1-d662-46ec-93f3-f04c1cfa5cfb.png)

Architecture
![image](https://user-images.githubusercontent.com/18043248/199888087-b438d0af-d9b0-4fc4-b1a2-a1f7f5fee23b.png)


Le tout est accessible via un serveur ubuntu, sur DigitalOcean, avec un framework Django.


