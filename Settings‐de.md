## Audio

![INSPEC Audio Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Audio Einstellungen")

Steuert die Audiodatei, die abgespielt wird, wenn der Algorithmus ausgelöst wird.

### Lautstärke (Media Volume)

Steuert die Lautstärke der Audiodatei. Sie ist relativ zur Medienlautstärke des Systems, die aufgedreht werden muss.

### Audiodatei (Audio Track)

Die Audiodatei, die abgespielt werden soll.

### Weißes Rauschen Abspielen (Play White Noise)

Spielt Audiodateien mit Stille ab, um die Verbindung zu Bluetooth-Audiokopfhörern und -Stirnbändern aufrechtzuerhalten.

### Audiodatei Wiederherstellen (Reset Audio Track)

Setzt die Audiodatei auf den Standardwert zurück.

## Vibration

![INSPEC Vibration Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/vibration.png?raw=true "INSPEC Vibration Einstellungen")

### Vibrieren (Vibrate)

Vibriert das Handy, wenn der Algorithmusausgelöst wird.

### Benachrichtigungen Senden (Send Notifications)

Sendet Benachrichtigungen, die so konfiguriert werden können, dass Smartwatches vibrieren, wenn der Algorithmus ausgelöst wird.

## LEDs

![INSPEC LED Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/led.gif?raw=true "INSPEC LED Einstellungen")

Steuert das Blinkverhalten der LEDs. Die rote, grüne und blaue LEDs können kombiniert werden, um Farben zu mischen.

### Rot

Schaltet die rote LED ein und aus.

### Grün

Schaltet die grüne LED ein und aus.

### Blau

Schaltet die blaue LED ein und aus.

### Intervall (Interval)

Legt die Verzögerung zwischen dem Ein- und Ausschalten der LEDs fest.

Reichweite: `1` - `1000` Millisekunden.

### Blinken (Flashes)

Legt fest, wie oft die LEDs wiederholt blinken sollen.

Reichweite: `1` - `32`.

## Algorithmus (Algorithm)

![INSPEC Algorithmus Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Algorithmus Einstellungen")

### REM-Detektion (REM Detection)

Überwacht das Videosignal und löst Audio und LEDs aus, wenn innerhalb einer Minute 8 Augenbewegungen oberhalb des Auslöseschwellenwerts gezählt werden. Wird zurückgesetzt, wenn eine Bewegung über dem Drehbewegungsschwellenwert erkannt wird.

### Bewegungsdetektion (Motion Detection)

Überwacht das Videosignal auf Bewegungen über dem  Bewegungsschwellenwerts.

### Gesichtsdetektion (Face Detection)

Überwacht das Videosignal und löst Audio und LEDs aus, wenn ein Gesicht erfasst wird.

### Auslöseschwelle (Trigger Threshold)

Die Anzahl der Pixel, die sich zwischen Videoframes ändern müssen, damit der Algorithmus sie als Bewegung zählt.

Reichweite: `1` - `1000`.

### Drehbewegungsschwelle (Toss Threshold)

Die Anzahl der Pixel, die sich zwischen den Videoframes ändern müssen, damit der REM-Detektionsalgorithmus dies als Drehbewegung betrachtet und die Augenbewegungszählung auf 0 zurücksetzt.

Reichweite: `100` - `10000`.

### Pixel Schwellenwert (Pixel Threshold)

Der Wert, um den sich ein einzelnes Pixel zwischen zwei Videoframes ändern muss, damit es in der Auslöseschwelle berücksichtigt wird.

Reichweite: `1` - `64`.

### Pixel Reichweite (Pixel Range)

Die Anzahl der benachbarten Pixel in einer Reihe, die über der Pixelschwelle liegen müssen, damit ein Pixel in der Auslöseschwelle gezählt wird. Dadurch wird das Hintergrundrauschen durch die Veränderung einzelner Pixel herausgefiltert.

Reichweite: `1` - `64`.

### Auslöseverzögerung (Sekunden) [Trigger Delay]

Die Verzögerung, bevor visuelle und akustische Alarme ausgelöst werden, wenn REM erkannt wird.

Range: `0` - `300`.

### Auslöseintervall (Minuten) [Trigger Interval]

Die Wartezeit zwischen den Auslösungen bei längeren REM-Phasen.

Range: `1` - `30`.

## Gesichtsdetektion (Face Detection)

![INSPEC Face Detection - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/face.png?raw=true "INSPEC Face Detection - Lucid Scribe Android")

### Gesicht Erfassen (Track Face)

Wenn diese Option aktiviert ist, misst der Algorithmus nur Abweichungen innerhalb des Bereichs eines Gesichts. Diese Funktion überschreibt einige Kameraeinstellungen zur Optimierung der Bilder für die Gesichtsdetektion.

### Augen Erfassen (Track Eyes)

Beschränkt den Algorithmus auf die Messung von Abweichungen innerhalb des Bereichs in der Nähe der Augen. Dadurch werden Atemartefakte durch Mundbewegungen herausgefiltert.

### Gesichtsregion Zeichnen (Draw Face Region)

Zeichnet ein Rechteck um die Gesichtsregion.

### Gesicht Stufen (Face Stages)

Niedrigere Stufen führen zu einer höheren Erkennungsrate, sind aber weniger genau.

Reichweite: `1` - `25`.

### Gesicht Schwellenwert (Face Threshold)

Ein höherer Schwellenwert führt zu einer höheren Erkennungsrate, aber auch zu mehr Fehlalarmen.

Reichweite: `0` - `1`.

### Gesicht Skalierungsfaktor (Face Scale Factor)

Ein niedrigerer Skalierungsfaktor verkleinert das Bild stärker und erkennt kleinere Objekte.

Reichweite: `1` - `2`.

## Netzwerk Einstellungen (Network Settings)

![INSPEC Netzwerk Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/network.png?raw=true "INSPEC Netzwerk Einstellungen")

### WLAN (Wi-Fi)

Wenn diese Funktion aktiviert ist, verbindet sich die Kamera mit dem konfigurierten WLAN-Netzwerk und verwendet den Sicherheitsschlüssel. Alle Geräte, die mit dem WLAN-Netzwerk verbunden sind, können dann auf den Videostream der Kamera über Port 8080 zugreifen.

#### Netzwerk Name (Network Name)

Der Name des WLAN-Netzwerks, mit dem eine Verbindung hergestellt werden soll.

#### Sicherheitsschlüssel (Security Key)

Das Passwort für das WLAN-Netzwerk.

### WLAN-Zugangspunkt (Access Point)

Wenn diese Funktion aktiviert ist, sendet die Kamera einen WLAN-Zugangspunkt, der von einem PC oder einem mobilen Gerät aus verbunden werden kann, um den Videostream auf Port 8080 zu übertragen.

#### Zugangspunkt Name (Access Point Name)

Der Name des WLAN-Zugangspunkts, den das Gerät ausstrahlt.

#### Zugangspunkt Passwort (Access Point Password)

Das Passwort für die Verbindung mit dem WLAN-Zugangspunkt.

### IP Adresse (IP Address)

Het IP-adres van het INSPEC apparaat.

### Tweede Stream Starten (Start Second Stream)

Start een tweede videostream op poort `8082` om een parallelle verbinding vanaf Lucid Scribe Desktop mogelijk te maken.

## Kamera Einstellungen (Camera Settings)

![INSPEC Kamera Einstellungen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Kamera Einstellungen")

### Pixelformat (Pixel Format)

Konfiguriert das Pixelformat für die Kamera.

- `Grayscale`: 8-Bits pro Pixel (Schwarzweiß).
- `RGB565`: 16-Bits pro Pixel (Farbe).

### Horizontal Spiegeln (Horizontal Mirror)

Spiegelt das Kamerabild.

### Vertikaler Flip (Vertical Flip)

Dreht das Kamerabild vertikal um.

### Helligkeit (Brightness)

Konfiguriert die Helligkeit des Kamerabildes.

Range: `-3` to `+3`.

### Kontrast (Contrast)

Konfiguriert den Kontrast des Kamerabildes.

Range: `-3` to `+3`.

### Sättigung (Saturation)

Konfiguriert die Sättigung des Kamerabildes.

Range: `-3` to `+3`.

## Zurücksetzen auf Standardwerte (Reset to Defaults)

Setzt die Einstellungen auf die Standardwerte zurück.