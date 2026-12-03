# Acheter ou louer ? Simulateur immobilier

Simulateur qui compare, mois par mois, le patrimoine d'un ménage qui **achète sa résidence principale** à celui d'un ménage qui **reste locataire et place son apport**. Il prend en charge la revente anticipée, la mise en location du bien (avec sa fiscalité) et l'impôt sur la plus-value.

Le simulateur est un **fichier HTML autonome** : [`simulateur-achat-location.html`](simulateur-achat-location.html). Il ne dépend d'aucune bibliothèque externe ni d'aucun serveur. Les calculs et les graphiques (SVG) tournent entièrement dans le navigateur.

## Utilisation

Ouvrez `simulateur-achat-location.html` dans un navigateur récent (double-clic ou glisser-déposer). Aucune installation n'est nécessaire.

Pour le servir en local :

```bash
python3 -m http.server 8000
```

puis ouvrez <http://localhost:8000/simulateur-achat-location.html>.

## Paramètres

| Groupe | Paramètres |
|---|---|
| Financement | apport, prix du bien, durée et taux du prêt |
| Coûts courants | charges + taxe foncière, travaux et entretien, loyer de référence si pas d'achat |
| Marchés | rendement du placement (net), croissance de l'immobilier |
| Mise en location *(option)* | date de mise en location, loyer perçu, régime fiscal (nu réel, micro-foncier, meublé micro-BIC, LMNP au réel, sans impôt), tranche marginale d'imposition, gestion, GLI, PNO, entretien, rotation et vacance des locataires, frais de relocation, ameublement, comptabilité et CFE |
| Revente *(option)* | date de revente, frais de revente |
| Hypothèses complémentaires | frais de notaire, assurance emprunteur, indexation des loyers / charges / travaux, horizon d'analyse, comparaison à budget égal |

Chaque champ a une valeur par défaut, des bornes et, pour beaucoup, une aide contextuelle.

## Résultats

- **Verdict** et indicateurs clés : montant emprunté, dépense mensuelle, coût du crédit, écart de patrimoine à l'horizon.
- **Bilan de la revente** (si l'option est activée), plus-value et impôt compris.
- **Mensualités de l'achat** et **mise en location** (rendement brut, rendement net d'impôt, trésorerie mensuelle).
- **Graphiques** :
  - effort mensuel, année par année ;
  - placement de l'apport et des écarts mensuels ;
  - patrimoine net : acheter ou louer ;
  - gain de l'achat selon la date de revente, avec le **seuil de rentabilité**.
- Tableau annuel détaillé et note de méthode générée selon les options actives.

## Méthode (résumé)

- **Même apport, même budget.** Le locataire place tout son apport. L'acheteur paie d'abord les frais de notaire, puis une partie du bien. Chaque mois, celui des deux ménages qui dépense le moins place la différence au même taux : les deux sortent la même somme.
- **Patrimoine de l'acheteur** = valeur du bien revalorisée − capital restant dû + sommes placées.
  **Patrimoine du locataire** = apport placé + écarts placés, intérêts compris.
- **Prêt** amortissable à mensualités constantes ; assurance calculée sur le capital emprunté.
- **Placements** composés mensuellement, à un taux supposé **net** d'impôts et de frais.
- **Revente** à la valeur de marché, moins les frais ; remboursement anticipé sans pénalité. Ensuite, l'ancien propriétaire paie le loyer de référence.
- **Location** : loyers indexés, vacance à chaque rotation, frais de gestion et d'assurance. L'impôt est calculé chaque année au TMI + prélèvements sociaux (17,2 % en nu, 18,6 % en meublé), avec plafonds micro-foncier / micro-BIC, report des déficits au réel et amortissements LMNP.
- **Plus-value** : exonérée pour une résidence principale ; sinon 19 % + 17,2 %, avec abattements pour durée de détention, surtaxe au-delà de 50 000 € et réintégration des amortissements LMNP (règle 2025).
- **Non modélisé** : frais de garantie et de dossier, fiscalité des placements, inflation générale (montants en euros courants), imputation des déficits fonciers sur le revenu global.

Le détail complet est affiché dans la section méthode du simulateur.

## Enregistrer et partager

- **URL** : tous les paramètres sont recopiés dans l'ancre de l'URL (`#apport=300&prix=500&…`). Copier le lien suffit pour partager un scénario.
- **Configurations nommées** : *Enregistrer la configuration* les sauvegarde dans le `localStorage` du navigateur, avec un nom et un commentaire. *Mes configurations* permet de les rechercher, recharger ou supprimer.
- **Export / import** : les configurations s'exportent dans un fichier `.json` et se réimportent dans un autre navigateur ou sur un autre poste.

> Le `localStorage` est propre à chaque navigateur et à chaque origine. Une page ouverte en `file://` et la même page servie en `http://localhost` n'ont pas les mêmes configurations : utilisez l'export / import pour les transférer.

## Avertissement

Cet outil sert à comparer des scénarios. Ce n'est pas un conseil financier ou fiscal. Les règles fiscales (droit français) sont simplifiées et les seuils évoluent chaque année : vérifiez-les pour votre situation.
