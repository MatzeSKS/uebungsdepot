# Übungsdepots (reine Simulation, keine Anlageberatung)

Letzter Lauf: 01.01.2027 (Freitag, Neujahr, Lauf ohne Kursdaten, keine Orders)

Vorheriger Lauf: 31.12.2026 (Donnerstag, Lauf ohne Kursdaten, keine Orders)

## Regeln

**Depot A (Aktien und Gold)**, Start 13.10.2026 mit 10.000 EUR, +500 EUR am 13. jedes Monats
- Einzelaktie max. 30 %, Krypto max. 25 %, Gold 10–20 %, Bargeld 5–15 %
- Verkauf bei mehr als 20 % Verlust ohne neue gute Nachricht
- Schließt Gold unter 3.900 USD: Goldposition halbieren. Gilt einmal pro Unterschreitung (vom Nutzer bestätigt am 31.10.2026). Erneut halbiert wird erst, wenn Gold zuvor wieder über 3.900 USD geschlossen hat und dann erneut darunter schließt.
  - Status: Halbierung am 31.10.2026 ausgeführt (Schluss 30.10.: 3.875,45 USD). Die Regel ist bis zu einem Schluss über 3.900 USD nicht mehr aktiv.
- Umschichten nur bei mehr als 5 Prozentpunkten Abweichung

**Depot B (Krypto)**, Start 17.10.2026 mit 10.000 EUR, +500 EUR am 17. jedes Monats
- BTC + ETH 40–60 %, einzelne Coin max. 35 %, Altcoins je max. 20 %
- LINK + AVAX zusammen max. 20 %, Bargeld 5–15 %
- Verkauf bei mehr als 30 % Verlust ohne neue gute Nachricht

## Aktueller Bestand Depot A (nach den Orders vom 31.10.2026)

| Position | Menge | Einstand | Kurs 31.10. | Wert EUR | Anteil | Ergebnis |
|---|---|---|---|---|---|---|
| Nvidia | 14,96 | 200,45 | 183,42 | 2.743,96 | 27,5 % | −8,5 % |
| Eli Lilly | 2,35 | 1.060,20 | 1.267,10 | 2.977,69 | 29,8 % | +19,5 % |
| Xetra-Gold | 6,225 g | 120,40 | 111,68 | 695,21 | 7,0 % | −7,2 % |
| Bitcoin | 0,0268 | 74.450 | 68.981 | 1.848,69 | 18,5 % | −7,3 % |
| Bargeld | | | | 1.710,77 | 17,1 % | |
| **Summe** | | | | **9.976,32** | | **−0,24 %** |

Eingezahlt: 11.000 EUR (inkl. Einzahlungen 13.11. und 13.12.2026, siehe Verlauf). Bargeld seit 13.12.: 2.710,77 EUR (Kurse der Positionen weiter Stand 31.10.; Positionen 8.265,55 + Bargeld = 10.976,32 EUR, alte Kurse). Nächste Einzahlung: 13.01.2027.

## Aktueller Bestand Depot B (Stand 01.11.2026)

| Position | Menge | Einstand | Kurs 01.11. | Wert EUR | Anteil | Ergebnis |
|---|---|---|---|---|---|---|
| Bitcoin | 0,0413 | 72.530 | 69.756 | 2.880,92 | 30,5 % | −3,8 % |
| Ethereum | 1,017 | 2.163 | 2.026,84 | 2.061,30 | 21,8 % | −6,3 % |
| Solana | 16,09 | 93,20 | 84,46 | 1.358,96 | 14,4 % | −9,4 % |
| XRP | 858 | 1,165 | 1,12 | 960,96 | 10,2 % | −3,9 % |
| Chainlink | 64,2 | 10,90 | 10,22 | 656,12 | 6,9 % | −6,2 % |
| Avalanche | 67,5 | 8,88 | 7,78 | 525,15 | 5,6 % | −12,4 % |
| Bargeld | | | | 1.006,40 | 10,6 % | |
| **Summe** | | | | **9.449,81** | | **−5,50 %** |

Eingezahlt: 11.000 EUR (inkl. Einzahlungen 17.11. und 17.12.2026, siehe Verlauf). Bargeld seit 17.12.: 2.006,40 EUR (Kurse der Positionen weiter Stand 01.11.). Nächste Einzahlung: 17.01.2027 (Sonntag, Buchung im nächsten Lauf).

**Beide Depots zusammen: 19.426,13 EUR bei 20.000 EUR eingezahlt (−573,87 EUR, −2,87 %).** Depot A mit dem Stand vom 31.10. (9.976,32 EUR), am 01.11. nicht neu bewertet.

## Termine
- 13.11.2026: Einzahlung Depot A (+500 EUR) gebucht
- 13.12.2026: Einzahlung Depot A (+500 EUR) gebucht (Lauf 14.12.)
- 13.01.2027: nächste Einzahlung Depot A
- 17.11.2026: Einzahlung Depot B (+500 EUR) gebucht
- 17.12.2026: Einzahlung Depot B (+500 EUR) gebucht (Lauf 17.12.)
- 17.01.2027: nächste Einzahlung Depot B
- 18.11.2026: Nvidia-Quartalszahlen

