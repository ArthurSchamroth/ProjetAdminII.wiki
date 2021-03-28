# Service interne
* Les services internes doivent comprendre différents services pour ce projet.
  * Une base de donnée
  * Un SOA interne
  * Un résolveur interne
  * Un service web

* Les différentes possibilités :
  1) Pour le DNS
Pour le service DNS, nous auront besoin d’un résolveur et un SOA interne. Bind9 comprend de base Ubuntu. 
  2) Pour le serveur Web
Les possibilités les plus connues concernant les serveurs Web sont Nginx, Apache et IIS
      * Nginx : Comme Apache, Nginx est un service d’hébergement web. C’est un serveur web open source et il est le plus utiliser après Apache. Nginx dépasse petit à petit Apache sur certains points.
      * Apache : Apache est un serveur web open source utiliser dans différents systèmes d’exploitations comme Unix et Windows. Les serveurs sous Apache sont souvent utiliser avec des bases de données MySQL.
      * IIS : Il est compris dans Windows directement et est développé par Microsoft. C’est le troisième service web le plus utilisé après Apache et Nginx. Le défaut d’IIS est qu’il est réservé à une utilisation sous Windows.
  3)	Pour la base de données
      * Nous utiliserions une base de données MySQL.

# Justifications
  1) DNS
      * Pour le DNS, Bind permet de configurer un résolveur et un SOA. Nous devrons donc mettre en place moins de services différents. La même technologie serait utiliser en interne et en externe ce qui facilite la gestion et la configuration.
  2) Serveur Web
      * Le serveur web Apache est le un dès plus fiable et les problèmes peuvent être rapidement réglé du à sa grande utilisation.
