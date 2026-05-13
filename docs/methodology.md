# Méthode AI Makers

> Comment on construit nos skills, et pourquoi cette approche fonctionne.

## Le principe : "Eat your own dog food"

Chez AI Makers, **on ne vend pas un skill qu'on n'utilise pas nous-mêmes**. Chaque skill listé dans ce dépôt a été :

1. **Construit pour résoudre un problème réel** chez AI Makers
2. **Testé en interne** pendant plusieurs semaines sur nos propres process
3. **Itéré** jusqu'à atteindre une fiabilité production
4. **Documenté** pour être déployé chez nos clients

Si un skill ne nous fait pas gagner du temps à nous, on ne le propose pas.

## Le cycle de vie d'un skill

```
1. PROBLÈME RÉEL identifié en interne
        ↓
2. PROTOTYPE rapide (Claude API + scripting)
        ↓
3. UTILISATION INTERNE pendant 2-4 semaines
        ↓
4. ITÉRATION sur les frictions réelles
        ↓
5. DOCUMENTATION (cette fiche)
        ↓
6. DÉPLOIEMENT CLIENT (adaptation au contexte)
        ↓
7. ITÉRATION CONTINUE avec retours client
```

## Pourquoi cette approche fonctionne

### 1. Aucun skill théorique
Tous nos skills résolvent un problème qu'on a vécu nous-mêmes. Pas de "ça pourrait être cool" — uniquement du "on en avait besoin tous les jours".

### 2. Battle-tested avant de vendre
Quand on vous propose un skill, il a déjà tourné des semaines en interne. Pas de bugs surprises chez le client.

### 3. Adaptation, pas application
Chaque déploiement client implique une adaptation au contexte (charte, ICP, ton, outils). Ce n'est jamais du copier-coller.

### 4. Documentation actionnable
Cette bibliothèque GitHub est la documentation publique. La doc interne est encore plus poussée — accessible aux clients en mission.

## Notre stack technique

- **LLMs** : Claude API (Sonnet 4.6 + Opus 4.7), GPT-4, Gemini 3 Pro
- **Orchestration** : n8n (cloud + self-hosted)
- **Génération images** : Gemini 3 Flash Image, Nano Banana
- **Génération HTML/PPTX** : Pretext, PptxGenJS
- **Recherche web** : Perplexity API, Exa, Firecrawl
- **MCP servers** : Notion, Gmail, Google Calendar, Stripe, Linear

## Notre méthode de déploiement chez un client

Voir [how-to-deploy.md](how-to-deploy.md) pour les détails du processus.

---

**Contact** : [othmane@aimakers.fr](mailto:othmane@aimakers.fr) · [aimakers.fr](https://aimakers.fr)