## Offene Punkte
- Netzwerkfreigabe fehlt: Die Cloud-Umgebung blockiert api.coingecko.com, ls-tc.de u. a. (403 bzw. Namensauflösung fehlgeschlagen). Ohne Freigabe dieser Domains sind keine Kurse abrufbar. Läufe vom 02.11., 03.11., 04.11., 05.11., 06.11., 08.11., 09.11., 10.11., 11.11., 12.11., 13.11., 15.11. , 16.11., 17.11., 18.11., 19.11., 20.11., 22.11., 23.11., 24.11., 25.11., 26.11., 27.11., 29.11., 30.11., 01.12., 02.12., 03.12., 07.12., 08.12., 09.12., 10.12., 11.12. 13.12. (nur Depot B) und 14.12., 15.12., 16.12. 17.12., 18.12., 21.12., 23.12., 24.12., 25.12. 27.12. (nur Depot B), 28.12., 29.12., 30.12., 31.12. und 01.01.2027 blieben deshalb ohne Bewertung. Zusätzlich blockiert: boerse.de (Namensauflösung fehlgeschlagen).
- Gold-Schlüsse vom 02.11. bis 09.11. (Regel 3.900 USD) nicht verlässlich geprüft (Websuche 10.11.: Gold laut Blogs/Portalen ca. 3.901 USD am 02.11., 4.018 am 04.11., 4.128 am 05.11., ca. 4.050 am 06.11., also vermutlich wieder über 3.900 USD; unbestätigt, Status daher unverändert); Status der Halbierungsregel unverändert.
- Lilly liegt mit 29,8 % knapp unter der 30-%-Grenze. Bei weiterem Anstieg muss im nächsten Lauf die Grenze geprüft werden.

- Depot A: Nach der Einzahlung vom 13.11. liegt Bargeld bei 2.210,77 EUR, grob 21 % (über dem Band 5–15 %), gerechnet mit Kursen vom 31.10. Sobald Kurse verfügbar sind, Anlage prüfen (Umschichten nur bei mehr als 5 Prozentpunkten Abweichung, das ist dann erfüllt). Läufe vom 13.11. ohne Bewertung. Seit 13.12.: Bargeld 2.710,77 EUR (ca. 25 %).

## Verlauf

### 28.10.2026: Anfangsstand (vom Nutzer vorgegeben)
Bestände wie vorgegeben übernommen. Kontrolle: Die Einstandswerte plus Bargeld ergeben bei beiden Depots genau 10.000,00 EUR.

### 31.10.2026: Lauf 1
**Kurse** (heute ist Samstag, kein Börsenhandel):
- Nvidia 183,42 EUR: Börse Stuttgart, 30.10. 21:56, nicht von heute. Die L&S-Seite war nicht erreichbar, Xetra-Schluss nicht gefunden.
- Eli Lilly 1.267,10 EUR: Lang & Schwarz, Stand 30.10. (geschlossen), nicht von heute
- Xetra-Gold 111,68 EUR/g: Börse Stuttgart, 30.10. 21:55, nicht von heute
- Gold-Schluss 30.10.: 3.875,45 USD/oz (L&S, 22:58, −3,6 %); gold.de 31.10. 09:58 unverändert 3.875,53 USD
- Krypto (CoinGecko, 31.10. 08:58 UTC, von heute): BTC 68.981, ETH 1.999,36, SOL 85,07, XRP 1,11, LINK 10,15, AVAX 7,53 EUR

**Nachrichten:**
- Eli Lilly (29.10.): Q3-Umsatz +39 % auf 24,4 Mrd. USD. Umsatzprognose 2026 auf 91–92 Mrd. USD angehoben, EPS-Prognose wegen IPR&D-Kosten leicht gesenkt. Aktie auf Rekordhoch.
- Nvidia (30.10.): −2,7 bis −4,4 %, unter die 100-Tage-Linie. Meldung über mögliche Kreditgarantien für ein Anthropic-Projekt. Keine neue negative Unternehmensnachricht.
- Gold (30.10.): −3,6 %, tiefster Stand seit fast einem Jahr, unter 3.900 USD
- Krypto: Markt weiter schwach, BTC unter 70.000 EUR

**Orders:**
- **Depot A: VERKAUF 6,225 g Xetra-Gold zu 111,68 EUR = 695,21 EUR.** Grund: Gold schloss am 30.10. bei 3.875,45 USD und damit unter 3.900 USD, also wird die Position halbiert. Gebucht zum letzten Kurs vom 30.10. (Wochenende). Realisierter Verlust: 6,225 × (111,68 − 120,40) = −54,28 EUR.
  - Danach liegt Gold bei 7,0 % (unter 10 %) und Bargeld bei 17,1 % (über 15 %). Beide Abweichungen sind kleiner als 5 Prozentpunkte, daher kein Rückkauf und kein Umschichten. Die Halbierungsregel geht hier der Bandregel vor.
- Depot A, sonst nichts: Kein Wert hat mehr als 20 % Verlust, Lilly mit 29,8 % unter 30 %, Krypto mit 18,5 % unter 25 %.
- Depot B: keine Order. BTC+ETH 52,1 % (Band 40–60), BTC 30,4 % (max. 35), größter Altcoin SOL 14,6 % (max. 20), LINK+AVAX 12,4 % (max. 20), Bargeld 10,7 %. Größter Verlust AVAX −15,2 % (Grenze −30 %).

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine (erster Lauf)

### 01.11.2026: Lauf 2 (Sonntag, nur Depot B)
**Kurse:** CoinGecko-API, Stand 01.11.2026 20:55–20:56 UTC, von heute: BTC 69.756, ETH 2.026,84, SOL 84,46, XRP 1,12, LINK 10,22, AVAX 7,78 EUR (BTC 77.840 USD).

**Nachrichten:**
- Bitcoin schloss den Oktober mit etwa −7,3 % ab, das schwächste Oktoberergebnis seit mindestens 2016 (cryptoticker.io)
- US-Spot-Bitcoin-ETFs: Abfluss von 643 Mio. USD am 30.10. (cryptoticker.io; das Datum ist zwischen den Quellen nicht einheitlich)
- Fear & Greed Index 30, also „Angst“
- Meldung über einen Hack bei Binance (ca. 6,3 Mrd. USD, 29.10.) aus einer Quelle, die wenig verlässlich wirkt. Nicht bestätigt, daher nicht als Entscheidungsgrund verwendet.

