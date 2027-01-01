# Une équipe de 7 agents pour une agence d'automatisation

Les consignes de sept agents Claude qui se partagent le travail d'une petite agence. Un agent = un projet Claude, avec ses instructions et ses fichiers de référence.

| Agent | Mission | Livrable |
|---|---|---|
| [1. CEO](agents/1-ceo.md) | Priorités de la semaine, relecture du travail des autres | Plan et décisions |
| [2. Catalogue & Offre](agents/2-catalogue-offre.md) | Automatisations utiles aux PME, tarifs, packs | Catalogue |
| [3. Prospection](agents/3-prospection.md) | Trouver des PME, préparer les emails | Fichier de leads, séquences |
| [4. Pipelines GitHub](agents/4-pipelines-github.md) | Pipelines open source et leurs licences | Bibliothèque documentée |
| [5. Site & Design](agents/5-site-design.md) | Site de l'agence | Maquettes, puis site |
| [6. Livraison](agents/6-livraison.md) | Modes d'emploi et interventions | Guides, checklists |
| [7. Data & Veille](agents/7-data-veille.md) | Chiffres et comparaison d'outils | Tableau de bord, notes |

```mermaid
flowchart TD
  CEO --> C[Catalogue & Offre]
  P4[Pipelines GitHub] --> C
  C --> S[Site & Design]
  C --> P[Prospection]
  S --> V((Client))
  P --> V
  V --> L[Livraison]
  L --> D[Data & Veille]
  D --> CEO
```

## Démarrer

1. Créer un projet Claude par agent, en commençant par CEO, Catalogue & Offre et Prospection : ce sont eux qui mènent à la première vente.
2. Coller le texte de la fiche dans les instructions du projet.
3. Ajouter les fichiers communs : [catalogue](https://github.com/Thomas-cfet/catalogue-automatisations-pme), grille de prix, ton de la marque.
4. Planifier ensuite ce qui se répète, comme un brief le lundi et une veille le jeudi.

## À régler avant de lancer

- **Emails de prospection.** En France, un email professionnel peut partir sans accord préalable si son objet concerne le métier du destinataire, s'il dit qui l'envoie et s'il permet de refuser gratuitement ([CNIL](https://www.cnil.fr/fr/cnil-direct/question/2002)). Aux Pays-Bas, il faut un accord préalable, même entre entreprises ([ACM](https://www.acm.nl/nl/verkoop-aan-consumenten/reclame-en-verleiden/spam-voorkomen-uw-reclame)).
- **Licences.** Un dépôt sans licence ne peut être ni réutilisé ni revendu.
- **Données des clients.** Accord écrit et contrat de sous-traitance (RGPD, article 28) : voir les [modèles](https://github.com/Thomas-cfet/modeles-contrats-automatisation).

Ces points sont des repères, pas un conseil juridique.

Le tableau de bord qui pilote cette équipe : [jarvis-agents-dashboard](https://github.com/Thomas-cfet/jarvis-agents-dashboard).

---

Projet de Thomas Coiffet, réalisé avec Claude.
