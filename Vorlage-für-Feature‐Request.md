Bei neuen Funktionalitäten ist es sinnvoll, diese Anforderung als User-Story zu formulieren. Das Issue besteht aus den Punkten User-Story, Akzeptanzkriterien und optional aus technischen Überlegungen. 

Eine Feature-Request könnte wie folgt aussehen:

---

## User Story

**Als** Benutzer der Anwendung, der regelmäßig mehrere Dateien hochlädt,

**möchte ich** die Möglichkeit haben, mehrere Dateien gleichzeitig auszuwählen und hochzuladen,

**damit** ich Zeit spare und den Prozess des Datei-Uploads effizienter gestalten kann.

## Akzeptanzkriterien
- [ ] Benutzer können im Datei-Upload-Dialog mehrere Dateien gleichzeitig auswählen.
- [ ] Der Fortschritt des Uploads wird für jede Datei separat angezeigt.
- [ ] Falls ein Upload fehlschlägt, wird der Benutzer informiert und die fehlgeschlagene Datei wird protokolliert.
- [ ] Die Funktion unterstützt alle Dateitypen, die im System erlaubt sind.

## Technische Überlegungen
- Die Benutzeroberfläche muss so angepasst werden, dass eine Mehrfachauswahl im Datei-Dialog möglich ist.
- Das Backend muss in der Lage sein, mehrere parallele Uploads zu verarbeiten, ohne die Performance zu beeinträchtigen.
- Sicherstellen, dass große Dateiuploads sicher und effizient abgewickelt werden können.

---

Diese Struktur folgt der klassischen User Story-Vorlage: *"Als [Rolle] möchte ich [Funktion], damit [Nutzen]"*. Sie stellt die Nutzerbedürfnisse in den Vordergrund und ermöglicht es dem Entwicklungsteam, das "Warum" hinter der Anforderung zu verstehen.

Zusätzlich zu der User Story und den Akzeptanzkriterien könntest du weitere Informationen oder technische Details aus dem ursprünglichen Feature-Request hinzufügen, um sicherzustellen, dass das Team alle notwendigen Informationen hat.