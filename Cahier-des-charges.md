# Cahier des charges : 


## 1. Réception de SMS
* Analyse des SMS reçus par un Raspberry Pi connecté à un module GSM.
* Identification de l'émetteur
* Action en fonction du contenu du message Valide ou Non f(Numéro)
* Allumage ou extinction du chauffage / ordinateur / etc représenté par une LED
* Extinction du module après demande de la confirmation de l’extinction du module

## 2. Envoi de SMS
* Envoi de confirmation/demande de validation
* Transmission état actuel du système
* SMS si problème/erreur du système
* Renvoi d’erreur si numéro de téléphone non autorisé à faire une action

## 3. Actions du contrôleur (Raspberry Pi)
* Communication par liaison série avec le module GSM. 


## 4. Fonctionnalité additionnelles  : 
* Configuration en réseau (connexion par navigateur en réseau local) :
    •Gestion de la configuration par le Raspberry Pi en wi-fi (serveur Apache local)
    •Modification de la liste de numéros autorisés à agir sur le système
    •Actions activées / désactivées
    •Paramétrage Carte SIM du serveur
    •Reset module si problème avec les SMS (en cas de problème)
    •Accès aux log complets du système
