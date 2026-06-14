# Draft — Article blog + déclinaison newsletter
*Source : webinaire du 12/06/2026 "Une IA peut-elle vraiment rédiger une proposition commerciale qui signe ?"*

> ⚠️ **Statut** : draft local, rien n'est poussé sur Ghost ni dans Kit. À valider/ajuster avant publication.
> ⚠️ **À vérifier avant publication** : les liens Google Doc/Slides ci-dessous sont des liens "edit". Avant de publier, passe-les en partage **"Lecture"** (sinon n'importe quel lecteur peut modifier tes documents).

---

## 🔎 Note SEO / AEO (mots-clés)

**Ta question : "proposition commerciale ia" ou "proposition commerciale Claude ia" ?**

Réponse courte : **les deux, et tu as raison de t'y intéresser**. Voici pourquoi.

- Sur Google Ads aujourd'hui, "proposition commerciale ia" affiche un volume ~0. Mais c'est exactement le cas pour "claude mcp" ou "claude skills" il y a un an — ces requêtes n'existaient pas dans les outils, et ton blog est aujourd'hui dessus en pole position. Les outils de volume mesurent le passé, pas les requêtes qu'on tape *aujourd'hui* dans ChatGPT, Claude ou Perplexity.
- C'est un pari **AEO/GEO** : peu de contenus francophones répondent précisément à "comment faire une proposition commerciale avec l'IA". Si tu es la référence claire sur cette formulation exacte (titre, H1, FAQ), tu as de bonnes chances d'être la source citée par les IA génératives quand la question est posée — et ce volume de recherche conversationnelle, lui, explose.
- "proposition commerciale" seul (880/mois, -41 % sur 1 an) est dominé par des chercheurs de templates — pas ta cible, et un terrain où tu ne gagneras pas la bataille SEO classique.
- Bonne nouvelle annexe : **"quelle ia utiliser"** affiche 720 recherches/mois, concurrence FAIBLE. Ça correspond exactement à ta 2e meilleure newsletter ("Quelle IA faut-il utiliser ?", 51,6 % OR / 11,6 % CTR) — je l'ai glissé en question FAQ.

**Décision retenue** : H1 et titre sur **"proposition commerciale avec l'IA"**, "Claude" en sous-titre/marque pour capter ton cluster existant. La FAQ ci-dessous cible explicitement les formulations conversationnelles ("comment faire...", "quelle ia utiliser...").

**Titre proposé** : *Proposition commerciale avec l'IA : la méthode complète avec Claude (3h → 20 minutes)*
**Slug proposé** : `/proposition-commerciale-ia-claude/`
**Meta description proposée** : *Comment faire une proposition commerciale avec l'IA ? La méthode complète avec Claude (projet, Skills, connecteurs Granola/CRM), un cas réel, un prompt à copier et une FAQ.*

---

# ARTICLE — Proposition commerciale avec l'IA : la méthode complète avec Claude (3h → 20 minutes)

Avant, une proposition commerciale me prenait 3 heures. En moyenne, avec des hauts et des bas selon la complexité du brief. Aujourd'hui, j'en boucle une en 20 minutes, et certaines me surprennent, parfois jusque dans les idées qu'elles proposent.

Je viens d'animer un webinaire sur ce sujet et plusieurs personnes m'ont demandé de détailler la méthode par écrit. Voilà donc le setup complet : le projet Claude que j'utilise, la méthode en deux étapes, un cas réel chez un client (la CCI 94), et de quoi reproduire ça chez toi.

## TL;DR — la méthode en bref

- **Setup** : un projet Claude dédié ("Mon directeur commercial") avec une mémoire propre, des instructions générales, et une Skill "proposition commerciale" qui porte *ta* méthode, pas une méthode générique.
- **Étape 1** : Claude analyse le besoin du client (contexte, enjeux, objectifs mesurables) et pose des questions de clarification si le brief est incomplet.
- **Étape 2** : Claude chiffre le budget à partir de ta grille tarifaire, à comparer à ta propre estimation.
- **Connecteurs** : retranscriptions d'appels (Granola), email, CRM (Attio) — Claude récupère le contexte du client sans copier-coller.
- **Résultat mesuré** : une proposition commerciale en **20 minutes au lieu de 3 heures**, avec en général **moins de 5 % de corrections**.
- **Bonus** : un cas réel s'est transformé en upsell signé, grâce au setup déjà prêt.
- **Modèles** : Opus pour concevoir la Skill (réflexion), Sonnet pour produire au quotidien (coût).
- **Ressources** : un prompt à copier pour analyser tes retranscriptions d'appels, et le support complet du webinaire (liens en fin d'article).

