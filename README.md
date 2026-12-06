# HOMIE

Die Haushalts-App, in der alle sehen, was zu tun ist und wer schon was erledigt hat.
Ohne Konto und ohne eigenen Server: Die Geräte eines Haushalts tauschen sich direkt und
Ende-zu-Ende verschlüsselt aus.

Hier liegen die fertigen Programme zum Herunterladen. Der Quelltext von HOMIE ist nicht
öffentlich.

## Installieren

Die neueste Version liegt immer unter
**[Releases › Latest](https://github.com/ExelerX/HOMIE/releases/latest)**.

**Windows**

1. `HOMIE_<Version>_x64-setup.exe` laden und starten.
2. Zeigt Windows „Der Computer wurde durch Windows geschützt“, liegt das daran, dass der
   Installer kein gekauftes Herausgeber-Zertifikat hat. Stammt die Datei von dieser Seite:
   **Weitere Informationen › Trotzdem ausführen**.

**Android**

1. `HOMIE_<Version>.apk` auf dem Handy laden und öffnen.
2. Android fragt beim ersten Mal, ob der Browser Apps installieren darf. Erlauben.

Echte HOMIE-APKs sind mit diesem Zertifikat unterschrieben (SHA-256):
`93:DB:EC:03:AF:40:AE:DF:BD:79:1C:7E:BC:3A:09:71:41:91:23:FD:52:8B:24:1F:FD:9C:CD:39:FC:79:89:9D`

**iPhone:** noch nicht verfügbar.

## Updates

Die App sucht beim Start und danach alle 12 Stunden selbst nach einer neuen Version und
zeigt sie unter **Mehr › Updates** an. Installiert wird erst, wenn du es antippst.

- **Windows:** Updates aus der App sind digital unterschrieben. Eine veränderte
  Update-Datei installiert die App nicht. Der Installer selbst hat kein gekauftes
  Herausgeber-Zertifikat (siehe oben).
- **Android:** Die App lädt die neue APK im Browser. Android installiert sie nur, wenn sie
  mit demselben Zertifikat unterschrieben ist wie die installierte App.

## Datenschutz

HOMIE hat kein Konto, keine Werbung und keine Auswertung, wer was in der App tut. Der
Herausgeber betreibt keinen Server und bekommt keine Daten aus deinem Haushalt.

Was ein Gerät verlässt:

- **Haushaltsdaten** gehen nur Ende-zu-Ende verschlüsselt an die Geräte deines Haushalts.
- **Im WLAN direkt:** Das Gerät meldet sich im eigenen WLAN als HOMIE-Gerät (mDNS).
- **Unterwegs verbinden:** Geräte finden sich über das Adressbuch und die Relays von n0,
  dem Team hinter iroh. Diese Dienste sehen die IP-Adresse und den öffentlichen
  Geräteschlüssel, nie Inhalte. Im Adressbuch selbst steht keine IP-Adresse.
- **Update-Suche und Download:** Abruf bei GitHub oder bei der Update-Adresse, die ein
  Admin eingetragen hat. Der Server sieht die IP-Adresse.
- **Abfuhrkalender:** Ein Gerät lädt den Kalender von der eingetragenen Adresse.
- **QR-Code scannen (Android):** nutzt Google ML Kit über die Google-Play-Dienste. Google
  kann dabei Diagnose- und Nutzungsdaten erhalten.

## Sicherheit

- Alles zwischen den Geräten ist Ende-zu-Ende verschlüsselt (MLS, RFC 9420) und vom
  sendenden Gerät unterschrieben.
- Die Sicherheit von HOMIE wurde noch nicht von einer unabhängigen Stelle geprüft.
- **Sicherheitslücke gefunden?** Bitte nicht als öffentliches Issue melden, sondern
  vertraulich über **Security › Report a vulnerability** in diesem Repository.

## Nutzung und Haftung

HOMIE ist ein privates Projekt. Die Nutzung ist kostenlos. HOMIE wird ohne Gewähr
bereitgestellt, so wie es ist, und kann Fehler enthalten. Verlass dich bei wichtigen
Terminen und Fristen nicht allein auf HOMIE. Gehaftet wird nur bei Vorsatz und grober
Fahrlässigkeit und dort, wo das Gesetz es zwingend vorsieht, etwa bei Verletzung von
Leben, Körper oder Gesundheit.

HOMIE ist ein unabhängiges Projekt und hat nichts mit Herstellern ähnlich benannter
Produkte zu tun.

## Lizenzen

HOMIE enthält freie Software anderer Autorinnen und Autoren, unter anderem Tauri,
Svelte, OpenMLS und iroh, und die Schrift Atkinson Hyperlegible Next (SIL Open Font
License 1.1). Alle Lizenzen und Hinweise stehen in der App unter
**Mehr › Über HOMIE › Lizenzen** und als `THIRD-PARTY-NOTICES.txt` bei jedem Release.
Für Google ML Kit (QR-Scanner unter Android) gelten die Nutzungsbedingungen von Google.
