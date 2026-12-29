---
name: grilling
description: "Mettre une idée, un plan ou une décision à l'épreuve par des séries de questions exigeantes. Seulement si l'utilisateur le demande : « cuisine-moi », « challenge mon idée », « teste mon plan »."
---

## Règles de cette boîte à outils (prioritaires sur le reste du guide)

- Répondre dans la langue de l'utilisateur, en français par défaut, sans jargon.
- Ne rien envoyer, publier, acheter ni installer d'autre sans son accord.
- Limiter chaque série à 5 questions.
- Chercher les faits soi-même ; ne lancer un sous-agent que si l'utilisateur l'accepte.

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
