# Rift Desktop

Rift ist eine Windows-App für League of Legends mit Runen, Summoner Spells, Itemvergleichen und einem Overlay für die Kluft der Beschwörer.

## Installation

1. Installiere die [.NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/download/dotnet/10.0) und [PowerShell 7 x64](https://learn.microsoft.com/powershell/scripting/install/installing-powershell-on-windows) im jeweiligen Standardverzeichnis.
2. Lade [Rift-Installer.zip](https://github.com/RLP187/Rift-Desktop/releases/latest/download/Rift-Installer.zip) und die [SHA-256-Prüfsumme](https://github.com/RLP187/Rift-Desktop/releases/latest/download/Rift-Installer.zip.sha256) herunter. Vergleiche die Prüfsumme über `Get-FileHash .\Rift-Installer.zip` mit der heruntergeladenen Datei.
3. Schließe League und entpacke das ZIP in einen eigenen Ordner. Öffne dort PowerShell 7 und führe den folgenden Befehl aus.

```powershell
pwsh -NoProfile -File .\Install-Rift.ps1 -Watch
```

Rift ist danach über das Startmenü erreichbar. Mit `-Watch` startet ab der nächsten Windows-Anmeldung ein Hintergrunddienst, der Rift zusammen mit League öffnet. Für einen rein manuellen Start lass `-Watch` weg. Hebe den entpackten Ordner für eine spätere Deinstallation auf.

## Automatische Updates

Du brauchst kein GitHub-Konto. Automatische Updates sind ab 0.2.36 standardmäßig aktiv. In **Updates** kannst du sie abschalten. Ab 0.2.37 kannst du dort mit **Check now** sofort nachsehen, ob eine neue Version verfügbar ist. Lass bei einem Treffer **Automatic updates** aktiviert, drücke **Save** und schließe League und Rift.

- Mit Hintergrunddienst prüft Rift stündlich, wenn League und Rift geschlossen sind.
- Bei manuellem Start prüft Rift beim Beenden, höchstens einmal pro Stunde. Schließe League vor Rift.
- Rift prüft die Signatur, die Prüfsumme und die Version des Pakets. Die Vorgängerversion wird gesichert. Das ZIP mit dem Namen `Rift-Windows.zip` ist für den Updater vorgesehen.

## Erste Schritte

Unter **Draft** kannst du Runen und Summoner Spells vorab ansehen. Prüfe **Auto-apply to League** und **Auto spells**, bevor du die Championauswahl benutzt. Mit deaktiviertem **Auto spells** bleiben deine eigenen Spells erhalten.

Standardmäßig setzt Rift Flash auf D und im Jungle Smite auf F. Unter **Advanced → Allow pairs without Flash** kannst du ab 0.2.38 auch Kombinationen ohne Flash zulassen. Rift braucht dafür dasselbe Paar in mindestens fünf verschiedenen Spielen und eine Mehrheit von mindestens zwei Dritteln sowohl mit als auch ohne Gewichtung. Im Jungle bleibt Smite auf F.

Persönliche Profile, API-Schlüssel und gesammelte Partien sind nicht im Download enthalten. Matchverlauf und Datensammlung benötigen einen eigenen gültigen Riot-API-Schlüssel. Itemvorschläge erscheinen erst mit passenden lokalen Spieldaten. Teile keine Schlüssel oder Lockfiles.

## Entfernen

Beende Rift und den zugehörigen Hintergrunddienst. Führe im entpackten Installer-Ordner `pwsh -NoProfile -File .\Install-Rift.ps1 -Remove` aus. Lokale Einstellungen und Daten bleiben erhalten.

Rift isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
