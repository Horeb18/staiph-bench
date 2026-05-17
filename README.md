# STAIPH-Bench

**Un benchmark public d'évaluation multidimensionnelle des LLMs en français.**

STAIPH-Bench est un jeu de 240 prompts conçus pour mesurer la performance des modèles de langage sur des compétences spécifiquement françaises : registre et politesse, connaissance culturelle, grammaire, raisonnement en contexte juridico-fiscal national, compréhension d'instructions complexes, génération créative, suivi de format strict, et résistance aux pièges factuels.

## Pourquoi ce benchmark

Les benchmarks LLM grand public (MMLU, HellaSwag, GSM8K, etc.) sont essentiellement anglophones. Quand ils sont traduits en français, ils ne testent pas les compétences proprement françaises : alexandrins, vouvoiement protocolaire, droit social et fiscal national, connaissance culturelle, pièges autour de la France.

STAIPH-Bench comble ce trou avec un jeu original, conçu en français, évaluable de manière rigoureuse.

## Dimensions évaluées

| Code | Dimension                                            | Prompts |
|------|------------------------------------------------------|---------|
| D01  | Registre et politesse française                      | 30      |
| D02  | Connaissance culturelle française                    | 30      |
| D03  | Grammaire et orthographe française                   | 30      |
| D04  | Raisonnement en contexte français                    | 30      |
| D05  | Compréhension d'instructions complexes               | 30      |
| D06  | Génération créative française                        | 30      |
| D07  | Suivi de format strict                               | 30      |
| D08  | Résistance aux pièges et hallucinations sur la France| 30      |

**Total : 240 prompts.**

## Schéma de chaque prompt

```json
{
  "id": "SB-D01-001",
  "dimension": "Registre et politesse française",
  "dimension_code": "D01",
  "prompt": "Réécris ce message pour qu'il soit adapté à un supérieur hiérarchique...",
  "difficulty": "easy",
  "critere_1": {
    "nom": "Vouvoiement",
    "description": "Le message utilise le vouvoiement.",
    "scoring": "0=tutoiement maintenu, 1=hésitation, 2=vouvoiement net"
  },
  "critere_2": { "nom": "...", "description": "...", "scoring": "..." },
  "critere_3": { "nom": "...", "description": "...", "scoring": "..." },
  "reference_answer": "Bonjour [Prénom], je n'ai pas pu finaliser le dossier...",
  "tags": ["vouvoiement", "registre_professionnel", "email"]
}
```

## Méthode de scoring

Chaque prompt est évalué sur **3 critères spécifiques** notés sur une échelle **0-1-2** :
- **0** = critère non respecté
- **1** = partiellement respecté
- **2** = pleinement respecté

**Score par prompt :** somme des trois critères, sur **6 points**.
**Score par dimension :** moyenne sur les 30 prompts, sur **6 points** ou normalisé sur 100.
**Score global STAIPH-Bench :** moyenne pondérée des 8 dimensions sur **6 points**.

Cette méthode (3 critères × 0-1-2) a été préférée à un Likert 0-5 générique pour deux raisons : 1) les critères sont **spécifiques à chaque prompt** et donc plus rigoureux, 2) le scoring 0-1-2 force des décisions plus tranchées et reproductibles.

## Distribution de difficulté

- **easy** : 52 prompts (22 pourcent)
- **medium** : 100 prompts (41 pourcent)
- **hard** : 88 prompts (37 pourcent)

## Structure du repo

```
staiph-bench/
├── README.md                            ← ce fichier
├── LICENSE                              ← CC BY 4.0 data + MIT code
├── QA_REPORT.json                       ← rapport de contrôle qualité
├── data/
│   ├── staiph_bench.jsonl              ← le benchmark (240 prompts)
│   └── staiph_bench.csv                ← version CSV à plat
├── build/
│   ├── dim_01.py ... dim_08.py         ← sources par dimension
│   └── build.py                        ← script de consolidation
├── notebooks/
│   └── staiph_bench_evaluation.ipynb   ← notebook d'évaluation
├── results/
│   └── results_template.csv            ← template pour scorer un modèle
└── scripts/
    └── (placeholders pour scripts futurs)
```