**Orders:** keine. Prüfung der Regeln: BTC+ETH 52,3 % (Band 40–60), BTC 30,5 % (max. 35), größter Altcoin SOL 14,4 % (max. 20), LINK+AVAX 12,5 % (max. 20), Bargeld 10,6 % (Band 5–15). Größter Verlust AVAX −12,4 % (Grenze −30 %). Keine Regel verlangt eine Order.

**Einzahlungen:** keine fällig (nächste 17.11.)

**Korrekturen:** keine. Depot A wurde in diesem Lauf nicht geprüft, Bestand und Bewertung vom 31.10. bleiben stehen.

### 01.11.2026: Umzug in die Cloud
Die Datei wurde vom lokalen Rechner in das GitHub-Repository MatzeSKS/uebungsdepot übernommen. Bestände unverändert. Ab jetzt laufen die Aktualisierungen als Cloud-Aufgaben (werktags 22:30 beide Depots, sonntags 18:00 nur Depot B, Ortszeit Wien).

### 02.11.2026: Lauf 3 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. CoinGecko-API und ls-tc.de lieferten 403 (Proxy) bzw. Namensauflösung fehlgeschlagen. Die Websuche fand nur undatierte Bitcoin-Momentaufnahmen (ca. 55.000–57.000 EUR) ohne Datum und nicht mit den Vortageskursen (69.756 EUR) vereinbar. Sie wurden deshalb nicht verwendet.

**Orders:** keine. Ohne verlässliche Kurse und Nachrichten ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben unverändert stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine


### 03.11.2026: Lauf 4 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt die Verbindung ab (403), www.boerse.de: Namensauflösung fehlgeschlagen. Die Websuche lieferte nur eine undatierte/modellierte Bitcoin-Angabe (ca. 71.750 EUR, Stand 01.11., sowie eine reine Prognose für den 03.11.) und widersprüchliche ältere Werte. Keine davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine

### 04.11.2026: Lauf 5 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt die Verbindung ab (403). Die Websuche lieferte für BTC nur Werte vom 25.10.2026 (71.632 EUR) und undatierte Angaben (ca. 55.500 EUR), für Gold nur Daten aus dem Frühjahr 2026. Nichts davon wurde verwendet. Keine Aktien- und Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine

### 05.11.2026: Lauf 6 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. CoinGecko, ls-tc.de und boerse.de sind per Proxy nicht erreichbar (kein Verbindungsaufbau). Die Websuche lieferte für BTC nur undatierte Werte (ca. 54.600–57.100 EUR, finanzen.net, BLOX, eToro), die sich nicht auf den 05.11. datieren lassen und nicht zu den Vortageskursen (69.756 EUR) passen. Nicht verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine. Hinweis: Der Checkout stand auf losem HEAD (kein Branch); der Lauf wurde auf master gesetzt.

### 06.11.2026: Lauf 7 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und gold.de: Proxy lehnt die Verbindung ab (403 bzw. Namensauflösung fehlgeschlagen). Die Websuche lieferte für BTC nur undatierte Werte (ca. 55.000–58.300 EUR, einmal 70.428 EUR) ohne verwertbares Datum. Nicht verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine. Der Checkout stand wieder auf losem HEAD; der Lauf wurde auf master gesetzt.

### 08.11.2026: Lauf 8 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy 403 (curl) bzw. Namensauflösung fehlgeschlagen (WebFetch); die Domain muss in den Netzwerkeinstellungen freigegeben werden. Die Websuche lieferte nur den datierten Wert BTC 73.013 EUR (20.10.2026) und undatierte Werte (ca. 55.000–80.000 EUR). Nichts davon wurde verwendet. Keine Nachrichten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestand und Bewertung Depot B vom 01.11. bleiben stehen.

**Einzahlungen:** keine fällig (nächste 17.11.)

**Korrekturen:** keine. Depot A wurde nicht geprüft, Bestand und Bewertung vom 31.10. bleiben unverändert. Der Checkout stand wieder auf losem HEAD; der Lauf wurde auf master gesetzt.

### 09.11.2026: Lauf 9 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy 403 (curl) bzw. Namensauflösung fehlgeschlagen (WebFetch); www.ls-tc.de: Proxy 403. Die Websuche lieferte nur einen datierten Wert von cryptoticker.io: BTC 75.692 USD (ca. 67.609 EUR) am 06.11.2026 morgens, also nicht von heute. Als Orientierung notiert, nicht für Bewertung oder Orders verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine

### 10.11.2026: Lauf 10 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine verlässlichen abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und gold.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für BTC nichts von heute (neuester datierter Wert 73.013 EUR am 20.10.2026, sonst undatiert). Für Gold nannten Nachrichtenseiten und Portale (usagold.com, finanztrends.de, tradingeconomics.com) ca. 3.901 USD (02.11.), 4.018 USD (04.11.), 4.128 USD (05.11.) und ca. 4.050 USD (06.11.); ein Schluss vom 09.11. fehlt, die Quellen widersprechen sich teils. Nur zur Orientierung notiert, nicht für Bewertung, Orders oder den Status der Halbierungsregel verwendet.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.11. und 17.11.)

**Korrekturen:** keine

### 11.11.2026: Lauf 11 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und gold.de: Proxy lehnt die Verbindung ab (curl Status 000, connect_rejected). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 73.013 EUR vom 20.10.2026, sonst undatierte oder alte Werte). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig. Am 13.11. (Depot A) und 17.11. (Depot B) werden 500 EUR gebucht; Lauf am 13.11. beachten, Nachbuchung mit richtigem Datum falls nötig.

**Korrekturen:** keine

