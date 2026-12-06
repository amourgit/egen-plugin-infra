# EGEN Plugin Infra

Infrastructure de référence du système de plugins : registre OCI (zot / Harbor), Flux, OpenFGA (modèle et tests), NATS, Envoy, OpenBao (clés de signature, ADR-17), Kyverno, observabilité (Prometheus, OpenTelemetry, Perses, ADR-19) et profils `small` / `standard`.

- **Langage** : Infrastructure as code (YAML, Helm, Flux)
- **Visibilité** : public

## Règles de travail

- Source normative : [étude technique et architecture cible](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet) et son Annexe A (règles de développement).
- Décisions d'architecture : [registre des ADR](https://github.com/amourgit/Frontend-esm-framework/tree/main/docs/systeme-plugin-complet/adr) (tous signés). Toute dérogation passe par un nouvel ADR.
- Un ticket = une branche = une demande de fusion (< 600 lignes hors tests) ; commits citant l'identifiant du ticket.
- `main` protégée : CI verte obligatoire. Aucun secret dans le dépôt (gitleaks en CI).
- Licence : Apache-2.0.

## Notes issues de la phase 0

- Registre de référence des essais : **zot** (referrers OCI 1.1 confirmés). Le comportement de **Harbor** reste à confirmer.
- Signature : cosign v3 ; clés gérées par OpenBao (`transit`) en production (ADR-17).
