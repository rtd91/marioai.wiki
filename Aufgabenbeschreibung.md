# Anbindung eines Java-Environments „Super Mario AI” mit OpenAI Gym (Java / Python):  
Quelle: https://code.google.com/archive/p/marioai/downloads
1. Extraktion der Features aus der Java-Engine:
    1. Konfigurierbare Größe (von Python aus) des Receptive Fields, welches folgende Informationen pro Zelle enthalten kann: Gegner (ja/nein) / Hindernis (ja/nein) / Münze (ja/nein) / Fragezeichen-Box (ja/nein) ... 
    2. Mario ist: (a) auf dem Boden, (b) in der Luft, (c) über einer Klippe, (d) ...  
    3. Mario Status: Running / Win / Dead
    4. Rewards müssen aus den übertragenen Größen ableitbar sein. Gewichtung im Python-Environment.

2. Kommunikation (Python -> Java) über TCP/IP mit Google Protobuf
    1. Initialisierung der Umgebung (Level-Parameter von Python -> Java)
        1. Schwierigkeitsgrad
        2. Level-Seed
        3. Größe: Receptive-Field, Level-Length
    2. Übertragung Zustandsinformationen mittels PB (Java -> Python)
    3. Übertragung der auszuführenden Aktion mittels PB (Python -> Java)
3. Python-Anbindung als OpenAI-Gym Environment
    1. env.observation_space und env.action_space definieren
    2. Python-RL-Beispiel mit Q-Learning in Tabellen 
4. Kapselung des Java-Environments als ausführbares JAR-File
    1. Initiales Maven-Projekt wird zur Verfügung gestellt(privates GitHub Repo)
    2. IP-Adresse und TCP-Port für die Kommunikation zwischen Python/Java müssen parametrierbar sein beim Aufruf, z.B. „java -jar marioai-0.0.2.jar -port 50000 -ip 127.0.0.1“
    3. Option für Visualisierung on/off
5. Ziel: Beispiel-Übung für die Vorlesung (.ipynb). Zum Beispiel:  Einfaches Level mit Sprung über Klippen + wenig Gegner