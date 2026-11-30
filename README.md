<div align="center">

# 📈 TradeAct

## Un signal ne vaut que s'il a été vérifié après coup.

Des modèles proposent, des agents débattent, des règles fixes protègent.<br>
Et un journal dit la vérité sur chaque signal, sans complaisance.

**Projet personnel de recherche et développement** · Utilisé au quotidien · Conçu par **ACT-IA**

</div>

<p align="center"><img src="captures/apercu.png" alt="Écran de décision" width="100%"></p>
<p align="center"><sub>L'écran de décision : une carte par valeur. TradeAct est un outil personnel : ce n'est ni un service, ni un conseil en investissement. Le code source reste privé.</sub></p>

---

## Pourquoi ce projet

La bourse est le terrain d'essai le plus exigeant qui soit pour un système d'aide à la décision. Les données sont bruitées, les erreurs coûtent, et la moindre fuite d'information dans un modèle donne des résultats flatteurs mais faux.

C'est donc mon laboratoire. J'y éprouve, sur des données réelles, les méthodes que je mets ensuite au service de mes clients : apprentissage automatique rigoureux, agents LLM encadrés, mesure honnête des résultats.

## Le principe

**Un faux signal coûte plus cher qu'un signal manqué. Toute l'architecture découle de cette phrase.**

<table>
<tr>
<td width="33%" valign="top" align="center">

### 🔍 Sourcé

Aucune affirmation sans source. Quand les sources sont minces, l'outil répond « information insuffisante ».<br>**Jamais d'hypothèse plausible.**

</td>
<td width="33%" valign="top" align="center">

### 🧪 Mesuré

Chaque signal est figé à sa création, puis confronté à ce que le prix a réellement fait.<br>**Le journal ne s'efface pas.**

</td>
<td width="33%" valign="top" align="center">

### 🛡️ Protégé

Taille de position et seuils de sortie viennent de règles fixes, lisibles et testées.<br>**Le risque n'est pas confié à un LLM.**

</td>
</tr>
</table>

## Le parcours d'un signal

| | Étape | Ce qui se passe |
|:---:|---|---|
| 1 | **Les données arrivent** | Cours, volumes et fondamentaux passent un contrôle qualité. Les fondamentaux sont pris tels qu'ils étaient connus le jour même, jamais corrigés après coup. |
| 2 | **Les modèles lisent** | Quatre modèles spécialisés (prix, forme des bougies, fondamentaux) sont combinés par un modèle arbitre, sur trois horizons : un jour, une semaine, un mois. |
| 3 | **Les agents débattent** | Un agent défend la hausse, un autre la baisse, un juge tranche. Les sources sont hiérarchisées : documents officiels d'abord, réseaux sociaux jamais moteurs. |
| 4 | **Les lectures fusionnent** | L'outil signale quand chiffres et récit convergent, et surtout quand ils divergent. Un score d'opportunité résume l'ensemble. |
| 5 | **Le risque cadre** | Seuil de sortie suggéré, distance au cours, perte maximale : calculés par des règles, pas par une opinion. |
| 6 | **Le journal vérifie** | Une fois l'horizon écoulé, le signal est comparé à la réalité. La mesure alimente les statistiques de l'outil. |

## À l'écran

<table>
<tr>
<td width="36%" valign="top">
<img src="captures/carte.png" alt="La carte d'une valeur" width="100%">
</td>
<td width="64%" valign="top">

**Une carte par valeur, tout se lit d'un coup d'œil.**

- **Concordance** : les lectures statistique et narrative vont-elles dans le même sens ?
- **Santé du secteur** : la valeur est replacée dans son secteur et dans son groupe de titres qui bougent ensemble.
- **Score d'opportunité** : la synthèse, avec le détail par horizon.
- **Potentiel** : l'écart entre le cours et la cible des analystes.
- **Investisseurs** : combien d'investisseurs suivis détiennent la valeur, et dans quel sens ils bougent.
- **Débat** : le dernier verdict, sa date, et un bouton pour le relancer.
- **Sortie** : le seuil suggéré, la distance et la perte maximale acceptée.

