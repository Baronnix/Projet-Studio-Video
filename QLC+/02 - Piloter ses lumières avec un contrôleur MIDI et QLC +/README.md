# 🎛️ QLC+ : Piloter ses lumières avec un contrôleur MIDI (Akai & DIY Arduino / ESP32)

## 🎯 Objectif du tutoriel

Dans ce tutoriel, nous allons apprendre à utiliser un contrôleur MIDI physique pour piloter QLC+ et déclencher facilement des scènes lumineuses sans avoir besoin de passer par la console virtuelle à la souris.

Nous allons reprendre notre installation précédente basée sur un projecteur Wash et deux scènes lumineuses :
- 🔴 Une scène rouge.
- 🔵 Une scène bleue.

L'objectif sera d'associer les boutons physiques du contrôleur MIDI aux fonctions de QLC+ pour pouvoir déclencher nos scènes directement depuis le matériel.

Nous verrons deux solutions :

1. **Un contrôleur MIDI commercial : l'Akai APC Mini MK2**
2. **Un contrôleur MIDI DIY :** un contrôleur personnalisé réalisé avec Arduino et/ou ESP32

À la fin du tutoriel, nous serons capables de :
- Connecter un contrôleur MIDI à l'ordinateur.
- Le reconnaître et le configurer dans QLC+.
- Associer les commandes MIDI aux fonctions de la console virtuelle.
- Déclencher les scènes rouge et bleue avec des boutons physiques.
- Réutiliser cette configuration pour piloter d'autres projecteurs et scènes.

# 📺 Vidéo

