## Audio

![INSPEC Audio Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/audio.png?raw=true "INSPEC Audio Instellingen")

Regelt het audiobestand dat wordt afgespeeld wanneer het algoritme wordt geactiveerd.

### Media Volume

Regelt het volume van het audiobestand. Het is relatief ten opzichte van het mediavolume van het systeem, dat ingeschakeld moet zijn.

### Audiobestand (Audio Track)

Het audiobestand dat wordt afgespeeld.

### Reset Audiobestand (Reset Audio Track)

Zet het audiobestand terug op de standaardwaarde.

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

Range: `1` - `1000` milliseconden.

### Knipperen

Bepaalt hoe vaak de LED's herhaald moeten knipperen.

Range: `1` - `32`.

## Algoritme (Algorithm)

![INSPEC Algoritme Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/algorithm.png?raw=true "INSPEC Algoritme Instellingen")

### REM-detectie (REM Detection)

Bewaakt het videosignaal en activeert audio en LED's als er binnen een minuut 8 oogbewegingen boven de triggerdrempel worden geteld. Reset wanneer beweging boven de draaidrempel wordt gedetecteerd.

### Bewegingsdetectie (Motion Detection)

Controleert het videosignaal op bewegingen boven de bewegingsdrempel.

### Triggerdrempel (Trigger Threshold)

Het aantal pixels dat moet veranderen tussen videoframes voordat het algoritme ze als beweging telt.

Range: `1` - `1000`.

### Draaidrempel (Toss Threshold)

Het aantal pixels dat moet veranderen tussen videoframes voordat het SEM-detectiealgoritme dit als draaibeweging opvat en de telling van de oogbeweging op 0 zet.

Range: `100` - `100000`.

### Pixeldrempel (Pixel Threshold)

De waarde die een individuele pixel moet veranderen tussen twee videoframes om deze in rekening te brengen voor de triggerdrempel.

Range: `1` - `64`.

### Pixelbereik (Pixel Range)

Het aantal aangrenzende pixels in een rij dat boven de pixeldrempel moet liggen om een pixel mee te tellen in de triggerdrempel. Dit filtert de achtergrondruis weg die wordt veroorzaakt door wijzigingen in individuele pixels.

Range: `1` - `64`.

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

## Camera Instellingen (Camera Settings)

![INSPEC Camera Instellingen](https://github.com/lucidcode/Halovision-INSPEC/raw/master/images/settings/camera.png?raw=true "INSPEC Camera Instellingen")

### Pixelformaat (Pixel Format)

Configureert het pixelformaat van de camera.

- `Grayscale`: 8 bits per pixel (zwart-wit).
- `RGB565`: 16 bits per pixel (kleur).

### Helderheid (Brightness)

Configureert de helderheid van het camerabeeld.

Range: `-3` to `+3`.

### Kontrast (Contrast)

Configureert het contrast van het camerabeeld.

Range: `-3` to `+3`.

### Verzadiging (Saturation)

Configureert de verzadiging van het camerabeeld.

Range: `-3` to `+3`.

## Terugzetten naar Standaardwaarden (Reset to Defaults)

Zet de instellingen terug naar de standaardwaarden.