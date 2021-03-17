# Besoins Techniques
# Besoins Techniques
* Le client a besoin de créer un sous-domaine au domaine "ephec-ti.be" afin de permettre la mise en place de deux sites et d'un outil web pour l'entreprise. <br>
* Le premier est destiné au grand public et présentera les différents produits de l'entreprise. (www.woodytoys.be)<br>
* Le second sera destiné aux revendeurs et permettra l'interaction en B2B. (b2b.woodytoys.be)<br>
L'outil Web sera quant à lui uniquement accessible depuis le réseau interne et permettra la gestion des contacts clients, des commandes, des stocks et l'organisation de la production.
* Il désire également que chaque poste de travail puissent accéder au réseau externe. 
* Pour ces différentes raisons, la mise en place d'un système DNS est nécessaire. 
# Identification et comparaisons des solutions possibles
## Descriptif des solutions possibles
Plusieurs types de DNS pourrait répondre à notre besoin, en effet, MaraDNS, PowerDNS, Cloudflare, Bind, ... sont des possibilités tout à fait envisageables pour la réalisation et la mise en place de ce service.
## Listing et Description
* MaraDNS : Il s'agit d'un serveur DNS présent, dans sa dernière version stable, sur les dépôts officiels de Debian. Il s'agit également d'un serveur autoritaire et non d'un serveur récursif, ce qui signifie qu'il s'agira du dernier de tous les serveurs DNS interrogés à donner l'IP finale recherchée par tout le processus. 
* PowerDNS : Il s'agit d'un serveur libre de nom de domaine (Licence GNU GPL). Il permet la gestion des noms de domaines directement depuis une base de données PostgresSQL ou MySQL.
* Cloudflare : Il s'agit d'une entreprise américaine qui propose un réseau de distribution de contenu, des services de sécurité internet et des services distribués de serveur de noms de domaine, le système fonctionne comme un serveur proxy inversé pour les sites Web. 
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
![SchémaDNS](https://user-images.githubusercontent.com/49406566/111488821-e5030c80-8739-11eb-838a-5689a637f0cc.PNG)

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