Lien Youtube: [https://www.youtube.com/watch?v=QwsOJeQ52QE](https://www.youtube.com/watch?v=QwsOJeQ52QE)

## 🧰 Matériel et prérequis

### Matériel nécessaire

- Un ordinateur sous Windows, Linux ou macOS.
- Le logiciel [QLC+](https://www.qlcplus.org/).
- Un projecteur Wash DMX.
- Une interface USB-DMX compatible avec QLC+.
- Un contrôleur MIDI Akai APC Mini MK2.

![akai_apc_mini_mk2.jpg](images/akai_apc_mini_mk2.jpg)

- Un contrôleur MIDI DIY basé sur Arduino ou ESP32 (pour la deuxième partie).

### Prérequis logiciels et connaissances

- Avoir installé et configuré QLC+.
- Savoir connecter un projecteur DMX et configurer son profil.
- Avoir créé les deux scènes lumineuses rouge et bleue dans QLC+.
- Connaître les bases du fonctionnement MIDI : Note On, Note Off et Control Change (CC).

Ce tutoriel repart du fichier QLC+ final du tutoriel [01 - Debuter avec QLC +](https://github.com/Baronnix/Projet-Studio-Video/tree/main/QLC%2B/01%20-%20Debuter%20avec%20QLC%20%2B)

## 🧠 1. Comprendre le fonctionnement d'un contrôleur MIDI

Avant de configurer QLC+, il est important de comprendre comment communiquent les contrôleurs MIDI.

Un contrôleur MIDI ne transmet pas directement une commande DMX au projecteur. Il envoie des messages MIDI à l'ordinateur, que QLC+ interprète ensuite pour déclencher les fonctions souhaitées.

Le fonctionnement est donc le suivant :

```text
Contrôleur MIDI
      |
      | Messages MIDI
      v
    QLC+
      |
      | Déclenchement d'une fonction
      v
Console virtuelle
      |
      | Commandes DMX
      v
Projecteur Wash
```

### Les principaux messages MIDI

Nous allons principalement rencontrer deux types de messages :

**Note On / Note Off**

Ces messages correspondent généralement à l'appui et au relâchement d'une touche ou d'un bouton.

- Note On : bouton activé.
- Note Off : bouton relâché.

**Control Change (CC)**

Ce message permet de transmettre une valeur comprise entre 0 et 127.

Il est notamment utilisé pour :
- Les potentiomètres.
- Les faders.
- Les encodeurs.
- Certains boutons configurables.

Pour notre utilisation, nous allons privilégier les boutons MIDI afin de déclencher directement nos scènes lumineuses.

## 🎹 2. Configuration du contrôleur Akai APC Mini MK2

Dans cette première partie, nous allons utiliser un contrôleur MIDI commercial : l'Akai APC Mini MK2.

Il possède plusieurs pads, boutons et potentiomètres qui peuvent être utilisés pour piloter QLC+.

### 2.1 Connexion du contrôleur

1. Connecter l'Akai APC Mini MK2 à l'ordinateur en USB.
2. Attendre que le système détecte le périphérique MIDI.
3. Lancer QLC+.
4. Ouvrir les paramètres d'entrée/sortie MIDI.
5. Vérifier que le périphérique Akai est disponible.

### 2.2 Activer le contrôleur MIDI dans QLC+

Dans QLC+, nous allons sélectionner le contrôleur MIDI comme périphérique d'entrée.

Il faut :
1. Ouvrir les paramètres d'entrée/sortie.
2. Identifier le périphérique MIDI correspondant à l'Akai.
3. L'activer en entrée.
4. Vérifier que QLC+ reçoit correctement les messages MIDI.

Attention : le nom exact des menus peut varier selon la version de QLC+ et le système d'exploitation.

### 2.3 Identifier les boutons MIDI

Chaque pad ou bouton du contrôleur envoie un message MIDI particulier.

Nous devons identifier :
- Le canal MIDI utilisé.
- Le numéro de note ou de Control Change.
- Le type de message envoyé.
- La valeur transmise lors de l'appui et du relâchement.

Nous pourrons ainsi déterminer précisément quel bouton physique correspond à quelle commande dans QLC+.

### 2.4 Associer les boutons aux fonctions de QLC+

Nous allons maintenant réaliser les associations dans QLC+.

Par exemple :

| Bouton Akai | Fonction QLC+ |
|---|---|
| Pad 1 | Activer la scène rouge |
| Pad 2 | Activer la scène bleue |
| Pad 3 | Arrêter la scène active |
| Pad 4 | Fonction supplémentaire |

L'objectif est de pouvoir déclencher les scènes depuis le contrôleur physique, exactement comme si nous cliquions sur les boutons correspondants dans la console virtuelle.

Nous vérifierons également le comportement des boutons lors de l'appui et du relâchement afin d'éviter les déclenchements multiples ou les arrêts involontaires.

### 2.5 Contrôler un Dimmer avec un fader MIDI

Nous allons maintenant utiliser un fader ou un potentiomètre de l'Akai APC Mini MK2 pour contrôler directement l'intensité lumineuse du projecteur Wash.

L'objectif est de pouvoir faire varier progressivement la luminosité du projecteur, de 0 à 100 %, simplement en déplaçant le fader.

**Configuration dans QLC+ :**

1. Ajouter une fonction Dimmer dans QLC+.
2. Associer cette fonction au canal DMX correspondant à l'intensité lumineuse du projecteur.
3. Ouvrir la configuration de la console virtuelle.
4. Ajouter un contrôle de type fader.
5. Associer le fader virtuel au contrôle MIDI correspondant au potentiomètre ou fader de l'Akai.
6. Vérifier que la valeur MIDI reçue permet de faire varier le Dimmer de 0 à 100 %.

**Correspondance MIDI :**

| Contrôle Akai | Message MIDI | Fonction QLC+ |
|---|---|---|
| Fader / potentiomètre 1 | Control Change (CC) | Dimmer |

Le contrôleur MIDI transmet une valeur comprise entre 0 et 127. QLC+ utilise cette valeur pour faire varier progressivement l'intensité lumineuse.

**Résultat attendu :**

- Fader en position basse : projecteur éteint (0 %).
- Fader à mi-course : luminosité à environ 50 %.
- Fader en position haute : luminosité maximale (100 %).

Nous disposons ainsi de deux types de commandes physiques :
- Des boutons pour déclencher les scènes rouge et bleue.
- Un fader pour ajuster manuellement l'intensité lumineuse.

### 2.6 Afficher une couleur sur les pads de l'Akai APC Mini MK2

L'Akai APC Mini MK2 dispose de 64 pads rétroéclairés avec des LED RGB. Nous allons exploiter cette fonctionnalité pour afficher visuellement l'état de nos scènes directement sur le contrôleur.

L'objectif est de pouvoir identifier rapidement quelle scène est active grâce à la couleur du pad correspondant.

**Exemple de fonctionnement :**

| Pad | Fonction | Couleur souhaitée |
|---|---|---|
| Pad 1 | Scène rouge | 🔴 Rouge |
| Pad 2 | Scène bleue | 🔵 Bleu |
| Pad 3 | Arrêt des scènes | ⚪ Blanc |

**Configuration :**

1. Identifier les messages MIDI permettant de contrôler les LED des pads de l'APC Mini MK2.
2. Vérifier le fonctionnement du retour MIDI (MIDI Output) dans QLC+.
3. Configurer les messages envoyés par QLC+ vers le contrôleur.
4. Associer une couleur à chaque pad.
5. Tester le changement de couleur lors de l'activation et de l'arrêt des scènes.

**Résultat attendu :**

- Lorsque la scène rouge est activée, le pad 1 s'allume en rouge.
- Lorsque la scène bleue est activée, le pad 2 s'allume en bleu.
- Lorsque les scènes sont arrêtées, les pads retrouvent leur état initial.

Cette fonctionnalité permet de transformer l'APC Mini MK2 en véritable pupitre lumineux avec un retour visuel sur les commandes actives.

**Remarque technique :** l'APC Mini MK2 utilise des messages MIDI spécifiques pour piloter les couleurs de ses pads. Il faudra donc identifier le protocole de retour MIDI du contrôleur et vérifier que QLC+ permet de transmettre les messages nécessaires. Si la gestion du retour MIDI est limitée, un petit programme intermédiaire pourra assurer la communication entre QLC+ et l'APC.

## 🔧 3. Utiliser un contrôleur MIDI DIY avec Arduino / ESP32

Dans cette deuxième partie, nous allons reproduire le fonctionnement précédent avec un contrôleur MIDI fait maison contenant une console et des boutons virtuels accessible en Wifi.

La conception du contrôleur est accessible dans [la série de tutoriels associée](https://github.com/Baronnix/ESP32/tree/main/Controleur%20Midi).

### 3.1 Comprendre le fonctionnement du contrôleur DIY

Le principe reste identique à celui de l'Akai.

Lorsqu'on appuie sur un bouton, le microcontrôleur génère un message MIDI qui sera transmis à l'ordinateur.

```text
Bouton Virtuel (Navigateur internet)
      |
      | Wifi
      v
Arduino / ESP32
      |
      | Message MIDI
      v
Ordinateur
      |
      v
    QLC+
      |
      v
Console virtuelle
      |
      v
Projecteur DMX
```

### 3.2 Configuration matérielle

Nous allons connecter les boutons virtuels aux entrées du microcontrôleur.

Pour chaque bouton, nous définirons un numéro de note MIDI et un canal.

Exemple de correspondance :

| Entrée physique | Message MIDI | Fonction |
|---|---|---|
| Bouton 1 | Note 60 | Scène rouge |
| Bouton 2 | Note 61 | Scène bleue |
| Bouton 3 | Note 62 | Arrêt |

### 3.3 Détection du contrôleur dans QLC+

Une fois les boutons configurés dans le contrôleur MIDI :

1. Connecter le contrôleur à l'ordinateur.
2. Vérifier que le périphérique MIDI est reconnu.
3. Ouvrir les paramètres MIDI de QLC+.
4. Sélectionner le périphérique en entrée.
5. Vérifier la réception des messages.

Nous pourrons ensuite reprendre exactement la même méthode d'association que pour le contrôleur Akai.

### 3.4 Association des boutons aux scènes

Nous allons associer les messages MIDI générés par notre contrôleur DIY aux fonctions de la console virtuelle.

Par exemple :

| Bouton DIY | Action |
|---|---|
| Bouton rouge | Activer la scène rouge |
| Bouton bleu | Activer la scène bleue |
| Bouton arrêt | Arrêter les effets |

L'avantage de cette approche est que nous pouvons concevoir notre propre pupitre de commande, avec autant de boutons et de contrôles que nécessaire.

## 🧪 4. Tests et validation

Une fois les deux contrôleurs configurés, nous allons effectuer plusieurs tests.

- Vérifier que chaque bouton MIDI est correctement détecté.
- Vérifier que la scène rouge se déclenche.
- Vérifier que la scène bleue se déclenche.
- Vérifier le comportement lors du passage d'une scène à l'autre.
- Tester l'arrêt des scènes.
- Vérifier qu'un appui prolongé ne provoque pas de déclenchements intempestifs.

Nous pourrons ainsi comparer les deux solutions et vérifier qu'elles permettent de piloter QLC+ de manière fiable.

## 📋 5. Conclusion

Nous avons vu comment transformer QLC+ en véritable pupitre de commande pilotable depuis un contrôleur MIDI.

Avec un contrôleur commercial comme l'Akai APC Mini MK2, la configuration est relativement simple et permet de disposer rapidement de commandes physiques.

Avec un contrôleur DIY basé sur Arduino ou ESP32, nous pouvons aller beaucoup plus loin et fabriquer une interface entièrement personnalisée.

Cette méthode ouvre de nombreuses possibilités :
- Piloter plusieurs projecteurs.
- Déclencher des scènes et des séquences.
- Contrôler des effets lumineux.
- Créer un pupitre DMX personnalisé.
- Intégrer QLC+ dans un studio vidéo ou une installation domotique.

L'objectif final est de disposer d'une interface physique simple, pratique et évolutive pour piloter ses éclairages sans passer systématiquement par la souris.

**À vous de jouer !** 🚀