### 12.11.2026: Lauf 12 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und www.gold.de: Proxy lehnt die Verbindung ab (curl Status 000, connect_rejected). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 73.013 EUR vom 20.10.2026, sonst undatierte Werte ca. 55.000-56.000 EUR). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig am 12.11. Morgen, 13.11., sind 500 EUR für Depot A fällig, am 17.11. 500 EUR für Depot B (Nachbuchung mit richtigem Datum, falls der Lauf ausfällt).

**Korrekturen:** keine

### 13.11.2026: Lauf 13 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und www.gold.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 73.013 EUR vom 20.10.2026, sonst undatierte Werte zwischen ca. 56.000 und 83.000 EUR). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** Depot A, 13.11.2026: +500 EUR Bargeld gebucht (Bargeld 1.710,77 → 2.210,77 EUR; eingezahlt 10.500 EUR). Depot B: am 17.11. fällig (Nachbuchung mit richtigem Datum, falls der Lauf ausfällt).

**Korrekturen:** keine. Depotwerte bleiben Stand 31.10. (A, ohne die neue Einzahlung 9.976,32 EUR; mit Einzahlung 10.476,32 EUR bei 10.500 EUR eingezahlt) bzw. 01.11. (B).

### 15.11.2026: Lauf 14 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt die Verbindung ab (curl: CONNECT tunnel failed, 403). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026 laut btc-echo.de, sonst undatierte Werte ca. 55.000-56.000 und 80.226 EUR). Nichts davon wurde verwendet. Keine Nachrichten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestand und Bewertung Depot B vom 01.11. bleiben stehen.

**Einzahlungen:** keine fällig am 15.11. Depot B: 500 EUR am 17.11. (Dienstag), wird im Lauf am 17.11. gebucht, sonst nachgebucht mit richtigem Datum.

**Korrekturen:** keine. Depot A wurde nicht geprüft, Bestand und Bewertung bleiben unverändert. Der Checkout stand auf losem HEAD und der lokale Stand war veraltet; der Lauf wurde auf den aktuellen master gesetzt.

### 16.11.2026: Lauf 15 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine verlässlichen abrufbar. api.coingecko.com, www.ls-tc.de und www.gold.de: kein Verbindungsaufbau (curl Status 000, connect_rejected; WebFetch: Namensauflösung fehlgeschlagen). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 73.013 EUR vom 20.10.2026, sonst undatierte Werte ca. 55.000-83.000 EUR). Für Gold (tradingeconomics/Goldesel, Websuche): ca. 4.070 USD Schluss 06.11., ca. 4.111 USD am 09.11., 4.049 USD am 10.11.; ein Schluss vom 13.11. fehlt. Gold lag damit vermutlich seit Anfang November über 3.900 USD, bestätigt ist das nicht. Nur zur Orientierung notiert, nicht für Bewertung, Orders oder den Status der Halbierungsregel verwendet.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig am 16.11. Depot B: 500 EUR am 17.11. (Dienstag), wird im nächsten Lauf gebucht, sonst nachgebucht mit richtigem Datum.

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 17.11.2026: Lauf 16 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und www.gold.de: Proxy lehnt die Verbindung ab (curl: CONNECT tunnel failed, 403). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 73.013 EUR vom 20.10.2026, sonst undatierte Werte ca. 55.000-83.000 EUR). Für Gold nannte die Suche TradingView: Wochenschluss 13.11. bei 3.883,9 USD (Admiral Markets: ca. 3.881,60 USD intraday am 13.11.) und widerspricht damit den früheren Portalwerten über 4.000 USD (06.-10.11.). Quellen widersprüchlich, nicht verifiziert (https://de.tradingview.com/chart/GOLD/nwq4t421/, https://admiralmarkets.com/de/analysen/traders-blog/goldpreis-prognose-heute-13-november-2026). Nur zur Orientierung, nicht für Bewertung, Orders oder den Status der Halbierungsregel verwendet. Falls Gold zwischenzeitlich über 3.900 USD geschlossen hat und jetzt wieder darunter liegt, wäre eine erneute Halbierung fällig; das lässt sich ohne gesicherte Schlusskurse nicht prüfen.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (Depot A) und 01.11. (Depot B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** Depot B, 17.11.2026: +500 EUR Bargeld gebucht (Bargeld 1.006,40 → 1.506,40 EUR; eingezahlt 10.500 EUR). Depot A: nächste am 13.12.

**Korrekturen:** keine. Depotwerte bleiben Stand 31.10. (A) bzw. 01.11. (B, ohne die neue Einzahlung 9.449,81 EUR; mit Einzahlung 9.949,81 EUR bei 10.500 EUR eingezahlt). Offen: Nvidia-Zahlen am 18.11.2026.

### 18.11.2026: Lauf 17 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com (curl: CONNECT tunnel failed, 403) und www.ls-tc.de (Status 000) sind per Proxy gesperrt. Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026 und 56.002 EUR vom 16.07.2026). Für Gold: Londoner Handel am 16.11. früh bis 3.832 USD, tiefster Stand seit Oktober 2025 (salzburg24.at); Wochenschluss 13.11. 3.883,9 USD (TradingView); eine einzelne Angabe von ca. 4.048 USD am 18.11. 12:00 passt nicht dazu und ist unplausibel. Alles nur zur Orientierung, nicht für Bewertung, Orders oder die Halbierungsregel verwendet. Gold lag laut diesen Quellen zuletzt unter 3.900 USD; ob zuvor ein Schluss darüber lag, bleibt ungeprüft.
**Nachrichten:** Nvidia-Zahlen (Q3 GJ2027) laut Kiplinger-Liveblog nach US-Handelsschluss; keine Ergebnisse gefunden (Suchtreffer betrafen das Vorjahresquartal und wurden nicht verwendet).

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 19.11.2026: Lauf 18 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte keine Kurse von heute und keine Ergebnisse zu den Nvidia-Zahlen vom 18.11.2026 (nur Berichte zu früheren Quartalen, nicht verwendet).

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 20.11.2026: Lauf 19 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026, 55.966,18 EUR vom 31.07.2026). Nichts davon wurde verwendet.
**Nachrichten:** Zu den Nvidia-Zahlen (Q3 GJ2027) widersprüchliche Suchtreffer: Meldungen nennen Veröffentlichung am 17. oder 18.11. nach US-Handelsschluss, Umsatz 115,8 Mrd. USD (ein Artikel desselben Anbieters nennt 96,2 Mrd. USD), Ausblick ca. 130 Mrd. USD; ein Bericht vom 18.11. spricht von Verkaufsdruck und gekappten Kurszielen, Kursreaktion nicht belegt. Mehrere Treffer betreffen frühere Quartale. Nicht für Orders verwendet. Quellen: https://goldesel.de/artikel/nvidia-quartalszahlen-q3-2027, https://www.boerse-express.com/news/articles/nvidia-aktie-analysten-kappen-kursziele-964262

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand wieder auf losem HEAD; der Lauf wurde auf master gesetzt.

