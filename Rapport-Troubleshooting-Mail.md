# Situation 1 :

## Symptômes signalés
Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.

## Outils et Résultats
### Démarrer tous les différents serveurs
- resolver, soa, dhcp, mail (dovecot, postfix)

### Vérification de la connectivité du serveur mail
- Machine utilisée : Client-1

- Commande : ping 192.168.0.5

- Output : La connexion a été établie.

- Déduction : La connectivité au serveur mail fonctionne correctement.

### Vérification des processus en cours
- Machine utilisée : mail

- Commande : ps aux

- Output : ![ps-aux](https://github.com/ywsq/Cheat_sheet/assets/147057159/abc5168c-a00b-426f-8f20-f059ad60d73f)

- Déduction : Les services sont en cours.

### Vérification de l'envoi d'un mail via mutt
- Machine utilisée : Client-1

- Commande : su toto

- Output : Changement de user effectué

- Commande : mutt -s "test" tutu@formation.lab

- Output : ![send-mail-failed](https://github.com/ywsq/Cheat_sheet/assets/147057159/671f3062-7a08-4607-9213-a24417f43d46)

- Déduction : Le problème est à l'envoi d'un mail, ce qui serait une erreur dans la configuration du Postfix.

## Explication
Dans la configuration main.cf du serveur mail, il y a une erreur à la ligne suivante:

mynetworks = 182.168.0.0/24 127.0.0.0/8 [::1]/128

L'adresse réseau à partir de laquelle les connexions SMTP sont accceptées est erronée. Il est donc impossible au client qui se situe sur le réseau 192.168.0.0/24 d’établir une connexion avec Postfix du serveur et donc d’envoyer des mails.

## Proposition de Solution
remplacer l'adresse 182.168.0.0/24 par 192.168.0.0/24.
il suffit de relancer le serveur afin de vérifier que la config a bien été mise à jour et vérifier l’envoi d’un nouveau mail.

## Redémarrage des Services
Redémarrage des services sur le serveur mail.

Obtention numéro de processus du service : ps aux

Commande de fin de processus : kill processus

Commande du service postfix : start postfix

Commande du service dovecot : dovecot

## Validation

Utilisation mutt pour envoyer un email depuis toto@formation.lab à tutu@formation.lab.

Machine : Client-1

Commande : mutt -s "validation" tutu@formation.lab

Output : L'envoi est réussi.

## Résultats

Dans le serveur mail, après modification de la ligne de configuration de l'adresse réseau acceptée pour les connexion SMTP, et le redémarrage des services, l'envoi de mail est fonctionnel.

# Situation 2 :

## Symptômes Signalés
Les employés se plaignent de ne pas savoir consulter leurs mails via mutt.

## Outils et Résultats
### Démarrer tous les différents serveurs
- resolver, soa, dhcp, mail (dovecot, postfix)

### Vérification de la connectivité
- Machine utilisée : Client-1

- Commande : ping 192.168.0.5

- Output : ![pingtest-server](https://github.com/ywsq/Cheat_sheet/assets/147057159/e4550393-1c8b-47b1-ab9a-4c5ddd478aa0)

- Déduction : La connectivité au serveur mail fonctionne correctement.

### Vérification de l'envoi d'un mail via mutt
- Machine utilisée : Client-1

- Commande : su toto

- Output : Changement de user effectué

- Commande : mutt -s "validation" tutu@formation.lab

- Output : L'envoi du mail a été effectué.

- Déduction : La configuration d'envoi de mail est fonctionnelle.

### Vérification de la réception
- Machine utilisée : Client-2

- Commande : su tutu

- Output : Changement de user effectué

- Commande : mutt

- Output : Aucun mail n'a été reçu.

- Déduction : L'envoi est confirmé depuis toto mais le mail n'a pas atteint la boite de réception de l'utilisateur tutu.

### Vérification du fichier /var/mail/tutu
- Machine utilisée : mail

- Commande : cd var/mail

- Output : Déplacement dans le fichier.

- Commande : cat tutu

- Output : ![cat-tutu](https://github.com/ywsq/Cheat_sheet/assets/147057159/2e04a839-afad-4740-81a2-6b812bfacc74)

- Déduction : L'envoi est fonctionnel et le mail est stocké dans le fichier var/mail/tutu présent dans le serveur mail.

## Explication
La configuration de l'envoi du mail est correcte mais l'utilisateur tutu ne reçoit pas le mail. 'mutt' utilise 'dovecot' pour établir la réception de mails des utilisateurs. Il faut vérifier le fichier de configuration de 'dovecot' sur le serveur mail.

Dans le fichier dovecot.conf, l’adresse de mail_location est erronée dans la partie du code suivante: 

INBOX=/etc/mail/%u

Le dossier '/var/mail' est le répertoire de réception des utilisateurs et non '/etc/mail'.
## Proposition de Solution :
Remplacer la partie du code INBOX=/etc/mail/%u par INBOX=/var/mail/%u.

## Redémarrage des Services
Redémarrage du processus 'dovecot'.

Commande de fin de processus : kill processus

Commande du service dovecot : dovecot

## Validation

Utilisation mutt pour envoyer un email depuis toto@formation.lab à tutu@formation.lab.

Machine : Client-1

Commande : mutt -s "check reception" tutu@formation.lab

Output : Mail sent.

Machine : Client-2

Commande : mutt

Output : ![check-recepction](https://github.com/ywsq/Cheat_sheet/assets/147057159/3bdb7484-5086-48a7-85dc-6cef5e235ef8)

## Résultats

Dans le serveur mail, après modification de la ligne de configuration INBOX=/etc/mail/%u en INBOX=/var/mail/%u, et le redémarrage des services, la réception de mail est fonctionnelle.