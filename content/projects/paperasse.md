---
name: Paperasse
status: Delivered
role: Projet personnel — conception & développement
order: 0
description: Un assistant RAG qui répond aux questions administratives des micro-entrepreneurs à partir des fiches officielles d'Entreprendre.Service-Public, cite ses sources et refuse les questions hors périmètre.
mission: "Construire de bout en bout un service LLM tel qu'on l'attend en production : en ligne, mesuré par un jeu d'évaluation, et dont je peux expliquer chaque brique."
problem: "Les réponses aux questions de micro-entrepreneur (TVA, facturation, CFE, cumul avec un salariat…) sont dispersées dans des centaines de fiches officielles. Un chatbot généraliste répond avec assurance, mais sans source et parfois avec des seuils faux : sur de l'administratif, une réponse non sourcée ne vaut rien."
method: "Ingestion du flux XML officiel « Entreprendre » (DILA, licence ouverte) et sélection des fiches utiles aux micro-entrepreneurs. Découpage par section de fiche, embeddings bge-m3 via Ollama, stockage dans PostgreSQL + pgvector. Recherche hybride écrite en SQL : similarité vectorielle et recherche plein texte en français, puis fusion des résultats. Génération avec Mistral Small, en streaming (Next.js + Vercel AI SDK), avec citation des fiches sources et refus explicite hors périmètre. Chaque requête est tracée dans Langfuse (coût, latence, tokens). Déploiement Docker + Caddy sur un VPS. Construit avec Claude Code selon une règle stricte : j'écris le cœur (découpage, recherche, prompt, évaluations), l'IA s'occupe de la plomberie (parsing, interface, déploiement)."
result: "En ligne. 96 % de réponses correctes sur un jeu d'évaluation de 47 questions tirées de cas réels : questions directes, multi-sources, formulées familièrement et hors périmètre. Coût et latence de chaque requête suivis dans Langfuse. Prochaine étape : exécuter les évaluations en CI."
tech:
  - TypeScript
  - Next.js
  - Vercel AI SDK
  - PostgreSQL
  - pgvector
  - Ollama
  - Mistral
  - Langfuse
  - Docker
  - Caddy
links:
  - label: Essayer Paperasse
    href: https://paperasse.duckdns.org/
images:
  - /projects/pasted-image-1798025320421.png
  - /projects/pasted-image-1798025616230.png
---