### 22.11.2026: Lauf 20 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt die Verbindung ab (curl Status 000, 403). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026 und 55.966,18 EUR vom 31.07.2026, https://www.btc-echo.de/kurs/bitcoin; sonst undatierte Werte). Nichts davon wurde verwendet. Keine Nachrichten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestand und Bewertung Depot B vom 01.11. (Bargeld seit 17.11.: 1.506,40 EUR) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 17.12. Depot B).

**Korrekturen:** keine. Depot A wurde nicht geprüft, Bestand und Bewertung bleiben unverändert. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 23.11.2026: Lauf 21 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026, sonst undatierte Werte ca. 55.700-58.900 EUR, https://www.btc-echo.de/kurs/bitcoin). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 24.11.2026: Lauf 22 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt die Verbindung ab (curl Status 000, connect_rejected 403). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, sonst undatierte Werte ca. 55.000-58.900 EUR, https://www.btc-echo.de/kurs/bitcoin). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 25.11.2026: Lauf 23 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de und www.gold.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, sonst undatierte Werte ca. 55.000-58.900 EUR, https://www.btc-echo.de/kurs/bitcoin). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 26.11.2026: Lauf 24 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de und www.gold.de: kein Verbindungsaufbau (curl Status 000, Proxy 403). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026, 55.966,18 EUR vom 31.07.2026, https://www.btc-echo.de/kurs/bitcoin). Für Gold: 3.884,29 USD am 13.11. (goldpricedata.com), 3.845 USD am 17.11. (tiefster Stand seit Sep. 2025), widersprüchlich dazu 4.048 USD am 18.11.; nichts vom 25.11. Nur zur Orientierung, nicht für Bewertung, Orders oder die Halbierungsregel verwendet.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 27.11.2026: Lauf 25 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin, sonst undatierte Werte ca. 55.000-58.900 EUR). Für Gold: 3.884,29 USD am 13.11. (https://www.goldpricedata.com/de/), 4.048 USD am 18.11. (finanztrends, widersprüchlich); kein Schluss vom 26.11. Nur zur Orientierung, nicht für Bewertung, Orders oder die Halbierungsregel verwendet.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 29.11.2026: Lauf 26 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt die Verbindung ab (curl Status 000, connect_rejected 403). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026 und 55.966,18 EUR vom 31.07.2026, https://www.btc-echo.de/kurs/bitcoin; sonst undatierte Werte ca. 55.000-60.000 EUR, einmal 80.226 EUR). Nichts davon wurde verwendet. Keine Nachrichten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestand und Bewertung Depot B vom 01.11. (Bargeld seit 17.11.: 1.506,40 EUR) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 17.12. Depot B).

