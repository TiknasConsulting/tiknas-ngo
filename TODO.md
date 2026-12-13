# Stand und Aufgaben des Spenden-Forks

Stand vom 12. Dezember 2026 auf `19.0-tiknas`.

- [x] Der im [ERP festgelegte Commit](../tiknas-erp/repos.yaml) entspricht `da9bf1d` mit türkischer Übersetzung für `donation` und `donation_base`. Beide Manifeste führen die Version `19.0.1.0.0`.
- [ ] [Test-Workflow](.github/workflows/test.yml) prüfen. Pull Requests nach `19.0-tiknas` sind berücksichtigt, ein direkter Push auf diesen Zweig startet den Testlauf derzeit nicht.
- [ ] Vor Ablösung des Forks prüfen, ob der gewählte OCA-Stand die Migration auf Odoo 19 und beide türkischen Übersetzungen enthält. Erst nach geprüfter Installation und Aktualisierung den ERP-Pin umstellen.

Vuslat-spezifische Arbeit steht im [Vuslat-Arbeitsstand](../vuslat/TODO.md). Die [Modultests](docs/dev_manual/README.md) und das [ERP-Verfahren](../tiknas-erp/docs/dev_manual/README.md) beschreiben die Nachweise.
