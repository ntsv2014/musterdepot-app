# Musterdepots (App)

Installierbare Web-App für die Musterdepots: https://ntsv2014.github.io/musterdepot-app/

Dieses Repo enthält nur den Code, keine Bestände. Bestände (`depots.json`) und Kurse (`data/kurse.json`, stündlich per Workflow) liegen im privaten Repo `ntsv2014/musterdepot`. Die App liest sie mit einem GitHub-Schlüssel (Fine-grained Token, nur Lesen), der nur im `localStorage` des Geräts liegt.

Zugänge, Geräte und Sperren verwaltet die App „Schlüssel“ (Repo `schluessel`), eingebunden über `/schluessel/wache.js`.
