# Besoins Techniques
* Les clients de l’entreprise doivent pouvoir contacter l’entreprise par internet en utilisant le VoIP. Tous les appels entrant doivent arriver sur le pc de la secrétaire en VoIP.
*Concernant les communications interne à l'entreprise:
    - Pour les ouvriers : Ils ont à leurs dispositions 2 téléphones IP, un dans le hangar et l’autre dans l’atelier, pour leurs permettre de joindre les autres départements interne de l’entreprise.
    - Pour les secrétaires : Ils disposent d’un softphone pour joindre n’importe qui que ce soit interne ou externe à l’entreprise.
    - Pour les comptables : Ils ont :
      * Un seul et unique numéro accessible depuis l’extérieur de l’entreprise et qui renvoie vers le premier comptable disponible.
      * Un numéro différent pour chaque bureau pour joindre l’extérieur et l’intérieur.
    - Pour les commerciaux : Ils ont :
      * Un téléphone IP dans leur bureau pour contacter l’extérieur et l’intérieur de l’entreprise.
      * Un smartphone chacun pour contacter n’importe qui lors de déplacement.
    - Pour la direction : Ils disposent d’une téléphone IP pour joindre n’importe qui en interne et en externe mais ils ne peuvent être join qu’en passant d’abord par le secrétariat.
    - Pour tous les employés : Ils ont une boite vocale.

# Identification et comparaisons des solutions possibles
## Descriptif des solutions possibles
Plusieurs types de DNS pourrait répondre à notre besoin, en effet, MaraDNS, PowerDNS, Cloudflare, Bind, ... sont des possibilités tout à fait envisageables pour la réalisation et la mise en place de ce service.
## Listing et Description
* MaraDNS : Il s'agit d'un serveur DNS présent, dans sa dernière version stable, sur les dépôts officiels de Debian. Il s'agit également d'un serveur autoritaire et non d'un serveur récursif, ce qui signifie qu'il s'agira du dernier de tous les serveurs DNS interrogés à donner l'IP finale recherchée par tout le processus. 
* PowerDNS : Il s'agit d'un serveur libre de nom de domaine (Licence GNU GPL). Il permet la gestion des noms de domaines directement depuis une base de données PostgresSQL ou MySQL.
* OpenDNS : Il s'agit d'un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursif accessibles sous certaines IP anycasts. 
* BIND : Il s'agit d'un serveur DNS agissant sur deux points importants, il s'agit d'un résolveur récursif dans son réseau et il agit également comme serveur de noms avec autorités dans les différents domaines de ce même réseau.

## Comparaison différentes solutions
| Noms DNS      | Résolveur récursif    | Serveur Autoritaire | Popularité (Doc) |                    
| ------------- | --------------------- | ------------------- | ---------------- |
| MaraDNS       | Non                   | Oui                 |                  |
| PowerDNS      | Non                   | Non                 |                  |
| OpenDNS       | Oui                   | Non                 |                  |
| BIND          | Oui                   | Oui                 | Très répandu     |


## Choix, descriptif et justification de la solution
Pour la mise en place de ce service, nous avons décidé de travailler avec le serveur DNS BIND car il s'agit du serveur DNS le plus utilisé, en effet, celui-ci est utilisé dans 79% des cas sur internet.<br> Nous pensons également qu'il s'agit d'un serveur DNS capable de réaliser l'ensemble des demandes pour ce service. <br>
Nous avons décidé d'utiliser plus particulièrement la version BIND9 car celle-ci corrige d'importantes lacunes de sécurité, en effet BIND9 est une réécriture complète des anciennes version.<br>
De part sa popularité, nous avons constaté qu'une multitude de documentations existait quant à son utilisation, cela nous aidera par la suite lors de son implémentation. <br>
Contrairement à d'autres, ce serveur peut être utilisé sur une multitude de systèmes d'exploitations. Nous facilitant ainsi son déploiement, les membres du groupe ne travaillant pas forcément sous le même OS. <br> 

# Modélisation Réseau

## Schémas Logique 
![SchémaDNS](https://user-images.githubusercontent.com/49406566/111981100-7e9a3780-8b07-11eb-8000-9354e2f52aa3.PNG)

## Explication Schéma
Afin de modéliser notre réseau, nous avons décidé de diviser celui-ci en 3 zone bien distinctes chacune contenant des éléments essentiels au reste du réseau.<br>
* L'Entreprise : Il s'agit d'une zone composée de 5 sous-réseaux représentant les 5 domaines de travail des employés, la direction, les commerciaux, la comptabilité, le secrétariat et l'atelier.
* Le DMZ : Il s'agit d'une zone contenant les éléments accessibles depuis le réseau externe (via internet) et depuis le réseau interne. Cette zone est protégée des deux cotés par des pare-feu. <br>
On y retrouve des services tels que SOA externe, le Web (Site vitrine et des revendeurs), le service Mail et le service VoIP.
* Le réseau interne : Il s'agit des services utilisables depuis la société et qui sont modifiables par celle-ci. On y retrouve le ERP (Intranet), le service SOA interne, la base de données et le résolveur DNS.<br>
Les routeurs sont quant à eux présents pour "gérer" les différentes zones et permettre la mise en place des différents sous-réseaux dans celles-ci. <br>
Nous retrouvons un réseau externe, il regroupe les visiteurs du site vitrine ainsi que les revendeurs qui ont accès au second site Web dédié à la revente.<br>
# Configuration

* Créer conteneur avec Docker.
* Configurer conteneur.
* Installer BIND9.
* Configurer BIND9.
* Configurer SOA externe avec BIND.
* Configurer fichier de zone.
* Permette l'utilisation du DNS en IPv6.

### **_Schamroth Arthur_**

