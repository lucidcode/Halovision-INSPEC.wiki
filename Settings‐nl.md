## Audio

![INSPEC Audio Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Audio Instellingen")

Regelt het audiobestand dat wordt afgespeeld wanneer het algoritme wordt geactiveerd.

### Media Volume

Regelt het volume van het audiobestand. Het is relatief ten opzichte van het mediavolume van het systeem, dat ingeschakeld moet zijn.

### Audiobestand (Audio Track)

Het audiobestand dat wordt afgespeeld.

### Witte Ruis Afspelen (Play White Noise)

Speelt audiobestanden met stilte af om verbinding te houden met Bluetooth audio-hoofdtelefoons en hoofdbanden.

### Reset Audiobestand (Reset Audio Track)

Zet het audiobestand terug op de standaardwaarde.

## Trilling

![INSPEC Trilling Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/vibration.png?raw=true "INSPEC Trilling Instellingen")

### Trillen (Vibrate)

Laat de mobiele telefoon trillen wanneer het algoritme wordt geactiveerd.

### Meldingen verzenden (Send Notifications)

Stuurt meldingen die kunnen worden geconfigureerd om smartwatches te laten trillen wanneer het algoritme wordt geactiveerd.

## LEDs

![INSPEC LED Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/led.gif?raw=true "INSPEC LED Instellingen")

Regelt het knippergedrag van de LED's. De rode, groene en blauwe LED's kunnen worden gecombineerd om kleuren te mengen.

### Rood

Schakelt de rode LED aan en uit.

### Groen

Schakelt de groene LED aan en uit.

### Blauw

Schakelt de blauwe LED aan en uit.

### Interval

Bepaalt de vertraging tussen het in- en uitschakelen van de LED's.

Bereik: `1` - `1000` milliseconden.

### Knipperen

Bepaalt hoe vaak de LED's herhaald moeten knipperen.

Bereik: `1` - `32`.

## Algoritme (Algorithm)

![INSPEC Algoritme Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Algoritme Instellingen")

### REM-detectie (REM Detection)

Bewaakt het videosignaal en activeert audio en LED's als er binnen een minuut 8 oogbewegingen boven de triggerdrempel worden geteld. Reset wanneer beweging boven de draaidrempel wordt gedetecteerd.

### Bewegingsdetectie (Motion Detection)

Controleert het videosignaal op bewegingen boven de bewegingsdrempel.

### Gezichtsdetectie (Face Detection)

Bewaakt het videosignaal en activeert audio en LED's wanneer een gezicht wordt gedetecteerd.

### Triggerdrempel (Trigger Threshold)

Het aantal pixels dat moet veranderen tussen videoframes voordat het algoritme ze als beweging telt.

Bereik: `1` - `1000`.

### Draaidrempel (Toss Threshold)

Het aantal pixels dat moet veranderen tussen videoframes voordat het SEM-detectiealgoritme dit als draaibeweging opvat en de telling van de oogbeweging op 0 zet.

Bereik: `100` - `10000`.

### Pixeldrempel (Pixel Threshold)

De waarde die een individuele pixel moet veranderen tussen twee videoframes om deze in rekening te brengen voor de triggerdrempel.

Bereik: `1` - `64`.

### Pixelbereik (Pixel Range)

Het aantal aangrenzende pixels in een rij dat boven de pixeldrempel moet liggen om een pixel mee te tellen in de triggerdrempel. Dit filtert de achtergrondruis weg die wordt veroorzaakt door wijzigingen in individuele pixels.

Bereik: `1` - `64`.

### Triggervertraging (seconden) [Trigger Delay]

De vertraging voordat visuele en akoestische alarmen worden geactiveerd wanneer REM wordt gedetecteerd.

Range: `0` - `300`.

### Triggerinterval (minuten) [Trigger Interval]

De wachttijd tussen triggers voor langere REM-fasen.

Range: `1` - `30`.

## Gezichtsdetectie (Face Detection)

![INSPEC Face Detection - Lucid Scribe Android](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/face.png?raw=true "INSPEC Face Detection - Lucid Scribe Android")

### Gesicht Detecteren (Track Face)

Als deze optie is geactiveerd, meet het algoritme alleen afwijkingen binnen het gebied van een gezicht. Deze functie overschrijft sommige camera-instellingen om de beelden te optimaliseren voor gezichtsdetectie.

### Ogen Detecteren (Track Eyes)

Beperkt het algoritme tot het meten van afwijkingen binnen het gebied bij de ogen. Dit filtert ademhalingsartefacten veroorzaakt door mondbewegingen.

### Teken Gezichtsregio (Draw Face Region)

Tekent een rechthoek rond de gezichtsregio.

### Gezicht Stappen (Face Stages)

Lagere niveaus leiden tot een hoger detectiepercentage, maar zijn minder nauwkeurig.

Bereik: `1` - `25`.

### Gezichtsdrempel (Face Threshold)

Een hogere drempelwaarde leidt tot een hoger detectiepercentage, maar ook tot meer valse alarmen.

Bereik: `0` - `1`.

### Gezichtsschaalfactor (Face Scale Factor)

Een lagere schaalfactor verkleint de afbeelding meer en herkent kleinere objecten.

Bereik: `1` - `2`.

## Netwerk Instellingen (Network Settings)

![INSPEC Netwerk Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/network.png?raw=true "INSPEC Netwerk Instellingen")

### Wi-Fi-Toegangspunt (Access Point)

Wanneer deze functie is geactiveerd, stuurt de camera een Wi-Fi-toegangspunt dat kan worden verbonden vanaf een pc of mobiel apparaat om de videostream te verzenden op poort 8080.

#### Toegangspunt Naam (Access Point Name)

De naam van het Wi-Fi-toegangspunt dat het apparaat uitzendt.

#### Toegangspunt Wachtwoord (Access Point Password)

Het wachtwoord om verbinding te maken met het Wi-Fi-toegangspunt.

### Wi-Fi

Als deze functie is geactiveerd, maakt de camera verbinding met het geconfigureerde Wi-Fi-netwerk en gebruikt de beveiligingssleutel. Alle apparaten die op het Wi-Fi-netwerk zijn aangesloten, hebben vervolgens toegang tot de videostream van de camera via poort 8080.

#### Netwerk Naam (Network Name)

De naam van het WLAN-netwerk waarmee een verbinding moet worden gemaakt.

#### Veiligheidssleutel (Security Key)

Het wachtwoord voor het Wi-Fi-netwerk.

### IP Adresse (IP Address)

Het IP-adres van het INSPEC apparaat.

### Tweede Stream Starten (Start Second Stream)

Start een tweede videostream op poort `8082` om een parallelle verbinding vanaf Lucid Scribe Desktop mogelijk te maken.

Startet einen zweiten Video-Stream auf Port `8082`, um eine parallele Verbindung von Lucid Scribe Desktop zu ermöglichen.

## Camera Instellingen (Camera Settings)

![INSPEC Camera Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Camera Instellingen")

### Pixelformaat (Pixel Format)

Configureert het pixelformaat van de camera.

- `Grayscale`: 8 bits per pixel (zwart-wit).
- `RGB565`: 16 bits per pixel (kleur).

### Horizontaal spiegel (Horizontal Mirror)

Spiegelt het camerabeeld.

### Verticale flip (Vertical Flip)

Draait het camerabeeld verticaal.

### Helderheid (Brightness)

Configureert de helderheid van het camerabeeld.

Bereik: `-3` to `+3`.

### Kontrast (Contrast)

Configureert het contrast van het camerabeeld.

Bereik: `-3` to `+3`.

### Verzadiging (Saturation)

Configureert de verzadiging van het camerabeeld.

Bereik: `-3` to `+3`.

## Terugzetten naar Standaardwaarden (Reset to Defaults)

Zet de instellingen terug naar de standaardwaarden.