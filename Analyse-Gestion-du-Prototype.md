# Schéma du prototype
![SchémaProtoDéfinitif](https://user-images.githubusercontent.com/49406566/111507631-2223ca80-874b-11eb-9317-99638f625f3c.PNG)

# Explications Schéma
Nous avons décidé de répartir nos trois VPS dans les trois zones du réseau.<br>
Ainsi nous retrouverons :
* Le 1er VPS (Arthur) : Il regroupe les services de l'intranet, on y retrouvera le web ERP, le SOA interne, la base de données et le résolveur DNS.
* Le 2ème VPS (Firmin) : Il regroupe les services de l'entreprise, on y retrouvera ainsi les sous-réseaux des périphériques de la direction, des commerciaux, de la comptabilité, du secrétariat et de l'atelier.
* Le 3ème VPS (Nathan) : Il regroupe les services du DNZ (zone démilitarisée), on y retrouvera le SOA externe, le web, le mail et le VoIP.

# Gestion des services
Pour ce qui concerne la gestions et le stockage des différents services, nous avons décidé d'utiliser Docker, bien qu'il existe certainement d'autres outils permettant la gestion des services, celui nous a déjà été présenté et nous avons eu la possibilité de déjà prendre en main.

### **_Schamroth Arthur_**