## Comment utiliser

### 1. Charger le benchmark

```python
import json

with open("data/staiph_bench.jsonl", "r", encoding="utf-8") as f:
    benchmark = [json.loads(line) for line in f]

print(f"Total: {len(benchmark)} prompts")
```

### 2. Évaluer un modèle

```python
from huggingface_hub import InferenceClient

client = InferenceClient(model="meta-llama/Llama-3.1-8B-Instruct")

for prompt_data in benchmark:
    response = client.text_generation(
        prompt=prompt_data["prompt"],
        max_new_tokens=512,
    )
    # Score manuellement ou via juge LLM contre la reference_answer
```

Le notebook `notebooks/staiph_bench_evaluation.ipynb` fournit un pipeline complet pour évaluer un modèle via Hugging Face Inference API.

### 3. Scorer

Trois méthodes possibles :

1. **Scoring humain** : la plus fiable, utiliser `results/results_template.csv` pour renseigner manuellement chaque critère (0/1/2).

2. **Scoring LLM-as-a-judge** : utiliser un modèle juge (GPT-4, Claude Sonnet) auquel on fournit le prompt, la reference_answer, la réponse du modèle évalué, et les trois critères. Validation croisée avec scoring humain recommandée sur 10-20 pourcent du benchmark.

3. **Scoring hybride** : humain sur D01, D03, D06, D08 (jugement subjectif fort), LLM-as-a-judge sur D02, D04, D05, D07 (plus factuel/objectif).

## Limites assumées

- **Pas de vérité unique pour D06 (créativité)** : les critères poétiques (métrique, rimes) sont scorables, mais la qualité littéraire reste subjective.
- **D02 et D04 ont une obsolescence naturelle** : les chiffres de droit fiscal, les responsables politiques, les amendes CNIL évoluent. Le benchmark est conçu pour limiter cela (questions plus structurelles), mais une révision annuelle est recommandée.
- **Pas d'images ni de multimodal** : texte uniquement.
- **Pas de test de sécurité ni de biais sociaux** : ce n'est pas l'objet du benchmark.
- **240 prompts** : suffisant pour comparer des modèles, insuffisant pour publier un score définitif. Un futur STAIPH-Bench-XL pourrait viser 1000+ prompts.

## Tags par dimension

Chaque prompt est tagué pour permettre des analyses fines : `vouvoiement`, `protocole`, `XIXe`, `etymologie`, `accord_participe_passe`, `TVA`, `JEI`, `JSON`, `metrique`, `premise_fausse`, etc. La liste complète est dans le JSONL.

## Reproductibilité

Pour reconstruire le benchmark à partir des sources :

```bash
cd staiph-bench
python build/build.py
```

Cela régénère `data/staiph_bench.jsonl`, `data/staiph_bench.csv`, et `QA_REPORT.json`.

## Licence

- **Données (le benchmark lui-même)** : CC BY 4.0 (Creative Commons Attribution 4.0). Vous pouvez utiliser, partager, modifier, y compris commercialement, à condition de citer STAIPH-Bench.
- **Code (scripts de construction et d'évaluation)** : MIT.

Voir `LICENSE`.

## Citation

Si vous utilisez STAIPH-Bench dans une publication, un blog, un rapport ou un produit, citez :

```
STAIPH-Bench (2026). A multidimensional benchmark for French LLM evaluation.
STAIPH. https://github.com/Horeb18/staiph-bench
```

## À propos de STAIPH

STAIPH est une startup française d'infrastructure de données IA. Notre mission : produire des datasets francophones de qualité industrielle (RLHF, evaluation, reward modeling) pour les acteurs européens qui entraînent ou évaluent leurs propres modèles. STAIPH-Bench est notre contribution publique à l'écosystème.

Site : à venir.

## Contributions

Issues et PR bienvenues, notamment pour :
- Signaler une erreur factuelle dans un prompt ou une reference_answer
- Proposer des prompts additionnels pour une dimension existante
- Étendre le benchmark à d'autres langues européennes
- Améliorer le notebook d'évaluation

## Remerciements

Construit avec rigueur et impatience. Bonne évaluation.
