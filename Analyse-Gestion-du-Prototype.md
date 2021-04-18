# Schéma du prototype
![SchémaProtoDéfinitif](https://user-images.githubusercontent.com/49406566/115147729-b9d34c00-a05c-11eb-949e-b1e60bda99f8.PNG)

# Explications Schéma
Nous avons décidé de répartir nos trois VPS dans les trois zones du réseau.<br>
Ainsi nous retrouverons :
* Le 1er VPS (Arthur) : Il regroupe les services de l'intranet, on y retrouvera le web ERP, le SOA interne, la base de données et le résolveur DNS.
* Le 2ème VPS (Firmin) : Il regroupe les services de l'entreprise, on y retrouvera ainsi les sous-réseaux des périphériques de la direction, des commerciaux, de la comptabilité, du secrétariat et de l'atelier.
* Le 3ème VPS (Nathan) : Il regroupe les services du DNZ (zone démilitarisée), on y retrouvera le SOA externe, le web, le mail et le VoIP.

# Justification Emplacements Services
* Nous avons décidé de placer les services dans trois ensembles bien déterminés correspondants aux trois "zones" du schéma réseaux sur nos 3 VPS respectifs, l'assemblement de ces services ne devrait pas poser de problèmes étant donnés qu'ils seront stockés via Docker dans des container qui faciliteront leur manipulation ainsi que leur utilisation.   

* Nous avons décidé de placer les services ERP, SOA Interne, Résolveur DNS et la Base de données dans l'Intranet présent sur le VPS d'Arthur car il sera le responsable de la mise en place et de la configuration des services internes. <br> 
Ces services font parties de l'intranet car ils sont exclusifs à la société et n'est accessible de l'extérieur. 

* Nous avons ensuite décidé de regrouper la direction, les commerciaux, la comptabilité, le secrétariat et l'atelier en un groupe "l'entreprise" car il s'agit des différents postes de travail qui composent cette société. Nous avons décidé de les placer sur le VPS de Firmin car il sera le responsable des ces différents postes.

* Enfin, nous avons décidé de regrouper le SOA externe, le Web, le Mail et le VoIP dans un groupe le "DNZ" (zone démilitarisée), car il s'agit de services pouvant être utilisé de l'extérieur mais qui ne doivent pas forcément accéder au réseau local de l'entreprise. 

# Transposabilité de la configuration 
Les configurations sont facilement transposables et applicable dans le cadre de l'entreprise étant donné que chacune sera stockée et traitée dans des containers Docker. Toutes les configurations seront également accessibles dans différentes sections du GitHub.<br>
Le fait d'avoir séparé l'intranet et les utilisateurs sur deux VPS différents ne posent pas réellement de problème puisque leur liaison sera facilitée de par l'utilisation de Docker.

# Gestion des services
Pour ce qui concerne la gestions et le stockage des différents services, nous avons décidé d'utiliser Docker, bien qu'il existe certainement d'autres outils permettant la gestion des services, celui nous a déjà été présenté et nous avons eu la possibilité de déjà prendre en main.

### **_Schamroth Arthur_**




