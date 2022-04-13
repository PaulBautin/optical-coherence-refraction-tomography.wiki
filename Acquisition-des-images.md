# 1. Allumer le système optique OCT
## 1.1 Allumer l’interrupteur de la boîte d’alimentation électrique située derrière le microscope OCT.
## 1.2 Allumer l’interrupteur de la carte d’acquisition graphique.
## 1.3 Allumer le laser en tournant la clé à on.

# 2. Préparation du dispositif de rotation
## 2.1 Insérer le capillaire dans la pièce en U
## 2.2 Insérer la pièce en U avec le capillaire dans la boîte hermétique et pousser cette pièce dans le fond du mandrin
## 2.3 Tourner le mandrin en tenant bien la pièce en grise afin de bien fixer le capillaire dans le mandrin. Il faut faire attention de ne pas serrer trop fort, le capillaire est fragile.
## 2.4 Mettre le labjack (élévateur à roulettes) sur la plateforme d’imagerie ainsi que le moteur sur l’extrémité droite de la plateforme, en ajoutant une vis afin de bien fixer le moteur.
## 2.5 Ensuite, prendre la boîte hermétique et l’insérer dans le moteur tout en tenant l’autre côté afin de ne pas abimer la fixation entre la boîte hermétique et le moteur. 
## 2.6 Toujours en tenant la boîte avec une main, tourner la roulette du labjack afin de monter celuici à la hauteur de la boîte hermétique, et vérifier avec un niveau (à déposer sur la longueur de la boîte) que la boîte est à niveau. Si non, ajuster avec la hauteur avec la roulette.

# 3. Ajout de l’eau
## 3.1 À l’aide du gallon rempli d’eau distillé, remplir un petit bécher d’eau distillé, puis le verser dans la boîte hermétique tranquillement. Répéter cette opération plusieurs fois jusqu’à une remplissage au ¾ de la boîte. Il faut verser dans les deux sections de la boîte hermétique, soit la section à gauche contenant la boîte en U et la section à droite contenant la fixation entre le mandrin et le moteur.
## 3.2 L’objectif doit être situé à environ 1 mm du capillaire, il faut donc remplir la boîte au ¾, puis positionner le capillaire à cette distance, à l’aide du moteur vertical de la plateforme. 

# 4. Ajustement spatiale avec le LiveView
## 4.1 Redémarrer le Kernel puis démarrer l’acquisition en direct en exécutant d’abord la cellule Initialisation pour acquisition puis B-scan en LiveView sur l’ordinateur relié au microscope OCT.
## 4.2 Grâce aux moteurs contrôlant le plateau situé sous l’objectif du microscope, positionner le système afin de visualiser l’échantillon dans la zone entre 0 et 1 du LiveView.

# 5. Acquisition volumique à plusieurs angles
## 5.1 Dans la cellule d’acquisition volumique, remplacer le nom du fichier par [angle]_degré_aaaamm-jj.
## 5.2 Lancer la cellule d’acquisition volumique et attendre que son exécution soit complétée avant de passer à la suivante.
## 5.3 Déplacer le moteur rotatif de 6 degrés à l’aide de son contrôle manuel.
## 5.4 Répéter les étapes de la section 4 afin de valider que l’échantillon soit toujours correctement positionné.
## 5.5 Répéter les étapes 5.1 à 5.4 jusqu’à l’obtention d’images sur 360°.


Pour la documentation détaillée et les images : [DocumentationOCRT - Acquisition.pdf](https://github.com/PaulBautin/optical-coherence-refraction-tomography/files/8477498/DocumentationOCRT.-.Acquisition.pdf)
