# Analyse Newsletter + Blog + SEO — Captain Marketing
*Session du 2026-06-12 — données Kit (50 derniers envois), Ghost (30 derniers articles), Google Search Console (90 jours, via navigateur), DataForSEO (mots-clés positionnés France).*

> ⚠️ GA4 inaccessible cette session : le token Google local a expiré (`invalid_rapt`) et la navigation vers analytics.google.com est bloquée. Pour réactiver les MCP `analytics-mcp` et `gsc-mcp` : `gcloud auth application-default login`.

---

## 1. Newsletter (Kit) — ce qui marche

**Santé globale (90 jours)** : 45,9 % d'ouverture moyenne, 6,8 % de clic, 0,33 % de désabonnement, 0,43 % de bounce. Liste : 1 257 abonnés actifs (+222 nouveaux depuis le 01/01, −80 départs, net +142, ≈ +26/mois net).

### Top éditions par taux de clic
| Édition | Date | OR | CTR | Clics |
|---|---|---|---|---|
| Ton système complet pour vendre avec l'IA | 26/02 | 48,6 % | **13,3 %** | 932 |
| Quelle IA faut-il utiliser ? | 12/03 | **51,6 %** | 11,6 % | 560 |
| 13 questions pour sauver tes appels de vente | 02/04 | 48,2 % | 11,4 % | 764 |
| Les lead magnets sont morts | 30/10 | **53,6 %** | 10,8 % | 529 |
| Comment optimiser ton profil LinkedIn avec l'IA | 19/02 | 51,1 % | 9,8 % | 626 |
| Comment Hacker le cerveau de tes audiences ? | 18/12 | 46,1 % | 9,3 % | 688 |
| Les 13 Lois du Marketing Viral | 06/11 | 50,0 % | 9,3 % | 468 |
| Comment analyser tes conversations commerciales | 09/04 | 48,9 % | 9,1 % | 653 |

### Patterns gagnants
1. **Vente/prospection augmentée par l'IA** = le cluster le plus cliqué (système de vente IA, appels commerciaux, profil LinkedIn).
2. **Listes numérotées** dans l'objet (13 questions, 13 lois, 9 trucs) : OR systématiquement ≥ 48 %.
3. **Objets "polarisants/contrariens"** ("Les lead magnets sont morts") : meilleur OR de la période.
4. **Objets vagues/storytelling** ("Tout commence par un problème", "kalimera") : OR les plus bas (38,8 % / 45,7 %) et CTR faibles.

### Signaux d'alerte
- **Le CTR s'érode** : 8–13 % de février à mi-avril → 3–6 % depuis fin avril → 2,9 % le 11/06. L'OR reste correct : le sujet est lu mais ne fait plus cliquer (moins de liens ? contenus moins "ressource" ?).
- **Les renvois aux non-ouvreurs ont disparu** depuis le 01/02. Ils ajoutaient ~100–120 ouvertures par édition (OR 15–22 % sur ~700 destinataires). À réactiver.
- **Croissance lente** : 40 nouveaux/mois bruts pour 14 départs. Le blog (4,3 k clics SEO/90 j) convertit peu vers la newsletter.

---

## 2. Blog (Ghost + GSC 90 jours)

**Totaux GSC** : 4 310 clics, 236 000 impressions, CTR 1,8 %, position moyenne 10,1. 212 pages indexées / 267 non indexées (à investiguer).

### Top pages (clics / impressions / CTR / position)
| Page | Clics | Imp. | CTR | Pos |
|---|---|---|---|---|
| /linkedin-claude-systeme-posts-ia/ | 631 | 8 291 | 7,6 % | 5,2 |
| /mcp-claude-liste-complete/ | 505 | 10 592 | 4,8 % | 6,2 |
| /provoquer-sa-chance/ | 311 | 23 535 | 1,3 % | 4,9 |
| /21-newsletters-marketing/ | 294 | 7 857 | 3,7 % | 7,8 |
| /veille-intelligence-artificielle-guide/ | 268 | 9 388 | 2,9 % | 7,3 |
| /prompt-auditer-profil-linkedin-ia/ | 240 | 5 050 | 4,8 % | 7,0 |
| /pourquoi-utiliser-claude/ | 169 | 6 472 | 2,6 % | 7,6 |
| /prompts-chatgpt-prospection-b2b/ | 151 | 6 033 | 2,5 % | 6,0 |
| /build-in-public/ | 115 | 4 834 | 2,4 % | 12,6 |
| /skills-claude-guide-complet/ | 94 | 3 210 | 2,9 % | 6,9 |

### Requêtes dominantes
"build in public" (99 clics), "captain marketing", "the next big shit", puis un **cluster Claude massif** : liste mcp claude, claude mcp list, meilleurs connecteurs claude, claude linkedin, skill claude linkedin, audit seo claude… → **la marque devient une référence "Claude pour le marketing" en France.**

