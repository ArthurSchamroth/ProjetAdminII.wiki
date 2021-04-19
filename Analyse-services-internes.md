# Service interne
* Les services internes doivent comprendre différents services pour ce projet.
  * Une base de donnée
  * Un SOA interne
  * Un résolveur interne
  * Un service web

* Les différentes possibilités :
  1) Pour le DNS
Pour le service DNS, nous auront besoin d’un résolveur et un SOA interne.
  2) Pour le serveur Web
Les possibilités les plus connues concernant les serveurs Web sont Nginx, Apache et IIS
      * Nginx : Comme Apache, Nginx est un service d’hébergement web. C’est un serveur web open source et il est le plus utiliser après Apache. Nginx dépasse petit à petit Apache sur certains points.
      * Apache : Apache est un serveur web open source utiliser dans différents systèmes d’exploitations comme Unix et Windows. Les serveurs sous Apache sont souvent utiliser avec des bases de données MySQL.
      * IIS : Il est compris dans Windows directement et est développé par Microsoft. C’est le troisième service web le plus utilisé après Apache et Nginx. Le défaut d’IIS est qu’il est réservé à une utilisation sous Windows.
  3)	Pour la base de données
      * Nous utiliserions une base de données MySQL.

## Listing et Description
* MaraDNS : Il s'agit d'un serveur DNS présent, dans sa dernière version stable, sur les dépôts officiels de Debian. Il s'agit également d'un serveur autoritaire et non d'un serveur récursif, ce qui signifie qu'il s'agira du dernier de tous les serveurs DNS interrogés à donner l'IP finale recherchée par tout le processus.
* PowerDNS : Il s'agit d'un serveur libre de nom de domaine (Licence GNU GPL). Il permet la gestion des noms de domaines directement depuis une base de données PostgresSQL ou MySQL.
* OpenDNS : Il s'agit d'un service gratuit de redirection DNS. Il se consulte via deux serveurs DNS récursif accessibles sous certaines IP anycasts.
* BIND : Il s'agit d'un serveur DNS agissant sur deux points importants, il s'agit d'un résolveur récursif dans son réseau et il agit également comme serveur de noms avec autorités dans les différents domaines de ce même réseau.

## Choix, descriptif et justification de la solution
Pour la mise en place de ce service, nous avons décidé de travailler avec le serveur DNS BIND car il s'agit du serveur DNS le plus utilisé, en effet, celui-ci est utilisé dans 79% des cas sur internet.<br>
Il s'agit également d'un serveur avec nous avons déjà eu l'occasion de travailler et que nous commençons à connaitre.<br>  
Nous pensons que son utilisation nous permettra de réaliser l'ensemble de ce service mais également dans les autres dans lesquels il sera également impliqué. En effet, nous devrons également travailler avec Docker et l'utilisation des deux services semblent totalement compatibles.
De par sa popularité, nous avons constaté qu'une multitude de documentations existait quant à son utilisation, cela nous aidera par la suite lors de son implémentation.<br>

## Comparaison différentes solutions

|   Noms DNS   |   Résolveur Récursif |   Serveur Autoritaire | Popularité |
|------------- | -------------------- | --------------------- | ---------- |
| MaraDNS      | Non                  | Oui                   |            |
| PowerDNS     | Non                  | Non                   |            |
| OpenDNS      | Oui                  | Non                   |            |
| BIND         | Oui                  | Oui                   |Très répandu|

# Justifications
  1) DNS
      * Pour le DNS, Bind permet de configurer un résolveur et un SOA. Nous devrons donc mettre en place moins de services différents. La même technologie serait utiliser en interne et en externe ce qui facilite la gestion et la configuration.
  2) Serveur Web
      * Le serveur web Apache est le un dès plus fiable et les problèmes peuvent être rapidement réglé du à sa grande utilisation.
