# Besoins Techniques 

L'utilisation des fonctionlitées du mail requiere la mise en place de plusieurs services permetant de faire le lien entre plusieurs clients internes ou externes a l'entreprise. nous avons donc besoin d'un serveur SMTP ainsi, d'un service POP3/IMAP ainsi que d'un DNS. 

Chaque employé disposera de sa propre adresse au format nom.prénom@woodytoys.be à laquelle ils auront acces grace a un logiciel client mail (MUA)

L'entreprise posede aussi deux adresses génériques : contact@woodytoys.be et b2b@woodytoys.be

# Identification et comparaisons des solutions possibles 
## Listing et Description des solutions possibles
### 1) POP3/IMAP : 
* POP3 : Permet de gerer les mails localement, donc directement sur la machine cliente
* iMAP : Permet de gerer les mails directement sur le serveur et donc d'y avoir acces depuis plusieurs clients

### protocol : 

Nous avons ici décidé de comparer les deux solutions IMAP et POP3 les plus utilisés : Dovecot et Courier Mail Server

* Dovecot : Serveur open source très reputé pour son service IMAP, utilisé sur la majorité des serveurs mail dans le monde, il porpose deja bon nombre de systemes de securité assez simple a mettre en place. Il est aussi peu gourment en resources et est assez bien documenté sur le web.

* Courier Mail Server : serveur réputé pour sa simplicité, la dcumentation est néanmoins moins accessible que celle de Dovecot et il est moins utilisé car moins complet notament au niveau de la sécurité.

### 2) SMTP : 
De nombreuses solutions sont diposnibles poour les serveures SMTP mais nous allons nous concentrer sur celles qui reviennent le plus souvent :  Exim, Sendmail, Qmail et Postfix.

* Exim : Le service SMTP le plus populaire actuelemnt, il est très aprécie pour sa sécurité, fiabilité et sa compatibilite avec le language Perle. Il est moyenement simple a mettre en place.

* Sendmail : service un peu obselete, pour les standards d'ajourd'hui, il est lent et plutot complexe a mettre en place.

* Qmail : service simple d'utilisation, il n'est cependant plus mis a jour depuis un certain temps ce qui peut poser certain problèmes de sécurité.

* Postfix : le second service SMTP le plus utilisé apres Exim, il presnet par defaut sur plusieurs systemes d'exploitation, il est régulieremnt mis a jour et bien documenté, sa mise en place est assez simple et il est aussi réputé pour sa sécuité. 

# Choix et justification de la solution

### POP3/IMAP : 

Nous avons beson d'acceder aux mails depuis l'interieur et l'exterieur de l'entreprive, c'est pourquoi nous alons utiliserle protocol IMAP car ce n'est pas possible avec POP3. nous avons choisit Devecot car il est gratuit, propose un package tres complet et est tres bien documenté et ainsi relativement facile a mettre en place. 

### SMTP : 

Notre choix s'est porté sur Postfix car il est deja intégré a Dovecot et sa popularité le rend plus fiable 

### Le Client : 
Nous allons utiliser le MUA integré a Postfix : PostfixAdmin pour plus de facilité de configuration 

# config 

* Installer docker sur un des VPS
* Installer Dovecot dans un container
* Installer le client sur les machines clientes
* Configurer Dovecot
* Configurer le client












