nom: WASIQ
prénom: YASSA
classe: 2TL-1
date: 02/01/2024

# SITUATION 1

## Symptôme Signalé

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. 

## Outils Utilisés et Résultats

### Vérification de configuration IP

- Machine utilisée : Client-1

- Commande : ifconfig

- Output : ![Capture_decran_de_2024-01-01_09-27-57](https://github.com/ywsq/Cheat_sheet/assets/147057159/56a9fb10-c844-440c-8f76-134ed116e2da)

- Déduction : Le poste Client-1 ne possède pas d'adresse IP.

### Vérification du fonctionnement du serveur DHCP

- Machine utilisée : Client-1

- Commande : dhclient -r

- Output : Killed old client process

- Commande : dhclient

- Output : Aucun output

- Commande : ifconfig

- Output : ![dhclient](https://github.com/ywsq/Cheat_sheet/assets/147057159/db81df0d-8333-4275-abd8-6acf526fcbfc)

- Déduction : Une adresse IP dynamique a été attribuée au poste Client-1.

### Vérification de la connexion au serveur distant

- Machine utilisée : Client-1

- Commande : ping 8.8.8.8

- Output : ![pingserveurdistant](https://github.com/ywsq/Cheat_sheet/assets/147057159/59127503-08f9-442d-906e-76f2573a875e)

- Déduction : Le poste Client-1 peut accéder à internet.

### Vérification de la connectivité au nom de domaine

- Machine utilisée : Client-1

- Commande : ping www.google.com

- Output : ![pingwebfailed](https://github.com/ywsq/Cheat_sheet/assets/147057159/06849771-e575-41f0-8937-837142d477ef)

- Déduction : La connectivité Internet depuis Client-1 ne fonctionne pas. Il n'y a pas de serveur DNS configuré.

### Explication

Le poste Client-1 n'obtient pas l’adresse du domaine lorsque celui-ci reçoit une adresse dynamique du serveur
DHCP.

## Proposition de Solution

Vérification Configuration DHCP :

Utilisation de cat /etc/dhcp/dhcpd.conf pour examiner la configuration DHCP du serveur.

Ajout de la ligne : option domain-name-servers 192.168.0.1;.

## Redémarrage des Services

Redémarrage des services DHCP sur les serveurs.

Obtention numéro de processus du service : ps aux

Commande de fin de processus : kill processus

Commande du service DHCP : dhcpd -cf /etc/dhcp/dhcpd.conf

Commande pour adresse IP dynamique : dhclient -r ensuite dhclient

## Validation

Utilisation de ping depuis Client-1 pour vérifier la résolution DNS.

Commande : ping www.google.com

Output : ![pingwebreussi](https://github.com/ywsq/Cheat_sheet/assets/147057159/d1f974db-67d0-4c85-8659-ab443e882981)

## Résultats
Après l'ajout de la ligne de configuration manquante dans le serveur DHCP et le redémarrage des services, la résolution DNS a été restaurée. Les tests de connectivité ont confirmé que Client-1 peut maintenant accéder à internet.



# SITUATION 2

## Symptôme signalé

L'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

## Outils Utilisés et Résultats

### Vérification de la connectivité locale

- Machine utilisée : Client-1

- Commande : ping 192.168.0.2

- Output : ![2pinglocalipadresse](https://github.com/ywsq/Cheat_sheet/assets/147057159/93975e4d-13cf-456e-bc49-138aa4c47a47)

- Déduction : La communication locale du réseau est fonctionnelle.

### Vérification de la connectivité au site intranet

- Machine utilisée : Client-1

- Commande : ping www.formation.lab

- Output : ![2pingnomdomainefailed](https://github.com/ywsq/Cheat_sheet/assets/147057159/9463274d-5e06-470d-9056-4a6229021715)

- Déduction : L'accès au site intranet n'est pas fonctionnelle.

### Explication : 

L'accès à Google fonctionne, le resolver semble fonctionner correctement. Le problème identifié est l'absence de configuration pour la zone formation.lab dans le fichier named.conf du resolver. Il est impératif de créer une zone dédiée à formation.lab. Dans cette zone, un forward avec l'adresse du SOA (192.168.0.2) est requis.

### Proposition de solution

Vérification du fichier /etc/bind/named.conf : 

Utilisation de cat etc/bind/named.conf

Ajout de la zone de formation.lab : ![namedconfresolver](https://github.com/ywsq/Cheat_sheet/assets/147057159/b25eeb63-6686-4923-9021-31129a14264a)

## Validation

Utilisation de ping depuis Client-1 pour vérifier la configuration du fichier named.conf

Commande : ping www.formation.lab

Output : ![2pingwwwformationlab](https://github.com/ywsq/Cheat_sheet/assets/147057159/68a6c764-a08d-49ed-bca7-c9bd30edc301)
![2pingsoaformationlab](https://github.com/ywsq/Cheat_sheet/assets/147057159/0681a042-954c-46ce-8937-bc79d4f99639)

## Résultats

Après l'ajout de la ligne de configuration manquante dans le resolver, les tests de connectivité ont confirmé que Client-1 peut maintenant accéder au site intranet de l'entreprise.

# SITUATION 3

## Symptôme signalé

Comme pour la situation 2, l'employé occupant le poste "Client-1" a bien accès à Internet, mais ne peut plus travailler sur le site intranet de l'entreprise.

## Outils Utilisés et Résultats

### Vérification de la connectivité au site intranet

Machine utilisée : Client-1

Commande : ping www.formation.lab

Output : ping: www.formation.lab: Temporary failure in name resolution

Déduction : Il n'y a pas accès au site intranet

### Vérification de la capture Wireshark

Machine utilisée : Client-1

Capture : ![wiresharkquery](https://github.com/ywsq/Cheat_sheet/assets/147057159/790ec48c-1d80-4d3e-985e-df62e069eb64)

Déduction : Une requête DNS pour le nom de domaine "www.formation.lab.formation.lab" est effectuée, cherchant à obtenir l'adresse IP associée à ce nom. La présence répétée de "formation.lab" dans le nom indique un problème dans la configuration du nom de domaine.

### Vérification des logs du serveur DNS

Machine utilisée : resolver

Commande : cd var/log/named

Output : www.formation.lab.formation.lab

Déduction : Il y a un problème dans la configuration SOA, la requête DNS pointe vers www.formation.lab.formation.lab.

### Vérification des fichiers dans le SOA

Machine utilisée : soa

Commande : cat etc/bind/formation.lab

Output : 
$ORIGIN    formation.lab.
$TTL 1d

@    IN    SOA    soa.formation.lab    vvds.ephec.be. (
        2001062501 ; serial
        21600      ; refresh after 6 hours
        3600       ; retry after 1 hour
        604800     ; expire after 1 week
        86400 )    ; minimum TTL of 1 day
;

@    IN    NS    soa.formation.lab
@    IN    MX    10    mail

soa        IN    A    192.168.0.2
resolver    IN    A    192.168.0.1
dhcpd        IN    A    192.168.0.3
www        IN    A    192.168.0.4
mail        IN    A    192.168.0.5

Déduction : La configuration du fichier n'est pas correcte.

### Explication : 

le NS pointe vers "soa.formation.lab" qui se réfère à lui-même. En supprimant "formation.lab" de la ligne NS, le serveur NS pour la zone par défaut est simplement "soa". Ce qui permet au serveur DNS de fonctionner correctement et de répondre aux requêtes pour la zone "formation.lab".

### Proposition de Solution

Modification du fichier /etc/bind/formation.lab : 

Utilisation de nano etc/bind/formation.lab

Suppression de "formation.lab" de la ligne NS :  @    IN    NS    soa

## Validation

Utilisation de ping depuis Client-1 pour vérifier l'accès au site intranet

Commande : ping soa.formation.lab

Output : ![3pinglocal](https://github.com/ywsq/Cheat_sheet/assets/147057159/400fb2b2-8ff6-402b-855c-66f08a1303b2)

## Résultats

Après la suppression de la ligne NS dans le soa, les tests de connectivité ont confirmé que Client-1 peut maintenant accéder au site intranet de l'entreprise.