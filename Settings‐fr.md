## Audio

![INSPEC Paramètres Audio](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Paramètres Audio")

Contrôle le fichier audio qui est lu lorsque l'algorithme est déclenché.

### Volume (Media Volume)

Contrôle le volume du fichier audio. Il est relatif au volume du média du système, qui doit être augmenté.

### Fichier Audio (Audio Track)

Le fichier audio à lire.

### Jouer au Bruit Blanc (Play White Noise)

Lit les fichiers audio en silence pour maintenir la connexion avec les casques et bandeaux audio Bluetooth.

### Restaurer Fichier Audio  (Reset Audio Track)

Rétablit le fichier audio à sa valeur par défaut.

## Vibration

![INSPEC Paramètres Vibration](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/vibration.png?raw=true "INSPEC Paramètres Vibration")

### Vibrer (Vibrate)

Vibre le téléphone portable lorsque l'algorithme est déclenché.

### Envoyer des Notifications (Send Notifications)

Envoie des notifications qui peuvent être configurées pour faire vibrer les smartwatches lorsque l'algorithme est déclenché.

## LED (LEDs)

![INSPEC Paramètres LED](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/led.gif?raw=true "INSPEC Paramètres LED")

Contrôle le clignotement des LED. Les LED rouges, vertes et bleues peuvent être combinées pour mélanger les couleurs.

### Rouge

Allume et éteint la LED rouge.

### Vert

Allume et éteint la LED verte.

### Bleu

Allume et éteint la LED bleue.

### Intervalle (Interval)

Définit le délai entre l'allumage et l'extinction des LED.

Plage de Valeurs: `1` - `1000` Millisecondes.

### Blinken (Flashes)

Définit la fréquence à laquelle les LED doivent clignoter de manière répétée.

Plage de Valeurs: `1` - `32`.

## Algorithme (Algorithm)

![INSPEC Paramètres Algorithme](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Paramètres Algorithme")

### Détection Sommeil Paradoxal (REM Detection)

Surveille le signal vidéo et déclenche l'audio et les LED si 8 mouvements oculaires supérieurs au seuil de déclenchement sont comptés en l'espace d'une minute. Se réinitialise lorsqu'un mouvement supérieur au seuil de mouvement de rotation est détecté.

### Détection Mouvement (Motion Detection)

Surveille le signal vidéo pour détecter tout mouvement supérieur à la valeur seuil de mouvement.

### Détection du Visage (Face Detection)

Surveille le signal vidéo et déclenche l'audio et les LED lorsqu'un visage est détecté.

### Seuil Déclenchement (Trigger Threshold)

Le nombre de pixels qui doivent changer entre les images vidéo pour que l'algorithme les compte comme mouvement.

Plage de Valeurs: `1` - `1000`.

### Seuil Rotation (Toss Threshold)

Le nombre de pixels qui doivent changer entre les images vidéo pour que l'algorithme de détection MEB considère cela comme un mouvement de rotation et remette le compte des mouvements oculaires à 0.

Plage de Valeurs: `100` - `10000`.

### Seuil Pixel (Pixel Threshold)

La valeur par laquelle un seul pixel doit changer entre deux images vidéo pour être pris en compte dans le seuil de déclenchement.

Plage de Valeurs: `1` - `64`.

### Pixels Étendue (Pixel Range)

Le nombre de pixels voisins dans une rangée qui doivent être supérieurs au seuil de pixels pour qu'un pixel soit compté dans le seuil de déclenchement. Cela permet de filtrer le bruit de fond dû à la modification de certains pixels.

Plage de Valeurs: `1` - `64`.

### Délai de déclenchement (secondes) [Trigger Delay]

Le délai avant que les alarmes visuelles et sonores ne se déclenchent lorsque le REM est détecté.

Range: `0` - `300`.

### Intervalle de déclenchement (minutes) [Trigger Interval]

Le temps d'attente entre les déclenchements en cas de phases de sommeil paradoxal prolongées.

Range: `1` - `30`.

## Détection du Visage (Face Detection)

![INSPEC Face Detection - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/face.png?raw=true "INSPEC Face Detection - Lucid Scribe Android")

### Saisir Visage (Track Face)

Lorsque cette option est activée, l'algorithme ne mesure les écarts que dans la zone d'un visage.Cette fonction remplace certains paramètres de la caméra afin d'optimiser les images pour la détection des visages.

### Saisir Yeux (Track Eyes)

Limite l'algorithme à la mesure des écarts dans la zone proche des yeux. Cela permet de filtrer les artefacts respiratoires dus aux mouvements de la bouche.

### Dessiner la Région du Visage (Draw Face Region)

Dessine un rectangle autour de la région du visage.

### Visage Étapes(Face Stages)

Les niveaux inférieurs entraînent un taux de détection plus élevé, mais sont moins précis.

Plage de Valeurs: `1` - `25`.

### Visage Seuil (Face Threshold)

Une valeur seuil plus élevée entraîne un taux de détection plus élevé, mais aussi davantage de fausses alertes.

Plage de Valeurs: `0` - `1`.

### Visage Facteur d'Échelle (Face Scale Factor)

Un facteur de mise à l'échelle plus faible réduit davantage l'image et détecte les objets plus petits.

Plage de Valeurs: `1` - `2`.

## Paramètres Réseau (Network Settings)

![INSPEC Paramètres Réseau](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/network.png?raw=true "INSPEC Paramètres Réseau")

### Point d'Accès Wi-Fi (Access Point)

Lorsque cette fonction est activée, la caméra envoie un point d'accès Wi-Fi qui peut être connecté à partir d'un PC ou d'un appareil mobile pour transmettre le flux vidéo sur le port 8080.

#### Nom du Point d'Accès (Access Point Name)

Le nom du point d'accès Wi-Fi diffusé par l'appareil.

#### Mot de Passe du Point d'Accès (Access Point Password)

Le mot de passe pour la connexion au point d'accès Wi-Fi.

### Wi-Fi

Lorsque cette fonction est activée, la caméra se connecte au réseau WLAN configuré et utilise la clé de sécurité. Tous les appareils connectés au réseau WLAN peuvent alors accéder au flux vidéo de la caméra via le port 8080.

#### Nom du Réseau (Network Name)

Le nom du réseau Wi-Fi auquel se connecter.

#### Clé de Sécurité (Security Key)

Le mot de passe pour le réseau Wi-Fi.

### Adresse IP (IP Address)

L'adresse IP de l'appareil INSPEC.

### Démarrer Deuxième Flux (Start Second Stream)

Démarre un deuxième flux vidéo sur le port `8082` pour permettre une connexion parallèle de Lucid Scribe Desktop.

## Paramètres Caméra (Camera Settings)

![INSPEC Paramètres Caméra](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Paramètres Caméra")

### Format de Pixel (Pixel Format)

Configure le format de pixel pour la caméra.

- `Grayscale`: 8 bits par pixel (noir et blanc).
- `RGB565`: 16 bits par pixel (couleur).

### Miroir Horizontal (Horizontal Mirror)

Miroir de l'image de la caméra.

### Flip Vertical (Vertical Flip)

Permet de faire pivoter l'image de la caméra verticalement.

### Luminosité (Brightness)

Configure la luminosité de l'image de la caméra.

Plage de Valeurs: `-3` to `+3`.

### Contraste (Contrast)

Configure le contraste de l'image de la caméra.

Plage de Valeurs: `-3` to `+3`.

### Saturation

Configure la saturation de l'image de la caméra.

Plage de Valeurs: `-3` to `+3`.

## Réinitialiser les valeurs par défaut (Reset to Defaults)

Rétablit les paramètres par défaut.