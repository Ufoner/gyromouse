# Privacy Policy / Datenschutzerklärung – GyroDeck (GyroMouse)

**Effective Date / Stand:** December 28, 2026  
**App Name:** GyroDeck (GyroMouse)  
**App Package:** `com.patric.gyromouse`  
**Developer / Verantwortlicher:** Patric Scheuerling (GitHub: https://github.com/Ufoner/gyromouse)

---

## 1. English Version

### Overview
GyroDeck (`com.patric.gyromouse`) turns an Android smartphone into a wireless gyroscope air mouse, precision trackpad, custom macro deck, and wireless PC microphone for a local Windows PC running `GyroMouseCompanion`.

### Permissions & Local Data Processing
* **Microphone (`android.permission.RECORD_AUDIO`):** Used strictly while you actively press or latch the in-app **Live PC-Mic** button (streaming real-time PCM audio solely over your local Wi-Fi/LAN via UDP to your paired Windows PC) or the **Dictate** button (converting speech to text via Android's system `RecognitionService` and sending the resulting text over local Wi-Fi/LAN to your paired PC). GyroDeck does not record in the background and does not store or upload audio to developer servers.
* **High-Sampling Motion Sensors (`HIGH_SAMPLING_RATE_SENSORS`):** Gyroscope and accelerometer readings are processed locally in real time to calculate pointer movement and transmitted solely to your paired Windows PC on your local network.
* **Local Network & Wake Lock (`INTERNET`, `ACCESS_WIFI_STATE`, `WAKE_LOCK`):** Used solely to discover and communicate with your local Windows PC over Wi-Fi/LAN (UDP ports 5555, 5556, 5557, 5558) and to keep the controller responsive while active on screen.
* **Local Preferences Only:** Custom macro slots, language selection, pointer speed, and your 4-digit local pairing PIN are stored locally on your device (`SharedPreferences`).
* **No Account, No Analytics, No Third-Party Sharing:** GyroDeck requires no user account, contains no advertising or analytics SDKs, and does not collect, sell, or share personal or sensitive user data with the developer or third parties.

### Payments
In-app purchases (`gyromouse_pro`) on Google Play are processed directly by Google under the Google Play Terms of Service. The developer does not receive or store your payment credentials.

### Contact
For privacy inquiries, please use the developer contact email published on the Google Play Store listing or open an issue at https://github.com/Ufoner/gyromouse.

---

## 2. Deutsche Fassung (Datenschutzerklärung)

### Überblick
GyroDeck (`com.patric.gyromouse`) verwandelt ein Android-Smartphone in eine kabellose Gyroskop-Laserpointer-Maus, ein Präzisions-Touchpad, ein Makro-Deck sowie ein kabelloses PC-Mikrofon für einen lokalen Windows-PC mit `GyroMouseCompanion`.

### Berechtigungen & lokale Datenverarbeitung
* **Mikrofon (`android.permission.RECORD_AUDIO`):** Wird ausschließlich verwendet, solange du aktiv die Taste **PC-Mikro** (Echtzeit-Audio-Stream über dein lokales WLAN/LAN per UDP an deinen gekoppelten Windows-PC) oder die Taste **Diktat** (Sprache-zu-Text über den Android-Systemdienst `RecognitionService` mit lokaler Textübertragung an deinen PC) betätigst. Es findet keine Hintergrundaufnahme und keine Speicherung oder Übertragung auf Server des Entwicklers statt.
* **Bewegungssensoren (`HIGH_SAMPLING_RATE_SENSORS`):** Gyroskop- und Beschleunigungsdaten werden lokal in Echtzeit in Mausbewegungen umgerechnet und ausschließlich im lokalen Netzwerk an deinen gekoppelten PC gesendet.
* **Lokales Netzwerk & Wake-Lock (`INTERNET`, `ACCESS_WIFI_STATE`, `WAKE_LOCK`):** Dient ausschließlich der lokalen PC-Erkennung und Steuerung im eigenen WLAN/LAN (UDP-Ports 5555, 5556, 5557, 5558) sowie der Bedienung bei aktivem Bildschirm.
* **Lokale Einstellungen:** Belegte Makro-Tasten, Sprachwahl, Zeigergeschwindigkeit und lokale 4-stellige PIN werden lokal auf deinem Endgerät gespeichert.
* **Kein Konto, kein Tracking, keine Weitergabe:** GyroDeck erfordert kein Benutzerkonto, enthält keine Werbe- oder Analyse-SDKs und erhebt, speichert oder teilt keine personenbezogenen Daten auf Servern des Entwicklers oder mit Dritten.

### Zahlungen
In-App-Käufe (`gyromouse_pro`) im Google Play Store werden direkt über Google Play abgewickelt. Zahlungsdaten werden nicht an den Entwickler übermittelt.

### Kontakt
Bei Fragen zum Datenschutz nutze bitte die im Google-Play-Store-Eintrag hinterlegte Entwickler-E-Mail-Adresse oder erstelle ein Issue unter https://github.com/Ufoner/gyromouse.