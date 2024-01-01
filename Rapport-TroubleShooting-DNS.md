# SYMPTÔMES

## Symptôme Signalé :

L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau. 

## Outils Utilisés et Résultats :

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

### Explication :

Le poste Client-1 n'obtient pas l’adresse du domaine lorsque celui-ci reçoit une adresse dynamique du serveur
DHCP.

## Proposition de Solution :

Vérification Configuration DHCP :

Utilisation de cat /etc/dhcp/dhcpd.conf pour examiner la configuration DHCP du serveur.

Ajout de la ligne : option domain-name-servers 192.168.0.1;.

## Redémarrage des Services :

Redémarrage des services DHCP sur les serveurs.

Obtention numéro de processus du service : ps aux

Commande de fin de processus : kill processus

Commande du service DHCP : dhcpd -cf /etc/dhcp/dhcpd.conf

Commande pour adresse IP dynamique : dhclient -r ensuite dhclient

## Validation :

Utilisation de ping depuis Client-1 pour vérifier la résolution DNS.

Commande : ping www.google.com

Output : ![pingwebreussi](https://github.com/ywsq/Cheat_sheet/assets/147057159/d1f974db-67d0-4c85-8659-ab443e882981)

## Résultats :
Après l'ajout de la ligne de configuration manquante dans le serveur DHCP et le redémarrage des services, la résolution DNS a été restaurée. Les tests de connectivité ont confirmé que Client-1 peut maintenant accéder à internet.