**Korrekturen:** keine. Depot A wurde nicht geprüft, Bestand und Bewertung bleiben unverändert. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 30.11.2026: Lauf 27 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt die Verbindung ab (curl Status 000, connect_rejected 403). Die Websuche lieferte für Bitcoin nichts von heute (neueste datierte Werte 55.571,53 EUR vom 04.08.2026 und 55.966,18 EUR vom 31.07.2026, https://www.btc-echo.de/kurs/bitcoin). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 01.12.2026: Lauf 28 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000, Proxy). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin, sonst undatierte Werte ca. 55.700-58.900 EUR). Nichts davon wurde verwendet. Keine Aktien-, Gold- oder Nachrichtendaten von heute gefunden.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt (der Standard-Branch heißt master, nicht main).

### 02.12.2026: Lauf 29 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: kein Verbindungsaufbau (curl Status 000, Proxy). Die Websuche lieferte für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin, sonst undatierte Werte ca. 55.000-58.900 EUR). Für Gold: Spot 3.881,60 USD bzw. Schluss 3.882,57 USD am 13.11. (https://admiralmarkets.com/de/analysen/traders-blog/goldpreis-prognose-heute-13-november-2026, https://www.goldpricedata.com/de/), Futures-Angaben (4.079,50 bzw. 4.363,90 USD, Investing/Yahoo) widersprüchlich und undatiert; kein Schluss vom 01.12. Nur zur Orientierung, nicht für Bewertung, Orders oder die Halbierungsregel verwendet. Termin: Fed-Entscheidung am 09.12.2026.

**Orders:** keine. Ohne verlässliche Kurse ist keine regelkonforme Entscheidung möglich. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Status der Gold-Halbierungsregel unverändert.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 03.12.2026: Lauf 30 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und www.gold.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin). Für Gold laut https://www.boerse-global.de/gold-dollar-rally-im-ruecken/847566 Spot-Schluss 30.11. ca. 3.628 USD und laut https://www.boerse-express.com/news/articles/gold-kaeufer-greifen-nach-wochentief-zu-967393 Wochenschluss 27.11. 3.654,03 USD (Sekundärquellen, Schluss vom 02.12. nicht gefunden). Nur zur Orientierung, nicht für Bewertung oder Orders verwendet. Gold liegt demnach weiter unter 3.900 USD, ein Schluss darüber ist nicht belegt, die Halbierungsregel bleibt also inaktiv (kein erneutes Halbieren). Nachrichten: starker Dollar und Zinserhöhungserwartung belasten Gold; Fed-Entscheidung am 09.12.2026.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 07.12.2026: Lauf 31 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.boerse.de und www.gold.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Für Bitcoin nichts von heute (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin; undatiert ca. 56.000-59.000 EUR, https://www.onvista.de/kryptowaehrungen/Bitcoin-Euro-BTC-EUR). Für Gold: ca. 3.640-3.730 USD am 04.12. (Sekundärquelle, teils KI-generiert, kein verlässlicher Schluss; https://www.cash-online.de/a/kurs-faellt-vor-us-jobbericht-wieder-unter-3-700-dollar-732519/). Nur zur Orientierung, nicht für Bewertung oder Orders verwendet. Gold liegt demnach weiter unter 3.900 USD, ein Schluss darüber ist nicht belegt, die Halbierungsregel bleibt inaktiv. Termine: Fed-Entscheidung 09.12., Einzahlung Depot A 13.12., Depot B 17.12.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 08.12.2026: Lauf 32 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com (curl ohne Antwort) und www.ls-tc.de (Namensauflösung fehlgeschlagen) blockiert. Websuche: nichts von heute für Bitcoin (neuester datierter Wert 55.571,53 EUR vom 04.08.2026, https://www.btc-echo.de/kurs/bitcoin; undatiert ca. 55.500-59.000 EUR). Nicht für Bewertung oder Orders verwendet. Goldstatus unverändert: kein belegter Schluss über 3.900 USD, Halbierungsregel inaktiv. Termine: Fed-Entscheidung 09.12., Einzahlung Depot A 13.12., Depot B 17.12.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine.

### 09.12.2026: Lauf 33 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Bitcoin ohne verlässlichen Wert von heute (einzelne Seite nennt 41.390,96 EUR Stand 05.12., andere undatiert 55.000-58.900 EUR, widersprüchlich, nicht verwendet). Gold: Futures-Settle 04.12. ca. 3.783 USD, intraday 07.12. ca. 3.757 USD, ein undatierter Spot-Schluss 3.628 USD (Sekundärquellen, https://www.cash-online.de/a/kurs-faellt-vor-us-jobbericht-wieder-unter-3-700-dollar-732519/, https://www.boerse-global.de/gold-dollar-rally-im-ruecken/847566). Nur zur Orientierung. Gold liegt demnach weiter unter 3.900 USD, Halbierungsregel inaktiv. Termine: Fed-Entscheidung 09.12., Einzahlung Depot A 13.12., Depot B 17.12.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 10.12.2026: Lauf 34 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Für Bitcoin nichts von heute. Einzelne Seiten nennen ca. 44.165 EUR (Tagesbericht 08.12.), ca. 43.775 EUR (undatiert) und 41.390,96 EUR (Stand 05.12.), andere undatiert 55.000-58.900 EUR. Widersprüchlich, nicht verwendet (https://www.onvista.de/kryptowaehrungen/Bitcoin-Euro-BTC-EUR, https://cryptoticker.io/de/krypto-crash-grund-bitcoin-ethereum-solana-xrp-analyse/). Für Gold kein Schluss vom 09.12. gefunden; Status unverändert: kein belegter Schluss über 3.900 USD, Halbierungsregel inaktiv. Die Fed-Entscheidung vom 09.12. wurde nicht belegt gefunden.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (nächste 13.12. Depot A, 17.12. Depot B; 13.12. ist ein Sonntag, Buchung beim nächsten Lauf mit Datum 13.12.).

**Korrekturen:** keine.

### 11.12.2026: Lauf 35 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt mit HTTP 403 ab. Websuche zu Bitcoin: nichts von heute; das jüngste datierte Ergebnis stammt vom 04.08.2026 (55.571,53 EUR, BTC-Echo), die übrigen Seiten sind undatiert (ca. 55.000-59.000 EUR). Nicht verwendet. Gold-Schluss vom 10.12. nicht belegt; Status unverändert, Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig (13.12. ist ein Sonntag: Depot A wird beim nächsten Lauf mit Datum 13.12. nachgebucht; Depot B am 17.12.).

**Korrekturen:** keine.

### 13.12.2026: Lauf 36 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt mit HTTP 403 ab. Websuche zu Bitcoin: nichts von heute; jüngste datierte Angaben vom 31.07. (ca. 55.966 EUR) und 04.08.2026 (ca. 55.572 EUR, https://www.btc-echo.de/kurs/bitcoin), übrige Seiten undatiert. Nicht verwendet.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestand und Bewertung von Depot B vom 01.11. bleiben stehen.

**Einzahlungen:** Depot B: keine fällig (nächste 17.12.2026, Donnerstag). Depot A: nicht geprüft; die am 13.12. fällige Einzahlung von Depot A ist weiter nicht gebucht und bleibt dem nächsten Lauf mit Depot A vorbehalten (Datum 13.12.).

**Depot A:** nicht geprüft, Bestand und Bewertung unverändert.

**Korrekturen:** keine.

