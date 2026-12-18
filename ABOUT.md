---
status: active
updated: 2026-12-17
---

# DocuSeal (version Agence Rose)

Notre fork de DocuSeal (signature électronique, licence AGPL v3), branche `rose`, qui tourne en production pour
l'agence. Le but : signer les contrats depuis Rose OS avec le logo de l'agence, en gardant le fork au plus près de la
version officielle pour pouvoir le mettre à jour facilement.

## Infos clés

- Production : https://docuseal.os.agencerose.com (instance Test : docuseal.test.os.agencerose.com, arrêtée sauf pour
  tester une mise à jour). Hébergement et démarrage : `docs/infra.md` de l'app (`../rose-os/docs/infra.md`).
- Code : fork public GitHub `Eyga31/docuseal` (remote `origin`), branche `rose` ; projet d'origine
  `docusealco/docuseal` (remote `upstream`). La branche `master` suit l'original.
- Fiche technique du fork (fichiers modifiés, marqués « Ajout Agence Rose », et procédure de mise à jour) : `ROSE.md`.
- Ajouts : logo de l'entreprise (formulaires, mails, piste d'audit) et import d'un contrat PDF par l'API
  (`POST /api/templates/pdf`), utilisé par Rose OS.

## État actuel

- En production : DocuSeal 3.4.3 + ajouts Agence Rose (mise à jour du 14/12/2026).
- Prochaine étape : à chaque nouvelle version officielle, rebaser `rose`, tester sur l'instance Test, puis mettre à
  jour la version de base dans `ROSE.md`.

## Décisions

- 09/11/2026 Garder la mention DocuSeal dans l'interface, parce que les conditions additionnelles de la licence
  (LICENSE_ADDITIONAL_TERMS) l'imposent
- 09/11/2026 Ajouter le logo de l'entreprise et l'import PDF par l'API dans un fork (branche `rose`)
