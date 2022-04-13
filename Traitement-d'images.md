# 1. Importations des images volumiques
## 1.1 Dans la cellule « Importation des images », remplacer le chemin d’accès vers le fichier contenant les images.
# 2. Rotation des images
## 2.1 Exécuter la cellule Rotation des tranches. Cette exécution a pour but de corriger les erreurs d’angle commises lors de l’acquisition des images. Elle permet de corriger l’axe optique de balayage du système OCT, car physiquement, il n’y a pas de marqueurs physiques qui s’assurent d’un balayage perpendiculaire au capillaire.

# 3. Moyennage des tranches
## 3.1 Exécuter la cellule Moyennage des tranches. Cette exécution a pour but de calculer la moyenne d’intensité de 5 images. Ce calcul permet de réduire le bruit présent dans l’image et d’augmenter le signal des billes présentes. Étant donné que le mandrin oscille légèrement lors des rotations et que la stabilité du système n’est pas parfaite, alors la moyenne de 5 tranches permet de corriger l’incertitude dans l’oscillation, et de s’assurer d’augmenter le degré de corrélation entre chacune des tranches de chaque angle.

# 4. Translation et mise à l’échelle des images pour centrer le capillaire et le transformer d’une ellipse vers une forme circulaire.
Dans le fichier nommé selection_manuelle_coords.py :
## 4.1 Exécuter le script, puis les images défileront une après l’autre. Il faut sélectionner les points dans l’ordre suivant : Haut, bas, gauche, droite, puis on ferme la fenêtre à chaque image. Une fois le processus complété, vérifier que la mention saving is done est indiqué dans le terminal. 
## 4.2 De retour dans le script principal (notebook), exécuter la cellule Recalage des images, qui utilisera les coordonnées obtenues précédemment. 

# 5. Conversion des images pour la reconstruction tomographique
La première étape est l’extraction des paramètres d’initialisation pour l’algorithme OCRT. 
## 5.1 Exécuter la cellule Initialisation OCRT, puis sélectionner les coordonnées des parois inférieures du capillaire, soit les deux points blancs très lumineux le plus proche de l’échantillon.
## 5.2 Ensuite, exécuter la prochaine cellule Sauvegarde des données pour OCRT, qui extrait les paramètres d’initialisation de la dernière étape, puis ajoute des paramètres provenant d’anciennes données fournis par les auteurs de l’algorithme. (K. Zhou, 2019) Le tout est sauvegardé dans une variable globale de type .mat.
_Zhou, Kevin & Qian, Ruobing & Degan, Simone & Farsiu, Sina & Izatt, Joseph. (2019). _
_Optical coherence refraction tomography. Nature Photonics. 13. 10.1038/s41566-019-0508-_
_1. _

## 5.3 La variable globale enregistrée doit maintenant être transférée sur un ordinateur de calcul très puissant ayant une grande mémoire vive, car l’algorithme OCRT demande au moins 48G de mémoire vive.
Si elle est transférée sur l’ordinateur de calcul au Prof. Frédéric Lesage, alors voici deux 
exemples pour transférer les données : 
// scp -r /Users/arnaudheroux/Desktop/GBM8970/test/data_cerveau2.mat 
// _octtomo@132.207.157.58:optical-coherence-refraction-tomography/data_
// scp -r /Users/arnaudheroux/Desktop/GBM8970/test/data_billes.mat 
// _octtomo@132.207.157.58:opticalcoherence-refraction-tomography/data_
En utilisant bien sûr le chemin local des images, puis le chemin désiré sur le compte créé sur l’ordinateur à distance.
Le chemin inverse, soit transférer des données de l’ordinateur vers le réseau local, s’effectue semblablement : 
// scp octtomo@132.207.157.58:/home/octtomo/optical-coherence-refraction-tomography/tranche.npy
/Users/arnaudheroux/Desktop/GBM8970/test/
# 6. Reconstruction tomographique OCRT
Une fois les données importées sur un ordinateur de calcul, on peut lancer le code de 
reconstruction tomographique qui se divise en deux, soit un script Jupyter Notebook qui sert à 
appeler différentes fonctions et le script OCRT.py contenant les fonctions. Ce dernier contient 
aussi les paramètres d’initialisation qui peuvent être modifier si jamais. Parmi ceux-ci, on 
ajoute des paramètres beaucoup plus détaillés qui peuvent influencer sur la qualité de la 
reconstruction, que ce soient les indices de réfraction du milieu d’immersion, du capillaire et 
de l’échantillon, tout comme les paramètres d’interpolation et les paramètres physiques des 
acquisitions OCT servant à quantifier spatialement les images.
## 6.1 Exécuter la première cellule en inscrivant le chemin des données.
## 6.2 Exécuter la deuxième cellule afin d’initialiser le processus.
## 6.3 Exécuter la troisième cellule qui permet d’importer les données et de construire le graphique pour l’utilisation de Tensorflow. 
## 6.4 Exécuter la quatrième cellule afin d’activer la boucle d’itération qui effectue une construction de la carte de l’indice de réfraction puis effectue une rétroprojection filtrée, et compare les résultats entre la rétroprojection initiale, puis celle obtenue après la reconstruction basée sur la propagation des rayons sur la carte de l’indice de réfraction, afin de minimiser l’erreur quadratique moyenne. Cette partie est très longue, car le nombre d’itérations peut varier entre 250 et 500. Il est défini par l’utilisateur. Dans notre cas, on choisissait 200 itérations. 
## 6.5 Ensuite, la prochaine cellule permet de sauvegarder les résultats.
## 6.6 La deuxième partie de l’algorithme est l’optimisation de la rétroprojection filtrée, cette foisci en se basant seulement sur le filtrage, donc en bloquant la carte de l’indice de réfraction. Encore une fois, le nombre d’itérations est défini par l’utilisateur et cette partie est encore plus longue. Dans notre cas, on choisissait 100 itérations.
## 6.7 La dernière cellule permet de sauvegarder ces nouveaux résultats.

Pour la documentation détaillée et les images : 
[DocumentationOCRT - Traitement images.pdf](https://github.com/PaulBautin/optical-coherence-refraction-tomography/files/8477547/DocumentationOCRT.-.Traitement.images.pdf)
 