### Opportunités SEO chiffrées (quick wins)
| Page / mot-clé | Constat | Action |
|---|---|---|
| /tendances-marketing-2026/ | 18 896 imp., CTR 0,1 %, pos 8 | Réécrire title/meta + rafraîchir |
| /creation-contenu/ | 11 550 imp., CTR 0,3 %, pos 16,5 | Refonte + maillage interne |
| "prompte chat gpt" (vol 8 100) | pos 71 sur /prompt-chatgpt-optimise/ | Refonte complète du guide prompts |
| "use ia / cas usage ia" (vol 6 600) | pos 14 sur /cas-usage-ia/ | Mise à jour pour passer top 10 |
| "marketing 4p" (vol 2 900) | pos 47 (et pos 21 sur "marketing mix 4p") | Enrichir /marketing-mix/ |
| /9-techniques-prompting-ia/ | pos 14,2, 3 031 imp. | Mise à jour 2026 |
| /provoquer-sa-chance/ | 23 535 imp., CTR 1,3 % seulement | Title plus cliquable + CTA newsletter |
| "substack c'est quoi" (vol 1 000) | pos 22 | Rafraîchir le guide Substack |

### Mots-clés déjà gagnés (à défendre)
build in public (pos 1), creation content (pos 2), loi de cunningham (pos 2), provoquer la chance (pos 2), top newsletter (pos 3), niche marketing (pos 3), effet google (pos 3), hooks marketing (pos 3), design system (pos 10), mcp claude (pos 8), prompting (pos 7).

---

## 3. Diagnostic croisé

1. **Le cluster "Claude pour le marketing" est ton moteur** : il domine le SEO émergent ET les meilleures newsletters. Personne d'autre ne tient ce créneau en FR.
2. **Le cluster "vente/prospection IA" fait cliquer la newsletter** mais est sous-exploité côté blog (le batch de 5 articles "transcriptions" du 09/06 arrive à point — à pousser en newsletter et maillage).
3. **Grosse audience "frameworks/psycho marketing"** (chance, Cunningham, Dunning-Kruger, SWOT, RICE) : trafic SEO durable, peu concurrentiel, bon réservoir d'abonnés si CTA newsletter présent.
4. **Fuite dans le funnel** : 4,3 k clics SEO/trimestre → ~40 abonnés/mois. Les pages à fort trafic n'ont probablement pas d'aimant à abonnés contextualisé.
5. **Le CTR newsletter baisse depuis fin avril** : revenir aux formats "ressource + lien" (système, template, prompt à copier) qui faisaient 9–13 %.

---

## 4. Les 50 idées de contenus

