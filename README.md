<div align="center">

# 📈 TradeAct

### Aide à la décision boursière : les statistiques proposent, les agents débattent, le risque tranche.

Projet personnel de recherche et développement · **ACT-IA**

</div>

> **Ceci est une présentation.** Le code source reste privé. TradeAct est un outil personnel : ce n'est ni un service, ni un conseil en investissement.

<p align="center"><img src="captures/apercu.png" alt="Écran de décision" width="100%"></p>
<p align="center"><sub>L'écran de décision : une carte par valeur, avec concordance des signaux, score d'opportunité, potentiel et seuil de sortie suggéré.</sub></p>

---

## Pourquoi ce projet

La bourse est le terrain d'essai le plus exigeant qui soit pour un système d'aide à la décision. Les données sont bruitées, les erreurs coûtent, et la moindre fuite d'information dans un modèle donne des résultats flatteurs mais faux.

C'est donc mon laboratoire. J'y éprouve, sur des données réelles, les méthodes que je mets ensuite au service de mes clients : apprentissage automatique rigoureux, agents LLM encadrés, mesure honnête des résultats.

## Ce que fait l'outil

- 🔢 **Une lecture statistique.** Quatre modèles spécialisés (prix, forme des bougies, fondamentaux) sont combinés par un modèle arbitre.
- 🗣️ **Un débat contradictoire.** Un agent défend la hausse, un autre la baisse, un juge tranche. Chaque argument doit citer sa source.
- 🔀 **Une fusion des deux lectures.** L'outil signale quand chiffres et récit convergent, et surtout quand ils divergent.
- 🛡️ **Une gestion du risque sans IA.** Taille de position et seuils de sortie sont calculés par des règles fixes, lisibles et testées.
- 📓 **Un journal à boucle fermée.** Chaque signal est réévalué après coup : l'outil sait dire quand il s'est trompé.
- 🧭 **Des groupes de titres qui bougent ensemble**, pour repérer les concentrations cachées d'un portefeuille.

## Comment ça marche

```mermaid
flowchart TD
    A["Cours, volumes et fondamentaux"] --> B["Quatre modèles spécialisés"]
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

## Ce qui fait la différence

| | |
|---|---|
| **Aucune fuite de données** | Les modèles sont évalués en avançant dans le temps, avec une période tampon et un jeu de contrôle gelé. |
| **Des données à leur date** | Les fondamentaux sont utilisés tels qu'ils étaient connus le jour même, jamais corrigés après coup. |
| **Des agents tenus en laisse** | Sans source citée, l'argument est rejeté. Le débat ne s'engage que si le cas le mérite. |
| **Le risque n'est pas confié à un LLM** | Les règles de protection sont déterministes. |
| **Des résultats mesurés** | Chaque signal est suivi avec son intervalle de confiance, pas avec une impression. |
| **Un contrôle qualité à l'entrée** | Les données de marché douteuses sont détectées et signalées dès leur arrivée. |

## Sentinelle, le service compagnon

*L'annonce qui compte, sur le téléphone en quelques instants.*

Service autonome qui surveille communiqués et dépôts réglementaires en quasi temps réel. Il les trie par règles explicables, sans LLM, et n'envoie que les alertes utiles sur Telegram, avec un plafond quotidien. Sobre par construction, il tourne sur un micro-serveur.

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
