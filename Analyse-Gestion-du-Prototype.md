# Schéma du prototype
![SchémaProtoDéfinitif](https://user-images.githubusercontent.com/49406566/115148495-256ae880-a060-11eb-8346-9ee655696d02.PNG)

# Explications Schéma
Nous avons décidé de répartir nos trois VPS dans les trois zones du réseau.<br>
Ainsi nous retrouverons :
* Le 1er VPS (Arthur) : Il regroupe les services de l'intranet, on y retrouvera le web ERP, le SOA interne, la base de données et le résolveur DNS.
* Le 2ème VPS (Firmin) : Il regroupe des services du DNZ (zone démilitarisée), on y retrouvera le SOA externe et le mail.
* Le 3ème VPS (Nathan) : Il regroupe des services du DNZ (zone démilitarisée), on y retrouvera le web et le VoIP.

# Justification Emplacements Services
* Nous avons décidé de placer les services dans trois ensembles bien déterminés correspondants aux trois "zones" du schéma réseaux sur nos 3 VPS respectifs, l'assemblement de ces services ne devrait pas poser de problèmes étant donnés qu'ils seront stockés via Docker dans des container qui faciliteront leur manipulation ainsi que leur utilisation.   

* Nous avons décidé de placer les services ERP, SOA Interne, Résolveur DNS et la Base de données dans l'Intranet présent sur le VPS d'Arthur car il sera le responsable de la mise en place et de la configuration des services internes. <br> 
Ces services font parties de l'intranet car ils sont exclusifs à la société et n'est accessible de l'extérieur. 

* Enfin, nous avons décidé de regrouper le SOA externe, le Web, le Mail et le VoIP dans deux groupes "DNZ" (zone démilitarisée), car il s'agit de services pouvant être utilisé de l'extérieur mais qui ne doivent pas forcément accéder au réseau local de l'entreprise. Nous avons décidé de séparer ce groupe DNZ en deux sous-groupes afin de faciliter leur implémentation. 

# Transposabilité de la configuration 
Les configurations sont facilement transposables et applicable dans le cadre de l'entreprise étant donné que chacune sera stockée et traitée dans des containers Docker.

# Gestion des services
Pour ce qui concerne la gestions et le stockage des différents services, nous avons décidé d'utiliser Docker, bien qu'il existe certainement d'autres outils permettant la gestion des services, celui nous a déjà été présenté et nous avons eu la possibilité de déjà prendre en main.

### **_Schamroth Arthur_**