**Légende** : 📰 = article blog, ✉️ = newsletter, 📰✉️ = les deux. ⭐ = priorité (impact attendu fort, données à l'appui).

### A. Cluster Claude / MCP / Skills (ton moteur SEO + newsletter)
1. ⭐📰✉️ Les meilleurs MCP marketing pour Claude — mise à jour trimestrielle de la liste (505 clics/90 j, requêtes en croissance)
2. ⭐📰 Claude Code pour marketeurs non-tech : le guide de démarrage pas à pas
3. ⭐📰✉️ 10 Skills Claude à installer pour ton marketing (cas d'usage + captures)
4. 📰 Comment créer ton propre Skill Claude (tutoriel complet)
5. ⭐📰✉️ Claude vs ChatGPT vs Gemini pour le marketing B2B : le comparatif 2026 ("Quelle IA utiliser ?" = 51,6 % OR / 11,6 % CTR)
6. 📰 Claude Projects vs Skills vs MCP : lequel utiliser pour quel besoin ?
7. 📰 Connecter Claude à Google Analytics et Search Console : tuto MCP complet
8. 📰✉️ Mon audit SEO 100 % Claude Code : la méthode mise à jour (requête "audit seo claude" CTR 35 %)
9. 📰 Construire un agent IA marketing autonome : cas pratique de A à Z
10. ✉️ Série "Le MCP de la semaine" : un connecteur testé + cas d'usage par édition

### B. Cluster LinkedIn × IA (page #1 du blog : 631 clics, pos 5,2)
11. ⭐📰 Optimiser son profil LinkedIn avec l'IA : la méthode 2026 (fusion/maj des 2 articles existants, 240+13 clics)
12. ⭐📰✉️ 30 jours de posts LinkedIn avec Claude : système + résultats chiffrés
13. 📰 Prospection LinkedIn augmentée : le workflow complet IA (commentaires, DM, suivi)
14. 📰 Newsletter LinkedIn vs Substack vs Kit : où publier en 2026 ? (requête "linkedin vs substack newsletter" existante)
15. 📰✉️ 50 hooks LinkedIn qui fonctionnent + le prompt générateur ("hooks marketing" pos 3)

### C. Cluster vente / prospection IA (meilleurs CTR newsletter : 9–13 %)
16. ⭐✉️📰 Le système complet pour vendre avec l'IA v2 (la v1 = record absolu : 932 clics)
17. ✉️ Pousser le batch "transcriptions d'appels" du 09/06 en série newsletter 3 épisodes
18. ⭐📰✉️ La checklist PDF "13 questions de découverte B2B" en lead magnet téléchargeable (édition à 764 clics)
19. 📰 Cold email B2B avec l'IA : séquence complète + templates à copier
20. 📰 CRM + IA : enrichir, scorer et relancer ses leads automatiquement
21. 📰 Construire son ICP à partir de vrais calls clients (méthode + prompts)
22. 📰✉️ Persona synthétique : tester son offre sur des clients simulés avant de lancer (maj de l'article d'avril)

### D. Quick wins SEO (impressions massives à convertir)
23. ⭐📰 Refonte /tendances-marketing-2026/ : nouveau title/meta + maj (18,9 k impressions gâchées à 0,1 % CTR)
24. ⭐📰 Refonte /creation-contenu/ : "Création de contenu avec l'IA : le guide 2026" (11,5 k imp., pos 16,5)
25. ⭐📰 Refonte du guide prompts ChatGPT ("prompte chat gpt" : 8 100 recherches/mois, pos 71)
26. 📰 Cas d'usage IA en entreprise : 25 exemples concrets par métier ("use ia" : 6 600 vol., pos 14)
27. 📰 Marketing mix : enrichir l'article 4P/4M pour "marketing 4p" (2 900 vol., pos 47)
28. 📰 Maj /9-techniques-prompting-ia/ → "Prompting 2026 : 12 techniques" (pos 14,2)
29. 📰 Maj guide Substack ("substack c'est quoi" : 1 000 vol., pos 22)
30. 📰 GEO : comment faire citer sa marque par ChatGPT, Perplexity et Google AI Overviews
31. 📰 SEO programmatique avec Claude Code : générer 50 pages propres
32. 📰 Étude de marché avec ChatGPT/Claude : méthode + prompts (requête existante pos 22)

### E. Newsletter growth & méta-contenu (cluster /21-newsletters/ + build in public)
33. ⭐📰✉️ Comment je suis passé de 0 à 1 250 abonnés : tous les chiffres (build in public = requête #1, 99 clics)
34. 📰 Maj "21 newsletters marketing à suivre" → édition 2026-2027 (294 clics, pos 7,8)
35. 📰✉️ Les lead magnets en 2026 : ce qui marche encore, ce qui est mort (record OR 53,6 %)
36. 📰 Kit (ex-ConvertKit) : le guide complet en français (quasi aucun contenu FR sérieux)
37. ✉️ Édition "coulisses" trimestrielle : stats blog + newsletter en transparence totale
38. 📰✉️ La séquence de bienvenue parfaite : 5 emails décortiqués + templates

### F. Build in public / marque personnelle (pos 1 Google à capitaliser)
39. ⭐📰 Maj majeure /build-in-public/ : 12 mois de bilan chiffré (115 clics, pos 12,6 → viser top 5)
40. 📰✉️ Solopreneur augmenté : ma stack IA complète 2026 (outils, coûts, workflows)
41. 📰 Stratégie de marque personnelle avec l'IA (maillage avec l'article branding du 08/06)

### G. Psycho & frameworks marketing (longue traîne SEO qui convertit)
42. 📰 20 biais cognitifs actionnables en marketing (le méta-guide, maillage vers Cunningham/Google/Dunning-Kruger)
43. 📰 Série "Effets psycho" : effet de simple exposition, effet IKEA, effet von Restorff (1 article court/mois)
44. 📰 Le méta-guide des frameworks : RICE, JTBD, SWOT, OKR — lequel pour quoi (regroupe 4 pages existantes)
45. 📰 La loi de Parkinson appliquée au marketing (format court éprouvé type /loi-de-cunningham/, pos 2)

### H. Formats newsletter pour relancer le CTR
46. ⭐✉️ Revenir au format "1 ressource cliquable" : chaque édition contient un asset à télécharger/copier (prompts, template, skill) — c'est ce qui faisait 9–13 % de CTR
47. ✉️ Réactiver le renvoi automatique aux non-ouvreurs J+3 (≈ +110 ouvertures/édition, abandonné depuis février)
48. ✉️ Teardown marketing d'une marque (l'édition Campari avait bien marché) — format mensuel
49. ✉️ Édition Q&A : répondre à 3 questions d'abonnés (génère des réponses = réengagement + idées)
50. ⭐✉️📰 Mini-cours email 5 jours "Vendre avec l'IA" comme lead magnet principal sur les pages à fort trafic (corrige la fuite blog → newsletter)

---

## 5. Par où commencer (si tu ne fais que 5 choses)

1. **#50** — installer le mini-cours "Vendre avec l'IA" en CTA sur les 10 pages les plus visitées (capte le trafic SEO existant).
2. **#23 + #24** — réécrire les titles/metas de /tendances-marketing-2026/ et /creation-contenu/ (30 k impressions sous-exploitées, gain immédiat).
3. **#47** — réactiver le renvoi aux non-ouvreurs dans Kit.
4. **#16** — rééditer le "système complet pour vendre avec l'IA" v2 (record historique de clics).
5. **#1 / #3** — maintenir la fraîcheur du cluster Claude (MCP + Skills), ton avantage concurrentiel le plus net.
