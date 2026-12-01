---
title: Datenschutzerklärung – Schulplaner
lang: de
---

# Datenschutzerklärung – Alexa-Skill „Schulplaner“

> ENTWURF (Stand 01.12.2026). Vor Veröffentlichung prüfen und die Platzhalter in
> `<...>` ersetzen. Amazon verlangt für `alexa::person_id:read` eine öffentlich
> erreichbare https-Adresse (Eintrag `privacyPolicyUrls` in `skill-metadaten.json`).
> Dies ist keine Rechtsberatung.

## 1. Verantwortlicher

<Name>, <Anschrift>, <E-Mail-Adresse>

## 2. Was der Skill macht

Der Skill beantwortet per Sprache Fragen zum Stundenplan, zu Schultagen,
Klassenarbeiten und Ferien der Kinder eines Haushalts. Die Stundenpläne und Termine
tragen die Eltern selbst ein.

## 3. Welche Daten verarbeitet werden

| Daten | Zweck | Herkunft |
|---|---|---|
| `userId`, `deviceId` der Alexa-Anfrage | Haushalt und Gerät erkennen | Alexa |
| `personId` (Stimmprofil-Kennung) | Sprecher erkennen: Rechte der Eltern, Zuordnung zum Kind | Alexa, nur mit Berechtigung und eingeschalteter Voice ID |
| Namen, Rollen (Eltern/Kind), Schule, Stundenpläne, Termine | Fragen beantworten | Eltern |
| Per Sprache angelegte Termine, Zuordnungen von Stimmen und Geräten | Speicherung zwischen Sitzungen | Eltern / Sprecher |
| Änderungsprotokoll (Quelle, Zeitpunkt, `personId`) | Änderungen nachvollziehen und rückgängig machen | Skill |
| Sprach-PIN (nur falls aktiviert) | Schutz von Änderungen | Eltern, nur als Hash gespeichert |

Der Skill erhält keine Sprachaufnahmen und kein Stimmprofil. Alexa liefert nur eine
Kennung, die den erkannten Sprecher bezeichnet.

## 4. Berechtigung `alexa::person_id:read`

Die Berechtigung wird nur für die Zuordnung von Stimmen zu Personen des Haushalts
genutzt. Sie ist freiwillig: Ohne Zustimmung oder ohne Voice ID bleibt der Skill
nutzbar, schreibende Aktionen sind dann nicht möglich. Die Zustimmung kann in der
Alexa-App jederzeit widerrufen werden.

## 5. Speicherort und Weitergabe

Die Daten liegen in der Infrastruktur von Amazon Web Services <Region eintragen>
(Alexa-hosted Skill bzw. DynamoDB). Eine Weitergabe an Dritte, Werbung oder Verkauf
findet nicht statt. Käufe und Werbung gibt es im Skill nicht.

## 6. Speicherdauer und Löschung

Die Daten eines Haushalts bleiben gespeichert, bis die Eltern die Löschung verlangen
oder der Skill deaktiviert und die Löschung beauftragt wird. Löschanfragen an die
Adresse unter Punkt 1.

## 7. Kinder

Der Skill wird von Eltern eingerichtet. Zuordnungen von Stimmen und Geräten zu Kindern
nehmen die Eltern vor. <Einstufung (an Kinder gerichtet ja/nein) nach Klärung eintragen.>

## 8. Rechte

Auskunft, Berichtigung, Löschung, Einschränkung, Widerspruch und Beschwerde bei einer
Aufsichtsbehörde nach DSGVO. Kontakt: siehe Punkt 1.

## 9. Änderungen

Diese Erklärung wird bei Änderungen des Skills angepasst; maßgeblich ist die jeweils
veröffentlichte Fassung.
