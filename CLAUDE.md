# sk-bestellen

@../fcd/CLAUDE.md

Hierboven horen de gezamenlijke regels van fcd-labs te staan. Zie je ze niet, haal dan eerst `fcd` op naast deze repository (`git clone https://github.com/fcd-labs/fcd.git ../fcd`) en lees `../fcd/CLAUDE.md` voordat je iets wijzigt.

Het subproduct Bestellen van het product ShowKitchen, voor alle showcases (Demo, Classic, Ideal), met stubs voor keuken, bar en kassa. Eén eigenaar. Een showcase legt in zijn configuratie vast welke versie hij gebruikt.
De way of working staat in `../fcd-demo/fcd-demo.md`; stappen, gates, drempels en afwijkingen in de configuratie `../fcd-demo/fcd/`. De intent staat in `sk-1dp-mvp0.md`.

- Subproduct Bestellen: containers `bestellen-frontend` (Angular) en `bestellen-backend` (Kotlin, Ktor, Maven). Releasen doen we op het subproduct.
- Stubs `stub-kitchen`, `stub-bar`, `stub-cash-register`: losse containers, niet onderdeel van Bestellen. Visie: elk subproduct verzorgt een stub van zichzelf; tot keuken, bar en kassa eigen subproducten zijn, staan hun stubs hier. Ze rollen mee uit, maar worden niet gereleased. De drie stubs hebben dezelfde code: een wijziging gaat drie keer.
- Contract first: `contracts/order.openapi.yaml` (de bestelling naar de stubs) en `bestellen/contracts/` (frontend–backend). Datamodel first: `bestellen/menu/menu.schema.json`.
- Een menu wijzigen gaat via de pipeline (`bestellen/menu/menu.yaml`).
- Elke wijziging: een regel in `CHANGELOG.md`. Een security-actie: ook een regel in `SECURITY.md`, in dezelfde commit.
- Bouwen, testen en controleren: `../fcd-pipeline/fcd ci .` (feiten over dit product in `ci/steps.sh`; de rest in de configuratie van de showcase). Versies in `versions.env`, met de hand of `fcd bump`.
- `main` staat op Bestellen 1.0.0 met een bewuste fout (de start van de demo). De pre-push-hook is daardoor altijd rood. Overslaan (`--no-verify`) mag alleen bij enkel tekst, en na akkoord per push; bij code nooit.
