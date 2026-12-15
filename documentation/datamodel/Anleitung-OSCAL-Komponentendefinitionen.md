# Anleitung: OSCAL-Komponentendefinitionen erstellen

**Stand:** 1. Dezember 2026 · **OSCAL-Version:** 1.2.3 · **Feldreferenz:** [Anhang: OSCAL-Felder](OSCAL-Felder-BSI.md)

Eine Komponentendefinition beschreibt wiederverwendbar, wie ein Produkt, ein Dienst, eine Richtlinie oder ein Prozess Anforderungen umsetzt. Diese Anleitung zeigt, wie Sie eine solche Datei erstellen.

## 1. Überblick

Eine Komponentendefinition bezieht sich immer auf einen vorhandenen Katalog:

```text
Quellkatalog ──▶ Profil ──▶ aufgelöster Katalog ◀── Komponentendefinition
```

Sie geben je Anforderung an, wie die Komponente sie umsetzt. Sie ändern dabei keine Anforderung: Texte und Auswahl gehören in den [Katalog oder das Profil](Anleitung-OSCAL-Profile.md).

Für die Einreichung gelten die gemeinsamen Vorgaben aus dem [OSCAL-Feldanhang](OSCAL-Felder-BSI.md) und die Prüfschritte in [Abschnitt 7](#7-prüfen).

## 2. Vorbereitung

| Was | Wo |
|---|---|
| NIST-Schema für Komponentendefinitionen | [`oscal_component_schema.json` (1.2.3)](https://github.com/usnistgov/OSCAL/releases/download/v1.2.3/oscal_component_schema.json) |
| BSI-Overlay-Schema | [`documentation/schemas/bsi_oscal_overlay_schema.json`](../schemas/bsi_oscal_overlay_schema.json) |
| Taxonomie-Vokabulare | Dateien `L1-…csv` bis `L4-…csv` (Veröffentlichung steht noch aus) |
| Bezugskatalog | Ein aufgelöster Katalog, z. B. [IT-Grundschutz++](https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/blob/main/control_layer/Grundschutz++/Grundschutz++-resolved_catalog.json); bei Produkten ohne Profil ein Quellkatalog |

Wählen Sie als Bezug den **aufgelösten Katalog**, wenn es zum Thema ein Profil gibt: Nur dort stehen Auswahl, Parameterwerte und angepasste Hinweise fertig zusammen. Basiert Ihre Arbeit auf einem neuen Profil, muss dessen aufgelöster Katalog zuerst vorliegen ([Anleitung für Profile, Abschnitt 9](Anleitung-OSCAL-Profile.md#9-der-aufgelöste-katalog)).

## 3. Aufbau

```text
component-definition
├── uuid                            Kennung dieser Dokumentfassung
├── metadata                        Titel, Identität, Geltungsbereich, Urheber
├── import-component-definitions    (optional) andere Definitionen einbinden
├── components[]                    die Komponenten
│   └── control-implementations[]   Umsetzung je Bezugskatalog
│       └── implemented-requirements[]   Umsetzung je Anforderung
├── capabilities[]                  (optional) Fähigkeiten aus mehreren Komponenten
└── back-matter                     Bezugskataloge und weitere Quellen
```

## 4. Schritt für Schritt

### Schritt 1: Datei anlegen

```text
implementation_layer/<Produkt-oder-Thema>/<Name>-component_definition.json
```

Die Endung `-component_definition.json` ist verbindlich, mit Unterstrich und in Kleinschreibung.

### Schritt 2: Identität festlegen

Wie bei Profilen gibt es zwei UUIDs, die sich unterscheiden müssen:

| Feld | Bedeutung | Änderung |
|---|---|---|
| `component-definition.uuid` | Diese Dokumentfassung | Neu bei **jeder** inhaltlichen Änderung |
| `metadata.document-ids[].identifier` | Das Dokument über alle Fassungen hinweg | **Nie** |

Für die `document-id` ist eine UUID der Version 4 Pflicht, und `scheme` muss exakt `https://www.ietf.org/rfc/rfc9562` lauten. Vergeben Sie die neue `uuid` auch bei Änderungen von Hand ([Anhang, 1.7](OSCAL-Felder-BSI.md#17-kennungen-über-fassungen-hinweg)).

Die UUIDs der Komponenten, `control-implementations` und `implemented-requirements` bleiben über Versionen hinweg stabil, solange das Element dasselbe bleibt. Ressourcen-UUIDs sollten nach Möglichkeit erhalten bleiben. [Feldanhang §1.5](OSCAL-Felder-BSI.md#15-back-matterresources)

### Schritt 3: Metadaten füllen

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `title` | Sprechender Titel | ja |
| `last-modified` | UTC, ganze Sekunden: `2026-11-04T12:00:00Z` | ja |
| `version` | Zeitstempel, `autosemver-…` oder frei gewählt, z. B. `1.0.0` ([Anhang, 1.4](OSCAL-Felder-BSI.md#14-metadata)) | ja |
| `oscal-version` | `1.2.3` | ja |
| `document-ids` | Siehe Schritt 2 | ja |
| `remarks` | Beschreibung der Definition und ihrer Grenzen, nicht leer | ja |
| `roles`, `parties`, `responsible-parties` | Ihre Organisation als `party` vom Typ `organization` in der Rolle `creator` mit freigegebenem externem Funktionspostfach. [Feldanhang §1.4](OSCAL-Felder-BSI.md#14-metadata) | Bei Einreichung Pflicht |

Zulässige Eigenschaften in `metadata.props`:

| Name | `ns` | Inhalt | Status |
|---|---|---|---|
| `scope` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | `#<uuid>` der Ressource des Bezugskatalogs | empfohlen |
| `scope_target_audience` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Zielgruppe als Freitext, ein Prop | empfohlen |
| `scope_implements_norm` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Umgesetzte Norm | optional |
| `scope_product` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Betrachtetes Produkt | empfohlen |
| `review-status` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | `draft`, oder das Prop weglassen | optional |
| `language` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Sprache des Inhalts als ISO-639-1-Code, z. B. `de` oder `en` | empfohlen |
| `keywords` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Schlagwörter, kommagetrennt in einer Eigenschaft | optional |
| `export-tool` | `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` | Interne Herkunftsangabe | optional |

Andere BSI-Eigenschaften sind in `metadata` nicht zulässig, auch `scope_security_level` nicht.

### Schritt 4: Komponenten beschreiben

Eine Datei kann mehrere Komponenten enthalten. Schneiden Sie sie so, dass jede für sich verständlich und wiederverwendbar ist: Bei Keycloak sind das etwa Realm, Admin Console und die OIDC/OAuth2-Endpunkte.

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `uuid` | Stabile UUID | ja |
| `type` | Einer der Typen unten | ja |
| `title` | Name der Komponente | ja |
| `description` | Was die Komponente ist und leistet | ja |
| `purpose` | Einzeiler zum Zweck | optional |
| `control-implementations` | Mindestens ein Eintrag | ja |
| `props` | Taxonomie, siehe unten | empfohlen |
| `responsible-roles` | Verantwortliche | optional |
| `links`, `remarks` | Verweise und Ergänzungen | optional |

**Typen:** `software`, `hardware`, `service`, `policy`, `process-procedure`, `plan`, `guidance`, `standard`, `validation`, `physical`, `interconnection`.

**Taxonomie:** Ordnen Sie die Komponente mit den vier Props `Taxonomy-L1` bis `Taxonomy-L4` ein. Sie verwenden den Namespace `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` oder die URL des jeweiligen Vokabulars und Werte aus den vier `L1-` bis `L4-`Vokabularen. Die Werte im Beispiel veranschaulichen den Aufbau, bis die Vokabulare veröffentlicht sind. Andere BSI-Eigenschaften sind auf Komponenten nicht zulässig.

**Verantwortliche:** Jede `role-id` in `responsible-roles` muss in `metadata.roles` definiert sein, und jede UUID in `party-uuids` in `metadata.parties`. Das vollständige Beispiel in [Abschnitt 6](#6-vollständiges-beispiel) dient als Vorlage. Vergeben Sie eigene Dokument- und Elementkennungen und tragen Sie die stabile UUID Ihrer Organisation ein. Übernehmen Sie die Dokumentkennung des Bezugskatalogs aus dessen Metadaten.

### Schritt 5: Bezugskatalog einbinden

Legen Sie je Bezugskatalog eine Ressource in `back-matter` an:

```json
{
  "uuid": "2b9d4e70-c1a6-4f83-a5e2-7c60f3d81b96",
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
}
```

- `document-ids` übernehmen Sie aus dem Bezugskatalog.
- Innerhalb der Bibliothek ist `href` ein relativer Pfad. Liegt Ihre Datei außerhalb, verwenden Sie die URL der Datei im öffentlichen Repository, festgelegt auf einen Commit. `main` als Verweis ist nicht zulässig, weil sich der Inhalt dahinter ändert.
- Nicht zulässig sind `attachment:`-Verweise und erfundene Pfade wie `../profile-<uuid>.json`.
- `hashes` ist optional und nur mit `"algorithm": "MD5"` zu verwenden. Bei aufgelösten Katalogen lassen Sie die Prüfsumme weg, weil das BSI diese Datei neu erzeugen kann.

Verweisen Sie in `control-implementations[].source` und im Prop `scope` auf diese Ressource: `#2b9d4e70-c1a6-4f83-a5e2-7c60f3d81b96`.

### Schritt 6: Umsetzungen beschreiben

Legen Sie je Komponente und Bezugskatalog eine `control-implementation` an:

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `uuid` | Stabile UUID | ja |
| `source` | `#<uuid>` der Ressource | ja |
| `description` | Überblick, wie die Komponente diese Anforderungen unterstützt | ja |
| `implemented-requirements` | Mindestens ein Eintrag | ja |
| `set-parameters` | Parameterwerte für alle Anforderungen dieser Gruppe | optional |
| `links` | Quellen und Verweise | optional |

Eigene BSI-Eigenschaften sind auf dieser Ebene nicht zulässig.

Für jede Anforderung, zu der Sie etwas aussagen, legen Sie ein `implemented-requirement` an:

| Feld | Vorgabe | Pflicht |
|---|---|---|
| `uuid` | Stabile UUID | ja |
| `control-id` | Exakt die `id` der Anforderung im Bezugskatalog | ja |
| `description` | Die Umsetzung, nicht leer | ja |
| `props` | Nur `config-commands` | optional |
| `links` | Belege mit `rel: reference` | empfohlen |
| `set-parameters` | Parameterwerte nur für diese Anforderung | optional |
| `statements` | Umsetzung je Statement-Teil | optional |
| `remarks` | Grenzen und Verantwortung der Betreibenden | optional |

**`control-id` richtig setzen.** Für NIST-konformes OSCAL übernehmen Sie die tatsächliche `id` der Anforderung aus der Bezugsquelle, z. B. `ASST.7.2`. Die BSI-Kriterien für OSCAL-Artefakte akzeptieren alternativ `_{alt-identifier}`. Dabei folgt auf den Unterstrich der unveränderte UUID-Wert des Props `alt-identifier` der Anforderung. Der Alias muss eindeutig auflösbar sein. Er erfüllt die NIST-Referenzregel, wenn er zugleich die tatsächliche `id` der Anforderung ist. Für `param-id` gilt die tatsächliche `id` des Parameters in der Bezugsquelle.

**`description` schreiben:** Formulieren Sie im Präsens als Ist-Zustand. Der Text muss zusammen mit den Parameterwerten alles enthalten, was ein Audit zur Konformitätsprüfung braucht. Verwenden Sie Begriffe aus den Vokabularen, nicht deren Synonyme. Unterstützt eine Komponente eine Anforderung nur teilweise, sagen Sie das offen, und nennen Sie in `remarks`, was bei den Betreibenden verbleibt.

**`config-commands` nutzen:** Das Prop enthält einen Befehl oder Konfigurationsausschnitt und steht im Namespace `https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces`. Setzen Sie für variable Teile Platzhalter wie `<HOME_REGION>` ein, und tragen Sie keine Zugangsdaten ein.

**Parameter setzen:** `set-parameters` enthält `param-id` und `values`. OSCAL erlaubt zusätzlich `remarks`. Ein Eintrag am `implemented-requirement` gilt vor einem Eintrag an der `control-implementation`. Das Feld `label` ist hier in OSCAL nicht erlaubt.

**`statements` nutzen:** Sinnvoll, wenn eine Anforderung Teilaussagen hat, die Sie getrennt behandeln wollen. `statement-id` ist die `id` des Statement-Parts im Katalog, z. B. `ASST.7.2_stm` im veröffentlichten Anwenderkatalog Grundschutz++. Übernehmen Sie die ID aus dem Bezugskatalog. Jedes Statement braucht `uuid` und `description`. BSI-Eigenschaften sind dort nicht zulässig.

### Schritt 7: Belege eintragen

Verlinken Sie Dokumentation mit `links`. Das `href` zeigt auf eine Ressource in `back-matter`:

```json
"links": [
  { "href": "#6e3a9c15-d07b-4e62-b8f4-1a5c7d2e9f03", "rel": "reference" }
]
```

## 5. Optionale Strukturen

### Fähigkeiten (`capabilities`)

Eine Fähigkeit fasst mehrere Komponenten zu einer Funktion zusammen, die erst gemeinsam entsteht:

```json
"capabilities": [
  {
    "uuid": "<uuid>",
    "name": "Datensicherung mit Offsite-Kopie",
    "description": "Sicherung und Replikation in ein zweites Rechenzentrum.",
    "incorporates-components": [
      { "component-uuid": "<uuid einer Komponente>", "description": "Erstellt die Sicherung." }
    ]
  }
]
```

Eine Fähigkeit kann eigene `control-implementations` im selben Aufbau wie eine Komponente tragen.

### Andere Definitionen einbinden

Mit `import-component-definitions` nutzen Sie Komponenten einer anderen Definition mit:

```json
"import-component-definitions": [
  { "href": "#<uuid einer Ressource in back-matter>" }
]
```

Die Ressource benennt die andere Datei und trägt deren `document-ids`.

## 6. Vollständiges Beispiel

Das Beispiel wurde gegen das NIST-Schema 1.2.3, das BSI-Overlay und die Referenzen zum veröffentlichten Anwenderkatalog Grundschutz++ geprüft.

```json
{
  "component-definition": {
    "uuid": "8c5e1a3f-b726-4d09-93f1-e04a6d7c2b58",
    "metadata": {
      "title": "Restic Datensicherung",
      "last-modified": "2026-11-04T12:00:00Z",
      "version": "1.0.0",
      "oscal-version": "1.2.3",
      "document-ids": [
        {
          "scheme": "https://www.ietf.org/rfc/rfc9562",
          "identifier": "d4f27b86-1e93-4c05-a7d6-92b0e5c3f418"
        }
      ],
      "props": [
        {
          "name": "scope",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "#2b9d4e70-c1a6-4f83-a5e2-7c60f3d81b96"
        },
        {
          "name": "scope_target_audience",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Betreibende von Linux-Servern"
        },
        {
          "name": "scope_product",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "restic ab Version 0.17"
        },
        {
          "name": "review-status",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "draft"
        },
        {
          "name": "language",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "de"
        },
        {
          "name": "keywords",
          "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
          "value": "Datensicherung, Löschung, restic"
        }
      ],
      "roles": [
        {
          "id": "creator",
          "title": "Creator"
        },
        {
          "id": "maintainer",
          "title": "Maintainer"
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
      "remarks": "Beschreibt, wie restic die Anforderungen an Aufbewahrung und Löschung von Sicherungen unterstützt. Die Festlegung der Fristen bleibt Aufgabe der Betreibenden."
    },
    "components": [
      {
        "uuid": "f70b2c94-6e1d-4a38-b5c7-30d9e8a4f162",
        "type": "software",
        "title": "restic",
        "description": "restic ist eine Open-Source-Software für verschlüsselte, deduplizierte Datensicherungen.",
        "purpose": "Erstellt und verwaltet Sicherungen von Dateien.",
        "props": [
          {
            "name": "Taxonomy-L1",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "Recover"
          },
          {
            "name": "Taxonomy-L2",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "Resilience & Recovery"
          },
          {
            "name": "Taxonomy-L3",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "Recovery Technology"
          },
          {
            "name": "Taxonomy-L4",
            "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
            "value": "Backup & Recovery"
          }
        ],
        "responsible-roles": [
          {
            "role-id": "maintainer",
            "party-uuids": [
              "7f6d0c54-2a1e-4c3b-9e57-3d1b8a6f4c21"
            ]
          }
        ],
        "control-implementations": [
          {
            "uuid": "19e6d3a8-4f70-4b2c-8a95-c7f1e2d0b364",
            "source": "#2b9d4e70-c1a6-4f83-a5e2-7c60f3d81b96",
            "description": "Die Anforderungen werden durch Aufbewahrungsregeln von restic unterstützt.",
            "set-parameters": [
              {
                "param-id": "asst.7.2-prm1",
                "values": [
                  "zehn Jahre"
                ]
              }
            ],
            "implemented-requirements": [
              {
                "uuid": "a2c84f17-93e6-4d5b-b071-6d8e1f3c5a29",
                "control-id": "ASST.7.2",
                "description": "restic löscht Sicherungen nach der konfigurierten Aufbewahrungsregel. Der Befehl wird regelmäßig zeitgesteuert ausgeführt.",
                "props": [
                  {
                    "name": "config-commands",
                    "ns": "https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces",
                    "value": "restic forget --keep-yearly 10 --prune"
                  }
                ],
                "links": [
                  {
                    "href": "#6e3a9c15-d07b-4e62-b8f4-1a5c7d2e9f03",
                    "rel": "reference"
                  }
                ],
                "remarks": "Die Frist muss zur Aufbewahrungsregel der Organisation passen."
              }
            ]
          }
        ]
      }
    ],
    "back-matter": {
      "resources": [
        {
          "uuid": "2b9d4e70-c1a6-4f83-a5e2-7c60f3d81b96",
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
          "uuid": "6e3a9c15-d07b-4e62-b8f4-1a5c7d2e9f03",
          "title": "restic-Dokumentation: Removing snapshots",
          "rlinks": [
            {
              "href": "https://restic.readthedocs.io/en/stable/060_forget.html"
            }
          ]
        }
      ]
    }
  }
}
```

## 7. Prüfen

Prüfen Sie die Datei gegen das NIST-Schema und das [BSI-Overlay](../schemas/bsi_oscal_overlay_schema.json). Prüfen Sie zusätzlich die Metaschema-Regeln für OSCAL 1.2.3 und die Auflösbarkeit der Referenzen.

Das Overlay meldet fehlende `remarks`, fehlende `document-ids`, leere Beschreibungen, Komponenten ohne `control-implementation` und BSI-Eigenschaften an falscher Stelle. Prüfen Sie außerdem von Hand:

- [ ] `component-definition.uuid` ist neu und unterscheidet sich von der `document-id`.
- [ ] `oscal-version` ist `1.2.3`. `last-modified` ist aktuell und in UTC mit ganzen Sekunden und `Z`. Im Zeitstempelmodus stimmt `version` damit überein.
- [ ] Für die Einreichung ist das freigegebene externe Funktionspostfach der urhebenden Organisation angegeben.
- [ ] Jedes `source` und `scope` führt über `back-matter` zu einer vorhandenen Datei.
- [ ] Jede `param-id` und `statement-id` stimmt exakt mit der Bezugsquelle überein. Jede `control-id` ist die tatsächliche Control-ID oder der nach den BSI-Kriterien für OSCAL-Artefakte eindeutig auflösbare Control-Alias.
- [ ] Jedes `#<uuid>` hat eine Ressource, jede `role-id` eine Rolle, jede Party-UUID eine `party`.
- [ ] Jede `description` beschreibt die Umsetzung im Präsens und ist prüfbar.
- [ ] Keine Zugangsdaten in `config-commands`.

## 8. Aufnahme in die Bibliothek

Wenden Sie sich an stand-der-technik@bsi.bund.de, um Ihre Komponentendefinition in die Bibliothek aufnehmen zu lassen. Das genaue Vorgehen stimmen wir dann mit Ihnen ab.

## 9. Häufige Fehler

| Symptom | Ursache | Behebung |
|---|---|---|
| `metadata.remarks` oder `document-ids` fehlt | BSI-Pflichtfeld | Ergänzen |
| Leere `implemented-requirement`-Beschreibung | Platzhalter nicht ersetzt | Text ergänzen oder Eintrag entfernen |
| Quelle nicht auflösbar | Falscher Pfad oder `attachment:` | Pfad zur echten Datei eintragen |
| Anforderung nicht in der Quelle | `control-id` fehlt im Bezugskatalog oder `label` statt `id` | `id` prüfen; Anforderung gegebenenfalls dem Profil hinzufügen |
| BSI-Eigenschaft an falscher Stelle | z. B. Taxonomie an `implemented-requirement` | An die zulässige Stelle verschieben |
| Eigenschaft `Keywords` gemeldet | Alte Schreibweise (großgeschrieben, Platzhalter-Namespace) | `keywords` mit `ns: https://github.com/BSI-Bund/Stand-der-Technik-Bibliothek/tree/main/documentation/namespaces` verwenden |
| `label` in `set-parameters` | Nicht Teil von OSCAL an dieser Stelle | Entfernen |
