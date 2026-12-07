# Burntime-Prüfung am 7. Dezember 2026

**Referenz:** jakobharder/burntime, Commit baea3013e6234b12a8633146413607cf34394b41, Tag v1.3.3-rc1. Unveränderter Quellcode, .NET SDK 10.0.400, Linux x64. Die Grafik entstand mit dem SDL-Offscreen-Treiber und Software-OpenGL.

- Das originale Testprogramm meldete 843 bestandene Prüfungen.
- Sechs Simulationen mit Seed 123 über jeweils 100 Runden. DOS und Amiga liefen jeweils mit der entsprechenden KI, Classic mit dem Standard der Kommandozeile. Die beiden Berichte jedes Regelwerks stimmen nach Ausschluss der Zeitmessungen überein. Alle Rohberichte liegen bei.
- Zwei Aufnahmedurchläufe mit dem deutschen Steam-Preset lieferten in allen vier Szenen identische RGB-Pixel. Die Antella-Aufnahme zeigt das vorhandene Remaster mit Extended-Regeln.
- Hardwareseitige Modelltests, neu generierte Medien und ein unbeaufsichtigter Ticketlauf auf dem Zielrechner waren nicht Teil dieses ausführbaren Referenztests.

## Wiederholen

Im Repository mit dem festgelegten SDK und verfügbaren Git-Tags:

```bash
dotnet build source/Burntime.MonoGame/Burntime.MonoGame.csproj -m:1
dotnet run --project source/Burntime.Remaster.Tests/Burntime.Remaster.Tests.csproj
dotnet bin/Debug/Burntime.dll --ai-simulate --rules classic --seed 123 --turns 100 --report classic.txt
dotnet bin/Debug/Burntime.dll --ai-simulate --rules dos --ai dos --seed 123 --turns 100 --report dos.txt
dotnet bin/Debug/Burntime.dll --ai-simulate --rules amiga --ai amiga --seed 123 --turns 100 --report amiga.txt
dotnet bin/Debug/Burntime.dll --store-capture steam aufnahmen --language=de
```

Der letzte Befehl braucht einen funktionierenden OpenGL-Kontext. Zum Vergleich der Berichte wurden ausschließlich die Zeilen zur langsamsten Runde, zur Anzahl langsamer Runden und im Format „took … ms“ ausgenommen.
