## Connexion au VPN de polytechnique Montréal
La première étape consiste à se connecter au VPN de polytechnique Montréal. Voici un aide mémoire pour se connecter: [aide mémoire](https://share.polymtl.ca/alfresco/service/api/path/content;cm:content/workspace/SpacesStore/Company%20Home/Sites/rentree/documentLibrary/Aide-m%C3%A9moire%20tutoriels%20A2020/Aide-Memoire_VPN.pdf?a=true&guest=true)

## Développement à distance utilisant VScode
VScode permet d'ouvrir des fichiers et coder sur un appareil à distance. 

### Les prérequis:
1. Installer openSSH: [documentation](https://docs.microsoft.com/en-gb/windows-server/administration/openssh/openssh_install_firstuse)
1. Installer VScode pour votre système: [lien](https://code.visualstudio.com/download)
3. Lors de votre première connexion avec VScode, il faut installer le package  "Remote Development" pour pouvoir se connecter à distance.

## Pour se connecter à distance la première fois
1. Vous pouvez vérifier que votre ordinateur peut se connecter à distance en utilisant la commande ssh dans le terminal. Ceci vérifiera que openssh est bien installé sur votre ordinateur.
```
ssh user@hostname 
# Or for Windows when using a domain / AAD account 
ssh user@domain@hostname 
```
ssh user@hostname devrait ressembler a : `paul@132.207.157.57`

2. Dans VScode, sélectionne Remote-SSH: Connect to Host... et utilise le même `user@hostname` que dans la première étape.
3. Une fois connecter vous pouvez-vous déplacer dans les dossiers en utilisant la commande `cd`
4. Un environnement de programmation doit être créé pour faire rouler le code 

## Créer un environnement de programmation avec Anaconda
Importer un fichier anaconda. Vous pouvez maintenant importer les packages nécessaires avec la commande `conda`

## Comment importer des fichiers
Des fichiers peuvent être importés sur l'ordinateur à distance avec la commande `scp` un exemple de commande:

`scp -r path_to_file octtomo@132.207.157.57:~/data`