### 14.12.2026: Lauf 37 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab. Websuche: Bitcoin nur Angaben vom 31.07./04.08.2026 (ca. 55.572 EUR, https://www.btc-echo.de/kurs/bitcoin) bzw. undatiert; Gold: ein Yahoo-Eintrag (COMEX Dez-26, ca. 4.342 USD) ohne Datum und ein Admiral-Markets-Wert vom 13.11. (3.881,60 USD). Nichts davon von heute, nicht verwendet. Gold-Schluss vom 11.12. nicht belegt; Status der Halbierungsregel unverändert.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** Depot A: +500 EUR für den 13.12.2026 (Sonntag) nachgebucht, Bargeld 2.210,77 → 2.710,77 EUR, eingezahlt gesamt 11.000 EUR. Depot B: keine fällig (nächste 17.12.2026).

**Korrekturen:** Die in den Läufen vom 13.12. offen gebliebene Einzahlung Depot A ist hiermit gebucht.

### 15.12.2026: Lauf 38 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de, www.gold.de und www.boerse.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Bitcoin nur undatierte Werte (ca. 55.000-58.900 EUR) bzw. 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin); Gold: nur undatierte Futures-Werte (COMEX Dez-26 ca. 4.364 USD, Yahoo) ohne Schluss vom 14.12. Nichts davon von heute, nicht verwendet. Status der Gold-Halbierungsregel unverändert (kein belegter Schluss über 3.900 USD seit 31.10.).

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig. Depot B: nächste Einzahlung 17.12.2026 (Donnerstag, +500 EUR). Depot A: 13.01.2027.

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 16.12.2026: Lauf 39 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Bitcoin nur undatierte Werte (ca. 55.800-58.900 EUR) bzw. 55.966 EUR vom 31.07.2026 (https://www.btc-echo.de/kurs/bitcoin); Gold: nur undatierte Futures-Werte (COMEX Dez-26 ca. 4.342-4.364 USD, Yahoo) ohne Schluss vom 15.12. Nichts davon von heute, nicht verwendet. Status der Gold-Halbierungsregel unverändert.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen.

**Einzahlungen:** keine fällig. Depot B: nächste Einzahlung 17.12.2026 (Donnerstag, +500 EUR, wird im Lauf vom 17.12. gebucht). Depot A: 13.01.2027.

**Korrekturen:** keine. Der Checkout stand wieder auf losem HEAD; der Lauf wurde auf master gesetzt.

### 17.12.2026: Lauf 40 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: nur nicht tagesgenaue Angaben (cash-online.de: Bitcoin ca. 46.941 USD am 10.12., Gold ca. 3.705-3.714 USD, ohne Uhrzeit/Börsenplatz, nicht von heute; weitere Treffer aus 2025/Anfang 2026). Nichts davon verwendet. Der Gold-Schluss vom 16.12. ist unbekannt, Status der Halbierungsregel unverändert (Hinweis: die Quelle deutet auf Gold unter 3.900 USD, ungeprüft).

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** Depot B: +500 EUR am 17.12.2026 gebucht, Bargeld 1.506,40 -> 2.006,40 EUR, eingezahlt 11.000 EUR. Depot A: nächste Einzahlung 13.01.2027. Depot B: nächste 17.01.2027 (Sonntag).

**Korrekturen:** keine.

### 18.12.2026: Lauf 41 (Freitag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com, www.ls-tc.de und www.gold.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: kein Schluss vom 18.12. Einzelne Treffer nennen Bitcoin 44.473,27 EUR bzw. 47.939,26 USD (Stand 13.12.2026, 22:09 Uhr, https://www.gold.de/kurse/bitcoinpreis/, nicht von heute) sowie ein Fed-Zinsanhebung auf 4,00-4,25 % (Angabe vom 10.12., unbestätigt). Gold: jüngster Wert 3.746 USD am 18.11., sonst widersprüchlich/undatiert. Nichts davon für Bewertung oder Orders verwendet. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv. Hinweis: Die Quellen deuten auf einen starken Kursrückgang bei Bitcoin (ca. 44.000 EUR gegenüber 69.756 EUR am 01.11.); die Verlustgrenze von Depot B (30 %) könnte bei BTC (Einstand 72.530) überschritten sein (ca. −39 %), ohne gesicherten Kurs aber keine Order.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen vom 31.10. (A) bzw. 01.11. (B) bleiben stehen. Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 21.12.2026: Lauf 42 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche (Bitcoin EUR, Gold-Schluss 19.12.): nur undatierte bzw. veraltete Werte (BTC ca. 55.000-59.000 EUR, Stand Juli/August 2026; Gold-Treffer aus 2025 oder ohne Datum). Nichts davon für Bewertung oder Orders verwendet. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung (Verlustgrenzen, Bänder, Goldregel nicht prüfbar). Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B).

**Korrekturen:** keine.

### 23.12.2026: Lauf 43 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche: Bitcoin nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte, nicht von heute. Gold: Treffer nennen Spot 3.654 USD am 21.12.2026, 06:50 UTC, und einen Freitagsschluss 3.652,19 USD (https://www.boerse-express.com/news/articles/gold-zweite-minuswoche-am-stueck-973421, https://financefeeds.com/de/goldpreis-heute-3654-anstieg-verblasst-vor-pce/); Jahr und Börsenplatz nicht gesichert, Schluss vom 22.12. nicht gefunden. Nicht für Orders verwendet. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt.

### 24.12.2026: Lauf 44 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt mit HTTP 403 ab. Websuche: Bitcoin nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte, nicht von heute. Gold: Spot ca. 3.654 USD am 21.12.2026, Wochenschluss 14.12. 3.657,45 USD (TradingView-Wochenschlusskurse, Stand 18.12.), Freitagsschluss ca. 3.652 USD (https://www.boerse-express.com/news/articles/gold-zweite-minuswoche-am-stueck-973421); Schluss vom 23.12. nicht gefunden. Nicht für Orders verwendet. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B).

**Korrekturen:** keine.

### 25.12.2026: Lauf 45 (Freitag, 1. Weihnachtstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche (Bitcoin EUR, Gold-Schluss 24.12.): nur Werte vom 04.08.2026 (BTC 55.571,53 EUR, https://www.btc-echo.de/kurs/bitcoin) bzw. undatierte Angaben und ein undatierter Yahoo-Futures-Wert (https://de.finance.yahoo.com/quote/GC%3DF/analysis/). Nichts davon verwendet. Xetra ist am 25.12. geschlossen. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B).

**Korrekturen:** keine.

### 27.12.2026: Lauf 46 (Sonntag, nur Depot B, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche (Bitcoin/Ethereum EUR, 27.12.2026): nur Stand 04.08.2026 (BTC 55.155 EUR, ETH 1.611,71 EUR) bzw. undatierte, widersprüchliche Werte (https://www.onvista.de/kryptowaehrungen/Bitcoin-Euro-BTC-EUR, https://www.boerse-express.com/boerse/kryptowaehrungen). Nichts davon verwendet, nicht von heute.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung (Bänder, Verlustgrenze 30 % nicht prüfbar). Bestand und Bewertung Depot B bleiben auf Stand 01.11. Depot A wurde in diesem Lauf nicht geprüft, Bestand und Bewertung unverändert.

**Einzahlungen:** keine fällig (17.12. gebucht, nächste 17.01.2027, Sonntag, Buchung im nächsten Lauf nach dem 17.01.).

**Korrekturen:** keine. Der Checkout stand auf losem HEAD; der Lauf wurde auf master gesetzt (Standard-Branch ist master, nicht main).

### 28.12.2026: Lauf 47 (Montag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche Bitcoin: kein Kurs vom 28.12.; nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte (ca. 55.000-59.000 EUR), nicht verwendet. Gold (Websuche): kein offizieller Schluss vom 24.12.; intraday am 24.12. ca. 3.633-3.660 USD (COMEX ca. 3.645 USD um 16:53 MEZ; https://aktiencheck.de/artikel/goldpreis-heiligabend-jahresbilanz-minus-16-prozent-fed-januar-24-12-2026-22-uhr, https://financefeeds.com/de/goldpreis-heute-3650-heiligabend-core-pce/), Schluss 18.12. ca. 3.654,53 USD. Sekundärquellen, nur zur Orientierung, nicht für Orders verwendet. Gold liegt demnach klar unter 3.900 USD, ein Schluss darüber ist nicht belegt, Halbierungsregel bleibt inaktiv (kein erneutes Halbieren).

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B, Sonntag).