**L'outil affiche ses propres limites.** Sur cette carte, il écrit lui-même « pas de signal directionnel » et « score non validé dans ce régime ». Un outil qui sait dire qu'il ne sait pas vaut mieux qu'un outil toujours sûr de lui.

</td>
</tr>
</table>

## L'honnêteté comme principe d'architecture

> *Le plus difficile n'est pas de produire un signal. C'est de s'interdire de se raconter des histoires.*

- **Aucune fuite de données.** Les modèles sont évalués en avançant dans le temps, avec une période tampon et un jeu de contrôle gelé.
- **La quarantaine.** Sous un seuil de confiance, un signal n'est pas diffusé : il attend une revue manuelle, et expire s'il n'est pas traité.
- **Pas de conclusion sur du bruit.** Tant que le nombre de signaux mesurés est insuffisant, la statistique s'affiche « non significative », avec son intervalle de confiance.
- **Un registre des essais.** Chaque expérience reçoit un numéro définitif et n'est jamais réécrite. Plus d'un millier d'essais y sont consignés, réussis ou non.
- **Pas d'argent sur une intuition.** Aucune règle n'est engagée avant d'avoir fait ses preuves sur des séances qu'elle n'avait jamais vues.

## Ce qu'un LLM seul ne fait pas

| | Un LLM interrogé sur une valeur | TradeAct |
|---|---|---|
| **Les chiffres** | Récités de mémoire | Tirés des données de marché ou d'une source officielle |
| **Les sources** | Rarement citées | Obligatoires, hiérarchisées |
| **Le doute** | Masqué par l'aplomb | Affiché sur la carte |
| **Le risque** | Laissé à l'appréciation | Règles fixes, testées |
| **La vérité** | Jamais mesurée | Journal à boucle fermée |
| **Le coût** | À chaque question | Budget calculé : quelques centimes par analyse |

## Sentinelle, le service compagnon

*L'annonce qui compte, sur le téléphone en quelques instants.*

Service autonome qui surveille communiqués et dépôts réglementaires en quasi temps réel. Il les trie par règles explicables, sans LLM, et n'envoie que les alertes utiles sur Telegram, avec un plafond quotidien. Sobre par construction, il tourne sur un micro-serveur.

👉 [Voir la présentation de Sentinelle](https://github.com/actia-mickael/sentinelle-alertes-boursieres)

## Comment ça marche

```mermaid
flowchart TD
    A["Cours, volumes et fondamentaux"] --> Q["Contrôle qualité des données"]
    Q --> B["Quatre modèles spécialisés"]
    B --> C["Modèle arbitre"]
    N["Actualités et publications"] --> D["Débat : haussier contre baissier"]
    D --> J["Juge"]
    C --> F["Fusion : concordance ou divergence"]
    J --> F
    F --> S["Score d'opportunité"]
    S --> R["Gestion du risque par règles fixes"]
    R --> O["Aide à la décision"]
    O --> L["Journal : le signal était-il juste ?"]
    L -.-> B
```

## Sous le capot

| Couche | Choix |
|---|---|
| Modèles | LightGBM, empilement de modèles, Optuna, MLflow |
| Agents | Claude via le SDK Anthropic, orchestration LangGraph |
| Serveur | Python 3.12, FastAPI, SQLAlchemy 2.0 asynchrone, PostgreSQL 16 |
| Interface | React, TypeScript, flux temps réel |
| Ouverture | Connecteur MCP pour interroger l'outil depuis Claude, avec des droits par rôle |
| Exploitation | Docker Compose, JupyterLab pour la recherche |

## État du projet

Utilisé au quotidien et en évolution continue. Plus de 430 commits et 330 tests automatisés.

---

<div align="center">

### Ces méthodes, appliquées à votre métier ?

**Parlons-en : le premier échange ne coûte qu'un café.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mickaël_Moisan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mickael-moisan-42605774/)
[![E-mail](https://img.shields.io/badge/E--mail-mickael.moisan@act--ia.fr-D97757?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:mickael.moisan@act-ia.fr)

[Voir mes autres réalisations](https://github.com/actia-mickael)

<sub>© ACT-IA, Mickaël Moisan. Tous droits réservés. Ce dépôt est une présentation : il ne contient pas le code source.</sub>

</div>
