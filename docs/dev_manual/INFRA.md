# Betriebsgrenzen von Tiknas NGO

Dieses Repository liefert die Module [donation](../../donation/) und [donation_base](../../donation_base/) für Odoo 19. Es hat keinen eigenen Webdienst und keine eigene produktive Datenbank.

[Tiknas ERP](../../../tiknas-erp/docs/dev_manual/INFRA.md) bindet beide Module über einen festen Commit in [repos.yaml](../../../tiknas-erp/repos.yaml) in sein Image ein. Installation, Aktualisierung, Sicherung und Wiederherstellung folgen dem ERP-Verfahren. [Vuslat](../../../vuslat/docs/dev_manual/INFRA.md) dokumentiert die Zielumgebungen des Vereins.

Die [lokalen Modultests](README.md) laufen isoliert. Zugangsdaten, Spenderlisten und Sicherungen gehören nicht ins Repository.