## Le setup : un projet Claude dédié au commercial

Tout part d'un projet Claude que j'ai appelé "Mon directeur commercial". C'est avec ce projet que je construis toutes mes propositions quand un client me fait une demande.

Un projet Claude, c'est très proche des Gems de Gemini ou des GPT personnalisés sur ChatGPT : tu as une mémoire qui s'enrichit au fil des conversations, des instructions générales, et des Skills (j'y reviens juste après).

La mémoire mérite un point d'attention. Elle s'incrémente toute seule, conversation après conversation, et c'est pratique. Mais de temps en temps, je vais y faire un tour pour vérifier ce que Claude a retenu. Une information qui ne concernait qu'une seule proposition peut se retrouver répliquée sur les suivantes si je ne corrige pas. Un petit ménage de temps en temps évite ce genre de dérive.

Côté instructions, je reste volontairement général : "Tu es l'assistant de Stéphane Truphème, consultant marketing, auteur et formateur (Captain Marketing). Ton rôle dans ce projet est de m'aider à créer des propositions commerciales professionnelles, de l'analyse du besoin client jusqu'au support final." J'ajoute un peu de contexte métier (mes audiences, ce que je fais), et quelques règles à respecter dans la rédaction. Rien de figé : si je vois que Claude part dans une direction qui ne me convient pas, je retouche ces instructions à la marge.

## Les Skills : ce qui évite à Claude de te sortir une réponse générique

C'est l'élément le plus important du dispositif. Une Skill, c'est une compétence que tu donnes à Claude pour qu'il travaille selon TA méthode, pas selon une méthode générique trouvée sur Internet. Si tu veux creuser ce point, j'ai écrit un [guide complet sur les Skills Claude](https://blog.captainmarketing.io/skills-claude-guide-complet/).

J'ai créé une Skill "proposition commerciale" qui contient mes directives de rédaction, la structure que je veux retrouver dans le document final, et le format de sortie (pour moi, un Google Doc).

Comment on construit une Skill ? Tu briefes Claude sur ce que tu veux, il te rédige un premier jet de Skill. Tu la relis, tu corriges ce qui ne te convient pas, tu la charges dans ton projet, puis tu testes. Tu affines jusqu'à obtenir des réponses qui te satisfont. Compte une bonne session de travail pour arriver à un résultat solide, mais c'est un investissement qui se rentabilise dès la première proposition.

## La méthode en deux étapes

Dans la Skill "proposition commerciale", j'ai découpé le travail en deux étapes.

**Étape 1 : l'analyse du besoin.** Claude structure le contexte du client, les enjeux identifiés, les objectifs mesurables. Et surtout : s'il manque des informations dans le brief, il me pose des questions de clarification avant d'aller plus loin. Ça m'oblige à vérifier qu'on a bien compris la demande, et ça évite de partir dans la mauvaise direction.

**Étape 2 : le chiffrage.** Je lui donne carte blanche sur le budget, en lui fournissant ma grille tarifaire. Ça me permet de vérifier deux choses : que sa proposition de prix correspond à ce que j'aurais fait moi-même, et que la grille que je lui ai donnée produit des résultats cohérents. Neuf fois sur dix, on tombe sur le même chiffre.

## Le cas réel : du brief flou à la proposition signée (CCI 94)

Voici comment ça se passe concrètement, sur un cas que j'ai traité récemment pour la CCI 94. Je travaille pour plusieurs CCI dans le cadre du programme "Boost Entrepreneur", financé par la BPI.

Mon interlocuteur, Sébastien, m'envoie un brief pour une nouvelle session. Le brief est long, mais il contient plusieurs zones d'ombre : je n'arrive pas à savoir s'il veut un atelier sur une demi-journée ou une journée complète, et le contenu prévu me semble bien trop dense pour tenir en trois ou quatre heures.

Plutôt que de deviner, je demande à Claude d'analyser la demande et de me proposer des questions à renvoyer à Sébastien. Je reprends ces questions, j'en améliore quelques-unes, et je les envoie. Comme certaines réponses risquent d'être longues, je propose à Sébastien un appel rapide plutôt qu'un échange par écrit. Il accepte et réserve un créneau dans mon agenda.

L'appel a lieu en visio, enregistré et retranscrit par Granola, mon outil de notes IA (Mac uniquement, mais il fonctionne aussi sur les appels téléphoniques et en présentiel — si tu veux comparer les options, j'ai fait un [comparatif des meilleurs AI notetakers en 2026](https://blog.captainmarketing.io/les-meilleurs-outils-de-transcription-ia-pour-tes-appels-commerciaux-comparatif-2026/)). Granola est connecté à Claude via un connecteur : je n'ai donc pas besoin d'aller copier-coller la retranscription.

Le prompt que j'envoie à Claude à ce moment-là est volontairement simple :

> *"Sur la base de l'email (la demande initiale) et de la conversation que tu trouveras dans Granola, fais-moi un récap précis de ce que souhaite le client. Avant de te lancer dans la proposition commerciale."*

Cette étape intermédiaire compte. Elle force Claude à réfléchir avant de rédiger, et elle me permet de vérifier qu'il a bien compris les enjeux avant de passer à la suite. Claude me ressort le contexte, le contenu attendu de l'atelier, le format, les conditions. Si tout est bon, je lui dis simplement : "Passe à la fiche d'analyse complète et à la proposition."

Claude produit alors une fiche d'analyse (les enjeux identifiés, le périmètre de la mission), un draft de proposition directement dans un Google Doc, et un budget basé sur ma grille tarifaire.

Sur ce type de proposition, je modifie en général moins de 5 % du contenu. Quand le résultat ne me convainc pas complètement, je peux monter jusqu'à 30 %, avec deux ou trois itérations supplémentaires. Mais dans les deux cas, on est loin des 3 heures de rédaction depuis zéro.

**Et l'histoire ne s'arrête pas là.** Sébastien hésitait à me confier un atelier supplémentaire ("l'atelier 1"), en plus de celui qu'on venait de cadrer. Comme tout le travail de préparation était déjà fait, j'ai simplement demandé à Claude de générer la proposition pour ce deuxième atelier, à partir des mêmes éléments. Je l'ai envoyée à Sébastien, qui a signé les deux ateliers. Un upsell réalisé avec quelques minutes de travail en plus.

*(Le support complet avec les captures d'écran de ce cas est disponible en fin d'article.)*

## Construire ta mine d'or : analyser tes retranscriptions d'appels

Sur deux ou trois enregistrements, l'exercice n'a pas grand intérêt. Mais à partir d'une trentaine de retranscriptions de calls clients et prospects, Claude commence à repérer des choses que tu ne captes pas forcément sur le moment, en plein appel :

- les **objections** qui reviennent avec une certaine fréquence,
- les **signaux d'achat** (les moments où ça bascule, ou pas),
- le **langage exact** de tes clients (leurs mots, pas les tiens),
- les **déclencheurs de décision** : les arguments qui finissent par convaincre,
- et, si tu analyses aussi les retranscriptions post-vente, les **frustrations** qui arrivent après la signature.

Ces informations dorment dans tes appels. Une fois extraites, elles servent à trois choses : améliorer tes propositions commerciales, écrire du [contenu marketing qui parle vraiment à ton audience](https://blog.captainmarketing.io/transformer-donnees-clients-contenu/), et construire une FAQ qui répond aux vraies questions (même celles que les prospects n'osent pas poser — j'avais détaillé ça dans [les 13 questions de découverte B2B](https://blog.captainmarketing.io/questions-decouverte-appels-commerciaux-b2b/)).

Si tu veux la version pas à pas pour mettre ça en place, j'ai écrit un article dédié : [Comment créer un Claude Project pour analyser tes transcriptions d'appels B2B](https://blog.captainmarketing.io/analyse-commerciale-transcriptions/) (et plus largement, [tes appels commerciaux sont une mine d'or marketing](https://blog.captainmarketing.io/transcription-conversations-commerciales-ia/)).

J'ai préparé un prompt prêt à l'emploi pour ce travail d'analyse. C'est un Google Doc, tu peux le copier et l'adapter à ta situation : [**Récupérer le prompt d'analyse de retranscriptions**](https://docs.google.com/document/d/11lA0Uf3EoW5ZGXwP1nrP_f-OA0gNnGSfEuAc6XQklrg/edit?usp=sharing).

## Pour aller plus loin : connecter Claude à ton CRM

Deuxième cas d'usage, un cran plus avancé : connecter Claude à Granola **et** à ton CRM (j'ai testé Attio, en version gratuite), via des connecteurs MCP (si tu ne sais pas ce qu'est le MCP, [j'ai fait la liste complète des connecteurs utiles en marketing](https://blog.captainmarketing.io/mcp-claude-liste-complete/)).

Je reprends un prospect que j'avais rencontré fin avril — Kitri Case, responsable communication dans un groupe de 1 000 personnes spécialisé dans la création de contenu pour des marques internationales. Le prompt :

> *"Fais-moi un résumé structuré : contexte, besoins exprimés, objections, signaux d'achat, prochaines étapes suggérées. Vérifie dans Attio si je lui ai bien envoyé la proposition commerciale, et dis-moi où on en est."*

Claude va chercher le bon meeting dans Granola, ressort le contexte complet de l'échange (les besoins, les deux options envisagées, les outils déjà testés sans succès, les signaux d'achat). Il va ensuite vérifier l'historique des échanges par email et le statut dans le CRM, et me propose des recommandations de relance — y compris une alerte : ce prospect évalue aussi d'autres propositions, et il faut en tenir compte dans le ton de la relance.

En pratique, ça veut dire que tu peux revenir de deux semaines de vacances, lancer ce prompt sur un prospect, et reprendre le fil exactement là où tu l'avais laissé.

## Prospection : LinkedIn, enrichissement de données, scoring

Trois usages complémentaires, plus rapides à mettre en place — et qui complètent bien ma série sur les [prompts ChatGPT pour la prospection B2B](https://blog.captainmarketing.io/prompts-chatgpt-prospection-b2b/) :

**Analyser un profil LinkedIn.** Via le plugin Claude pour Chrome (ou un navigateur full IA comme Dia), tu peux demander à Claude d'analyser l'activité d'un profil : fréquence de publication, sujets de prédilection, niveau d'engagement. De quoi décider si ce prospect se travaille mieux par LinkedIn ou par email, et avec quel angle.

**Enrichir un contact sans changer d'outil.** À partir d'un nom et d'une entreprise scrapés sur LinkedIn, Claude peut interroger un outil d'enrichissement (Apollo, ou Drop Contact côté français) pour retrouver l'email professionnel — parfois en déduisant le format à partir des adresses d'autres collaborateurs de la même entreprise.

**Scorer et qualifier.** Tu peux demander à Claude de noter un prospect de 1 à 10 selon vos critères (définis dans une Skill), puis de l'insérer directement dans ton CRM avec son score et le résumé de ses besoins. Tu ouvres ensuite ton CRM avec une liste de prospects déjà qualifiés et documentés.

## Quel modèle utiliser : Opus ou Sonnet ?

Pour construire ta Skill "proposition commerciale" ou réfléchir à l'architecture de ton setup, Opus est plus adapté : c'est le modèle qui réfléchit le plus, un peu comme un architecte qui dessine le plan avant que les ouvriers ne construisent.

Pour la production au quotidien (générer une proposition une fois la Skill en place), Sonnet suffit largement, et il consomme beaucoup moins de tokens. Opus pour concevoir, Sonnet pour produire.

## Pour aller encore plus loin : les plugins Cowork

Claude Cowork permet d'aller au-delà du chat classique, en te connectant à tes outils (Granola, CRM, Gmail...) et en regroupant tes Skills dans des plugins dédiés. J'en ai construit trois :

- **Persona Synthétique** : simule un panel de clients potentiels pour challenger une nouvelle idée d'offre avant de la lancer.
- **Usine à Contenu** : un ensemble de Skills pour analyser des contenus concurrents et produire les tiens.
- **Sales Accelerator** : affiner ton ICP (profil client idéal), générer des requêtes booléennes pour LinkedIn et Sales Navigator, diagnostiquer une campagne de prospection, personnaliser tes messages, enrichir un fichier de prospects en cascade.

Chacun de ces plugins mériterait son propre article. Si ça t'intéresse, dis-le moi en réponse à cette newsletter, j'en ferai un format dédié.

## FAQ — Proposition commerciale et IA

**Comment faire une proposition commerciale avec l'IA ?**
La méthode tient en trois briques : un projet IA dédié (mémoire propre + instructions claires), une Skill qui porte ta propre méthode de rédaction (structure, ton, format), et des connecteurs (email, outil de transcription, CRM) qui apportent le contexte réel du client. L'IA analyse d'abord le besoin et pose des questions si le brief est incomplet, puis rédige la proposition et chiffre le budget.

**Claude, ChatGPT ou Gemini : quelle IA utiliser pour une proposition commerciale ?**
Claude a l'avantage de proposer un environnement de travail (Cowork) où l'on peut créer des Skills et connecter des outils externes (notetaker, CRM, email) directement. ChatGPT propose une approche comparable avec Codex. Le choix dépend surtout des outils que tu utilises déjà au quotidien : commence par regarder où sont déjà tes données (emails, CRM, notes de réunion) et choisis l'IA qui s'y connecte le plus simplement.

**Qu'est-ce qu'une Skill Claude, et pourquoi c'est important pour une proposition commerciale ?**
Une Skill est un ensemble d'instructions et de directives que tu donnes à Claude pour qu'il travaille selon ta méthode (structure du document, ton, grille tarifaire, format de sortie) plutôt que de produire une réponse générique. Pour une proposition commerciale, la Skill évite de repartir de zéro à chaque fois et garantit une structure cohérente d'un document à l'autre.

**Combien de temps faut-il pour rédiger une proposition commerciale avec l'IA ?**
Avec un setup en place (projet + Skill + connecteurs), comptez environ 20 minutes, contre 3 heures en moyenne sans IA. Les corrections manuelles représentent généralement moins de 5 % du contenu, et peuvent monter jusqu'à 30 % sur les dossiers plus complexes.

**Claude Opus ou Sonnet pour rédiger une proposition commerciale ?**
Opus est plus adapté pour concevoir la Skill et définir la méthode (tâche de réflexion). Sonnet est suffisant pour la production quotidienne une fois la Skill en place, et coûte moins de tokens.

**Comment connecter Claude à son CRM pour le suivi commercial ?**
Via des connecteurs (protocole MCP), Claude peut accéder à des outils comme un CRM (Attio par exemple), un outil de transcription (Granola) ou Gmail. Cela permet de demander un résumé structuré d'un prospect (besoins, objections, signaux d'achat, statut dans le CRM) en un seul prompt, sans changer d'outil.

**Quel outil de transcription IA (notetaker) utiliser pour ses appels commerciaux ?**
Granola est utilisé dans cette méthode (Mac uniquement, fonctionne sur visio, téléphone et présentiel). D'autres notetakers existent avec des fonctionnalités proches — voir le [comparatif des meilleurs AI notetakers 2026](https://blog.captainmarketing.io/les-meilleurs-outils-de-transcription-ia-pour-tes-appels-commerciaux-comparatif-2026/) pour choisir selon ton setup.

**Faut-il un prompt spécifique pour analyser ses appels clients avec l'IA ?**
Oui : un prompt dédié permet d'extraire de façon structurée les objections, signaux d'achat, langage client et déclencheurs de décision à partir de tes retranscriptions. Un exemple prêt à copier est disponible [ici](https://docs.google.com/document/d/11lA0Uf3EoW5ZGXwP1nrP_f-OA0gNnGSfEuAc6XQklrg/edit?usp=sharing).

## Les ressources à récupérer

- **Le support complet du webinaire** (captures d'écran, démo pas à pas) : [voir le support](https://docs.google.com/presentation/d/1IZfvmL0zy3F-pEPuCEkUmHoAq_IyvIany6WxJr8GbMk/edit?usp=sharing)
- **Le prompt d'analyse de retranscriptions** (objections, signaux d'achat, langage client, déclencheurs de décision, frustrations post-achat) : [récupérer le prompt](https://docs.google.com/document/d/11lA0Uf3EoW5ZGXwP1nrP_f-OA0gNnGSfEuAc6XQklrg/edit?usp=sharing)

## En résumé

La méthode tient en trois briques : un projet Claude avec une mémoire propre et des instructions claires, une Skill "proposition commerciale" qui porte TA méthode (pas une méthode générique), et des connecteurs (Granola, CRM, email) qui apportent le contexte réel de chaque client. Le résultat : des propositions en 20 minutes au lieu de 3 heures, avec parfois un upsell signé en prime.

---

# DÉCLINAISON NEWSLETTER

**Objet (3 options)** :
1. Comment j'ai réduit mes propositions commerciales de 3h à 20 minutes
2. Le prompt qui a transformé un appel client en proposition signée (et un upsell)
3. Ma méthode complète pour vendre avec Claude : le cas CCI 94

**Aperçu (preview text)** : Brief flou, appel enregistré, proposition prête en 20 minutes — et un atelier supplémentaire vendu sans effort.

---

Avant, une proposition commerciale me prenait 3 heures. En moyenne.

La semaine dernière, j'ai reçu un brief flou d'un client CCI. Le genre de brief où tu relis trois fois sans être sûr de ce qu'on te demande vraiment : une demi-journée d'atelier ou une journée complète ? Le contenu prévu semblait bien trop dense pour tenir en 3-4 heures, mais rien ne le confirmait noir sur blanc.

Plutôt que de deviner — ou de relancer le client avec une liste de questions écrites qui l'auraient obligé à tout rédiger — j'ai demandé à Claude d'analyser le brief et de transformer mes doutes en questions claires. Je les ai un peu retravaillées, et j'ai proposé à mon interlocuteur un appel rapide plutôt qu'une réponse écrite.

On s'est appelés. L'appel, enregistré et retranscrit automatiquement par mon outil de notes (Granola, connecté à Claude), est allé nourrir directement la conversation. Un seul prompt plus tard :

- un récap précis de ce que voulait vraiment le client,
- une fiche d'analyse des enjeux,
- et un draft de proposition complet dans un Google Doc, budget inclus, basé sur ma propre grille tarifaire.

Temps total : 20 minutes. Corrections : moins de 5 %.

Et la suite est encore meilleure. Mon interlocuteur hésitait sur un deuxième atelier, en plus de celui qu'on venait de cadrer. Comme tout le setup était déjà prêt (le contexte, la grille, le format), j'ai demandé à Claude de générer la proposition pour ce deuxième atelier à partir des mêmes éléments. Envoyée, signée. Un upsell réalisé en quelques minutes, sans effort de vente supplémentaire.

Ce qui rend ça possible, ce n'est pas un outil magique. C'est trois éléments simples mis en place une bonne fois pour toutes :

1. Un projet Claude dédié, avec des instructions sur ton métier et ton positionnement.
2. Une "Skill" qui contient *ta* méthode de rédaction (structure, ton, grille tarifaire) — pas une méthode générique.
3. Des connecteurs vers tes outils (notes de réunion, CRM, email) pour que Claude ait le contexte sans copier-coller.

J'ai détaillé toute la méthode dans un nouvel article : le setup pas à pas, le cas CCI 94 complet, comment connecter Claude à ton CRM pour ne plus jamais perdre le fil avec un prospect, et une FAQ pour les questions qu'on me pose le plus souvent (Claude, ChatGPT ou Gemini ? Opus ou Sonnet ? etc.)

👉 **[Lire la méthode complète →](https://blog.captainmarketing.io/proposition-commerciale-ia-claude/)**

Et pour aller plus loin tout de suite : si tu enregistres tes appels clients (Granola ou autre), j'ai préparé un prompt à copier-coller pour analyser tes retranscriptions et en sortir les objections, signaux d'achat et déclencheurs de décision de tes prospects. C'est le même prompt qui a servi de base au cas que je viens de te raconter.

👉 **[Récupérer le prompt →](https://docs.google.com/document/d/11lA0Uf3EoW5ZGXwP1nrP_f-OA0gNnGSfEuAc6XQklrg/edit?usp=sharing)**

Et si tu veux voir le déroulé complet en images (le brief, les questions générées, la fiche d'analyse, la proposition finale), j'ai mis le support du webinaire en ligne.

👉 **[Voir le support →](https://docs.google.com/presentation/d/1IZfvmL0zy3F-pEPuCEkUmHoAq_IyvIany6WxJr8GbMk/edit?usp=sharing)**

À la semaine prochaine,
Stéphane
