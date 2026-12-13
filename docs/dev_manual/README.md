# Spendenbasis entwickeln und testen

Der Fork liefert Odoo-19-Module aus dem Zweig `19.0-tiknas`. Prüfe vor Änderungen den Zweig und den in [ERP repos.yaml](../../../tiknas-erp/repos.yaml) eingetragenen Commit. Der Standardzweig des Remotes kann abweichen.

| Modul | Aufgabe | Regressionstests |
|---|---|---|
| [donation_base](../../donation_base/__manifest__.py) | Stammdaten, Produkte, Kontakte und Bescheinigungen auf Basis von `account` | [Bescheinigungen](../../donation_base/tests/test_donation_tax_receipt.py) |
| [donation](../../donation/__manifest__.py) | Spenden, Zahlungsarten, Validierung und Buchung auf Basis von `donation_base` | [Spendenfälle](../../donation/tests/test_donation.py) |

## Vorgehen

1. Reproduziere den Fehler mit dem betroffenen Modultest in einer leeren Odoo-19-Testdatenbank. Prüfe insbesondere den Buchungssatz und die Auswirkung auf Bescheinigungen. Verwende Testdaten.
2. Installiere auf dem isolierten Testsystem mit `odoo -d ngo_test -i donation --test-enable --test-tags /donation_base,/donation --stop-after-init`. Beide Modulverzeichnisse müssen im Add-on-Pfad liegen.
3. Wiederhole die Prüfung mit `-u donation_base,donation` anstelle von `-i donation`. Prüfe bei Übersetzungen die betroffenen Sprachdateien.
4. Übernimm einen geprüften Commit über einen gesonderten ERP-Pin. Das [ERP-Testverfahren](../../../tiknas-erp/docs/dev_manual/quality/TEST-AND-RELEASE.md) testet den festgelegten Stand. Lokale Änderungen am Fork gelangen erst über eine geänderte Quelle in diesen Lauf.

OCA-Modultexte bleiben unter `donation/readme/` und `donation_base/readme/`. Beachte die generierten Bereiche im Root-README sowie die Lizenzen in den Manifesten. Töpfe, Website, Antragsprüfung und Ortsdaten gehören zum [ERP](../../../tiknas-erp/docs/dev_manual/README.md) und den [Vuslat-Anforderungen](../../../vuslat/docs/dev_manual/README.md).

[Stand und Aufgaben](../../TODO.md) · [Infrastruktur](../../INFRA.md)