**Korrekturen:** keine.

### 29.12.2026: Lauf 48 (Dienstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche Bitcoin: kein Kurs vom 29.12.; nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte (ca. 55.000-59.000 EUR, einmal 80.226 EUR), nicht verwendet. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B, Sonntag).

**Korrekturen:** keine.

### 30.12.2026: Lauf 49 (Mittwoch, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche Bitcoin: kein Kurs vom 30.12.; nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte (ca. 55.000-59.000 EUR), nicht verwendet. Gold (Websuche): kein Schluss vom 29.12. gefunden; neueste Angabe Spot ca. 3.614 USD am Morgen des 28.12. (https://aktiencheck.de/artikel/goldpreis-zinsangst-3614-dollar-wochenstart-28-12-2026-6-uhr), Sekundärquelle, nur zur Orientierung. Gold liegt klar unter 3.900 USD, Halbierungsregel bleibt inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B, Sonntag).

**Korrekturen:** keine. Checkout stand wieder auf losem HEAD; auf master gewechselt.

### 31.12.2026: Lauf 50 (Donnerstag, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche Bitcoin: kein Kurs vom 31.12.; nur BTC-ECHO 55.571,53 EUR vom 04.08.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte (ca. 56.000-59.000 EUR, einmal 80.226 EUR), nicht verwendet. Gold (Websuche): kein Schluss vom 30.12. gefunden; neueste belegte Angabe Spot-Schluss 24.12. 3.638,64 USD, COMEX Feb 3.646,70 USD (Trading Economics, über https://de.tradingeconomics.com/commodity/gold/news/511939 bzw. https://financefeeds.com/de/goldpreis-heute-3639-vier-sitzungen-abwaertsjahr/), Sekundärquellen, nur zur Orientierung. Gold klar unter 3.900 USD, Halbierungsregel bleibt inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B, Sonntag).

**Korrekturen:** keine. Checkout stand auf losem HEAD; auf master gewechselt (Standard-Branch ist master).

### 01.01.2027: Lauf 51 (Freitag, Neujahr, Lauf ohne Kursdaten)
**Kurse:** Keine abrufbar. api.coingecko.com und www.ls-tc.de: Proxy lehnt mit HTTP 403 ab (curl Status 000). Websuche Bitcoin: kein Kurs vom 01.01.2027; nur BTC-ECHO 55.966,18 EUR vom 31.07.2026 (https://www.btc-echo.de/kurs/bitcoin) und undatierte Werte (ca. 55.000-58.900 EUR), nicht verwendet. Börsen sind am 01.01. geschlossen. Gold-Status unverändert: kein belegter Schluss über 3.900 USD seit 31.10., Halbierungsregel inaktiv.

**Orders:** keine. Ohne verlässliche Kurse keine regelkonforme Entscheidung. Bestände und Bewertungen bleiben auf Stand 31.10. (A) bzw. 01.11. (B). Nvidia-Zahlen vom 18.11. weiterhin nicht geprüft.

**Einzahlungen:** keine fällig (nächste 13.01.2027 Depot A, 17.01.2027 Depot B, Sonntag).

**Korrekturen:** keine.
