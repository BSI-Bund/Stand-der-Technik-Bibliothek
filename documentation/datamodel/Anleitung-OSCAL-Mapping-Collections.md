# Anleitung: OSCAL-Mapping-Collections erstellen

**Stand:** 1. Dezember 2026 · **OSCAL-Version:** 1.2.3 · **Feldreferenz:** [Anhang: OSCAL-Felder](OSCAL-Felder-BSI.md#5-mapping-collection)

Eine Mapping Collection ordnet die Anforderungen eines Katalogs oder Profils denen eines anderen zu, z. B. die Maßnahmen aus Anhang A der ISO/IEC 27001 den Anforderungen des Kernels. Sie richtet sich an Organisationen, die solche Zuordnungen beitragen möchten. Eine allgemeine Einführung bietet die [OSCAL-Referenz des Mapping-Modells](https://pages.nist.gov/OSCAL-Reference/models/v1.2.3/mapping/json-outline/).

## 1. Überblick

Eine Mapping Collection verändert keine Anforderung. Sie hält nur fest, wie Anforderungen zweier Dokumente zueinander stehen:

```text
Quelle (Katalog oder Profil) ──[Beziehung]──▶ Ziel (Katalog oder Profil)
```

Jede einzelne Zuordnung liest sich als Satz: „Die Quelle ist [Beziehung] dem Ziel“. Die Richtung ist wichtig, denn `subset-of` und `superset-of` kehren sich um, wenn Sie Quelle und Ziel tauschen.

Für die Einreichung gelten die gemeinsamen Vorgaben aus dem [OSCAL-Feldanhang](OSCAL-Felder-BSI.md) und die Prüfschritte in [Abschnitt 6](#6-prüfen).

## 2. Vorbereitung

Legen Sie bereit:

| Was | Wo |
|---|---|
| NIST-Schema für Mapping Collections | [`oscal_mapping_schema.json` (1.2.3)](https://github.com/usnistgov/OSCAL/releases/download/v1.2.3/oscal_mapping_schema.json) |
| BSI-Overlay-Schema | [`documentation/schemas/bsi_oscal_overlay_schema.json`](../schemas/bsi_oscal_overlay_schema.json) |
| Quelle und Ziel | Kataloge oder Profile aus [`control_layer/`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/control_layer), z. B. [`Kernel/BSI-Stand-der-Technik-Kernel-catalog.json`](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json) |

Quelle und Ziel müssen in der Bibliothek liegen oder mit ihr aufgenommen werden. Ein externer Standard wie ISO/IEC 27001 braucht dafür einen eigenen OSCAL-Katalog, als Quelle. Der Katalog `ISO27001-AnnexA-catalog.json` steht in der öffentlichen Bibliothek noch aus.

### Drei Regeln für Bezeichner

1. **Übernehmen Sie `id` exakt aus Quelle und Ziel.** `id-ref` enthält die `id` der Anforderung, nicht ihr `label`. Im VPN-Profil hat die Anforderung mit der `id` `ARCH.2.2.1` das `label` `VPN.1.1`; einzutragen ist `ARCH.2.2.1`.
2. **Ergänzen Sie den `alt-identifier`.** Trägt die Anforderung im Katalog ein Prop `alt-identifier`, übernehmen Sie es an den Eintrag in `sources` oder `targets`. Über diese UUID bleibt die Zuordnung auch dann eindeutig, wenn sich die `id` einer Anforderung ändert.
3. **Rechnen Sie mit beiden ID-Formen.** Das Zielbild für Anforderungen ist `_<uuid>` als `id`, der Bestand verwendet noch überwiegend lesbare IDs wie `ASST.7.3`. Bauen Sie deshalb nie Logik auf die Form einer ID.

## 3. Aufbau

```text
mapping-collection
├── uuid            Kennung dieser Dokumentfassung
├── metadata        Titel, Identität, Urheber
├── provenance      Herkunft und Zweck der gesamten Sammlung
├── mappings[]      eine Zuordnung je Paar aus Quelle und Ziel
│   └── maps[]      die einzelnen Zuordnungen von Anforderungen
└── back-matter     Quellen und Ziele
```

`uuid`, `metadata`, `provenance` und `mappings` verlangt OSCAL. `back-matter` brauchen Sie, weil jedes `mapping` darauf verweist.

## 4. Schritt für Schritt

### Schritt 1: Datei anlegen

Legen Sie die Datei nach folgendem Muster ab:

```text
control_layer/Mappings/<Mapping-Kontext>/<Name>-mapping_collection.json
```

Die Endung `-mapping_collection.json` ist verbindlich, mit Unterstrich und in Kleinschreibung. Der Mapping-Kontext benennt das Paar, z. B. `ISO-27001-zu-Kernel`.

### Schritt 2: Identität festlegen

Wie bei Profilen gibt es zwei UUIDs, die sich unterscheiden müssen:

| Feld | Bedeutung | Änderung |
|---|---|---|
| `mapping-collection.uuid` | Diese Dokumentfassung | Neu bei **jeder** inhaltlichen Änderung |
| `metadata.document-ids[].identifier` | Das Dokument über alle Fassungen hinweg | **Nie** |

Verwenden Sie zufällige UUIDs der Version 4. `scheme` muss exakt `https://www.ietf.org/rfc/rfc9562` lauten. Vergeben Sie die neue `uuid` auch bei Änderungen von Hand ([Anhang, 1.7](OSCAL-Felder-BSI.md#17-kennungen-über-fassungen-hinweg)). Die UUIDs der `mappings` und `maps` bleiben über Versionen hinweg stabil, solange das Element dasselbe bleibt. Ressourcen-UUIDs sollten nach Möglichkeit erhalten bleiben. [Feldanhang §1.5](OSCAL-Felder-BSI.md#15-back-matterresources)

### Schritt 3: Metadaten füllen

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `title` | Sprechender Titel mit Quelle und Ziel | ja |
| `last-modified` | UTC, ganze Sekunden: `2026-11-25T12:00:00Z` | ja |
| `version` | Zeitstempel, `autosemver-…` oder frei gewählt, z. B. `1.0.0` ([Anhang, 1.4](OSCAL-Felder-BSI.md#14-metadata)) | ja |
| `oscal-version` | `1.2.3` | ja |
| `document-ids` | Siehe Schritt 2 | ja |
| `remarks` | Was die Sammlung abdeckt und was nicht | empfohlen |
| `roles`, `parties`, `responsible-parties` | Ihre Organisation als `party` vom Typ `organization` in der Rolle `creator` mit freigegebenem externem Funktionspostfach. [Feldanhang §1.4](OSCAL-Felder-BSI.md#14-metadata) | Bei Einreichung Pflicht |

Zulässige Eigenschaften in `metadata.props`:

| Name | `ns` | Inhalt | Status |
|---|---|---|---|
| `review-status` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | `draft`, oder das Prop weglassen | optional |
| `export-tool` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Interne Herkunftsangabe | optional |
| `language` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Sprache des Inhalts als ISO-639-1-Code, z. B. `de` oder `en` | empfohlen |
| `keywords` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Schlagwörter, kommagetrennt in einer Eigenschaft | optional |

Der Wert `approved` entsteht erst im Review des BSI, setzen Sie ihn nicht selbst.

### Schritt 4: Herkunft beschreiben

`provenance` beschreibt die gesamte Sammlung. Alle vier Felder sind Pflicht:

| Feld | Werte | Bedeutung |
|---|---|---|
| `method` | `human`, `automation`, `hybrid` | Von Hand erstellt, maschinell erzeugt, oder maschinell vorgeschlagen und von Menschen geprüft |
| `matching-rationale` | `syntactic`, `semantic`, `functional` | Abgleich nach Wortlaut, nach Bedeutung oder nach Wirkung |
| `status` | `complete`, `not-complete`, `draft`, `deprecated`, `superseded` | Bearbeitungsstand der Sammlung |
| `mapping-description` | Markup-Text | Zweck, Vorgehen und Leserichtung |

Die Werte sind fest vorgegeben. Freitext ist in `method`, `matching-rationale` und `status` nicht zulässig.

### Schritt 5: Quelle und Ziel einbinden

Legen Sie für Quelle und Ziel je eine Ressource in `back-matter` an:

```json
{
  "uuid": "9d0bee01-5961-4e77-8cc5-b5d416893928",
  "title": "BSI Stand der Technik Kernel",
  "document-ids": [
    {
      "scheme": "https://www.ietf.org/rfc/rfc9562",
      "identifier": "870cdae4-9c16-4e96-a357-40b02c02b34c"
    }
  ],
  "rlinks": [
    {
      "href": "https://raw.githubusercontent.com/BSI-Bund/Stand-der-Technik-Bibliothek/685defc38c3ecbe5534bee922244c4b105c7d218/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json",
      "media-type": "application/oscal.catalog+json"
    }
  ]
}
```

- `document-ids` übernehmen Sie aus den Metadaten der Quelle oder des Ziels. Darüber bleibt die Zuordnung auch nach einer neuen Fassung oder einem Umzug der Datei auffindbar.
- Das Beispiel verwendet die Rohdateien der öffentlichen Kataloge, festgelegt auf einen Commit. In der Bibliothek verwenden Sie relative Pfade. Aus `control_layer/Mappings/<Mapping-Kontext>/` führen `../../` nach `control_layer/`.
- Ist ein Profil Quelle oder Ziel, lautet `media-type` `application/oscal.profile+json`, und das rlink zeigt auf dessen `-profile.json`.

Danach legen Sie je Paar aus Quelle und Ziel ein `mapping` an, das auf diese Ressourcen verweist:

```json
{
  "uuid": "8969fd93-f58a-45f2-9d49-79c4802951b5",
  "source-resource": { "type": "catalog", "href": "#c5559e4a-8da6-4c0f-8e2f-1532d816ada4" },
  "target-resource": { "type": "catalog", "href": "#9d0bee01-5961-4e77-8cc5-b5d416893928" },
  "maps": [ ... ]
}
```

`type` ist `catalog` oder `profile`. Ordnen Sie eine Quelle mehreren Zielen zu, legen Sie je Ziel ein eigenes `mapping` in derselben Sammlung an. `method`, `matching-rationale` und `status` setzen Sie am `mapping` nur, wenn sie von `provenance` abweichen.

### Schritt 6: Anforderungen zuordnen

Jedes Element in `maps` ordnet eine oder mehrere Anforderungen der Quelle einer oder mehreren Anforderungen des Ziels zu:

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `uuid` | Stabile UUID | ja |
| `relationship` | Eine der Beziehungen unten | ja |
| `sources`, `targets` | Je mindestens ein Eintrag mit `type` und `id-ref` | ja |
| `confidence-score` | Wie sicher die Zuordnung ist | optional |
| `matching-rationale` | Nur wenn diese Zuordnung von `provenance` abweicht | optional |
| `props` | `method` im Namespace `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces`, wenn diese Zuordnung anders entstanden ist als die übrigen | optional |
| `remarks` | Begründung | empfohlen |

**Beziehungen:** Lesen Sie jede Zuordnung als „Quelle [Beziehung] Ziel“.

| `relationship` | Bedeutung |
|---|---|
| `equal-to` | Quelle und Ziel sind gleich, auch im Wortlaut. |
| `equivalent-to` | Quelle und Ziel fordern dasselbe, anders formuliert. |
| `subset-of` | Die Quelle ist im Ziel enthalten: Wer das Ziel erfüllt, erfüllt auch die Quelle, das Ziel fordert aber mehr. |
| `superset-of` | Die Quelle fordert mehr als das Ziel: Wer die Quelle erfüllt, erfüllt auch das Ziel. |
| `intersects-with` | Quelle und Ziel überschneiden sich, jede fordert auch etwas, das die andere nicht fordert. |
| `no-relationship` | Quelle und Ziel wurden verglichen und haben nichts gemeinsam. |

Begründen Sie `subset-of`, `superset-of` und `intersects-with` in `remarks`: Was fehlt auf welcher Seite?

**Mehrere Anforderungen in einer Zuordnung:** Stehen in `targets` mehrere Anforderungen, gilt die Beziehung zwischen der Quelle und diesen Anforderungen zusammen. Stehen die einzelnen Anforderungen in unterschiedlicher Beziehung zur Quelle, legen Sie je Paar eine eigene Zuordnung an.

**Einträge in `sources` und `targets`:**

```json
{
  "type": "control",
  "id-ref": "ASST.7.3",
  "props": [
    { "name": "alt-identifier", "value": "7dc77e01-b62b-4e7f-bb4c-d9c67551d8fa" }
  ]
}
```

`type` ist `control` für eine Anforderung oder `statement` für einen Statement-Part. `alt-identifier` steht ohne `ns`, genau wie im Katalog.

**Konfidenz:** `confidence-score` enthält entweder einen Anteil von 0 bis 1, z. B. `{ "percentage": 0.7 }`, oder eine Kategorie, z. B. `{ "category": "high" }`. Zulässige Kategorien sind `high`, `medium`, `low` und `unspecified`.

## 5. Vollständiges Beispiel

Das Beispiel ordnet drei identische Anforderungen aus dem Anwenderkatalog Grundschutz++ ihren Vorlagen im Kernel zu. Vergeben Sie bei eigener Verwendung neue UUIDs für Dokument, Mappings, Maps und Ressourcen. Übernehmen Sie die Kennungen von Quell- und Zielkatalog sowie der referenzierten Anforderungen aus den jeweiligen Metadaten und Controls.

```json
{
  "mapping-collection": {
    "uuid": "ad9c9af0-e444-4c15-b14f-ce13ec7c6f73",
    "metadata": {
      "title": "Grundschutz++ zu Stand der Technik Kernel (Auszug Löschung)",
      "last-modified": "2026-11-25T12:00:00Z",
      "version": "1.0.0",
      "oscal-version": "1.2.3",
      "document-ids": [
        {
          "scheme": "https://www.ietf.org/rfc/rfc9562",
          "identifier": "4c3dce11-d7e2-461b-82b1-06652baedd61"
        }
      ],
      "props": [
        {
          "name": "review-status",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "draft"
        }
      ],
      "roles": [
        {
          "id": "creator",
          "title": "Creator"
        }
      ],
      "parties": [
        {
          "uuid": "7f6d0c54-2a1e-4c3b-9e57-3d1b8a6f4c21",
          "type": "organization",
          "name": "Beispiel-Community e. V.",
          "email-addresses": [
            "oscal@example.org"
          ]
        }
      ],
      "responsible-parties": [
        {
          "role-id": "creator",
          "party-uuids": [
            "7f6d0c54-2a1e-4c3b-9e57-3d1b8a6f4c21"
          ]
        }
      ],
      "remarks": "Zeigt ausgewählte identische Anforderungen zu Löschung und Aufbewahrung in beiden Katalogen."
    },
    "provenance": {
      "method": "human",
      "matching-rationale": "syntactic",
      "status": "complete",
      "mapping-description": "Vergleich ausgewählter Anforderungen im Anwenderkatalog Grundschutz++ mit ihren Vorlagen im Kernel."
    },
    "mappings": [
      {
        "uuid": "8969fd93-f58a-45f2-9d49-79c4802951b5",
        "source-resource": {
          "type": "catalog",
          "href": "#c5559e4a-8da6-4c0f-8e2f-1532d816ada4"
        },
        "target-resource": {
          "type": "catalog",
          "href": "#9d0bee01-5961-4e77-8cc5-b5d416893928"
        },
        "maps": [
          {
            "uuid": "0b3cbc8d-4f4c-40e7-9017-f0b98bda924d",
            "relationship": "equal-to",
            "sources": [
              {
                "type": "control",
                "id-ref": "ASST.7.3",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "7dc77e01-b62b-4e7f-bb4c-d9c67551d8fa"
                  }
                ]
              }
            ],
            "targets": [
              {
                "type": "control",
                "id-ref": "ASST.7.3",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "7dc77e01-b62b-4e7f-bb4c-d9c67551d8fa"
                  }
                ]
              }
            ],
            "confidence-score": {
              "category": "high"
            },
            "props": [
              {
                "name": "method",
                "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
                "value": "automation"
              }
            ]
          },
          {
            "uuid": "75ee3a8f-7a23-4125-b3f4-e19711c213ca",
            "relationship": "equal-to",
            "sources": [
              {
                "type": "control",
                "id-ref": "ASST.7.3.1",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "93178616-6931-48e6-aee7-d51742868d4f"
                  }
                ]
              }
            ],
            "targets": [
              {
                "type": "control",
                "id-ref": "ASST.7.3.1",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "93178616-6931-48e6-aee7-d51742868d4f"
                  }
                ]
              }
            ],
            "confidence-score": {
              "percentage": 0.7
            }
          },
          {
            "uuid": "1dcb20f2-b77b-4218-8846-150e164b1f64",
            "relationship": "equal-to",
            "sources": [
              {
                "type": "control",
                "id-ref": "ASST.7.2",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "2574ffa3-fa96-4eed-8a9a-e67216d499d9"
                  }
                ]
              }
            ],
            "targets": [
              {
                "type": "control",
                "id-ref": "ASST.7.2",
                "props": [
                  {
                    "name": "alt-identifier",
                    "value": "2574ffa3-fa96-4eed-8a9a-e67216d499d9"
                  }
                ]
              }
            ]
          }
        ]
      }
    ],
    "back-matter": {
      "resources": [
        {
          "uuid": "c5559e4a-8da6-4c0f-8e2f-1532d816ada4",
          "title": "Anwenderkatalog Grundschutz++",
          "document-ids": [
            {
              "scheme": "https://www.ietf.org/rfc/rfc9562",
              "identifier": "ebe77c16-3ddc-42ce-8d53-eff5b6e23334"
            }
          ],
          "rlinks": [
            {
              "href": "https://raw.githubusercontent.com/BSI-Bund/Stand-der-Technik-Bibliothek/685defc38c3ecbe5534bee922244c4b105c7d218/control_layer/Grundschutz%2B%2B/Grundschutz%2B%2B-resolved_catalog.json",
              "media-type": "application/oscal.catalog+json"
            }
          ]
        },
        {
          "uuid": "9d0bee01-5961-4e77-8cc5-b5d416893928",
          "title": "BSI Stand der Technik Kernel",
          "document-ids": [
            {
              "scheme": "https://www.ietf.org/rfc/rfc9562",
              "identifier": "870cdae4-9c16-4e96-a357-40b02c02b34c"
            }
          ],
          "rlinks": [
            {
              "href": "https://raw.githubusercontent.com/BSI-Bund/Stand-der-Technik-Bibliothek/685defc38c3ecbe5534bee922244c4b105c7d218/control_layer/Kernel/BSI-Stand-der-Technik-Kernel-catalog.json",
              "media-type": "application/oscal.catalog+json"
            }
          ]
        }
      ]
    }
  }
}
```

## 6. Prüfen

Prüfen Sie die Datei gegen das NIST-Schema und das [BSI-Overlay](../schemas/bsi_oscal_overlay_schema.json). Prüfen Sie zusätzlich die Metaschema-Regeln für OSCAL 1.2.3 und die Auflösbarkeit der Referenzen.

Die Schemata prüfen nicht alles. Gehen Sie deshalb auch diese Punkte durch:

- [ ] `mapping-collection.uuid` ist neu und unterscheidet sich von der `document-id`.
- [ ] `oscal-version` ist `1.2.3`. `last-modified` ist aktuell und in UTC mit ganzen Sekunden und `Z`. Im Zeitstempelmodus stimmt `version` damit überein.
- [ ] Für die Einreichung ist das freigegebene externe Funktionspostfach der urhebenden Organisation angegeben.
- [ ] Jedes `source-resource.href` und `target-resource.href` hat eine Ressource in `back-matter`, und jedes rlink führt zu einer vorhandenen Datei.
- [ ] Jede Ressource von Quelle und Ziel trägt deren `document-id`.
- [ ] Jedes `id-ref` kommt in Quelle oder Ziel exakt so vor, und jeder `alt-identifier` gehört zu dieser Anforderung.
- [ ] Die Leserichtung stimmt: `subset-of` und `superset-of` sind nicht vertauscht.
- [ ] `subset-of`, `superset-of` und `intersects-with` sind in `remarks` begründet.
- [ ] UUIDs kommen im Dokument nur einmal vor.

## 7. Aufnahme in die Bibliothek

Wenden Sie sich an stand-der-technik@bsi.bund.de, um Ihre Mapping Collection in die Bibliothek aufnehmen zu lassen. Das genaue Vorgehen stimmen wir dann mit Ihnen ab.

## 8. Häufige Fehler

| Symptom | Ursache | Behebung |
|---|---|---|
| `provenance` unvollständig | `method`, `matching-rationale`, `status` oder `mapping-description` fehlt | Alle vier Felder ergänzen |
| `matching-rationale` ungültig | Freitext statt eines der drei Werte | `syntactic`, `semantic` oder `functional` eintragen |
| `method` ungültig | Alte Werte wie `manual` oder `auto` | `human`, `automation` oder `hybrid` eintragen |
| Quelle oder Ziel nicht auflösbar | Keine Ressource zur `#uuid` oder falscher relativer Pfad | `back-matter` und Pfad prüfen |
| Anforderung nicht gefunden | `label` statt `id` in `id-ref` | `id` aus dem Katalog übernehmen |
| Zuordnung nach neuer Katalogfassung falsch | `id` einer Anforderung hat sich geändert | `alt-identifier` an jedem Eintrag ergänzen |
| Namespace falsch | Alter, falsch geschriebener oder fremder `ns` an einer BSI-Eigenschaft wie `review-status` oder `method` | Wert aus [Anhang, Abschnitt 1.3](OSCAL-Felder-BSI.md#13-namespaces) verwenden |
