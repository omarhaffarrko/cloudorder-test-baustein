# Baustein: Geräte-Check (Test)

Ein harmloser Test-Baustein. Er liest Gerätedaten aus und stellt die
Bildschirm-Abschaltzeit auf 10 Minuten. Es wird nichts installiert und nichts gelöscht.

## Ablauf

1. Hersteller, Modell und Android-Version auslesen (ältere Geräte ab Android 4.4 möglich):
   - `getprop ro.product.manufacturer`
   - `getprop ro.product.model`
   - `getprop ro.build.version.release`
2. Akkustand prüfen: `dumpsys battery`. Den Ladestand (`level`) und ob das Gerät lädt dem Kunden mitteilen.
3. Freien Speicher prüfen: `df -h /data`. Funktioniert `-h` nicht, `df /data` verwenden.
4. Aktuelle Abschaltzeit lesen: `settings get system screen_off_timeout` (Wert in Millisekunden).
5. Abschaltzeit auf 10 Minuten setzen: `settings put system screen_off_timeout 600000`.
6. Kontrolle: `settings get system screen_off_timeout` muss `600000` liefern.
7. Bildschirm einschalten, damit der Kunde etwas sieht: `input keyevent KEYCODE_WAKEUP`. Schlägt das fehl (ältere Android-Versionen), ist das kein Abbruchgrund.

## Erfolg

Erfolgreich, wenn Schritt 6 den Wert `600000` liefert. Fasse am Ende in zwei, drei Sätzen
zusammen: Gerät, Akkustand, freier Speicher, alte und neue Abschaltzeit.

## Grenzen

- Keine anderen Einstellungen ändern.
- Schlägt Schritt 5 fehl (z. B. fehlende Berechtigung), abbrechen und den Grund nennen.
