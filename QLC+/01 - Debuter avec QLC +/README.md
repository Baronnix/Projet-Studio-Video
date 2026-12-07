# Tutoriel : Débuter avec QLC+ – Contrôler son premier projecteur DMX

## 1. Objectif du tutoriel

Dans ce premier tutoriel consacré à QLC+, nous allons apprendre à contrôler un projecteur Wash DMX à partir d'un ordinateur.

L'objectif est de découvrir les fonctionnalités essentielles du logiciel et de réaliser un premier petit système de contrôle lumière.

À la fin de ce tutoriel, nous saurons :

- Connecter un projecteur DMX à un ordinateur.
- Configurer une interface USB-DMX dans QLC+.
- Ajouter et configurer un projecteur dans le logiciel.
- Contrôler manuellement les différents canaux DMX.
- Créer deux scènes lumineuses différentes.
- Créer une console virtuelle avec deux boutons.
- Passer d'une scène à l'autre facilement.

### 📺 Vidéo

Lien Youtube: [https://www.youtube.com/watch?v=fwzp5xZ_b5I](https://www.youtube.com/watch?v=fwzp5xZ_b5I)

### Matériel nécessaire

- Un ordinateur sous Windows, Linux ou macOS (dans ce tutoriel nous utiliserons Windows).
- Le logiciel QLC+.
- Un projecteur Wash DMX (environ 80 €).

![wash_dmx](images/wash_dmx.jpg)

- Un adaptateur USB-DMX compatible avec QLC+.

![usb_dmx](images/usb_dmx.jpg)

- Un câble DMX adapté au projecteur.

![cable_dmx](images/cable_dmx.jpg)

## 2. Comprendre rapidement le fonctionnement du DMX

Avant de commencer, quelques notions sont nécessaires.

Le DMX512 est un protocole permettant de contrôler des équipements d'éclairage.

Chaque projecteur possède une adresse DMX de départ et utilise un certain nombre de canaux.

Par exemple, un projecteur utilisant 8 canaux DMX peut avoir cette configuration :

| Canal | Fonction |
|---|---|
| 1 | Dimmer général |
| 2 | Rouge |
| 3 | Vert |
| 4 | Bleu |
| 5 | Blanc |
| 6 | Stroboscope |
| 7 | Mode automatique |
| 8 | Vitesse |

Attention : cette répartition est uniquement illustrative. Il faudra utiliser la notice de notre projecteur pour connaître les véritables fonctions de ses canaux.

Chaque canal peut recevoir une valeur comprise entre 0 et 255.

Le logiciel QLC+ va envoyer ces valeurs à travers notre interface USB-DMX.

## 3. Installer QLC+

### Étape 1 : Télécharger le logiciel

1. Ouvrir le site officiel : https://www.qlcplus.org/
2. Accéder à la rubrique Download.
3. Télécharger la version correspondant à son système d'exploitation.
4. Installer le logiciel.
5. Lancer QLC+.

### Étape 2 : Découvrir l'interface

Au premier démarrage, nous retrouvons plusieurs espaces de travail :

- **Fixtures** : gestion des projecteurs et équipements DMX.
- **Functions** : création des scènes, chasers et autres fonctions.
- **Show Manager** : organisation des éléments du spectacle.
- **Virtual Console** : création d'une interface de commande personnalisée.
- **Simple Desk** : contrôle manuel des canaux DMX.

Pour ce premier tutoriel, nous allons principalement utiliser Fixtures, Functions et Virtual Console.

## 4. Brancher et configurer le matériel

### Étape 1 : Connecter le projecteur

1. Éteindre le projecteur.
2. Relier la sortie DMX de l'adaptateur USB-DMX à l'entrée DMX du projecteur.
3. Brancher l'adaptateur USB sur l'ordinateur.
4. Allumer le projecteur.

Respecter le sens du signal : l'adaptateur est relié à l'entrée DMX du projecteur.

### Étape 2 : Configurer l'adresse DMX

À l'aide des boutons du projecteur :

1. Accéder à son menu de configuration.
2. Sélectionner le menu DMX Address.
3. Configurer l'adresse de départ sur 001.
4. Valider le réglage.

Nous utiliserons ici l'adresse 001 pour simplifier les explications.

### Étape 3 : Configurer l'interface dans QLC+

1. Ouvrir l'onglet Inputs/Outputs.
2. Sélectionner l'univers DMX 1.
3. Rechercher l'adaptateur USB-DMX dans les interfaces disponibles.
4. Sélectionner le plugin correspondant à l'interface.
5. Activer la sortie Output.
6. Vérifier que l'interface est correctement initialisée.

Le nom du plugin dépend du modèle d'adaptateur utilisé.

Si l'adaptateur n'apparaît pas, vérifier son pilote, sa reconnaissance par le système et sa compatibilité avec QLC+.

## 5. Ajouter le projecteur dans QLC+

Nous allons maintenant déclarer notre projecteur dans le logiciel.

### Étape 1 : Ouvrir l'onglet Fixtures

1. Accéder à l'onglet Fixtures.
2. Cliquer sur le bouton d'ajout d'un projecteur.
3. Rechercher le fabricant et le modèle dans la bibliothèque QLC+.

### Étape 2 : Choisir le mode DMX

Certains projecteurs proposent plusieurs modes DMX :

- Mode 3 canaux.
- Mode 7 canaux.
- Mode 8 canaux.
- Mode 12 canaux, etc.

Choisir exactement le mode configuré dans le menu du projecteur.

Si le modèle n'existe pas dans la bibliothèque :

- Rechercher un profil compatible.
- Ou créer un nouveau profil à partir de la notice DMX du projecteur.

### Étape 3 : Configurer le projecteur

1. Sélectionner le projecteur.
2. Choisir l'univers DMX 1.
3. Définir l'adresse de départ sur 001.
4. Valider l'ajout.

QLC+ connaît maintenant la correspondance entre les fonctions du projecteur et les canaux DMX.

## 6. Tester le contrôle manuel du projecteur

Avant de créer nos scènes, nous allons vérifier que tout fonctionne.

### Étape 1 : Ouvrir le Simple Desk

Accéder à l'onglet Simple Desk.

Cet espace permet de contrôler directement les valeurs des canaux DMX.

### Étape 2 : Tester les canaux

1. Sélectionner l'univers DMX 1.
2. Augmenter progressivement la valeur du dimmer.
3. Tester les fonctions de couleur.
4. Tester les autres fonctions disponibles.

Si le projecteur utilise des canaux RGB :

- Rouge : 255.
- Vert : 0.
- Bleu : 0.

Nous devrions obtenir une lumière rouge.

Pour obtenir du bleu :

- Rouge : 0.
- Vert : 0.
- Bleu : 255.

Si les résultats ne correspondent pas aux couleurs attendues, vérifier le profil DMX et le mode de fonctionnement du projecteur.

### Étape 3 : Vérifier les autres fonctions

Tester également :

- Le dimmer général.
- Le blanc, si disponible.
- Le stroboscope.
- Les éventuels modes automatiques.

Attention à ne pas activer involontairement un mode automatique ou un stroboscope pendant les tests.

## 7. Créer notre première scène lumineuse

Nous allons maintenant enregistrer une première ambiance.

Notre première scène sera une ambiance bleue.

### Étape 1 : Ouvrir l'onglet Functions

1. Accéder à l'onglet Functions.
2. Cliquer sur Add.
3. Sélectionner Scene.
4. Donner un nom à notre scène : `Scene Bleue`.

### Étape 2 : Configurer la scène

Dans les paramètres de la scène :

1. Ajouter notre projecteur.
2. Sélectionner les canaux à contrôler.
3. Définir les valeurs souhaitées.

Configuration indicative :

| Fonction | Valeur |
|---|---:|
| Dimmer | 180 |
| Rouge | 0 |
| Vert | 0 |
| Bleu | 255 |
| Blanc | 0 |

Adapter les valeurs en fonction des canaux réellement disponibles sur notre projecteur.

### Étape 3 : Enregistrer et tester

1. Valider la configuration.
2. Lancer la scène.
3. Vérifier que le projecteur affiche bien une lumière bleue.

Notre première scène est créée !

## 8. Créer notre deuxième scène lumineuse

Nous allons maintenant créer une deuxième ambiance : une lumière rouge.

### Étape 1 : Ajouter une nouvelle scène

1. Dans l'onglet Functions, cliquer sur Add.
2. Sélectionner Scene.
3. Donner le nom `Scene Rouge`.

### Étape 2 : Configurer les valeurs

Configuration indicative :

| Fonction | Valeur |
|---|---:|
| Dimmer | 255 |
| Rouge | 255 |
| Vert | 0 |
| Bleu | 0 |
| Blanc | 0 |

### Étape 3 : Enregistrer et tester

1. Valider la configuration.
2. Lancer la scène.
3. Vérifier que le projecteur affiche une lumière rouge.

Nous avons maintenant deux scènes indépendantes.

## 9. Créer notre console virtuelle

Nous allons maintenant créer une interface simple pour piloter nos deux scènes.

### Étape 1 : Ouvrir la Virtual Console

1. Accéder à l'onglet Virtual Console.
2. Activer le mode édition si nécessaire.
3. Ajouter un cadre (Frame).
4. Nommer ce cadre `Mes scènes`.

### Étape 2 : Ajouter un bouton pour la scène bleue

1. Ajouter un bouton dans la console.
2. Modifier ses propriétés.
3. Lui donner le nom `BLEU`.
4. Sélectionner la fonction `Scene Bleue`.
5. Choisir un fonctionnement de type bouton interrupteur (Toggle).
6. Personnaliser sa couleur si cette option est disponible.

### Étape 3 : Ajouter un bouton pour la scène rouge

Répéter les mêmes opérations :

1. Ajouter un deuxième bouton.
2. Lui donner le nom `ROUGE`.
3. Associer la fonction `Scene Rouge`.
4. Choisir le fonctionnement Toggle.
5. Personnaliser sa couleur.

### Étape 4 : Empêcher les scènes de fonctionner simultanément

Pour ce premier exercice, nous voulons qu'une seule scène soit active à la fois.

Pour cela, nous allons utiliser une Solo Frame.

1. Configurer le cadre contenant les deux boutons comme une Solo Frame.
2. Vérifier que les deux boutons déclenchent bien leurs scènes respectives.
3. Quitter le mode édition.

La Solo Frame permet de gérer les fonctions de manière exclusive : lorsqu'une scène est activée, la précédente est arrêtée.

## 10. Tester notre installation

Nous allons maintenant vérifier le fonctionnement complet.

### Test 1 : Activer la scène bleue

1. Cliquer sur le bouton BLEU.
2. Vérifier que le projecteur s'allume en bleu.

### Test 2 : Passer à la scène rouge

1. Cliquer sur le bouton ROUGE.
2. Vérifier que le projecteur passe au rouge.
3. Vérifier que la scène bleue ne continue pas à s'exécuter.

### Test 3 : Revenir à la scène bleue

1. Cliquer à nouveau sur BLEU.
2. Vérifier le retour à l'ambiance bleue.

Nous disposons maintenant d'une première console lumineuse fonctionnelle !

## 11. Sauvegarder notre projet

Avant de terminer :

1. Ouvrir le menu File.
2. Sélectionner Save As.
3. Donner un nom au projet, par exemple `Premier_Projet_QLC`.
4. Enregistrer le fichier au format QLC+.

Le projet pourra ensuite être rouvert pour ajouter de nouveaux projecteurs, des scènes et des commandes.

## 12. Conclusion et perspectives

Nous avons découvert les bases de QLC+ et réalisé notre premier système de contrôle lumière.

Nous savons maintenant :

- Configurer une interface USB-DMX.
- Ajouter un projecteur.
- Contrôler ses canaux DMX.
- Créer des scènes lumineuses.
- Construire une console virtuelle.
- Passer d'une ambiance à une autre.

Ce n'est que le début !

Dans les prochains tutoriels, nous pourrons aller plus loin :

- Créer des transitions progressives entre les scènes.
- Ajouter plusieurs projecteurs.
- Créer des animations lumineuses avec les Chasers.
- Contrôler QLC+ avec un contrôleur MIDI.
- Piloter QLC+ depuis un Stream Deck DIY.
- Intégrer le contrôle lumière dans OBS Studio et Home Assistant.

**L'objectif final : construire progressivement une véritable régie lumière personnalisée et accessible, avec du matériel abordable et des logiciels gratuits.**