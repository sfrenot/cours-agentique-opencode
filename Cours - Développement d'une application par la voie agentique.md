# Développement d'une application par la voie agentique avec opencode

<!-- Fichier généré depuis Deroulement-cours-opencode.html par outils/html_vers_md.py. -->
<!-- Balises : #informaticien, #généraliste (portée : la section ### qui les précède), #tous, #note. -->

#tous
- **Auteur** Stéphane Frénot
- **Avec** Claude (Anthropic)
- **Durée** 4 × 3 h (adaptable)

## Présentation et prérequis

### Version Informaticien
#informaticien

- **Outil** opencode v2.4.1 (TUI et `opencode run`)
- **Modèles** `ll_wired-qwen3.8:27b-mlx` · `ll_wired-qwen3.5:0.8b`
Déroulé des séances, schémas d'appui et exercices corrigés. On travaille avec des modèles locaux modestes : les exercices restent courts, découpés, et vérifiables à l'œil.

> [!note]
> **Prérequis.** Avant la première séance, chaque participant doit avoir obtenu son accès auprès de Stéphane Frénot. Il donne accès à un environnement opencode et aux modèles du cours. Il y a deux voies d'accès :
>
> - **SSH** vers la machine d'accès (`<machine-acces>`, communiquée avec l'accès), à travers le VPN INSA, depuis le terminal natif (macOS, Linux, Windows). Sous Windows, activer le client OpenSSH : Paramètres → Système → Fonctionnalités facultatives → « Client OpenSSH ».
> - **Bureau virtuel** : la machine « opencode » du bureau virtuel de l'INSA.
>
> On peut aussi travailler depuis son éditeur, par exemple VS Code avec l'extension Remote-SSH : terminal, fichiers et éditeur sur la machine d'accès dans la même fenêtre. Vérification : `ssh <login>@<machine-acces>`, puis `opencode models | grep wired`.
>
> Installation d'opencode sur un autre poste : voir le site [opencode.ai](https://opencode.ai). Il est déjà installé sur la machine d'accès et sur le bureau virtuel.
>
> **Plusieurs sur une même machine.** Si vous êtes plusieurs sur une même machine, vous devez lancer opencode avec l'option standalone active : `opencode --standalone` (aussi pour `opencode run`). Par défaut, opencode se connecte à un service de fond propre à chaque compte, mais qui écoute pour tous sur le même port (`127.0.0.1:49374`) : le premier lancé l'occupe et le service des autres ne démarre pas (« Managed service port 49374 … is already in use »). Avec `--standalone`, chaque lancement a son serveur privé sur un port libre. Pour en faire le comportement par défaut du compte : `opencode service set disabled true`.

### Version Généraliste
#généraliste

- **Outil** opencode, un assistant d'IA qui agit
- **Modèles** modèles d'IA hébergés à l'INSA
Une initiation pour celles et ceux qui ne sont pas informaticiens : confier de petites tâches à un assistant d'IA qui agit, comprendre ce qu'il fait en coulisses, et reprendre la main quand il se trompe.

> [!note]
> **Avant de commencer.** Demandez votre accès à Stéphane Frénot. Pour suivre le TP, il faut se connecter à un environnement opencode. Deux possibilités :
>
> - **Le bureau virtuel de l'INSA** : ouvrez la machine « opencode ». Il n'y a rien à installer.
> - **Une connexion à distance depuis votre ordinateur** vers la machine d'accès, dont le nom vous est donné avec votre accès, en étant connecté au VPN de l'INSA. Ouvrez la fenêtre de commande de votre ordinateur (Terminal sur macOS et Linux, Terminal ou PowerShell sur Windows) et tapez `ssh <login>@<machine-acces>`.
>
> Sous Windows, vérifiez que la commande `ssh` est disponible : Paramètres → Système → Fonctionnalités facultatives → « Client OpenSSH ».
>
> **Plusieurs sur une même machine.** Si vous êtes plusieurs sur une même machine, vous devez lancer opencode avec l'option standalone active : tapez `opencode --standalone` au lieu de `opencode`. Sinon, l'assistant d'un autre participant peut occuper la place du vôtre et opencode refuse de démarrer.

## Plan général

### Plan général
#informaticien

Le cours progresse de l'usage vers la compréhension, puis vers la maîtrise. On commence par se servir d'opencode, on regarde ensuite ce qu'il envoie réellement au modèle, on ajoute des agents spécialisés, et on termine par l'exploitation : sessions, diagnostic, réinitialisation et mini-projet.

| Séance | Thème | Notions clés | Livrable de fin de séance |
|---|---|---|---|
| S1 | **Du prompt à l'agent** | 4 niveaux d'interaction, approche agile / ingénierie, boucle agentique, TUI et mode headless | Page HTML « compteur » générée par l'agent |
| S2 | **Harnais et contexte** | Ce que voit le LLM, tokens et fenêtre, compaction, `AGENTS.md`, permissions, `/undo` | `AGENTS.md` et `opencode.json` de projet |
| S3 | **Outils et agents** | Skills, outils minimaux, agents Plan/Build, sous-agents, modèle léger, extensions (MCP, plugins) | Deux sous-agents : `web-explore` et `remote-python` |
| S4 | **État, maintenance, projet** | Sessions et base, service de fond, diagnostic, réinitialisation graduée | Mini-projet au choix (quiz, boîte en papier, emploi du temps, bioscience) réalisé à partir d'une spécification |

> [!abstract] Objectifs du cours
> - Programmer des applications simples mais démonstratives par la voie agentique.
> - Interagir avec le CLI opencode et comprendre les actions possibles.
> - Comprendre l'architecture fonctionnelle d'opencode : boucle, harnais, contexte, outils, agents.
> - Savoir maintenir et réinitialiser opencode sans perdre son travail.

### Le cours en un coup d'œil
#généraliste

Un assistant comme opencode ne se contente pas de répondre à des questions. Il peut aussi agir : créer et modifier des fichiers, lancer des programmes, chercher sur le web. Ce cours apprend à lui confier de petites tâches, à comprendre ce qu'il fait en coulisses et à reprendre la main quand il se trompe.

Aucune connaissance en programmation n'est demandée. Les quelques commandes à taper sont données et expliquées.

| Séance | Thème | Ce que vous apprenez | Ce que vous emportez |
|---|---|---|---|
| 1 | **Découvrir l'assistant** | Poser une question ou confier une tâche, voir l'assistant travailler | Une petite page web créée par l'assistant |
| 2 | **Ce que l'assistant voit et retient** | La mémoire de travail, la fiche de consignes, les autorisations, le retour en arrière | Votre fiche de consignes |
| 3 | **Des assistants spécialisés** | Les fiches de savoir-faire, préparer avant d'agir, confier une recherche à un petit assistant | Un assistant de recherche sur le web |
| 4 | **Reprendre et réparer** | Retrouver une conversation, redémarrer proprement, mener un projet | Un quiz, une boîte en papier, un emploi du temps ou une analyse d'ADN |

> [!note]
> Un mot vous semble obscur ? Le lexique en fin de cours donne, pour chaque terme, le mot employé ici et le mot du métier.

## Infrastructure

### L'infrastructure utilisée
#informaticien

opencode tourne sur une machine de TP. Il ne calcule rien lui-même : chaque appel au modèle part en HTTP vers la passerelle LiteLLM, qui le transmet au Mac Studio où les modèles sont chargés. Les sessions sont stockées dans une base SQLite gérée par un service de fond. Le TUI n'est qu'un client de ce service.

![[schemas/figure-i1.svg]]
**Figure I1 · Infrastructure du cours.** Le modèle tourne sur une autre machine que le harnais. Le service de fond porte la boucle agentique et la base des sessions, et le TUI n'en est qu'un client. En pointillé, le chemin ajouté en S3 pour exécuter du Python à distance.

> [!note]
> **À vérifier avant la séance 1.** Chaque compte étudiant doit avoir le fournisseur `litellm` déclaré dans `~/.config/opencode/opencode.json` (URL `http://gatewayllm:4000/v1` et clé personnelle). La commande `opencode models | grep wired` doit lister les deux modèles du cours.

#### Comment opencode trouve un modèle

Un modèle se désigne par un identifiant `fournisseur/modèle`. La première partie dit à opencode **par où** passer, la seconde **quel** modèle demander. La liste vient de deux sources :

- **Les fournisseurs déclarés dans `opencode.json`** : ici `litellm`. Le plugin `opencode-plugin-litellm` interroge la passerelle et récupère tout seul la liste des modèles qu'elle sert. Il n'y a rien à recopier dans la configuration.
- **Le fournisseur intégré `opencode`** (OpenCode Zen), un service en ligne qui propose des modèles hébergés, dont certains gratuits.

![[schemas/figure-i2.svg]]
**Figure I2 · Le chemin dépend du fournisseur.** Le préfixe de l'identifiant décide du chemin. `litellm/…` reste dans le réseau de l'école, `opencode/…` part vers un service sur internet.

| Identifiant | Fournisseur | Où il tourne | Usage dans le cours |
|---|---|---|---|
| `litellm/ll_wired-qwen3.8:27b-mlx` | `litellm`, déclaré dans `opencode.json` | `serveurllm`, via `gatewayllm` | Raisonnement, agent principal (fenêtre de 110 k tokens, 16 Go en mémoire) |
| `litellm/ll_wired-qwen3.5:0.8b` | `litellm` | `serveurllm`, via `gatewayllm` | Sous-agents légers (`web-explore`, 500 Mo en mémoire) |
| `opencode/big-pickle` | `opencode`, intégré (OpenCode Zen) | Service en ligne, hors INSA | Modèle gratuit proposé par défaut au premier lancement. Pratique pour tester, mais les questions et les fichiers lus quittent le réseau de l'école. |

Pour chercher un modèle :

```
opencode models | grep qwen          # filtrer la liste complète dans le shell
opencode models | grep -i pickle

# dans le TUI : /models, puis taper quelques lettres (« qwen », « pickle ») pour filtrer

opencode run -m litellm/ll_wired-qwen3.5:0.8b "Dis bonjour en une phrase."
opencode run -m opencode/big-pickle "Dis bonjour en une phrase."
```

Dans le nom `ll_wired-qwen3.8:27b-mlx`, le début désigne l'hébergement côté passerelle et la fin le modèle et son format (`27b` : 27 milliards de paramètres, `mlx` : format pour puces Apple). Le choix fait avec `/models` vaut pour la session. Un agent peut imposer le sien avec la ligne `model:` de son fichier (S3).

### Où tourne l'assistant ?
#généraliste

Vous travaillez depuis votre ordinateur, mais l'assistant tourne sur une machine de l'INSA à laquelle vous vous connectez à distance. Le modèle d'IA, la partie qui « réfléchit » et rédige, tourne sur un troisième ordinateur, lui aussi installé à l'INSA.

![[schemas/figure-g1.svg]]
**Figure G1 · Trois ordinateurs, trois rôles.** Vos questions et vos fichiers restent dans le réseau de l'école, contrairement à ce qui se passe avec ChatGPT ou Claude.

Deux modèles sont disponibles. Le grand (27 milliards de réglages internes, 16 Go en mémoire) sert à réfléchir. Le tout petit (0,8 milliard, 500 Mo en mémoire) montre ce qu'on peut faire avec très peu de moyens. Tous deux sont bien moins puissants que les IA du commerce : on leur confie des tâches courtes et précises, et on vérifie le résultat.

#### Choisir un modèle

Dans opencode, chaque modèle a un nom en deux parties, par exemple `litellm/ll_wired-qwen3.5:0.8b`. La première partie indique **par où passer** pour joindre le modèle, la seconde **quel modèle** utiliser. Pour en choisir un, tapez `/models` dans l'assistant, puis quelques lettres (« qwen », « pickle ») : la liste se réduit aux modèles dont le nom contient ces lettres.

![[schemas/figure-g2.svg]]
**Figure G2 · Choisir un modèle.** Le début du nom décide du chemin : `litellm/…` reste à l'INSA, `opencode/…` part sur internet.

| Modèle | Où il tourne | À quoi il sert ici |
|---|---|---|
| **Qwen 3.8** (grand, 16 Go en mémoire)<br>`litellm/ll_wired-qwen3.8:27b-mlx` | Serveur de l'INSA | Le modèle principal du cours : il réfléchit et agit. |
| **Qwen 3.5** (tout petit, 500 Mo en mémoire)<br>`litellm/ll_wired-qwen3.5:0.8b` | Serveur de l'INSA | Les tâches simples, comme l'assistant de recherche de la séance 3. |
| **Big Pickle**<br>`opencode/big-pickle` | Service en ligne, sur internet | Gratuit et proposé par défaut au premier lancement. Pratique pour essayer, mais vos questions et vos fichiers quittent l'école : choisissez plutôt un modèle Qwen. |

## Séance 1

### Séance 1 · Du prompt à l'agent
#informaticien

> [!abstract] À la fin de la séance, l'étudiant sait
> - situer une demande parmi les 4 niveaux d'interaction ;
> - lancer opencode, choisir un modèle, dialoguer et exporter une session ;
> - expliquer la boucle agentique et pourquoi son déroulement n'est pas déterministe ;
> - faire produire une petite application par l'agent.

#### Déroulé

| Durée | Activité | Support |
|---|---|---|
| 0:00–0:15 | Tour de table : outil de chat habituel ? accès à un LLM souverain ? quel CLI (pi, opencode, Claude Code, qwen code) ? | Questions du cours |
| 0:15–0:45 | Les 4 niveaux d'interaction. Approche agile et approche ingénierie. | Schéma 1 |
| 0:45–1:05 | Qu'est-ce qu'un CLI/TUI ? Démonstration : `opencode`, `/models`, premier échange. | Démonstration en direct |
| 1:05–1:30 | La boucle agentique. | Schéma 2 |
| 1:30–2:00 | TP : E1, expérience test1 / test2 | Exercice E1 |
| 2:00–2:25 | TP : E2, mode headless, et E3, les outils minimaux | Exercices E2, E3 |
| 2:25–3:00 | TP : E4, première application | Exercice E4 |

#### Les 4 niveaux d'interaction

D'un niveau au suivant, la demande s'enrichit. Au niveau 4, la demande ne part plus en une seule fois : elle déclenche une suite d'allers-retours entre la machine et le modèle.

![[schemas/figure-i3.svg]]
**Figure I3 · Les 4 niveaux d'interaction.** Aux niveaux 1 à 3, il y a un seul aller-retour. Au niveau 4, le nombre de tours n'est pas connu d'avance.

Deux façons extrêmes de chercher une solution :

- **Agile** : on dialogue avec l'agent et on converge par questions et réponses successives.
- **Ingénierie** : on prépare des documents en amont (spécification, `AGENTS.md`), puis on les confronte au raisonnement du modèle.

|   | Agile | Ingénierie |
|---|---|---|
| **Ce qu'elle permet** | Corriger les éléments au fil de l'évolution, et suivre le raisonnement du modèle | Reproduire les résultats, par exemple pour essayer différentes solutions à une problématique générique |
| **À choisir pour** | Un prototype, la création d'un document, une solution ponctuelle | Standardiser un projet de production : la démarche d'ingénierie y est obligatoire |

**Dans ce cours**, sur 4 séances, on déroule une approche agile, en précisant les éléments d'ingénierie quand c'est possible : `AGENTS.md` en S2, fichiers d'agents en S3, `SPEC.md` des mini-projets en S4. Toutes les solutions intermédiaires, avec une documentation partielle, sont valides, et l'évolution des modèles ne permet pas de stabiliser une approche plus qu'une autre.

#### Qu'est-ce qu'un CLI comme opencode ?

Un CLI (*Command Line Interface*) ou TUI (*Terminal User Interface*) est un interpréteur de commandes transmises par un terminal. On lance la commande `opencode` (ou `claude`) dans sa fenêtre.

![[images/opencode-lancement.png]]
**Figure I4 · opencode au lancement.** L'agent courant (Build), le modèle (Big Pickle), le dossier de travail et les raccourcis <kbd>Shift</kbd>+<kbd>Tab</kbd> (agents) et <kbd>Ctrl</kbd>+<kbd>P</kbd> (commandes).

Cette fenêtre est l'équivalent strict du shell qui dialogue avec le système d'exploitation, sauf que ce shell-ci dialogue avec un LLM, et éventuellement avec le système. C'est un agent qui tourne sur la boucle d'action suivante.

#### La boucle agentique

![[schemas/figure-i5.svg]]
**Figure I5 · La boucle agentique.** Le modèle n'agit jamais lui-même. Il demande une action, le harnais l'exécute et réinjecte le résultat. La boucle s'arrête quand le modèle répond par du texte, parfois dès le premier tour.

La réponse finale peut arriver tout de suite, comme lorsqu'on interroge un moteur de recherche ou qu'on reste au niveau du prompt. Cette boucle est le point clé de la programmation agentique : elle est pilotable, configurable et autonome. Il est pourtant impossible de lui donner un comportement exact et formel, car son déroulement dépend de la demande initiale et du modèle utilisé. Elle est subie.

> [!note]
> **Note.** On peut limiter le nombre de tours de la boucle avec le paramètre `steps` d'un agent ou d'un sous-agent (par exemple `steps: 25`). Cela évite qu'il parte en boucle : une fois la limite atteinte, il doit répondre. Voir les fichiers d'agents de la séance 3.

#### Exercices

> [!question] E1 · Prompt direct ou fichier joint : comparer les exports (découverte · 25 min)
> 1. `mkdir test1 && cd test1 && opencode`. Choisir `litellm/ll_wired-qwen3.8:27b-mlx` avec `/models`. Écrire : *Bonjour, qui es-tu ?* puis `/export`.
> 2. Dans un autre terminal : `mkdir test2 && cd test2 && echo "Bonjour, qui es-tu ?" > greeting.md && opencode`. Taper `@greeting.md`, valider, puis `/export`.
> 3. Comparer les deux exports : nombre de messages, présence d'un appel d'outil, taille.
>
> > [!success]- Correction
> > - Dans **test1**, l'export contient un message utilisateur et une réponse texte, sans outil.
> > - Dans **test2**, la mention `@greeting.md` fait lire le fichier par le harnais. Son contenu est injecté dans le message avec le chemin du fichier, sous forme de partie « fichier » ou de résultat de `read`. L'export est plus dense alors que la question est la même.
> > - Mesure rapide : `wc -c` sur les deux exports. Le compteur de tokens de la barre latérale montre aussi l'écart.
> > - **Ce qu'il faut retenir :** le modèle a reçu plus que la phrase tapée, et c'est le harnais qui a ajouté ce texte. Dans les deux cas, la réponse « qui es-tu » dépend aussi du prompt système d'opencode, invisible à l'écran.

> [!note]
> **Le préfixe `!` : lancer une commande shell depuis le prompt.** Un message qui commence par `!` n'est pas envoyé au modèle : opencode exécute la commande dans le dossier du projet (`!ls -la`, `!git status`, `!cat erreur.log`), affiche sa sortie et l'ajoute à la session comme un résultat d'outil. Le modèle la voit donc au tour suivant, sans avoir eu à appeler lui-même `bash`. C'est pratique pour lui montrer un état ou une erreur, mais la sortie consomme du contexte : préférer des commandes courtes et non interactives (pas de `vim` ni de `top`).

> [!question] E2 · Le mode headless : `opencode run` (découverte · 15 min)
> Sans ouvrir le TUI, demander à l'agent de compter les fichiers `.md` du dossier courant, une fois en sortie texte et une fois en sortie JSON. Repérer dans le JSON les appels d'outils.
>
> > [!success]- Correction
> > ```
> > cd test2
> > opencode run -m litellm/ll_wired-qwen3.8:27b-mlx \
> >   "Combien y a-t-il de fichiers .md dans ce dossier ? Réponds par un nombre."
> >
> > opencode run -m litellm/ll_wired-qwen3.8:27b-mlx --format json \
> >   "Combien y a-t-il de fichiers .md dans ce dossier ? Réponds par un nombre." > run.json
> > grep -o '"tool":"[a-z_]*"' run.json | sort | uniq -c
> > ```
> >
> > On doit voir au moins un appel `glob`, `bash` (`ls`) ou `list` avant la réponse `1`. Chaque exécution crée aussi une session. Avec `--archived`, elle n'apparaît pas dans `/sessions`, ce qui est pratique pour des scripts.
> >
> > Le choix d'outil peut changer d'une exécution à l'autre : on voit concrètement que la boucle n'est pas déterministe.

> [!question] E3 · Les fonctions minimales pour travailler avec un OS (réflexion · 10 min)
> Avant de regarder la liste des outils d'opencode : de quelles actions minimales un agent a-t-il besoin pour tout faire sur un ordinateur ? Les classer par catégorie.
>
> > [!success]- Correction
> > | Besoin | Outil opencode | Remarque |
> > |---|---|---|
> > | Lire | `read` | Indispensable pour observer |
> > | Écrire, modifier | `edit` (et écriture) | Agir sur le projet |
> > | Exécuter | `bash` / shell | À lui seul, il couvre presque tout le reste |
> > | Chercher | `glob`, `grep` | Économise le contexte par rapport à un `read` complet |
> > | Interroger l'humain | `question` | Lever une ambiguïté |
> > | S'organiser | `todowrite` / `todoread` | Mémoire de travail de la session |
> > | Déléguer | `task` (sous-agent) | Voir S3 |
> > | Sortir de la machine | `webfetch`, `websearch` | Information externe |
> >
> > Le minimum strict, c'est **lire, écrire et exécuter**. Les autres outils existent pour la sécurité (des permissions plus fines que « bash ») et pour l'efficacité (moins de tokens consommés).

> [!question] E4 · Première application : un compteur de clics (application · 35 min)
> Dans un dossier `compteur/`, faire produire par l'agent un fichier unique `index.html` : un bouton « +1 », un bouton « Remise à zéro », l'affichage de la valeur, sans bibliothèque externe. Ouvrir le résultat dans un navigateur.
>
> Contrainte : obtenir le résultat en **un seul prompt**, puis l'améliorer en **deux prompts** au plus (ajout d'un bouton « −1 » qui ne descend jamais sous 0).
>
> > [!success]- Correction
> > Prompt qui fonctionne bien avec le 27b :
> >
> > ```
> > Crée un fichier index.html autonome (HTML, CSS et JavaScript dans le même fichier,
> > aucune bibliothèque externe). Il affiche un nombre au centre, initialisé à 0,
> > et deux boutons : "+1" et "Remise à zéro". Moins de 60 lignes.
> > ```
> >
> > Résultat attendu, à comparer avec celui de l'agent :
> >
> > ```
> > <!doctype html>
> > <html lang="fr"><head><meta charset="utf-8"><title>Compteur</title>
> > <style>body{font-family:sans-serif;text-align:center;margin-top:20vh}
> > #v{font-size:4rem}button{font-size:1.2rem;margin:.3rem}</style></head>
> > <body>
> >   <div id="v">0</div>
> >   <button id="plus">+1</button>
> >   <button id="moins">-1</button>
> >   <button id="raz">Remise à zéro</button>
> > <script>
> >   let n = 0; const v = document.getElementById('v');
> >   const maj = () => v.textContent = n;
> >   plus.onclick  = () => { n++; maj(); };
> >   moins.onclick = () => { if (n > 0) n--; maj(); };
> >   raz.onclick   = () => { n = 0; maj(); };
> > </script>
> > </body></html>
> > ```
> >
> > Points de vérification : la page s'ouvre sans erreur dans la console du navigateur, le bouton −1 s'arrête à 0, aucune balise `<script src>` externe n'apparaît. Si le modèle produit un projet complet (npm, framework), c'est que le prompt n'était pas assez contraint. On rappelle « fichier unique » et « aucune bibliothèque ».

### Séance 1 · Découvrir l'assistant
#généraliste

> [!abstract] À la fin de la séance, vous savez
> - faire la différence entre poser une question et confier une tâche ;
> - ouvrir opencode et lui parler ;
> - expliquer en deux phrases comment l'assistant travaille ;
> - faire créer une petite page web.

| Durée | Activité |
|---|---|
| 0:00–0:15 | Tour de table : quels outils d'IA utilisez-vous déjà, et pour quoi faire ? |
| 0:15–0:40 | Quatre façons de s'adresser à une IA |
| 0:40–1:00 | Démonstration : ouvrir opencode, choisir le modèle, premier échange |
| 1:00–1:20 | Comment l'assistant travaille |
| 1:20–1:45 | Exercice G1 : « Bonjour, qui es-tu ? » |
| 1:45–2:15 | Exercice G2 : une liste de courses à cocher |
| 2:15–2:30 | Exercice G3 : faire vérifier la page par opencode |
| 2:30–2:45 | Exercice G4 : les limites du tout petit modèle |
| 2:45–3:00 | Exercice G5 : mêmes questions avec Big Pickle, mesure du débit |

#### Quatre façons de s'adresser à une IA

1. **Poser une question**, comme dans un chat.
2. **Soigner sa consigne** : préciser le rôle (« tu es un professeur de français »), le format (« en trois points »), la longueur.
3. **Joindre ses documents** : l'IA répond à partir de vos propres documents, et pas seulement de ce qu'elle a appris.
4. **Confier une tâche** : l'assistant enchaîne lui-même plusieurs étapes (lire, écrire, vérifier) avant de vous répondre. C'est l'objet de ce cours.

Pour obtenir ce que l'on veut, deux façons de travailler s'opposent :

- **Au fil de la conversation** : on discute, on corrige et on converge petit à petit. On peut rectifier en cours de route et suivre le raisonnement de l'assistant. C'est le bon choix pour un prototype, un document ou un besoin ponctuel.
- **Avec un cahier des charges** : on écrit d'abord ce que l'on veut, et l'assistant s'y réfère. Les résultats sont reproductibles, ce qui permet par exemple d'essayer plusieurs solutions au même problème. C'est indispensable dès qu'un travail doit devenir une routine fiable.

Dans ce cours, on travaille surtout au fil de la conversation, en ajoutant des éléments de cahier des charges quand c'est possible : la fiche de consignes en séance 2, puis le cahier des charges des projets en séance 4. Les solutions intermédiaires sont toutes valables.

#### À quoi ressemble opencode

opencode s'utilise dans une fenêtre de commande : on tape `opencode`, et une zone de saisie apparaît. On y écrit ses demandes comme dans un chat, mais l'assistant peut aussi agir sur les fichiers du dossier où on l'a ouvert.

![[images/opencode-lancement.png]]
**Figure G3 · opencode au lancement.** En bas de la zone de saisie : le mode (Build) et le modèle utilisé (Big Pickle). En dessous : le dossier de travail.

#### Comment l'assistant travaille

![[schemas/figure-g4.svg]]
**Figure G4 · Comment l'assistant travaille.** Le modèle d'IA n'agit jamais lui-même. Il demande une action, opencode l'exécute et lui rapporte le résultat, et ainsi de suite jusqu'à la réponse finale.

Le nombre d'allers-retours change d'une fois à l'autre : on ne peut pas prévoir exactement ce que fera l'assistant. C'est pourquoi on vérifie toujours le résultat.

> [!note]
> **Note.** On peut limiter le nombre d'allers-retours, grâce à un réglage appelé *steps* (« étapes »). Cela évite qu'un assistant, ou un assistant spécialisé, tourne en rond sans fin. On le retrouve en séance 3.

#### Exercices

> [!question] G1 · « Bonjour, qui es-tu ? », de deux façons (découverte · 40 min)
> Dans la fenêtre de commande de la machine de TP, tapez ces lignes une par une. Le texte après `#` est une explication, il n'est pas à taper.
>
> ```
> mkdir test1      # crée un dossier « test1 »
> cd test1         # entre dans ce dossier
> opencode         # ouvre l'assistant
> ```
>
> Tapez `/models` et choisissez le modèle **qwen3.8 27b**. Écrivez *Bonjour, qui es-tu ?*, lisez la réponse, puis tapez `/export` pour enregistrer la conversation.
>
> Recommencez dans un second dossier, mais en mettant cette fois la question dans un fichier :
>
> ```
> mkdir test2
> cd test2
> echo "Bonjour, qui es-tu ?" > greeting.md   # écrit la question dans un fichier
> opencode
> ```
>
> Dans l'assistant, tapez `@greeting.md` (le `@` joint un fichier), validez, puis `/export`.
>
> > [!success]- Ce qu'il faut observer
> > - Dans le premier cas, la conversation enregistrée contient votre phrase et la réponse, rien de plus.
> > - Dans le second, l'assistant déclenche un outil de lecture de fichier (l'action `read`) pour lire le contenu de `greeting.md`, puis le joint à la question. On voit cet appel d'outil dans l'enregistrement, qui est plus long alors que la question est la même.
> > - Notez aussi que les deux réponses à la même question peuvent ne pas avoir le même niveau de détail. Le modèle ne répond jamais deux fois exactement de la même façon, et il n'a pas reçu le même texte dans les deux cas.
> > - Ce qu'il faut retenir : le modèle reçoit toujours plus que ce que vous tapez. opencode ajoute ses propres règles et le contenu des fichiers. C'est le sujet de la séance 2.

> [!note]
> **Le point d'exclamation `!`.** Un message qui commence par `!` n'est pas une question pour l'assistant : c'est une commande pour la fenêtre de commande, lancée sans quitter opencode. Par exemple `!ls` affiche la liste des fichiers du dossier. Le résultat s'affiche et l'assistant le voit aussi : vous pouvez ensuite lui demander « Que contient ce dossier ? ».

> [!question] G2 · Une liste de courses à cocher (application · 50 min)
> Créez un dossier `courses`, entrez-y et ouvrez opencode, comme dans G1. Copiez cette consigne :
>
> ```
> Crée un fichier index.html qui affiche une liste de courses : un champ pour écrire
> un article, un bouton "Ajouter", et une case à cocher devant chaque article.
> Tout dans un seul fichier, sans rien télécharger d'internet. Moins de 60 lignes.
> ```
>
> Pour voir la page, copiez le fichier sur votre ordinateur. Dans une fenêtre de commande de **votre ordinateur** (pas dans opencode), tapez :
>
> ```
> scp <login>@<machine-acces>:courses/index.html .
> ```
>
> Ouvrez le fichier `index.html` récupéré dans votre navigateur. Demandez ensuite une amélioration : *Ajoute un bouton qui supprime les articles cochés.*
>
> > [!success]- Ce qu'il faut observer
> > - La page s'ouvre, on peut ajouter des articles et les cocher. Le nouveau bouton efface les articles cochés et garde les autres.
> > - Si l'assistant a créé plusieurs fichiers ou veut installer des logiciels, c'est que la consigne n'était pas assez précise. Rappelez-lui « un seul fichier, rien à télécharger ».
> > - Ce qu'il faut retenir : plus la consigne est précise et courte, plus un petit modèle réussit. Une tâche à la fois.

> [!question] G3 · Faire vérifier la page par opencode (application · 15 min)
> Toujours dans le dossier `courses`, demandez à l'assistant de contrôler son propre travail :
>
> ```
> Vérifie le fichier index.html sans le modifier. Pour chaque point de la consigne
> (champ de saisie, bouton Ajouter, case à cocher devant chaque article, bouton qui
> supprime les articles cochés, un seul fichier sans rien télécharger d'internet),
> réponds "OK" ou "manquant", avec la ligne concernée. Signale aussi les erreurs
> que tu repères dans le code.
> ```
>
> Comparez ensuite son verdict avec ce que vous avez constaté vous-même dans le navigateur en G2.
>
> > [!success]- Ce qu'il faut observer
> > - Pour vérifier, l'assistant relit le fichier avec l'outil de lecture (`read`), parfois aussi avec une recherche dans le texte (`grep`). Il ne modifie rien, parce que la consigne le lui interdit.
> > - Il répond point par point. Une liste de contrôle précise donne une vérification plus fiable qu'un simple « vérifie que ça marche ».
> > - Il lit le code, mais il ne voit pas la page s'afficher : il peut dire « OK » pour un bouton qui ne fonctionne pas. Sa vérification complète la vôtre, elle ne la remplace pas.
> > - S'il signale un point « manquant », demandez-lui de le corriger, puis relancez la vérification : c'est la démarche « faire, vérifier, corriger » qui servira dans les projets.

> [!question] G4 · Les limites du tout petit modèle (observation · 15 min)
> Dans un nouveau dossier `limites`, ouvrez opencode, tapez `/models` et choisissez **Qwen 3.5** (`litellm/ll_wired-qwen3.5:0.8b`, 500 Mo en mémoire). Posez-lui ces quatre demandes, une par une, et notez ce qui se passe :
>
> 1. *Quelle est la capitale de la France ?*
> 2. *J'ai 3 boîtes de 12 œufs. J'en casse 6, puis je donne la moitié de ce qui reste. Combien m'en reste-t-il ?*
> 3. *Crée un fichier courses.txt qui contient trois articles, un par ligne.*
> 4. *Crée un fichier index.html avec une liste de courses à cocher, comme en G2.*
>
> > [!success]- Ce qu'il faut observer
> > - **Question 1** : réponse juste et rapide. Pour une question simple et connue, le petit modèle suffit.
> > - **Question 2** : la bonne réponse est 15 (3 × 12 = 36, 36 − 6 = 30, puis 30 ÷ 2 = 15). Le petit modèle se trompe souvent dans un raisonnement en plusieurs étapes, tout en répondant avec assurance.
> > - **Question 3** : la tâche demande une action. Le petit modèle peut réussir, mais il lui arrive d'afficher le contenu du fichier au lieu de le créer, ou de mal utiliser l'outil d'écriture.
> > - **Question 4** : la tâche est trop longue pour lui. On voit des pages incomplètes, des consignes oubliées, voire un assistant qui tourne en rond jusqu'à la limite d'étapes (*steps*).
> > - Avec Qwen 3.8, les questions 2 et 4 réussissent bien plus souvent, mais la réponse prend plus de temps.
> > - **Ce qu'il faut retenir :** un modèle très léger est rapide et peu coûteux, mais il ne convient qu'à des tâches courtes, simples et bien cadrées. C'est pourquoi on le réserve en séance 3 à un assistant spécialisé qui suit une procédure en quelques étapes. Une réponse affirmée n'est pas une réponse juste : il faut vérifier.

> [!question] G5 · Mêmes questions avec Big Pickle : la vitesse de réponse (observation · 15 min)
> Toujours dans le dossier `limites`, tapez `/models` et choisissez **Big Pickle** (`opencode/big-pickle`). Posez-lui les quatre demandes de G4, une par une.
>
> À chaque réponse, relevez le **débit** affiché par opencode, en **tokens par seconde** (morceaux de mots produits par seconde). S'il n'apparaît pas, l'option correspondante est `"session": { "tps": true }` dans le fichier `~/.config/opencode/cli.json`. Notez vos relevés dans un tableau :
>
> | Modèle | Débit (tokens/s) | Calcul des œufs juste ? | Liste de courses réussie ? |
> |---|---|---|---|
> | Qwen 3.5 (G4, serveur de l'INSA) | … | … | … |
> | Big Pickle (service en ligne) | … | … | … |
>
> > [!note]
> > **Attention.** Big Pickle tourne hors de l'INSA : vos questions partent sur internet. Ici, ce sont des questions sans enjeu. N'y mettez jamais de données personnelles ou confidentielles.
>
> > [!success]- Ce qu'il faut observer
> > - Big Pickle est un modèle bien plus gros, hébergé sur des serveurs spécialisés. Il réussit en général le calcul des œufs et la liste de courses là où Qwen 3.5 échoue.
> > - Le débit ne mesure que la vitesse d'écriture, pas la qualité. Un tout petit modèle peut écrire vite des réponses fausses, un gros modèle peut écrire plus lentement des réponses justes.
> > - Le débit dépend aussi de la machine et de sa charge. Pendant le TP, tout le groupe interroge le même serveur de l'INSA : les débits baissent quand tout le monde travaille en même temps. Avant de conclure, comparez vos chiffres avec ceux de vos voisins.
> > - Pour Big Pickle s'ajoute le temps de trajet sur internet : la première réponse peut mettre plus longtemps à commencer, même si le débit est ensuite élevé.
> > - **Ce qu'il faut retenir :** choisir un modèle, c'est arbitrer entre la qualité des réponses, la vitesse, le coût et la confidentialité. Aucun modèle ne gagne sur les quatre tableaux.

## Séance 2

### Séance 2 · Harnais et contexte
#informaticien

> [!abstract] À la fin de la séance, l'étudiant sait
> - distinguer ce que le harnais fait de ce que le modèle voit ;
> - estimer la taille d'un contexte et anticiper la compaction ;
> - écrire un `AGENTS.md` utile pour un petit modèle ;
> - régler les permissions allow ask deny et annuler une modification.

#### Déroulé

| Durée | Activité | Support |
|---|---|---|
| 0:00–0:25 | Les choses cachées : harnais et contexte | Schéma 3 et tableau |
| 0:25–0:40 | Tokens, fenêtre, compaction : ordres de grandeur entre Claude et Qwen | Tableaux du cours |
| 0:40–1:15 | TP : E5, écrire un `AGENTS.md` | Exercice E5 |
| 1:15–1:50 | TP : E6, permissions de projet | Exercice E6 |
| 1:50–2:05 | TP : E7, `/undo` et `/redo` | Exercice E7 |
| 2:05–2:30 | TP : E8, mesurer et compacter le contexte | Exercice E8 |
| 2:30–3:00 | Bilan de la séance et rattrapage des exercices | — |

#### Harnais et contexte

![[schemas/figure-i6.svg]]
**Figure I6 · Harnais et contexte.** Le harnais se configure, le contexte se subit. Un meilleur `AGENTS.md` améliore le contexte mais ne change rien au harnais. À l'inverse, changer de harnais avec le même modèle change le résultat.

|   | Harnais | Contexte |
|---|---|---|
| **Nature** | Du code qui tourne sur la machine | Du texte (des tokens) |
| **Durée de vie** | Toute la session | Reconstruit à chaque appel au LLM |
| **Rôle** | Décide quoi envoyer, exécute, applique les règles | Ce que le modèle « sait » à cet instant |
| **Limite** | Ce que le programme sait faire | La fenêtre : 110 000 tokens déclarés pour le 27b |
| **On agit dessus via** | Config, plugins, agents, permissions | Ce qu'on écrit, les fichiers lus, `/compact` |

> [!note]
> **Repères.** 1 token ≈ 0,65 mot en français ≈ 3,8 caractères. 110 000 tokens représentent environ 230 pages de livre, dont 10 à 20 k sont consommés avant le premier message (prompt système, outils, `AGENTS.md`). La sortie est limitée à 8 192 tokens : un fichier long ne peut pas être écrit d'un seul coup.
>
> Autres repères : 1 page de livre ≈ 300 mots, 1 page Word ≈ 500 mots, 1 feuillet = 1 500 signes. Les tokenizers diffèrent d'un modèle à l'autre : ce sont des ordres de grandeur.

Le contexte est la zone de rappel que le harnais transmet au LLM à chaque appel, complétée des nouveaux faits significatifs. Sa taille fait le coût d'une session et s'ajoute à la mémoire dont le modèle a besoin pour produire une réponse. Pour aller plus vite, il peut être mis en cache sur le serveur afin de ne pas être rechargé à chaque appel. La taille de la fenêtre pèse beaucoup sur les capacités de raisonnement : avec 110 k tokens, le Qwen 3.8 peut recevoir à chaque requête l'équivalent d'environ 230 pages. Lors d'un compactage, la fenêtre est réduite et une partie de l'information précédente est perdue. Le compactage peut être problématique sur certains modèles.

##### Claude et Qwen : fenêtre de contexte

|   | Claude (Opus 5.5) | ll-qwen3.8:27b-mlx |
|---|---|---|
| **Harnais** | Claude Code | opencode |
| **Fenêtre de contexte** | 1 000 000 tokens | 262 144 au maximum (modèle), 110 000 déclarés dans opencode |
| **En pages de livre (~300 mots)** | ~2 200 pages | ~600 au maximum, ~230 avec la limite d'opencode |
| **En pages Word (~500 mots)** | ~1 300 pages | ~140 pages (limite d'opencode) |
| **Réservé avant la conversation** | ~31 k (prompt, outils, skills, MCP) | ~10 à 20 k (prompt, outils, `AGENTS.md`) |
| **Marge de compaction / sortie** | 33 k (compaction automatique) | 8 192 (sortie maximale) |
| **Taille du modèle** | Non publiée | 27,8 milliards de paramètres, NVFP4 (4 bits) |
| **Où il tourne** | Cloud Anthropic | Local : `serveurllm` (Mac Studio M2 Ultra, 192 Go), via LiteLLM |
| **Coût** | Payant | Gratuit (hors électricité) |
| **Confidentialité** | Données envoyées à Anthropic | Rien ne sort du réseau INSA |

##### Exemple : occupation d'une session Claude (`/context`)

| Catégorie | Tokens | % |
|---|---|---|
| Prompt système | 3 k | 0,3 % |
| Outils système | 18,3 k | 1,8 % |
| Outils différés (système + MCP) | 30,2 k | 3,0 % |
| Skills | 6,2 k | 0,6 % |
| Instructions MCP | 0,7 k | 0,1 % |
| Messages (la conversation) | 122,4 k | 12,2 % |
| Marge d'autocompaction | 33 k | 3,3 % |
| **Espace libre** | **816,4 k** | **81,6 %** |
| **Total utilisé** | **150,7 k / 1 M** | **15 %** |

Le fichier `AGENTS.md` pilote ce contexte : il indique les informations pertinentes et peut déclencher certaines actions. Le contexte peut aussi être manipulé par les fichiers de configuration du CLI, et certaines actions produisent une information qui y est ajoutée.

#### Exercices

> [!question] E5 · Un `AGENTS.md` pour un petit modèle (configuration · 40 min)
> Dans `compteur/`, lancer `/init` et lire le fichier `AGENTS.md` produit. Le remplacer par un fichier de 10 lignes au plus qui impose : réponses en français, fichiers HTML autonomes, modifications par petites étapes, et vérification de la taille d'un fichier avant de le lire. Tester avec : *Ajoute un historique des 5 dernières valeurs sous le compteur.*
>
> > [!success]- Correction
> > ```
> > # Projet compteur
> >
> > - Réponds toujours en français, en phrases courtes.
> > - Une application = un seul fichier HTML autonome, sans bibliothèque externe.
> > - Modifie le code par petites étapes : un `edit` ne remplace pas plus de 50 lignes.
> > - N'écris jamais plus de 150 lignes en un seul appel : squelette d'abord, puis `edit`.
> > - Si un `edit` échoue, relis le fichier avant de réessayer ; ne répète pas le même appel.
> > - Avant de lire un fichier, regarde sa taille (`wc -l`) ; au-delà de 200 lignes,
> >   utilise `grep` ou lis seulement les lignes utiles.
> > ```
> >
> > Ces règles viennent de l'`AGENTS.md` utilisé sur la machine de préparation. Elles corrigent des échecs réels du 27b : des `edit` trop gros qui échouent, ou la lecture d'un fichier entier qui sature le contexte. Pour observer l'effet, refaire la demande avec et sans le fichier, puis comparer le nombre d'appels `edit` dans `/export`.
> >
> > Point de cours : `AGENTS.md` est injecté à chaque appel. Chaque ligne coûte des tokens sur tous les tours, il faut donc rester bref.

> [!question] E6 · Permissions de projet (configuration · 40 min)
> Créer un `opencode.json` à la racine de `compteur/` qui : demande confirmation avant toute modification de fichier, interdit `rm`, autorise `ls` et `cat` sans demander, et demande pour le reste des commandes shell. Tester en demandant à l'agent de supprimer `index.html`.
>
> > [!success]- Correction
> > ```
> > {
> >   "$schema": "https://opencode.ai/config.json",
> >   "permission": {
> >     "edit": "ask",
> >     "bash": {
> >       "*": "ask",
> >       "ls*": "allow",
> >       "cat *": "allow",
> >       "rm *": "deny"
> >     }
> >   }
> > }
> > ```
> >
> > Vérification : `opencode debug config` liste les sources de configuration fusionnées (globale puis projet). Lors du test, la commande `rm` est refusée sans dialogue, et l'agent doit l'expliquer. Un petit modèle tente parfois un contournement (`mv`, `find -delete`) : c'est l'occasion de montrer que `"*": "ask"` le rattrape.
> >
> > La règle la plus spécifique l'emporte : `rm *` passe avant `*`. C'est le même mécanisme que le `python*: deny` de la configuration globale, qui oblige à passer par le sous-agent distant (S3).

> [!question] E7 · Revenir en arrière (manipulation · 20 min)
> Demander : *Passe le fond de la page en bleu foncé et le texte en blanc.* Vérifier dans le navigateur, puis taper `/undo`, recharger la page, taper `/redo` et recharger encore.
>
> > [!success]- Correction
> > `/undo` retire le dernier échange **et** restaure les fichiers modifiés pendant ce tour. Le fond redevient clair et le message réapparaît dans la zone de saisie, prêt à être reformulé. `/redo` rétablit l'échange et les fichiers.
> >
> > Limite à faire constater : une action externe (une requête web, une commande sur une autre machine) n'est pas annulée. Seuls les fichiers du projet le sont.

> [!question] E8 · Mesurer et compacter le contexte (observation · 30 min)
> Générer un gros fichier : `seq 1 20000 | sed 's/^/ligne /' > gros.txt`. Dans une nouvelle session, demander *Lis gros.txt et dis-moi ce que contient la ligne 12345*, en notant le compteur de tokens. Recommencer dans une autre session avec l'`AGENTS.md` de E5. Enfin, lancer `/compact` et comparer.
>
> > [!success]- Correction
> > - Sans consigne, l'agent lit le fichier : `read` tronque, mais plusieurs milliers de tokens partent quand même, et le modèle peut répondre faux s'il n'a vu qu'un extrait.
> > - Avec la règle « `wc -l` puis `grep` », l'agent fait `grep -n "^ligne 12345$" gros.txt` : quelques dizaines de tokens et une réponse exacte.
> > - `/compact` remplace l'historique par un résumé : le compteur baisse, mais les détails (par exemple le numéro exact) peuvent disparaître. C'est le prix de la compaction. Ici, `"compaction": {"auto": true}` la déclenche aussi automatiquement près de la limite.

#### La commande `/btw` : une question à côté

`/btw` pose une question ponctuelle sur la session en cours, sans l'ajouter à la conversation. Exemple : `/btw que fait la fonction maj() du compteur ?`

- Le modèle répond à partir du contexte déjà présent dans la session.
- La réponse s'affiche dans une fenêtre séparée, et ni la question ni la réponse ne sont ajoutées à l'historique.
- Le modèle n'appelle aucun outil et ne fait aucune action : il ne lit pas de fichier et ne modifie rien.

C'est l'outil adapté pour demander une explication en cours de travail. Le contexte ne grossit pas, et l'agent ne se met pas à modifier le code à partir d'une simple question. S'il faut lire un fichier qui n'est pas encore dans le contexte, posez une question normale.

### Séance 2 · Ce que l'assistant voit et retient
#généraliste

> [!abstract] À la fin de la séance, vous savez
> - ce que le modèle reçoit réellement à chaque étape ;
> - écrire une fiche de consignes que l'assistant lit à chaque fois ;
> - choisir ce que l'assistant a le droit de faire seul, ce qu'il doit demander et ce qui lui est interdit ;
> - annuler une modification.

| Durée | Activité |
|---|---|
| 0:00–0:30 | La mémoire de travail du modèle |
| 0:30–1:05 | Exercice G6 : votre fiche de consignes |
| 1:05–1:35 | Exercice G7 : demander la permission |
| 1:35–2:00 | Exercice G8 : revenir en arrière |
| 2:00–2:25 | Exercice G9 : une question à côté avec `/btw` |
| 2:25–3:00 | Bilan de la séance et rattrapage des exercices |

#### Ce que le modèle reçoit à chaque fois

![[schemas/figure-g5.svg]]
**Figure G5 · La mémoire de travail.** Le modèle n'a pas d'autre mémoire que ce bloc. Ce qui n'y figure pas, il ne le sait pas.

Le bloc grossit à chaque échange. Quand il devient trop gros (pour notre modèle, l'équivalent d'environ 230 pages de livre), opencode le résume automatiquement et des détails se perdent. Les IA comptent ce volume en « morceaux de mots » : environ 3 morceaux pour 2 mots en français.

|   | L'assistant (opencode) | La mémoire de travail |
|---|---|---|
| **C'est** | Un programme | Du texte |
| **Il change** | Rarement : on le règle une fois | À chaque échange : il grossit |
| **On agit dessus** | En réglant les autorisations et les assistants | Par ce qu'on écrit et les fichiers qu'on joint |

Notre modèle comparé à une IA du commerce :

|   | Claude (Anthropic) | Qwen 3.8 (INSA) |
|---|---|---|
| **Mémoire de travail** | Environ 2 200 pages de livre | Environ 230 pages |
| **Où il tourne** | Sur les serveurs d'Anthropic | Sur un serveur de l'INSA |
| **Coût** | Payant | Gratuit (hors électricité) |
| **Vos données** | Envoyées à Anthropic | Restent dans le réseau de l'INSA |

#### Exercices

> [!question] G6 · Votre fiche de consignes (réglage · 40 min)
> Dans le dossier `courses`, tapez `/init` : l'assistant écrit lui-même une fiche de consignes, le fichier `AGENTS.md`. Lisez-la. Demandez-lui ensuite de la remplacer par vos propres consignes, en langage courant, avec au plus 6 lignes. Exemple de demande : *Remplace le contenu de AGENTS.md par ces consignes : …*
>
> > [!success]- Exemple de fiche
> > ```
> > # Mes consignes
> > - Réponds en français, avec des phrases courtes.
> > - Ajoute mon prénom <xxx> à tes réponses.
> > - Explique ce que tu vas faire avant de modifier un fichier.
> > - Fais les modifications par petites étapes.
> > - Si quelque chose échoue, dis-le au lieu de réessayer sans fin.
> > ```
> >
> > Testez avec : *Ajoute un compteur du nombre d'articles en haut de la liste.* Si votre prénom apparaît dans la réponse, la fiche a bien été lue. La fiche est relue à chaque étape : elle coûte de la place dans la mémoire de travail, il faut donc la garder courte.

> [!question] G7 · Demander la permission (réglage · 35 min)
> Chaque action de l'assistant a l'un de trois statuts : autorisé (il agit seul), demander (il vous pose la question) ou interdit. Demandez à l'assistant de créer, dans le dossier `courses`, un fichier `opencode.json` avec exactement ce contenu :
>
> ```
> {
>   "$schema": "https://opencode.ai/config.json",
>   "permission": {
>     "edit": "ask",
>     "bash": { "*": "ask", "rm *": "deny" }
>   }
> }
> ```
>
> Quittez opencode. Dans la fenêtre de commande, toujours dans le dossier `courses`, vérifiez que la configuration est valide avec la commande `opencode debug config`. Si vos modifications s'affichent (les lignes `"edit": "ask"` et `"rm *": "deny"`), c'est que la configuration est prise en compte.
>
> Rouvrez opencode. Demandez ensuite : *Change la couleur du titre en bleu*, puis *Supprime le fichier index.html*.
>
> > [!success]- Ce qu'il faut observer
> > - `"edit": "ask"` : avant de modifier le fichier, l'assistant affiche la modification et attend votre accord.
> > - `"rm *": "deny"` : la suppression (`rm`) est refusée d'office. L'assistant ne peut pas passer outre, parce que c'est opencode qui bloque l'action, pas le modèle qui décide.
> > - `"*": "ask"` : toutes les autres commandes demandent votre accord. Si l'assistant cherche un autre moyen d'effacer le fichier, il doit vous le demander.

> [!question] G8 · Revenir en arrière (manipulation · 30 min)
> **Sauvegarder les versions des fichiers.** Pour revenir en arrière, il faut avoir gardé une trace des états successifs des fichiers, un peu comme les versions successives d'un document. Un outil appelé **git** s'en charge : il enregistre ces versions dans le dossier du projet. opencode s'appuie dessus pour annuler une modification. Sans dépôt git, `/undo` ne remet pas forcément les fichiers dans leur état précédent.
>
> Dans le dossier `courses`, commencez par demander : *Ajoute un dépôt git à la racine du projet.*
>
> Demandez ensuite : *Mets le fond de la page en bleu foncé et le texte en blanc.* Récupérez la page et regardez-la. Tapez ensuite `/undo`, récupérez de nouveau la page, puis tapez `/redo`.
>
> > [!success]- Ce qu'il faut observer
> > À la première demande, l'assistant lance la commande `git init`. Le dossier contient désormais un dossier caché `.git`, où seront rangées les versions. Vous n'avez pas besoin d'y toucher.
> >
> > `/undo` annule le dernier échange **et** remet les fichiers dans leur état précédent : le fond redevient clair. Votre demande réapparaît dans la zone de saisie, prête à être reformulée. `/redo` rétablit l'échange et la modification. Attention : seules les modifications de fichiers sont annulées. Une recherche web ou un message envoyé ne peuvent pas être « dé-faits ».

> [!question] G9 · Une question à côté avec `/btw` (manipulation · 20 min)
> En plein travail, on a souvent une question rapide (« à quoi sert cette ligne ? ») sans vouloir l'ajouter à la conversation. Tapez par exemple : `/btw à quoi sert le bouton Ajouter dans le fichier ?`
>
> > [!success]- Ce qu'il faut observer
> > - La réponse s'affiche dans une fenêtre à part. Elle n'est pas ajoutée à la conversation, et la mémoire de travail ne grossit pas.
> > - Le modèle répond avec ce qu'il sait déjà de la conversation. Il ne fait aucune action : il n'ouvre aucun fichier et ne modifie rien.
> > - C'est l'outil idéal pour demander une explication sans risque. Si la réponse demande de lire un fichier pas encore ouvert, posez une question normale.

## Séance 3

### Séance 3 · Outils, agents et orchestration
#informaticien

> [!abstract] À la fin de la séance, l'étudiant sait
> - écrire une skill, chargée à la demande, et en installer une existante ;
> - alterner entre les agents primaires Plan et Build ;
> - décrire un sous-agent dans un fichier Markdown : modèle, permissions, procédure ;
> - confier une tâche simple à un modèle de 0,8 milliard de paramètres ;
> - déporter l'exécution de code sur une machine tierce.

#### Déroulé

| Durée | Activité | Support |
|---|---|---|
| 0:00–0:30 | Les skills. TP : E9, une skill de cuisine | Exercice E9 |
| 0:30–0:45 | Retour sur E3 : la liste des outils d'opencode et leur statut | Tableau des outils du cours |
| 0:45–1:05 | Agents primaires (<kbd>Shift</kbd>+<kbd>Tab</kbd>) et sous-agents (`explore`, `general`, puis les nôtres) | Schéma 4, E10 |
| 1:05–1:45 | TP : E11, sous-agent d'exploration web sur le 0,8b | Exercice E11 |
| 1:45–2:25 | TP : E12, sous-agent d'exécution Python distante | Exercice E12 |
| 2:25–2:50 | TP : E13, orchestration complète | Exercice E13 |
| 2:50–3:00 | Extensions : skills, MCP, plugins. Comment choisir ? | Discussion |

#### Les skills : un savoir-faire chargé à la demande

Une skill est un dossier qui contient un fichier `SKILL.md` : un en-tête (`name`, `description`) suivi d'instructions. Au démarrage, opencode ne place dans le contexte que le **nom et la description** de chaque skill. Quand une demande correspond à la description, le modèle appelle l'outil `skill`, et c'est seulement à ce moment que les instructions entrent dans le contexte.

|   | `AGENTS.md` | Skill |
|---|---|---|
| **Chargé** | À chaque appel | À la demande, quand le modèle le décide |
| **Contenu** | Règles générales du projet | Procédure précise pour une tâche donnée |
| **Coût en contexte** | Tout le texte, tout le temps | La description seule, puis le texte quand la skill sert |
| **Déclenchement** | Automatique | Par le modèle, d'après la description |

On range donc dans une skill un savoir-faire précis et occasionnel. La description fait tout le travail de déclenchement : elle doit reprendre les mots que l'utilisateur emploiera. Pour charger les skills de façon fiable, on utilise le Qwen 3.8 (27b).

> [!question] E9 · Une skill de cuisine : `recette-ajustee` (configuration · 30 min)
> Dans un dossier `cuisine/`, créer le fichier `.agents/skills/recette-ajustee/SKILL.md` :
>
> ```
> ---
> name: recette-ajustee
> description: Adapte une recette de cuisine à un nombre de personnes et produit la liste de courses. À utiliser dès qu'on demande d'ajuster une recette, de changer le nombre de personnes ou de préparer les courses d'un repas.
> ---
> 1. Calcule le coefficient : personnes voulues ÷ personnes de la recette.
> 2. Multiplie chaque quantité. Arrondis à l'unité ce qui ne se coupe pas
>    (œufs, citrons, pincées) ; arrondis les grammes à 10 g près.
> 3. Écris la recette ajustée, puis la liste de courses regroupée par rayon :
>    frais, épicerie, fruits et légumes.
> 4. Termine par une ligne : « Coefficient appliqué : × … ».
> ```
>
> Lancer `opencode` avec le modèle `litellm/ll_wired-qwen3.8:27b-mlx` et vérifier avec `/skills` que la skill est reconnue. Demander ensuite :
>
> ```
> Voici ma recette de crêpes pour 4 personnes : 250 g de farine, 3 œufs,
> 50 cl de lait, 1 pincée de sel. Adapte-la pour 10 personnes et fais-moi
> la liste de courses.
> ```
>
> Refaire la même demande dans un dossier sans la skill, puis comparer les deux exports (`/export`).
>
> > [!success]- Correction
> > Résultat attendu avec la skill :
> >
> > ```
> > Crêpes pour 10 personnes
> > - 630 g de farine
> > - 8 œufs
> > - 125 cl de lait (1,25 l)
> > - 3 pincées de sel
> >
> > Liste de courses
> > - Frais : 8 œufs, 1,25 l de lait
> > - Épicerie : 630 g de farine, sel
> > - Fruits et légumes : rien
> >
> > Coefficient appliqué : × 2,5
> > ```
> >
> > - Dans l'export, un appel à l'outil `skill` (avec `recette-ajustee`) précède la réponse : les instructions sont entrées dans le contexte à ce moment-là, pas avant.
> > - Les règles sont appliquées : 7,5 œufs arrondis à 8, 625 g de farine arrondis à 630 g, liste rangée par rayon, ligne finale du coefficient.
> > - Sans la skill, le format change d'une fois à l'autre, et l'on voit souvent « 7,5 œufs » ou une liste de courses non classée.
> > - Si le modèle ne charge pas la skill, deux réglages : enrichir la description avec les mots de la demande (« recette », « personnes », « courses »), ou demander explicitement *Utilise la skill recette-ajustee*.

> [!question] E9b · Trouver et installer une skill existante (pour aller plus loin · 25 min)
> Avec le Qwen 3.8, demander simplement :
>
> ```
> find a skill for png processing
> ```
>
> Suivre ce que fait l'agent, puis, **avant d'accepter l'installation**, lui faire afficher le `SKILL.md` trouvé. Une fois la skill installée, vérifier avec `/skills`, puis demander : *Redimensionne photo.png à 50 %.*
>
> > [!success]- Correction
> > - La demande déclenche la skill `find-skills`, si elle est installée (c'est le cas sur la machine d'accès, dans `~/.agents/skills/`). Elle décrit l'écosystème des skills ([skills.sh](https://skills.sh/)) et son CLI `npx skills find` / `npx skills add`.
> > - `npx` n'est pas installé sur la machine d'accès : l'agent se rabat sur GitHub et trouve `github/awesome-copilot@image-manipulation-image-magick` (format `propriétaire/dépôt@skill`). Il l'installe dans `~/.agents/skills/image-manipulation-image-magick/SKILL.md`.
> > - L'en-tête de la skill contient : `compatibility: Requires ImageMagick installed and available as magick on PATH`. Or ImageMagick n'est pas installé sur la machine d'accès : la demande de redimensionnement échoue (`magick` introuvable). Une skill apporte un savoir-faire, pas les outils qu'il utilise.
> > - Deux issues : demander l'installation d'ImageMagick à l'administrateur, ou faire exécuter les commandes sur une autre machine, comme le sous-agent `remote-python` écrit plus loin dans cette séance (E12).
> > - **Sécurité.** Une skill trouvée sur internet est écrite par un inconnu, et elle entre dans le contexte avec autorité. Elle peut faire lancer des commandes. On la lit avant de l'installer, comme un script, et les permissions (`"*": "ask"`) restent le filet de sécurité.

> [!question] E9c · Une skill Excel : la recette en tableur (pour aller plus loin · 35 min · après E13)
> Ajouter une skill de traitement de fichiers Excel, puis l'utiliser sur la recette de E9 :
>
> 1. Avec le Qwen 3.8, dans le dossier `cuisine/` : `find a skill for excel files`. Lire le `SKILL.md` proposé avant d'accepter l'installation, puis vérifier avec `/skills`.
> 2. Demander ensuite :
>
> ```
> À partir de la recette de crêpes ajustée pour 10 personnes, fabrique un
> fichier recette.xlsx avec deux feuilles :
> - "Recette" : le nombre de personnes de la recette (4) et le nombre voulu (10),
>   le coefficient, puis un tableau Ingrédient / Unité / Pour 4 / Pour 10, où la
>   colonne Pour 10 est calculée par des formules à partir du coefficient ;
> - "Courses" : la liste de courses par rayon, qui reprend les quantités de la
>   feuille Recette.
> ```
>
> Récupérer `recette.xlsx` sur son poste, l'ouvrir dans Excel ou LibreOffice, puis changer le nombre de personnes voulues.
>
> > [!success]- Correction
> > - `find-skills` propose la skill `xlsx` du dépôt `anthropics/skills` (`anthropics/skills@xlsx`). Elle s'installe dans `~/.agents/skills/xlsx/` avec un `SKILL.md`, une licence et un dossier `scripts/` (dont `recalc.py`).
> > - Sa lecture montre ses prérequis : Python avec `openpyxl` et `pandas`, et LibreOffice pour recalculer les formules. Sur la machine d'accès, Python est interdit par les permissions (`python*: deny`), `openpyxl` n'est pas installé et LibreOffice non plus.
> > - L'agent écrit donc le script (par exemple `creer_recette.py`) et le confie au sous-agent `remote-python` (E12), qui l'exécute sur `serveurllm` avec `~/.local/bin/uv run --with openpyxl creer_recette.py`, puis rapatrie `recette.xlsx` avec `scp`. D'où le prérequis : avoir fait E12 et E13.
> > - La skill impose ses règles, et c'est tout son intérêt : police Arial, **formules plutôt que valeurs calculées**, hypothèses documentées. Feuille « Recette » attendue :
> >
> > | Cellule | Contenu | Valeur affichée |
> > |---|---|---|
> > | B1 | Personnes de la recette | 4 |
> > | B2 | Personnes voulues | 10 |
> > | B3 | `=B2/B1` | 2,5 |
> > | D6 | Farine : `=ROUND(C6*$B$3,-1)` | 630 |
> > | D7 | Œufs : `=ROUNDUP(C7*$B$3,0)` | 8 |
> > | D8 | Lait (cl) : `=C8*$B$3` | 125 |
> > | D9 | Sel (pincées) : `=ROUNDUP(C9*$B$3,0)` | 3 |
> >
> > - La feuille « Courses » renvoie à ces cellules (`=Recette!D7`…) plutôt que de recopier les nombres. En passant B2 de 10 à 6, toute la recette et la liste de courses se recalculent à l'ouverture.
> > - L'étape de recalcul de la skill (`recalc.py`, qui appelle LibreOffice) échoue faute de LibreOffice. Ce n'est pas bloquant : Excel ou LibreOffice recalculent les formules à l'ouverture du fichier. C'est un nouvel exemple de skill dont un outil manque, comme ImageMagick en E9b.

#### Les outils d'opencode et leur statut

Dans la boucle, le LLM demande implicitement des actions au CLI. Leur nombre est limité : il n'est pas nécessaire de savoir faire beaucoup de choses pour pouvoir tout faire. Exemple sur la machine de préparation, pour l'agent Build :

| Outil | Catégorie | Rôle | Statut (agent `build`) |
|---|---|---|---|
| `read` | Fichiers | Lire un fichier | autorisé (`*.env` : demande) |
| `edit` | Fichiers | Modifier ou créer un fichier | autorisé |
| `glob` | Recherche | Trouver des fichiers par motif (`**/*.py`) | autorisé |
| `grep` | Recherche | Chercher dans le contenu des fichiers | autorisé |
| `shell` | Exécution | Exécuter une commande bash | autorisé (sauf `python*`, `pip*`, `uv *`, `pytest*`, `ipython*` : interdit) |
| `webfetch` | Web | Lire une page web | autorisé |
| `websearch` | Web | Faire une recherche web | autorisé |
| `browser` | Web | Piloter un navigateur | interdit |
| `todowrite` | Organisation | Écrire la liste de tâches de la session | autorisé |
| `todoread` | Organisation | Lire la liste de tâches | autorisé |
| `question` | Interaction | Poser une question à l'utilisateur | autorisé |
| `skill` | Extension | Charger une skill | autorisé |
| `subagent` | Délégation | Déléguer à un sous-agent (`explore`, `general`…) | autorisé |
| `external_directory` | Permission | Accès aux fichiers hors du projet | autorisé |

#### Orchestration par sous-agents

La boucle tourne avec un agent principal, dans le TUI ou sans interface avec `opencode run`. Elle peut lancer plusieurs agents qui s'occupent chacun d'une tâche, par exemple : *Lance 3 agents pour vérifier le prix des yaourts chez Auchan, Leclerc et Intermarché.* L'agent `explore` analyse du code ou un répertoire à plusieurs niveaux de profondeur (`quick`, `medium`, `thorough`). L'agent `general` peut lancer d'autres agents.

![[schemas/figure-i7.svg]]
**Figure I7 · Orchestration par sous-agents.** Chaque sous-agent travaille dans son propre contexte, et seul son compte rendu revient dans le contexte de l'agent principal. C'est aussi un outil d'économie de tokens : la page web lue par `web-explore` ne remplit pas le contexte A.

#### Exercices

> [!question] E10 · Plan puis Build (manipulation · 20 min)
> Dans un dossier `convertisseur/`, passer en agent **Plan** avec <kbd>Shift</kbd>+<kbd>Tab</kbd> et demander : *Prépare le plan d'une page HTML autonome qui convertit des °C en °F et inversement.* Constater que rien n'est écrit. Repasser en **Build** et demander : *Applique le plan.*
>
> > [!success]- Correction
> > L'agent Plan a les modifications de fichiers désactivées ou soumises à demande : il propose un plan (fichier unique, deux champs, formule `F = C × 9/5 + 32`, mise à jour à la saisie) sans toucher au disque. Le passage en Build garde l'historique : le plan est dans le contexte et Build l'exécute. `opencode debug agents` montre les permissions effectives de chacun.
> >
> > Ce qu'il faut retenir : un « agent » d'opencode est surtout un jeu de permissions, un prompt et un modèle appliqués à la même boucle.

> [!question] E11 · Sous-agent d'exploration web sur le modèle 0,8b (agent · 40 min)
> Écrire le fichier agent d'un sous-agent `web-explore` qui fonctionne avec `litellm/ll_wired-qwen3.5:0.8b`, en lecture seule, avec uniquement les outils web et de lecture. Le tester depuis Build : *Utilise web-explore pour trouver la commande d'installation d'opencode sur opencode.ai.*
>
> > [!success]- Correction
> > Fichier `~/.config/opencode/agents/web-explore.md` (ou `.opencode/agents/` dans le projet) :
> >
> > ```
> > ---
> > description: Récupère et résume des pages web (webfetch, websearch). Lecture seule.
> >   À utiliser pour toute recherche ou relevé d'information sur Internet.
> > mode: subagent
> > steps: 25            # garde-fou : force une réponse si le modèle boucle
> > model: litellm/ll_wired-qwen3.5:0.8b
> > permission:
> >   task: deny         # pas de sous-sous-agent
> >   edit: deny
> >   write: deny
> >   shell: deny
> >   webfetch: allow
> >   websearch: allow
> >   read: allow
> >   grep: allow
> >   glob: allow
> > ---
> > Tu explores des pages web et tu résumes l'information. Tu ne modifies aucun fichier
> > et tu n'exécutes aucune commande.
> >
> > ## Procédure
> > 1. Si l'URL est inconnue, utilise d'abord `websearch`.
> > 2. Récupère la page avec `webfetch` (format markdown).
> > 3. Extrais seulement les faits qui répondent à la question.
> >
> > ## Règles
> > - Une URL à la fois. Ne suppose jamais le contenu d'une page non récupérée.
> > - Si une URL échoue, essaie une autre source ; ne recommence pas la même.
> > - Réponse courte : l'essentiel et l'URL d'origine.
> > ```
> >
> > Vérification : `opencode debug agents | grep web-explore`. Pour un modèle de 0,8b, trois choses font la différence : une description précise (c'est elle qui fait choisir l'agent), une procédure numérotée courte, et `steps` pour couper les boucles d'outils. On peut montrer en contre-exemple le même agent avec un prompt long et vague : il boucle ou invente le contenu de la page.

> [!question] E12 · Sous-agent d'exécution Python distante (agent · 40 min)
> La configuration globale interdit `python*`, `pip*`, `uv *` et `pytest*` en local. Écrire un sous-agent `remote-python` qui copie le projet sur la machine indiquée dans sa description, y exécute le script avec `uv` et rapporte la sortie. Il ne modifie aucun fichier.
>
> > [!success]- Correction
> > Squelette de `~/.config/opencode/agents/remote-python.md`. Remplacer `LOGIN` par son identifiant sur `serveurllm`, après avoir installé sa clé SSH avec `ssh-copy-id` pour que `BatchMode` fonctionne.
> >
> > ```
> > ---
> > description: Exécute les scripts Python sur serveurllm. À utiliser pour
> >   TOUTE exécution de code Python, test ou installation de paquet - jamais en local.
> > mode: subagent
> > steps: 25
> > model: litellm/ll_wired-qwen3.8:27b-mlx
> > permission:
> >   task: deny
> >   edit: deny                 # exécution seule : les corrections restent au parent
> >   bash:
> >     "*": ask
> >     "python*": deny
> >     "pip*": deny
> >     "uv *": deny
> >     "pwd": allow
> >     "ls*": allow
> >     "basename *": allow
> >     "tar czf - *": allow
> >     "ssh -o BatchMode=yes LOGIN@serveurllm *": allow
> >     "scp -o BatchMode=yes *": allow
> > ---
> > Tu es l'agent d'exécution distante. Python ne s'exécute JAMAIS en local.
> > Si la connexion SSH échoue, arrête-toi et rapporte l'erreur.
> > Tu ne crées ni ne modifies aucun fichier. Si l'exécution échoue, ne corrige rien :
> > rapporte l'erreur à l'agent qui t'a lancé.
> >
> > ## Procédure (PROJET = résultat de `basename "$PWD"`)
> > 1. Copier :
> >    tar czf - --exclude=.git --exclude=.venv --exclude=__pycache__ . | \
> >      ssh -o BatchMode=yes LOGIN@serveurllm \
> >      "mkdir -p ~/opencode-runs/PROJET && tar xzf - -C ~/opencode-runs/PROJET"
> > 2. Exécuter :
> >    ssh -o BatchMode=yes LOGIN@serveurllm \
> >      "cd ~/opencode-runs/PROJET && ~/.local/bin/uv run script.py"
> > 3. Dépendances : ~/.local/bin/uv run --with numpy script.py (jamais pip install).
> >
> > ## Compte rendu
> > La commande exécutée, le code de sortie, les dernières lignes de la sortie.
> > ```
> >
> > Points de cours :
> >
> > - Les permissions de commande sont des motifs : la ligne `ssh ... LOGIN@serveurllm *` n'autorise que cette machine.
> > - `~/.local/bin/uv` en chemin absolu, parce que le `PATH` d'une session SSH non interactive ne contient pas `uv`.
> > - Ajouter dans l'`AGENTS.md` du parent : « toute exécution Python passe par `remote-python` ; écris toi-même les scripts ». Sans cette ligne, le 27b tente `python3`, se fait refuser, puis abandonne.

> [!question] E13 · Orchestration : écrire en local, exécuter à distance (application · 25 min)
> Dans un dossier `stats/`, fournir `notes.csv` (colonnes `nom,note`, 10 lignes). Demander à Build : *Écris stats.py qui affiche la moyenne, le minimum et le maximum de notes.csv avec le module csv uniquement, puis fais-le exécuter par remote-python.*
>
> > [!success]- Correction
> > ```
> > import csv
> >
> > with open("notes.csv", newline="", encoding="utf-8") as f:
> >     notes = [float(r["note"]) for r in csv.DictReader(f)]
> >
> > print(f"n = {len(notes)}")
> > print(f"moyenne = {sum(notes) / len(notes):.2f}")
> > print(f"min = {min(notes)}  max = {max(notes)}")
> > ```
> >
> > Séquence attendue dans l'export : `edit` (création de `stats.py`) dans le contexte A, puis `task → remote-python`, avec dans le contexte D les appels `basename`, `tar | ssh` et `ssh … uv run stats.py`, puis le compte rendu résumé renvoyé à A. Si le script échoue, c'est A qui corrige, puis relance un **nouveau** sous-agent.

#### Mécanismes d'extension

Le vocabulaire n'est pas normalisé. Ce qui distingue les mécanismes, c'est le moment où ils entrent dans le contexte et ce qu'ils ajoutent au harnais.

| Mécanisme | Ce que c'est | Coût en contexte | Commande |
|---|---|---|---|
| **Sous-agent** | Prompt, modèle et permissions dans un fichier `.md` | Seule la description est chargée chez le parent | `opencode debug agents` |
| **Skill** | Instructions et fichiers chargés à la demande via l'outil `skill` | Description seule, puis le contenu quand il est chargé | — |
| **MCP** | Serveur externe qui ajoute des outils | Définitions d'outils à chaque appel | `opencode mcp list` |
| **Plugin** | Code qui modifie le harnais lui-même (ex. `opencode-plugin-litellm`) | Aucun en soi | `opencode plugin list` |

### Séance 3 · Des assistants spécialisés
#généraliste

> [!abstract] À la fin de la séance, vous savez
> - donner à l'assistant une fiche de savoir-faire qu'il ne sort qu'au besoin ;
> - faire préparer un plan avant de laisser l'assistant agir ;
> - expliquer pourquoi on confie une partie du travail à un assistant spécialisé ;
> - créer un assistant de recherche sur le web avec le petit modèle.

| Durée | Activité |
|---|---|
| 0:00–0:35 | Les fiches de savoir-faire. Exercice G10 : une recette sur mesure |
| 0:35–1:00 | Plusieurs assistants, plusieurs rôles |
| 1:00–1:35 | Exercice G11 : préparer avant d'agir |
| 1:35–2:35 | Exercice G12 : un assistant de recherche sur le web |
| 2:35–3:00 | G13 : démonstration, confier un calcul à une autre machine |

#### Les fiches de savoir-faire (skills)

La fiche de consignes (G6) est relue à chaque étape : elle occupe toujours de la place dans la mémoire de travail. Pour un savoir-faire dont on ne se sert que de temps en temps, opencode propose des **fiches de savoir-faire**, appelées *skills*. L'assistant ne garde en mémoire que leur titre et une phrase qui dit à quoi elles servent. Il ne sort la fiche complète que lorsqu'une demande correspond à cette phrase, comme on ouvre un livre de recettes à la bonne page seulement quand on cuisine.

> [!question] G10 · Une recette sur mesure (réglage · 35 min)
> Créez un dossier `cuisine`, ouvrez opencode et choisissez le modèle **Qwen 3.8** avec `/models`. Demandez-lui de créer la fiche de savoir-faire :
>
> ```
> Crée une skill recette-ajustee dans le projet, dans le fichier
> .agents/skills/recette-ajustee/SKILL.md, avec exactement ce contenu :
> ```
>
> ```
> ---
> name: recette-ajustee
> description: Adapte une recette de cuisine à un nombre de personnes et produit la liste de courses. À utiliser dès qu'on demande d'ajuster une recette, de changer le nombre de personnes ou de préparer les courses d'un repas.
> ---
> 1. Calcule le coefficient : personnes voulues ÷ personnes de la recette.
> 2. Multiplie chaque quantité. Arrondis à l'unité ce qui ne se coupe pas
>    (œufs, citrons, pincées) ; arrondis les grammes à 10 g près.
> 3. Écris la recette ajustée, puis la liste de courses regroupée par rayon :
>    frais, épicerie, fruits et légumes.
> 4. Termine par une ligne : « Coefficient appliqué : × … ».
> ```
>
> Quittez et rouvrez opencode, puis tapez `/skills` : la fiche `recette-ajustee` doit apparaître. Demandez ensuite :
>
> ```
> Voici ma recette de crêpes pour 4 personnes : 250 g de farine, 3 œufs,
> 50 cl de lait, 1 pincée de sel. Adapte-la pour 10 personnes et fais-moi
> la liste de courses.
> ```
>
> > [!success]- Ce qu'il faut observer
> > Vous devez obtenir à peu près ceci :
> >
> > ```
> > Crêpes pour 10 personnes
> > - 630 g de farine
> > - 8 œufs
> > - 125 cl de lait (1,25 l)
> > - 3 pincées de sel
> >
> > Liste de courses
> > - Frais : 8 œufs, 1,25 l de lait
> > - Épicerie : 630 g de farine, sel
> > - Fruits et légumes : rien
> >
> > Coefficient appliqué : × 2,5
> > ```
> >
> > - L'assistant a reconnu une demande de cuisine et a sorti la fiche au bon moment. Dans l'enregistrement de la conversation (`/export`), on voit l'action `skill` juste avant la réponse.
> > - Les règles de la fiche sont respectées : 8 œufs et non 7,5, la farine arrondie à 630 g, les courses rangées par rayon, et la ligne finale du coefficient.
> > - Faites la même demande dans un autre dossier, sans la fiche : la présentation change, et des « 7,5 œufs » peuvent apparaître.
> > - Si l'assistant n'utilise pas la fiche, demandez-le explicitement : *Utilise la skill recette-ajustee.* La phrase de description est essentielle : c'est elle qui permet à l'assistant de savoir quand sortir la fiche.

> [!question] G10b · Trouver une fiche de savoir-faire toute faite (pour aller plus loin · 25 min)
> Des fiches de savoir-faire écrites par d'autres sont partagées sur internet. Avec le Qwen 3.8, demandez (la demande se fait en anglais, la langue de ces fiches) :
>
> ```
> find a skill for png processing
> ```
>
> Regardez ce que fait l'assistant. **Avant d'accepter l'installation**, demandez-lui : *Montre-moi le contenu de cette skill et explique-moi ce qu'elle fait.* Une fois la fiche installée, tapez `/skills`, puis demandez : *Réduis l'image photo.png de moitié.*
>
> > [!success]- Ce qu'il faut observer
> > - L'assistant utilise une fiche déjà installée, `find-skills`, qui sait chercher d'autres fiches. Il cherche sur GitHub, un grand site de partage, et trouve `image-manipulation-image-magick`, qui retouche des images.
> > - En lisant la fiche, on découvre qu'elle a besoin d'un logiciel, ImageMagick. Il n'est pas installé sur la machine d'accès : la réduction de l'image échoue. Une fiche explique comment faire, mais elle n'apporte pas l'outil.
> > - Une fiche trouvée sur internet a été écrite par un inconnu, et l'assistant suivra ses instructions. Lisez-la toujours avant de l'installer, et gardez les autorisations « demander » de l'exercice G7 : elles vous laissent le dernier mot.

> [!question] G10c · La recette dans un tableur Excel (pour aller plus loin · 35 min · après G13)
> On ajoute une deuxième fiche de savoir-faire, pour les fichiers Excel, puis on s'en sert pour mettre la recette de G10 dans un tableur.
>
> 1. Dans le dossier `cuisine`, avec le Qwen 3.8, demandez : `find a skill for excel files`. Faites-vous expliquer la fiche trouvée avant d'accepter son installation, puis tapez `/skills`.
> 2. Demandez ensuite :
>
> ```
> À partir de la recette de crêpes ajustée pour 10 personnes, fabrique un
> fichier recette.xlsx avec deux feuilles :
> - "Recette" : le nombre de personnes de la recette (4) et le nombre voulu (10),
>   le coefficient, puis un tableau Ingrédient / Unité / Pour 4 / Pour 10, où la
>   colonne Pour 10 est calculée par des formules à partir du coefficient ;
> - "Courses" : la liste de courses par rayon, qui reprend les quantités de la
>   feuille Recette.
> ```
>
> Récupérez le fichier `recette.xlsx` sur votre ordinateur, comme la page web de G2, et ouvrez-le dans Excel ou LibreOffice. Changez le nombre de personnes voulues : que se passe-t-il ?
>
> > [!success]- Ce qu'il faut observer
> > - L'assistant trouve la fiche `xlsx`, publiée par Anthropic. En la lisant, on découvre qu'elle a besoin du langage Python et de modules spécialisés. Sur la machine d'accès, l'assistant n'a pas le droit de lancer Python : il écrit le programme et le fait exécuter sur le serveur de l'INSA par l'assistant de calcul (G13), qui rapporte le fichier.
> > - La fiche impose ses règles : par exemple, des **formules** plutôt que des nombres recopiés. Le tableau ressemble à ceci :
> >
> > | Cellule | Contenu | Valeur affichée |
> > |---|---|---|
> > | B1 | Personnes de la recette | 4 |
> > | B2 | Personnes voulues | 10 |
> > | B3 | `=B2/B1` | 2,5 |
> > | D6 | Farine : `=ROUND(C6*$B$3,-1)` | 630 |
> > | D7 | Œufs : `=ROUNDUP(C7*$B$3,0)` | 8 |
> > | D8 | Lait (cl) : `=C8*$B$3` | 125 |
> > | D9 | Sel (pincées) : `=ROUNDUP(C9*$B$3,0)` | 3 |
> >
> > - Si vous remplacez 10 par 6 dans la case B2, toutes les quantités et la liste de courses se mettent à jour d'elles-mêmes : c'est l'intérêt des formules.
> > - Une étape de vérification de la fiche a besoin d'un logiciel absent de la machine (LibreOffice). Ce n'est pas grave ici : le tableur refait les calculs à l'ouverture du fichier. Mais c'est une nouvelle preuve qu'une fiche toute faite suppose des outils qu'il faut avoir.

#### Plusieurs assistants, plusieurs rôles

opencode a deux modes principaux, que l'on change avec les touches <kbd>Shift</kbd>+<kbd>Tab</kbd> : **Plan** réfléchit et propose sans rien toucher, **Build** agit. Il peut aussi confier une partie du travail à des **assistants spécialisés**. Chacun a sa propre mémoire de travail et ses propres autorisations, et il peut utiliser un autre modèle.

![[schemas/figure-g6.svg]]
**Figure G6 · Les assistants spécialisés.** Chaque assistant spécialisé travaille dans sa propre mémoire et ne rapporte qu'un résumé. La page web lue par l'assistant de recherche n'encombre pas la mémoire de l'assistant principal.

Exemple : *Lance 3 assistants pour comparer le prix des yaourts chez Auchan, Leclerc et Intermarché.* Chaque assistant cherche de son côté, en même temps, et l'assistant principal compare les trois résumés.

#### Exercices

> [!question] G11 · Préparer avant d'agir (manipulation · 35 min)
> Dans un nouveau dossier `convertisseur`, ouvrez opencode, appuyez sur <kbd>Shift</kbd>+<kbd>Tab</kbd> (touche majuscule et touche tabulation) pour passer en mode **Plan** et demandez : *Prépare le plan d'une page web qui convertit des euros en dollars, avec un taux fixe de 1 € = 1,10 $.* Vérifiez qu'aucun fichier n'a été créé. Repassez en mode **Build** avec <kbd>Shift</kbd>+<kbd>Tab</kbd> et demandez : *Applique le plan.*
>
> > [!success]- Ce qu'il faut observer
> > En mode Plan, l'assistant décrit ce qu'il compte faire (un seul fichier, un champ en euros, le résultat en dollars, la formule) sans rien écrire. En mode Build, il garde le plan en mémoire et l'exécute. Relire le plan avant de dire « applique » permet de corriger un malentendu avant qu'il ne coûte du temps.

> [!question] G12 · Un assistant de recherche sur le web (réglage · 60 min)
> Un assistant spécialisé se décrit dans un simple fichier texte. Plutôt que de l'écrire vous-même, demandez à l'assistant principal de le créer :
>
> ```
> Crée un agent web-explore qui permet de chercher et résumer des pages web
> sans modifier les fichiers. Pose-moi les questions de permission et choisis
> un modèle léger local. Mets-lui ces instructions :
> 1. Si tu ne connais pas l'adresse de la page, cherche-la d'abord.
> 2. Lis la page.
> 3. Réponds en trois phrases au plus, avec l'adresse de la page.
> Ne devine jamais le contenu d'une page que tu n'as pas lue.
> ```
>
> Répondez à ses questions sur les permissions : l'assistant de recherche doit pouvoir lire le web, mais ni modifier des fichiers ni lancer des commandes. Quittez et rouvrez opencode, puis demandez : *Utilise web-explore pour trouver le nombre d'habitants de Lyon sur fr.wikipedia.org.*
>
> > [!success]- Ce qu'il faut observer
> > L'assistant crée un fichier `web-explore.md` dans un dossier d'agents (par exemple `~/.config/opencode/agents/`). Faites-le-vous afficher. Il doit ressembler à ceci :
> >
> > ```
> > ---
> > description: Cherche et résume des pages web. Ne modifie aucun fichier.
> > mode: subagent
> > steps: 25
> > model: litellm/ll_wired-qwen3.5:0.8b
> > permission:
> >   task: deny
> >   edit: deny
> >   shell: deny
> >   webfetch: allow
> >   websearch: allow
> > ---
> > Tu cherches et tu résumes de l'information sur le web.
> > 1. Si tu ne connais pas l'adresse de la page, cherche-la d'abord.
> > 2. Lis la page.
> > 3. Réponds en trois phrases au plus, avec l'adresse de la page.
> > Ne devine jamais le contenu d'une page que tu n'as pas lue.
> > ```
> >
> > - Le haut du fichier, entre les deux lignes `---`, contient les réglages : le modèle choisi et les permissions que vous avez accordées (lire le web : oui ; modifier des fichiers, lancer des commandes : non). Le bas contient les consignes, en langage courant.
> > - Vérifiez que le modèle choisi est bien un modèle léger, comme **Qwen 3.5** (`litellm/ll_wired-qwen3.5:0.8b`). Sinon, demandez à l'assistant de le changer.
> > - Si une ligne `steps` manque, demandez-la : `steps: 25` oblige l'assistant à répondre au bout de 25 étapes s'il tourne en rond.
> > - L'assistant principal confie la recherche à `web-explore` et reçoit seulement sa réponse courte.
> > - Le petit modèle se trompe plus souvent. Il faut lui donner des étapes numérotées, simples et peu nombreuses : c'est pourquoi on garde vos instructions 1, 2 et 3.

> [!question] G13 · Confier un calcul à une autre machine (démonstration · 25 min)
> Sur la machine de TP, l'assistant n'a pas le droit de lancer lui-même des programmes Python. Un assistant spécialisé, préparé par l'enseignant, envoie le programme au serveur de l'INSA, le lance là-bas et rapporte le résultat. Démonstration : à partir d'un fichier de notes, l'assistant écrit un petit programme de calcul de moyenne et le fait exécuter à distance.
>
> > [!success]- Ce qu'il faut observer
> > Le travail se partage en trois temps : l'assistant principal écrit le programme, l'assistant de calcul l'exécute ailleurs sans pouvoir le modifier, puis le résultat revient. Si le calcul échoue, c'est l'assistant principal qui corrige. Ce partage des rôles est réutilisé dans le projet « emploi du temps ».

## Séance 4

### Séance 4 · État, maintenance et mini-projet
#informaticien

> [!abstract] À la fin de la séance, l'étudiant sait
> - retrouver, reprendre, dupliquer et exporter une session ;
> - diagnostiquer une configuration cassée ;
> - réinitialiser opencode au bon niveau, sans perdre son travail ;
> - mener un petit projet par l'approche ingénierie.

#### Déroulé

| Durée | Activité | Support |
|---|---|---|
| 0:00–0:20 | Mémoire et état : le service de fond, la base, les sessions | Schéma de l'infrastructure |
| 0:20–0:45 | TP : E14, sessions | Exercice E14 |
| 0:45–1:20 | TP : E15, diagnostic d'une configuration cassée | Exercice E15 |
| 1:20–1:40 | E16 : l'échelle de réinitialisation | Tableau E16 |
| 1:40–2:50 | Mini-projet au choix : E17 (quiz), E18 (boîte en papier), E19 (emploi du temps) ou E20 (bioscience) | Exercices E17 à E20 |
| 2:50–3:00 | Bilan : agile ou ingénierie ? | Discussion |

> [!note]
> **Où sont les choses** (`opencode debug paths`). Configuration : `~/.config/opencode`. Données et base des sessions : `~/.local/share/opencode/opencode.db`. Journaux : `~/.local/share/opencode/log`. Cache : `~/.cache/opencode`. État : `~/.local/state/opencode`.

#### Exercices

> [!question] E14 · Manipuler les sessions (manipulation · 25 min)
> Retrouver la session de E4 et la reprendre. La dupliquer pour tester une variante (thème sombre) sans toucher l'originale. Exporter la session en JSON depuis le shell.
>
> > [!success]- Correction
> > ```
> > # dans le TUI
> > /sessions          # liste et choix d'une session du projet
> > /resume            # reprendre
> > /fork              # dupliquer à partir du point courant
> > /clear             # repartir d'un contexte vide (nouvelle session)
> >
> > # depuis le shell
> > cd compteur
> > opencode session list
> > opencode -c                          # reprendre la dernière session
> > opencode session export <ID> > compteur-session.json
> > opencode session import compteur-session.json
> > ```
> >
> > Une session est liée au **projet** (le dossier) : `opencode session list` lancé ailleurs ne la montre pas. Le fork copie l'historique, donc le contexte, mais pas les fichiers : les deux branches modifient le même `index.html`. Pour isoler aussi les fichiers, il faut `opencode run --worktree` dans un dépôt git.

> [!question] E15 · Diagnostiquer une configuration cassée (maintenance · 35 min)
> Sauvegarder la configuration, puis la casser volontairement en retirant une virgule dans `opencode.json` du projet `compteur/`. Lancer opencode, observer, diagnostiquer et réparer. Faire de même avec un nom de modèle erroné dans un agent.
>
> > [!success]- Correction
> > ```
> > cp opencode.json opencode.json.bak-$(date +%Y%m%d)   # toujours avant de modifier
> >
> > opencode debug config     # sources de config et erreur de parsing éventuelle
> > opencode debug agents     # agent avec modèle inconnu ?
> > opencode models | grep wired
> > opencode service status   # le service de fond répond-il ?
> > ls -t ~/.local/share/opencode/log | head -1           # journal le plus récent
> > tail -n 50 ~/.local/share/opencode/log/<fichier>
> >
> > cp opencode.json.bak-AAAAMMJJ opencode.json            # réparer
> > opencode service restart  # recharger après un changement de config globale
> > ```
> >
> > Méthode à retenir : sauvegarder, puis regarder la configuration effective, les agents, les modèles, le service et les journaux, dans cet ordre. La configuration du projet se superpose à la configuration globale, donc une erreur peut venir de l'une ou de l'autre.

> [!question] E16 · L'échelle de réinitialisation (maintenance · 20 min)
> Pour chaque symptôme, choisir le niveau de réinitialisation **le plus bas** qui le règle.
>
> Symptômes : (a) l'agent tourne en rond depuis 20 tours ; (b) le TUI ne répond plus mais les autres sessions fonctionnent ; (c) `opencode` ne démarre plus du tout après une mise à jour ; (d) un plugin récemment installé fait échouer chaque appel ; (e) on veut rendre une machine de TP propre pour le groupe suivant.
>
> > [!success]- Correction
> > | Niveau | Action | Ce qui est perdu | Symptôme |
> > |---|---|---|---|
> > | 1 | `/undo`, `/compact` ou `/clear` | Le contexte courant | (a) |
> > | 2 | `opencode session delete <ID>` | Une session | — |
> > | 3 | `opencode service restart` | Rien (les sessions sont en base) | (b) |
> > | 4 | `opencode plugin remove …` ou retour au `.bak` de config | La dernière modification de config | (d) |
> > | 5 | `opencode service stop` puis `mv ~/.cache/opencode ~/.cache/opencode.old` | Le cache (retéléchargé au lancement) | (c), avec `opencode upgrade` |
> > | 6 | `opencode service stop` puis `mv ~/.local/share/opencode ~/.local/share/opencode.old` | Toutes les sessions et les identifiants | (e) |
> >
> > On **déplace** plutôt qu'on ne supprime : un retour arrière reste possible. On arrête le service avant de toucher à la base, sinon il la réécrit. `opencode uninstall` conserve volontairement sessions, configuration et état. Au niveau 6, il faut refaire `opencode auth login` si les identifiants étaient stockés là.

### Séance 4 · Reprendre et réparer
#généraliste

> [!abstract] À la fin de la séance, vous savez
> - retrouver et reprendre une conversation ;
> - réagir quand l'assistant ne fonctionne plus, sans rien perdre ;
> - mener un petit projet avec un cahier des charges.

| Durée | Activité |
|---|---|
| 0:00–0:30 | Exercice G14 : retrouver son travail |
| 0:30–1:00 | Exercice G15 : quand ça ne marche plus |
| 1:00–1:15 | Exercice G16 : faire du ménage (sessions, serveur de fond, `/pair`) |
| 1:15–2:50 | Projet au choix : P1 à P6 (quiz d'ingénierie, emploi du temps, boîte en papier, bioscience, génie civil) |
| 2:50–3:00 | Bilan : au fil de la conversation ou avec un cahier des charges ? |

> [!question] G14 · Retrouver son travail (manipulation · 30 min)
> opencode enregistre chaque conversation et la range avec le dossier dans lequel vous l'avez ouverte. Retournez dans le dossier `courses`, ouvrez opencode et essayez :
>
> |   |   |
> |---|---|
> | `/sessions` | Voir la liste des conversations de ce dossier |
> | `/resume` | Reprendre une conversation là où vous l'aviez laissée |
> | `/fork` | Faire une copie de la conversation pour essayer une variante |
> | `/clear` | Démarrer une conversation vierge |
>
> > [!success]- Ce qu'il faut observer
> > Les conversations sont liées au dossier : ouvert depuis un autre dossier, opencode ne les montre pas. Une copie faite avec `/fork` duplique la conversation, pas les fichiers. Les deux versions travaillent donc sur le même `index.html`.

> [!question] G15 · Quand ça ne marche plus (réflexion · 30 min)
> Pour chaque situation, choisissez la réaction la plus douce qui règle le problème.
>
> > [!success]- Réponses
> > | Situation | Réaction | Ce que vous perdez |
> > |---|---|---|
> > | L'assistant tourne en rond ou s'embrouille | `/undo`, ou `/clear` pour repartir à neuf | La conversation en cours |
> > | L'écran ne répond plus | Dans la fenêtre de commande : `opencode service restart` | Rien : les conversations sont enregistrées |
> > | Ça ne marche plus après avoir changé un réglage | Remettre la copie de sauvegarde du fichier de réglages | Le dernier réglage |
> > | Rien ne fonctionne | Prévenir Stéphane Frénot | — |
> >
> > Deux réflexes : **faire une copie** d'un fichier de réglages avant de le modifier (vous pouvez demander à l'assistant de le faire), et **ne jamais supprimer** vous-même les dossiers d'opencode, car vos conversations y sont rangées.

> [!question] G16 · Faire du ménage (manipulation · 15 min)
> Au fil des séances, opencode accumule des conversations et laisse tourner un programme en arrière-plan. Voici comment repartir proprement. Ces commandes se tapent dans la fenêtre de commande, pas dans opencode.
>
> **Supprimer des conversations enregistrées**
>
> ```
> opencode session list                   # liste les conversations du dossier, avec leur identifiant
> opencode session delete <sessionId>     # supprime la conversation qui porte cet identifiant
> ```
>
> Remplacez `<sessionId>` par l'identifiant affiché par la première commande. Comme pour `/sessions`, la liste ne montre que les conversations du dossier dans lequel vous êtes.
>
> **Repartir de zéro**
>
> À chaque démarrage, opencode lance un serveur qui continue de tourner en arrière-plan, même quand on a fermé la fenêtre. Pour être sûr de repartir de zéro, arrêtez tous les programmes opencode :
>
> ```
> pkill -f opencode
> ```
>
> Cette commande ferme aussi toutes vos fenêtres opencode encore ouvertes : enregistrez votre travail avant. Elle n'arrête que vos propres programmes, pas ceux des autres utilisateurs de la machine. Le serveur redémarre tout seul au prochain lancement d'`opencode`, et vos conversations enregistrées sont conservées.
>
> **La commande `/pair`**
>
> Dans opencode, `/pair` (ou `/web`) sert à **relier un autre appareil** au serveur d'opencode. Elle affiche une adresse de connexion qui contient un code. En l'ouvrant dans un navigateur, on retrouve ses conversations ailleurs que dans la fenêtre de commande. Cette adresse donne accès à votre opencode : ne la partagez pas.
>
> **À vous :** listez les conversations du dossier `courses` et supprimez-en une dont vous n'avez plus besoin. Vérifiez ensuite avec `/sessions` dans opencode qu'elle a disparu.

## Mini-projets

### Mini-projets
#informaticien

Quatre projets, à mener en binôme en S4 ou en travail personnel. Ils suivent la même démarche : une spécification écrite à la main, un plan validé en agent Plan, une réalisation par petites étapes, puis une vérification qui ne dépend pas du modèle (une règle graduée, un script de contrôle).

> [!note]
> **Règle commune.** Le modèle est mauvais en géométrie et en combinatoire. On ne lui demande donc ni de « calculer » un patron ni de « trouver » un emploi du temps de tête. On lui fait écrire le fichier ou le programme qui le fait, et on vérifie le résultat avec un outil.

> [!question] E17 · Mini-projet : un quiz en approche ingénierie (projet · 70 min)
> Par binôme, dans un dossier `quiz/` vierge, écrire un fichier `SPEC.md` qui propose la génération d'un QCM dans un domaine d'ingénierie à choisir dans la liste des départements de spécialité de l'INSA de Lyon : Biosciences (BS), Génie civil et urbanisme (GCU), Génie électrique (GE), Génie énergétique et environnement (GEN), Génie industriel (GI), Génie mécanique (GM), Informatique (IF), Science et génie des matériaux (SGM), Télécommunications, services et usages (TC).
>
> 1. Écrire à la main `SPEC.md` (une demi-page au plus), qui fixe le domaine choisi, et `AGENTS.md`, en reprenant E5.
> 2. En agent Plan : *Lis SPEC.md et propose un plan en étapes de moins de 50 lignes de code chacune.*
> 3. En Build : réaliser étape par étape, vérifier dans le navigateur après chaque étape et utiliser `/undo` si besoin.
> 4. Option : ajouter `check.py`, qui valide le fichier `questions.json`, et le faire exécuter par `remote-python`.
> 5. Exporter la session et noter le nombre de tours et d'échecs d'`edit`.
>
> > [!success]- Correction : exemple de SPEC.md et grille
> > ```
> > # Quiz HTML
> >
> > ## But
> > Une page index.html autonome (aucune bibliothèque) qui pose 5 questions à choix multiple
> > sur un domaine d'ingénierie : ici le Génie électrique (GE) de l'INSA de Lyon
> > (loi d'Ohm, puissance, condensateur, transformateur, diode).
> >
> > ## Données
> > questions.json : [{"q": "...", "choix": ["a","b","c"], "bonne": 1}, ...]
> > Les questions sont aussi recopiées dans index.html (ouverture sans serveur).
> >
> > ## Comportement
> > - Une question à la fois, 3 boutons de réponse.
> > - Après un clic : vert si juste, rouge sinon, bouton "Suivante".
> > - À la fin : score "x / 5" et bouton "Recommencer".
> >
> > ## Contraintes
> > - Moins de 150 lignes au total. Français. Pas de framework.
> > ```
> >
> > | Critère | Points |
> > |---|---|
> > | Le quiz fonctionne et respecte la spécification | 6 |
> > | `SPEC.md` et `AGENTS.md` clairs, courts et testables | 4 |
> > | Plan découpé, étapes vérifiées une à une | 4 |
> > | Analyse de l'export : tours, échecs, ce qui a amélioré le comportement | 4 |
> > | Option `remote-python` réussie | 2 |
> >
> > Pour la discussion finale, faire réaliser le même quiz par un autre binôme en approche **agile**, sans `SPEC.md`, puis comparer le nombre de tours, la taille du contexte en fin de session et le respect des contraintes.

> [!question] E18 · Boîte en papier de 5 cm × 5 cm avec couvercle lié (projet · 70 à 90 min)
> Produire un patron imprimable, à l'échelle réelle, d'une boîte cubique de 5 cm de côté, dont le couvercle est attaché au dos de la boîte et fermé par un rabat glissé à l'avant. On découpe le patron, on le plie et on le colle : la boîte doit se fermer.
>
> ![[schemas/figure-i8a.svg]]
> ![[schemas/figure-i8b.svg]]
> **Figure I8 · La boîte et son patron.** À gauche, la boîte assemblée, couvercle ouvert. À droite, son patron, dessiné en millimètres : traits pleins à découper, pointillés à plier. Les quatre languettes « colle » des côtés se collent à l'intérieur du dos et de la face avant. Le couvercle pivote sur le pli dos/couvercle, et son rabat se glisse derrière la face avant.
>
> **Livrables**
>
> - `SPEC.md` écrit à la main : dimensions, liste des pièces, conventions de trait, format d'impression.
> - `patron.svg` à l'échelle 1 : `width="160mm" height="222mm"`, `viewBox` en millimètres, pour une impression A4 « taille réelle ».
> - `index.html` qui affiche le patron et rappelle les étapes de pliage.
> - Option S3 : `patron.py`, paramétré par le côté `c`, qui régénère `patron.svg`. Il est exécuté par `remote-python` et le fichier est rapatrié avec `scp`.
> - La boîte réelle, pliée et collée.
>
> **Démarche conseillée**
>
> 1. Dans `SPEC.md`, donner la **position de chaque pièce en millimètres**. C'est ce qui fait réussir un modèle de 27b : il recopie une géométrie, il ne l'invente pas.
> 2. En Build, faire produire d'abord le carré du fond seul, l'ouvrir dans le navigateur et vérifier qu'il mesure 50 mm à la règle sur l'impression. Ajouter ensuite les pièces une à une.
> 3. Imprimer, plier, monter, et noter dans le compte rendu ce qui ne s'emboîte pas.
>
> > [!success]- Correction
> > Extrait de `SPEC.md` qui suffit au modèle :
> >
> > ```
> > # Patron de boîte 5 cm avec couvercle lié
> >
> > Unités : millimètres. Feuille SVG : width="160mm" height="222mm" viewBox="0 0 160 222".
> > Traits : découpe = trait plein noir 0.3 ; pli = pointillé 2 1.5.
> >
> > | Pièce      | Forme     | Position (x, y, largeur, hauteur) ou sommets |
> > |------------|-----------|---------------------------------------------|
> > | couvercle  | carré     | 55, 15, 50, 50                               |
> > | dos        | carré     | 55, 65, 50, 50                               |
> > | fond       | carré     | 55, 115, 50, 50                              |
> > | avant      | carré     | 55, 165, 50, 50                              |
> > | côté G     | carré     | 5, 115, 50, 50                               |
> > | côté D     | carré     | 105, 115, 50, 50                             |
> > | rabat      | trapèze   | (57,15) (61,5) (99,5) (103,15)              |
> > | rabats couvercle | trapèzes | (55,17)(45,25)(45,55)(55,63) et symétrique en x=105 |
> > | languettes | trapèzes de 10 mm | bords haut et bas des deux côtés    |
> >
> > Plis : toutes les arêtes communes entre deux pièces.
> > ```
> >
> > Résultat attendu pour `patron.svg` (extrait) :
> >
> > ```
> > <svg xmlns="http://www.w3.org/2000/svg" width="160mm" height="222mm" viewBox="0 0 160 222">
> >   <g fill="none" stroke="#000" stroke-width="0.3">
> >     <rect x="55" y="15"  width="50" height="50"/>   <!-- couvercle -->
> >     <rect x="55" y="65"  width="50" height="50"/>   <!-- dos -->
> >     <rect x="55" y="115" width="50" height="50"/>   <!-- fond -->
> >     <rect x="55" y="165" width="50" height="50"/>   <!-- avant -->
> >     <rect x="5"  y="115" width="50" height="50"/>   <!-- côté G -->
> >     <rect x="105" y="115" width="50" height="50"/>  <!-- côté D -->
> >     <polygon points="57,15 61,5 99,5 103,15"/>     <!-- rabat -->
> >     <polygon points="5,115 10,105 45,105 55,115"/> <!-- languette -->
> >     <!-- … autres languettes et rabats du couvercle … -->
> >   </g>
> >   <g stroke="#000" stroke-width="0.3" stroke-dasharray="2 1.5">
> >     <line x1="5" y1="115" x2="155" y2="115"/>      <!-- plis côtés/fond/languettes -->
> >     <line x1="5" y1="165" x2="155" y2="165"/>
> >     <!-- … plis du couvercle, du dos et du rabat … -->
> >   </g>
> > </svg>
> > ```
> >
> > Version paramétrée (option) : toutes les positions s'écrivent à partir de `c` (côté), `t = c/5` (languette) et `m = 5` (marge). Par exemple `X0 = m + c` et `Y0 = m + t` pour le coin du couvercle, puis le dos en `(X0, Y0 + c)` et le fond en `(X0, Y0 + 2c)`. La taille de la feuille vaut `(3c + 2m) × (4c + t + 2m)`. Avec `c = 50`, on retrouve exactement le tableau ci-dessus. C'est le test de non-régression à faire exécuter par `remote-python` : comparer la sortie de `patron.py 50` au fichier validé.
> >
> > Erreurs fréquentes du modèle et parades :
> >
> > - Une `viewBox` en pixels avec `width="600"` : la boîte imprimée ne mesure plus 5 cm. On impose les `mm` dans la spécification.
> > - Le couvercle attaché au fond au lieu du dos : la boîte n'a plus de charnière. On demande un schéma ASCII de la croix avant le SVG.
> > - Les languettes oubliées : la boîte ne tient pas. La liste des pièces de `SPEC.md` sert de liste de contrôle.
> > - L'impression mise à l'échelle par le navigateur : on imprime en « taille réelle / 100 % » et on vérifie la cote de 50 mm à la règle.

> [!question] E19 · Emploi du temps d'un département de formation (projet · 2 × 90 min)
> Produire l'emploi du temps d'une semaine pour plusieurs groupes d'un département, à partir de fichiers de données (cours, salles, indisponibilités des enseignants), avec un contrôle automatique des contraintes.
>
> > [!note]
> > **Jeu de données d'exemple.** Les contraintes et les fichiers ci-dessous servent d'exemple. Ils seront remplacés par les contraintes réelles du département fournies par l'enseignant. La démarche et la structure des fichiers restent les mêmes.
>
> **Contraintes (exemple)**
>
> - **Créneaux** : du lundi au vendredi, 4 créneaux de 1 h 45 par jour (08:00, 10:15, 14:00, 16:15).
> - **Contraintes dures** : un groupe, un enseignant et une salle ont au plus une séance par créneau. Le type de salle (TD/TP) correspond au cours. Les indisponibilités des enseignants sont respectées. Un groupe a au plus une séance d'une même matière par jour.
> - **Préférence** (bonus) : éviter les trous dans la journée d'un groupe.
>
> **Fichiers fournis**
>
> ```
> # donnees/cours.csv
> groupe,matiere,enseignant,type_salle,nb_seances
> 3TC-G1,Réseaux,Martin,TP,2
> 3TC-G1,Programmation,Bernard,TP,2
> 3TC-G1,Maths,Petit,TD,2
> 3TC-G2,Réseaux,Martin,TP,2
> 3TC-G2,Programmation,Bernard,TP,2
> 3TC-G2,Maths,Petit,TD,2
> 4TC-G1,Systèmes,Martin,TD,2
> 4TC-G1,IA,Bernard,TP,2
> ```
>
> ```
> # donnees/salles.csv
> salle,type
> TP-101,TP
> TP-102,TP
> TD-201,TD
>
> # donnees/indispo.csv
> enseignant,jour,creneau
> Martin,Lun,08:00
> Martin,Mer,14:00
> Bernard,Ven,16:15
> Petit,Mar,10:15
> ```
>
> **Fichiers à produire**
>
> | Fichier | Rôle | Écrit par |
> |---|---|---|
> | `SPEC.md` | Créneaux, contraintes dures et préférences, format des fichiers | Le binôme, à la main |
> | `planning.py` | Lit `donnees/` et place les séances par retour arrière. Écrit `edt.csv`. | L'agent Build |
> | `verif.py` | Contrôle indépendant de chaque contrainte dure sur `edt.csv` | L'agent Build, dans une **autre session** |
> | `rendu.py` → `edt.html` | Une grille jours × créneaux par groupe, en HTML autonome | L'agent Build |
> | `edt.csv` | `jour,creneau,groupe,matiere,enseignant,salle` | Produit par `planning.py` |
>
> **Démarche conseillée**
>
> 1. Écrire `SPEC.md`, puis demander à l'agent Plan un découpage en fichiers de moins de 80 lignes.
> 2. Faire écrire `planning.py`, l'exécuter par `remote-python` et rapatrier `edt.csv`.
> 3. Dans une **nouvelle session** (`/clear`), faire écrire `verif.py` à partir de `SPEC.md` seulement, sans montrer `planning.py`. Le vérificateur ne doit pas partager les erreurs du solveur.
> 4. Ajouter une indisponibilité qui rend le problème impossible et vérifier que `planning.py` le signale proprement.
> 5. Générer `edt.html` et l'ouvrir dans le navigateur.
>
> > [!success]- Correction
> > `planning.py` : placement par retour arrière, en commençant par les enseignants les plus chargés.
> >
> > ```
> > import csv
> >
> > JOURS = ["Lun", "Mar", "Mer", "Jeu", "Ven"]
> > CRENEAUX = ["08:00", "10:15", "14:00", "16:15"]
> > SLOTS = [(j, c) for j in JOURS for c in CRENEAUX]
> >
> > def lire(nom):
> >     with open(nom, newline="", encoding="utf-8") as f:
> >         return list(csv.DictReader(f))
> >
> > cours = lire("donnees/cours.csv")
> > salles = lire("donnees/salles.csv")
> > indispo = {(r["enseignant"], r["jour"], r["creneau"]) for r in lire("donnees/indispo.csv")}
> >
> > charge = {}
> > for c in cours:
> >     charge[c["enseignant"]] = charge.get(c["enseignant"], 0) + int(c["nb_seances"])
> > seances = [c for c in cours for _ in range(int(c["nb_seances"]))]
> > seances.sort(key=lambda s: -charge[s["enseignant"]])   # les plus contraints d'abord
> >
> > occupe, edt = set(), []
> >
> > def possibles(s):
> >     for j, c in SLOTS:
> >         if (s["enseignant"], j, c) in indispo: continue
> >         if ("g", s["groupe"], j, c) in occupe or ("e", s["enseignant"], j, c) in occupe: continue
> >         if ("m", s["groupe"], s["matiere"], j) in occupe: continue
> >         for salle in salles:
> >             if salle["type"] == s["type_salle"] and ("s", salle["salle"], j, c) not in occupe:
> >                 yield j, c, salle["salle"]
> >
> > def placer(i):
> >     if i == len(seances):
> >         return True
> >     s = seances[i]
> >     for j, c, salle in possibles(s):
> >         cles = [("g", s["groupe"], j, c), ("e", s["enseignant"], j, c),
> >                 ("s", salle, j, c), ("m", s["groupe"], s["matiere"], j)]
> >         occupe.update(cles); edt.append((j, c, s, salle))
> >         if placer(i + 1):
> >             return True
> >         occupe.difference_update(cles); edt.pop()
> >     return False
> >
> > if not placer(0):
> >     raise SystemExit("Aucune solution : relâcher une contrainte ou ajouter une salle.")
> >
> > edt.sort(key=lambda e: (JOURS.index(e[0]), CRENEAUX.index(e[1]), e[2]["groupe"]))
> > with open("edt.csv", "w", newline="", encoding="utf-8") as f:
> >     w = csv.writer(f)
> >     w.writerow(["jour", "creneau", "groupe", "matiere", "enseignant", "salle"])
> >     for j, c, s, salle in edt:
> >         w.writerow([j, c, s["groupe"], s["matiere"], s["enseignant"], salle])
> > print(len(edt), "séances placées sur", len(seances))
> > ```
> >
> > `verif.py` : contrôle écrit indépendamment, à partir de la spécification.
> >
> > ```
> > import csv
> > from collections import Counter
> >
> > def lire(nom):
> >     with open(nom, newline="", encoding="utf-8") as f:
> >         return list(csv.DictReader(f))
> >
> > edt = lire("edt.csv")
> > cours = lire("donnees/cours.csv")
> > types = {r["salle"]: r["type"] for r in lire("donnees/salles.csv")}
> > indispo = {(r["enseignant"], r["jour"], r["creneau"]) for r in lire("donnees/indispo.csv")}
> > erreurs = []
> >
> > for cle in ("groupe", "enseignant", "salle"):
> >     for k, n in Counter((r["jour"], r["creneau"], r[cle]) for r in edt).items():
> >         if n > 1: erreurs.append(f"{cle} en double : {k}")
> > for k, n in Counter((r["groupe"], r["matiere"], r["jour"]) for r in edt).items():
> >     if n > 1: erreurs.append(f"matière deux fois le même jour : {k}")
> > attendu = {(c["groupe"], c["matiere"]): c for c in cours}
> > for r in edt:
> >     c = attendu[(r["groupe"], r["matiere"])]
> >     if types[r["salle"]] != c["type_salle"]: erreurs.append(f"mauvais type de salle : {r}")
> >     if (r["enseignant"], r["jour"], r["creneau"]) in indispo: erreurs.append(f"indisponibilité : {r}")
> > placees = Counter((r["groupe"], r["matiere"]) for r in edt)
> > for k, c in attendu.items():
> >     if placees[k] != int(c["nb_seances"]): erreurs.append(f"nombre de séances : {k}")
> >
> > print("\n".join(erreurs) or f"OK : {len(edt)} séances, aucune contrainte violée")
> > ```
> >
> > Exécution attendue par `remote-python` :
> >
> > ```
> > uv run planning.py   →  16 séances placées sur 16
> > uv run verif.py      →  OK : 16 séances, aucune contrainte violée
> > ```
> >
> > `rendu.py` lit `edt.csv` et écrit, pour chaque groupe, un `<table>` de 4 lignes (créneaux) sur 5 colonnes (jours). Chaque case contient la matière, l'enseignant et la salle. On le demande en dernier, quand les données sont justes.
> >
> > Points de cours :
> >
> > - Le modèle n'a jamais « résolu » l'emploi du temps : il a écrit un solveur et un vérificateur. Avec des données réelles (une vingtaine de groupes), seul ce partage des rôles tient.
> > - Écrire le vérificateur dans une session séparée évite que le contexte du solveur influence le contrôle. C'est l'usage le plus utile de `/clear` et des sous-agents.
> > - Le retour arrière simple suffit pour une semaine et quelques groupes. Au-delà, on peut demander à l'agent de passer à OR-Tools (`uv run --with ortools`) : `verif.py` reste inchangé et sert de test.
> > - La préférence « pas de trous » se traite après coup : compter les trous par groupe dans `verif.py`, puis essayer plusieurs ordres de créneaux et garder le meilleur.

> [!question] E20 · Bioscience : analyser des séquences d'ADN avec des skills métier (projet · 90 min)
> À faire en utilisant : [https://github.com/GPTomics/bioSkills](https://github.com/GPTomics/bioSkills).
>
> Ce dépôt (licence MIT, archivé, donc sans mises à jour) rassemble plus de 60 catégories de skills de bio-informatique, écrites pour les agents de code, dont opencode. Chaque skill décrit les bonnes pratiques et des exemples de code Biopython, R ou ligne de commande. Le projet consiste à installer **seulement** les skills utiles, puis à faire analyser un petit fichier de séquences ADN au format FASTA, avec une vérification indépendante.
>
> **Installation ciblée**
>
> ```
> git clone https://github.com/GPTomics/bioSkills.git ~/bioSkills
> cd ~/bioSkills
> ./install-opencode.sh --list                    # catalogue des skills
> ./install-opencode.sh --categories "sequence-io,sequence-manipulation"
>                                                 # → ~/.config/opencode/skills/bio-*
> ```
>
> Vérifier dans opencode avec `/skills`. Lire auparavant un `SKILL.md`, par exemple `sequence-io/sequence-statistics/SKILL.md` : l'en-tête annonce l'outil utilisé (`primary_tool: Bio.SeqIO`) et les prérequis.
>
> > [!note]
> > **Pourquoi pas tout installer ?** La description de chaque skill installée est ajoutée au contexte. Avec plusieurs centaines de skills, un modèle de 110k tokens perd de la place et choisit moins bien. Deux catégories suffisent ici. Après le projet : `./install-opencode.sh --uninstall`.
>
> **Fichier fourni**
>
> ```
> # sequences.fasta
> >gene1 exemple court
> ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
> >gene2 debut du gene thrL d'E. coli
> ATGAAACGCATTAGCACCACCATTACCACCACCATCACCATTACCACAGGTAACGGTGCGGGCTGA
> >gene3 avec un site EcoRI
> ATGGAATTCCTGGCTAAAGAATTCGGTTAA
> ```
>
> **Travail demandé**
>
> 1. Écrire `SPEC.md` à la main : pour chaque séquence, la longueur, le taux de GC (en %, une décimale), le brin complémentaire inverse, la traduction en protéine jusqu'au premier codon stop, et la position (à partir de 1) des sites EcoRI `GAATTC`. Sortie : `resultats.csv`.
> 2. En Build, demander `analyse.py` en citant les skills (*utilise les skills bio-sequence-statistics, bio-reverse-complement et bio-transcription-translation*). L'exécuter par `remote-python` avec `uv run --with biopython`, puis rapatrier `resultats.csv`.
> 3. Dans une **nouvelle session**, faire écrire `verif.py` **sans Biopython** (table du code génétique écrite dans le fichier) à partir de `SPEC.md` seul, et comparer les deux résultats.
> 4. Bonus : demander un graphique du taux de GC par séquence (skill `data-visualization`, à installer à part).
>
> > [!success]- Correction
> > Résultats attendus :
> >
> > | Séquence | Longueur | GC % | Protéine (jusqu'au stop) | EcoRI |
> > |---|---|---|---|---|
> > | `gene1` | 39 | 56,4 | `MAIVMGR` | aucun |
> > | `gene2` | 66 | 51,5 | `MKRISTTITTTITITTGNGAG` | aucun |
> > | `gene3` | 30 | 36,7 | `MEFLAKEFG` | 4 et 19 |
> >
> > Complémentaire inverse de `gene1` : `CTATCGGGCACCCTTTCAGCGGCCCATTACAATGGCCAT`.
> >
> > Cœur de `analyse.py` :
> >
> > ```
> > from Bio import SeqIO
> > from Bio.SeqUtils import gc_fraction
> >
> > for r in SeqIO.parse("sequences.fasta", "fasta"):
> >     s = r.seq
> >     sites = [i + 1 for i in range(len(s)) if str(s).startswith("GAATTC", i)]
> >     print(r.id, len(s), round(100 * gc_fraction(s), 1),
> >           s.reverse_complement(), s.translate(to_stop=True), sites)
> > ```
> >
> > Points de cours :
> >
> > - `gene1` contient un codon stop au milieu (`TGA`, en 8e position) : la traduction complète donne `MAIVMGR*KGAR*`. Sans `to_stop=True`, ou si `SPEC.md` est flou sur ce point, les deux programmes divergent. C'est le cas que la vérification doit faire apparaître.
> > - Les positions d'EcoRI sont un piège classique : Python compte à partir de 0, la biologie à partir de 1. `SPEC.md` doit le dire.
> > - Les skills contiennent des commandes `pip install` : sur la machine d'accès, Python est interdit par les permissions. L'agent doit passer par `remote-python` et `uv run --with biopython`. Un refus de permission n'est pas une panne.
> > - Une skill métier donne au petit modèle les bons noms de fonctions (`gc_fraction` plutôt que l'ancien `GC`, retiré de Biopython), mais ne remplace pas la vérification.

### Projets
#généraliste

Six projets à mener en binôme. Tous suivent la même démarche : on écrit d'abord ce que l'on veut, on fait préparer un plan, on avance par petites étapes et on vérifie le résultat avec un moyen qui ne dépend pas de l'IA (une règle graduée, un programme de contrôle).

> [!note]
> **À savoir.** Ces modèles sont mauvais en géométrie et en casse-tête. On ne leur demande donc pas de « trouver » la solution de tête : on leur fait fabriquer le fichier ou le programme qui la produit, et on vérifie.

> [!question] P1 · Un quiz d'ingénierie avec un cahier des charges (projet · 70 min)
> À deux, dans un dossier `quiz`, écrivez un fichier `SPEC.md` qui propose la génération d'un QCM dans un domaine d'ingénierie, à choisir dans la liste des départements de spécialité de l'INSA de Lyon : Biosciences (BS), Génie civil et urbanisme (GCU), Génie électrique (GE), Génie énergétique et environnement (GEN), Génie industriel (GI), Génie mécanique (GM), Informatique (IF), Science et génie des matériaux (SGM), Télécommunications, services et usages (TC).
>
> 1. Rédigez `SPEC.md` vous-mêmes, en une demi-page au plus : le domaine choisi, le nombre de questions, ce qui se passe quand on répond, ce qui s'affiche à la fin. Vous pouvez demander à l'assistant de relire votre texte, mais pas de l'écrire à votre place.
> 2. Passez en mode Plan (<kbd>Shift</kbd>+<kbd>Tab</kbd>) et demandez : *Lis SPEC.md et propose un plan en petites étapes.*
> 3. Passez en mode Build et faites réaliser le plan étape par étape. Après chaque étape, récupérez la page comme en G2 et vérifiez-la dans votre navigateur. Utilisez `/undo` si une étape se passe mal.
> 4. **Relisez les questions et les bonnes réponses** : l'assistant peut se tromper sur le fond. Corrigez celles qui sont fausses.
>
> > [!success]- Ce qu'il faut obtenir
> > Un exemple de cahier des charges :
> >
> > ```
> > # Quiz de génie électrique
> >
> > Une page index.html qui pose 5 questions à choix multiple
> > sur le génie électrique (loi d'Ohm, puissance, condensateur, transformateur, diode).
> >
> > - Une question à la fois, 3 réponses possibles.
> > - Après un clic : vert si c'est juste, rouge sinon, puis un bouton "Suivante".
> > - À la fin : le score "x / 5" et un bouton "Recommencer".
> > - Tout dans un seul fichier, en français, sans rien télécharger d'internet.
> > ```
> >
> > - Avec un cahier des charges précis, l'assistant fait moins d'allers-retours et respecte mieux les consignes (un seul fichier, 5 questions, le score à la fin).
> > - Comparez avec un autre binôme qui a fait le même quiz **sans** cahier des charges, au fil de la conversation : nombre d'échanges, nombre de corrections, respect des consignes. C'est le sujet du bilan de la séance.
> > - Une question fausse dans le quiz rappelle que l'assistant rédige avec assurance même quand il se trompe : c'est à vous de vérifier le contenu.
> > - La version « Informaticien » du cours détaille la même démarche (exercice E17), avec une grille de notation.

> [!question] P2 · L'emploi du temps d'un département (projet · 2 × 90 min)
> Construire l'emploi du temps d'une semaine pour plusieurs groupes d'étudiants, à partir de trois tableaux : les cours, les salles et les absences des enseignants. Les contraintes ci-dessous sont un exemple. Elles seront remplacées par celles du département.
>
> **Les règles à respecter (exemple)**
>
> - Du lundi au vendredi, 4 créneaux par jour : 8 h, 10 h 15, 14 h, 16 h 15.
> - Un groupe, un enseignant ou une salle ne peut pas être à deux endroits au même créneau.
> - Les TP ont lieu en salle de TP, les TD en salle de TD.
> - Un enseignant n'a pas cours quand il est absent.
> - Un groupe a au plus une séance d'une même matière par jour.
>
> **Les tableaux fournis**
>
> Ce sont de simples tableaux au format CSV, que l'on peut ouvrir et enregistrer avec Excel ou LibreOffice :
>
> | Groupe | Matière | Enseignant | Salle | Séances |
> |---|---|---|---|---|
> | 3TC-G1 | Réseaux | Martin | TP | 2 |
> | 3TC-G1 | Programmation | Bernard | TP | 2 |
> | 3TC-G1 | Maths | Petit | TD | 2 |
> | … même chose pour 3TC-G2, puis 4TC-G1 : Systèmes et IA |   |   |   |   |
>
> | Absences | Jour | Créneau |
> |---|---|---|
> | Martin | Lundi | 8 h |
> | Martin | Mercredi | 14 h |
> | Bernard | Vendredi | 16 h 15 |
> | Petit | Mardi | 10 h 15 |
>
> **Étapes**
>
> 1. Faites écrire par l'assistant un cahier des charges, `SPEC.md`, qui reprend les règles ci-dessus en phrases simples.
> 2. Demandez **un programme** qui construit l'emploi du temps à partir des tableaux. Ne demandez pas à l'assistant de le construire de tête : il se tromperait.
> 3. Faites exécuter ce programme par l'assistant de calcul (vu en G13).
> 4. Démarrez une **nouvelle conversation** avec `/clear` et demandez un **second programme** qui vérifie chaque règle sur le résultat, à partir du seul `SPEC.md`.
> 5. Demandez enfin une page web qui affiche l'emploi du temps de chaque groupe sous forme de grille.
>
> > [!success]- Ce qu'il faut obtenir
> > - Avec les tableaux d'exemple, le premier programme place les 16 séances, et le second annonce « aucune règle violée ».
> > - Pourquoi deux programmes, écrits dans deux conversations différentes ? Si le même raisonnement construit et vérifie, il risque de faire deux fois la même erreur. Une conversation vierge donne un regard neuf.
> > - Essayez d'ajouter une absence qui rend l'emploi du temps impossible : le programme doit le dire clairement, plutôt que de produire un emploi du temps faux.
> > - Le code complet des deux programmes se trouve dans la version « Informaticien » du cours (exercice E19).

#### Projets de spécialité

Les quatre projets suivants sont propres à une spécialité : P3 (génie mécanique, GM), P4 (biosciences, BS), P5 et P6 (génie civil, GCU). Choisissez la vôtre pour n'afficher que ses projets.

> [!question] P3 · Une boîte en papier de 5 cm avec couvercle attaché (projet · GM · 90 min)
> Faire produire un patron à imprimer, à taille réelle, d'une boîte en forme de cube de 5 cm de côté. Le couvercle est attaché au dos de la boîte et se ferme par un rabat glissé à l'avant. On découpe, on plie, on colle : la boîte doit se fermer.
>
> ![[schemas/figure-g7a.svg]]
> ![[schemas/figure-g7b.svg]]
> **Figure G7 · La boîte et son patron.** À gauche, la boîte montée, couvercle ouvert. À droite, son patron : traits pleins à découper, pointillés à plier. Les quatre pattes « colle » se collent à l'intérieur du dos et de l'avant.
>
> **Étapes**
>
> 1. Demandez à l'assistant de créer un fichier `SPEC.md` (votre cahier des charges) contenant le tableau des pièces ci-dessous.
> 2. Demandez : *À partir de SPEC.md, crée patron.svg. Commence seulement par le carré du fond.* Récupérez le fichier comme en G2, imprimez-le en « taille réelle » et mesurez à la règle : le carré doit faire 5 cm.
> 3. Faites ajouter les autres pièces une à une, en vérifiant à chaque fois.
> 4. Imprimez, découpez, pliez, collez. Notez ce qui ne s'emboîte pas.
>
> > [!success]- Le tableau des pièces à fournir à l'assistant
> > ```
> > # Patron de boîte 5 cm avec couvercle attaché
> > Unités : millimètres. Fichier SVG : width="160mm" height="222mm" viewBox="0 0 160 222".
> > Découpe = trait plein. Pli = trait pointillé.
> >
> > | Pièce      | Position : gauche, haut, largeur, hauteur      |
> > |------------|------------------------------------------------|
> > | couvercle  | 55, 15, 50, 50                                 |
> > | dos        | 55, 65, 50, 50                                 |
> > | fond       | 55, 115, 50, 50                                |
> > | avant      | 55, 165, 50, 50                                |
> > | côté gauche| 5, 115, 50, 50                                 |
> > | côté droit | 105, 115, 50, 50                               |
> > | rabat      | trapèze (57,15) (61,5) (99,5) (103,15)        |
> > | pattes     | trapèzes de 10 mm en haut et en bas des côtés  |
> > ```
> >
> > Pourquoi donner les positions ? Un petit modèle ne sait pas « imaginer » un patron, mais il recopie très bien un tableau. Erreurs fréquentes : un dessin en pixels au lieu de millimètres (la boîte imprimée n'a pas la bonne taille), un couvercle attaché au fond au lieu du dos, des pattes de collage oubliées, une impression réduite par le navigateur. La règle graduée détecte trois de ces quatre erreurs.

> [!question] P4 · Bioscience : analyser des séquences d'ADN (projet · BS · 90 min)
> À faire en utilisant : [https://github.com/GPTomics/bioSkills](https://github.com/GPTomics/bioSkills).
>
> Ce dépôt rassemble des fiches de savoir-faire (skills, voir la séance 3) en biologie : lire des fichiers de séquences, calculer des statistiques, traduire un gène en protéine, etc. On en installe quelques-unes, puis on fait analyser trois courtes séquences d'ADN par l'assistant.
>
> **Le fichier fourni**
>
> Un fichier `sequences.fasta`, au format texte habituel en biologie : une ligne de titre qui commence par `>`, puis la séquence.
>
> ```
> >gene1 exemple court
> ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG
> >gene2 debut du gene thrL d'E. coli
> ATGAAACGCATTAGCACCACCATTACCACCACCATCACCATTACCACAGGTAACGGTGCGGGCTGA
> >gene3 avec un site EcoRI
> ATGGAATTCCTGGCTAAAGAATTCGGTTAA
> ```
>
> **Étapes**
>
> 1. Demandez à l'assistant : *Récupère le dépôt https://github.com/GPTomics/bioSkills dans ~/bioSkills et installe seulement les catégories sequence-io et sequence-manipulation pour opencode. Explique-moi ce que tu fais avant de lancer une commande.* Vérifiez ensuite avec `/skills`.
> 2. Faites écrire un cahier des charges `SPEC.md` : pour chaque séquence, sa longueur, son taux de GC (la part des lettres G et C), la protéine obtenue jusqu'au premier « stop », et la position du motif `GAATTC` (en comptant à partir de 1).
> 3. Demandez un programme qui produit ces résultats en utilisant les fiches installées, et faites-le exécuter par l'assistant de calcul (vu en G13).
> 4. Dans une **nouvelle conversation** (`/clear`), faites écrire un second programme de vérification, sans les fiches, à partir du seul `SPEC.md`, et comparez.
>
> > [!success]- Ce qu'il faut obtenir
> > - Longueurs 39, 66 et 30 ; taux de GC 56,4 %, 51,5 % et 36,7 %.
> > - Protéines : `MAIVMGR`, `MKRISTTITTTITITTGNGAG` et `MEFLAKEFG`. Le motif `GAATTC` n'apparaît que dans `gene3`, aux positions 4 et 19.
> > - La première séquence contient un « stop » au milieu. Si les deux programmes ne s'arrêtent pas au même endroit, c'est que le cahier des charges n'était pas assez précis : c'est justement ce que la vérification doit révéler.
> > - N'installez pas toutes les fiches : chacune occupe un peu de la mémoire de travail de l'assistant. Le détail est dans la version « Informaticien » (exercice E20).

> [!question] P5 · Génie civil : contrôler le calcul d'une poutre (projet · GCU · 90 min)
> À faire en utilisant : [https://github.com/orhnch/engineering-agent-skills](https://github.com/orhnch/engineering-agent-skills) (la fiche `structural-results-check`).
>
> Un logiciel de calcul de structures ne plante presque jamais sur un modèle faux : il donne des résultats sûrs d'eux pour une charge saisie deux fois ou une poutre posée sur le mauvais axe. Cette fiche de savoir-faire (skill, voir la séance 3) apprend à l'assistant à contrôler ces résultats par des calculs « à la main » indépendants : équilibre des réactions, recalcul d'une poutre, vraisemblance. Elle apporte un petit programme de calcul et une table d'« empreintes d'erreurs » : quand deux valeurs ne concordent pas, leur rapport indique la cause probable (× 2 : une charge comptée deux fois ; une puissance de 10 : une erreur d'unité, etc.).
>
> **La situation**
>
> Un collègue a modélisé une poutre continue en acier, un profilé IPE 300 (E = 210 GPa) : deux travées de 6 m et 8 m, une articulation en A, des appuis simples en B (à 6 m de A) et en C (à 14 m). Deux cas de charge :
>
> - **G** : 15 kN/m sur toute la longueur, poids propre compris ;
> - **Q** : une charge ponctuelle de 40 kN à 3 m de A.
>
> Il vous transmet ses résultats, qui contiennent **deux erreurs**. Dans un dossier `controle-poutre`, créez les deux fichiers suivants (vous-mêmes, ou en les dictant à l'assistant).
>
> `reactions.csv`, les réactions d'appui exportées du logiciel :
>
> ```
> Joint,OutputCase,F1,F2,F3
> A,G,0,0,57.500
> B,G,0,0,266.875
> C,G,0,0,95.625
> A,Q,0,0,16.786
> B,Q,0,0,25.625
> C,Q,0,0,-2.411
> ```
>
> `resultats.md`, ses autres résultats pour le cas Q :
>
> ```
> Moment maximal en travée 1 : 50,36 kN·m
> Moment sur l'appui B : -19,29 kN·m
> Flèche maximale en travée 1 : 107,9 mm
> ```
>
> **Étapes**
>
> 1. Ouvrez opencode dans `controle-poutre`, choisissez le modèle **Qwen 3.8** et demandez : *Récupère le dépôt https://github.com/orhnch/engineering-agent-skills dans ~/engineering-agent-skills et copie seulement le dossier skills/structural-results-check dans .agents/skills/ de ce dossier. Explique-moi ce que tu fais avant de lancer une commande.* Quittez et rouvrez opencode, puis vérifiez avec `/skills` que la fiche est reconnue. Parcourez son `SKILL.md` (en anglais) et son fichier `references/error-fingerprints.md`.
> 2. Passez en mode Plan (<kbd>Shift</kbd>+<kbd>Tab</kbd>) et donnez la demande ci-dessous. Elle ne nomme pas la fiche : c'est sa description qui doit la déclencher. Passez ensuite en mode Build pour faire réaliser le plan.
> 3. Pendant que l'assistant travaille, notez les calculs qu'il lance (le programme `check.py` de la fiche, avec `equilibrium`, `beam` ou `compare`). Faites-vous expliquer chaque écart trouvé.
> 4. Refaites la même demande dans un dossier qui n'a pas la fiche, et comparez les deux conclusions.
> 5. **À vous :** faites corriger les deux fichiers par l'assistant, puis relancez le contrôle. Il ne doit plus rester d'écart.
>
> ```
> Un collègue a modélisé une poutre continue en IPE 300 (acier, E = 210 GPa) :
> deux travées de 6 m et 8 m, articulation en A, appuis simples en B (x = 6 m)
> et C (x = 14 m).
> Cas G : 15 kN/m sur toute la longueur (poids propre compris).
> Cas Q : 40 kN ponctuels à 3 m de A.
> Ses résultats sont dans reactions.csv et resultats.md. Peut-on les utiliser ?
> Réponds en français.
> ```
>
> > [!success]- Ce qu'il faut obtenir
> > | Grandeur | Modèle | Contrôle | Rapport | Conclusion |
> > |---|---|---|---|---|
> > | Somme des réactions, cas G | 420,0 kN | 210,0 kN (15 × 14) | **2** | Charge appliquée deux fois : résultats inutilisables |
> > | Somme des réactions, cas Q | 40,0 kN | 40,0 kN | 1 | Concorde |
> > | Réactions A / B / C, cas Q | 16,79 / 25,63 / −2,41 kN | idem | 1 | Concorde (C se soulève) |
> > | Moment en travée 1, cas Q | 50,36 kN·m | 50,36 kN·m | 1 | Concorde |
> > | Moment sur l'appui B, cas Q | −19,29 kN·m | −19,29 kN·m | 1 | Concorde |
> > | Flèche en travée 1, cas Q | 107,9 mm | 7,8 mm | **13,8** | Section tournée : la poutre fléchit sur son axe faible |
> >
> > - **Deux erreurs, deux empreintes.** Le rapport 2 dans le cas G désigne une charge saisie deux fois. Le rapport 13,8 est celui des deux inerties de l'IPE 300 (8 356 cm⁴ contre 604 cm⁴) : le profilé est posé à plat.
> > - La section tournée ne change ni les réactions ni les moments, car la poutre a la même section partout. Seule la flèche la trahit. Un simple contrôle de vraisemblance suffisait : une flèche de L/56 est absurde, on vise en général L/300.
> > - La fiche impose son vocabulaire : l'assistant doit écrire que les résultats sont « cohérents avec un contrôle indépendant », jamais qu'ils sont « vérifiés ».
> > - Sans la fiche, l'assistant recalcule souvent chaque travée comme une poutre isolée, ce qui est faux pour une poutre continue. Il signale des écarts sans en trouver la cause.

> [!question] P6 · Génie civil : choisir les poutres d'une passerelle (projet · GCU · 90 min)
> Une passerelle piétonne de 2 m de large repose sur deux poutres en acier S235, des profilés IPE posés sur deux appuis. Le bureau d'études veut savoir quel profilé choisir pour chaque portée, de 6 à 16 m par pas de 2 m, et quelle masse d'acier cela représente.
>
> Un modèle d'IA ne connaît pas de façon fiable les règles de calcul ni les caractéristiques des profilés : il les invente ou en oublie. Vous allez donc lui écrire trois fiches de savoir-faire (skills, voir la séance 3) : les charges, la vérification d'une poutre avec le catalogue des profilés, et le format de la note de calcul. Ce sont des **règles simplifiées**, inspirées des Eurocodes : ni déversement, ni effort tranchant, ni vibrations.
>
> **Les trois fiches**
>
> Dans un dossier `passerelle`, ouvrez opencode, choisissez le modèle **Qwen 3.8** et faites créer les fichiers suivants, comme en G10 (*Crée le fichier … avec exactement ce contenu :*).
>
> `.agents/skills/charges-passerelle/SKILL.md`
>
> ```
> ---
> name: charges-passerelle
> description: Hypothèses de charges d'une passerelle piétonne et combinaisons ELU et ELS. À utiliser dès qu'on calcule les charges, le poids propre ou les combinaisons de charges d'une passerelle ou d'une poutre de passerelle.
> ---
> 1. Chaque poutre reprend une bande de 1 m de largeur de passerelle.
> 2. Charges permanentes G (kN/m) : plancher 0,5 kN/m² × 1 m, plus le poids
>    propre du profilé : masse (kg/m) × 9,81 / 1000.
> 3. Charge d'exploitation piétonne Q : 5 kN/m² × 1 m = 5 kN/m.
> 4. Combinaisons : ELU p = 1,35 G + 1,5 Q ; ELS p = G + Q.
> 5. Indique toujours les valeurs de G, Q, p ELU et p ELS utilisées.
> ```
>
> `.agents/skills/verif-poutre-acier/SKILL.md`
>
> ```
> ---
> name: verif-poutre-acier
> description: Vérifie et choisit un profilé IPE en acier S235 pour une poutre sur deux appuis chargée uniformément. À utiliser dès qu'on dimensionne, choisit ou vérifie une poutre IPE, un profilé en acier ou une flèche.
> ---
> 1. Les profilés autorisés et leurs caractéristiques sont dans le fichier
>    ipe.csv, à côté de ce fichier. N'utilise jamais d'autre valeur.
> 2. Moment maximal : M = p ELU × L² / 8 (kN·m).
> 3. Résistance : σ = M / Wel ≤ 235 MPa (M en N·mm, Wel en mm³).
> 4. Flèche : f = 5 × p ELS × L⁴ / (384 × E × I), avec E = 210 000 MPa.
>    Il faut f ≤ L / 300.
> 5. Le poids propre dépend du profilé : recalcule les charges pour chaque
>    profilé essayé.
> 6. Retiens le plus petit IPE du fichier qui passe les deux vérifications,
>    et indique quel critère est le plus proche de sa limite.
> ```
>
> `.agents/skills/verif-poutre-acier/ipe.csv` : une fiche peut aussi transporter des données, pas seulement des consignes.
>
> ```
> profil,Iy_cm4,Wel_cm3,masse_kg_m
> IPE 160,869,109,15.8
> IPE 180,1317,146,18.8
> IPE 200,1943,194,22.4
> IPE 220,2772,252,26.2
> IPE 240,3892,324,30.7
> IPE 270,5790,429,36.1
> IPE 300,8356,557,42.2
> IPE 330,11770,713,49.1
> IPE 360,16270,904,57.1
> IPE 400,23130,1156,66.3
> IPE 450,33740,1500,77.6
> IPE 500,48200,1928,90.7
> IPE 550,67120,2441,106.0
> IPE 600,92080,3069,122.0
> ```
>
> `.agents/skills/note-de-calcul/SKILL.md`
>
> ```
> ---
> name: note-de-calcul
> description: Format d'une note de calcul de pré-dimensionnement. À utiliser dès qu'on rédige une note de calcul, un rapport de dimensionnement ou une synthèse de résultats de structure.
> ---
> 1. Un titre, puis un paragraphe « Hypothèses » : charges, matériau, limites.
> 2. Un tableau, une ligne par portée : portée, profilé, M (kN·m), σ (MPa),
>    taux en résistance (%), flèche (mm), limite L/300 (mm), taux en
>    flèche (%), critère dimensionnant.
> 3. Unités SI ; une décimale pour M et la flèche, aucune pour σ et les taux.
> 4. Une conclusion de trois phrases au plus.
> 5. Termine par : « Pré-dimensionnement, à faire valider par un ingénieur. »
> ```
>
> **Étapes**
>
> 1. Quittez et rouvrez opencode, puis vérifiez avec `/skills` que les trois fiches sont reconnues.
> 2. Passez en mode Plan (<kbd>Shift</kbd>+<kbd>Tab</kbd>) et donnez la demande ci-dessous. Relisez le plan : il doit s'appuyer sur les trois fiches. Passez ensuite en mode Build pour le faire réaliser.
> 3. Pendant que l'assistant travaille, repérez le moment où il charge chaque fiche. Ouvrez ensuite `note.md` et le graphique.
> 4. Recommencez dans un dossier `passerelle-sans`, qui n'a pas les fiches, et comparez les profilés choisis.
> 5. **À vous :** refaites le calcul pour une passerelle de 3 m de large (chaque poutre reprend alors 1,5 m). Quelle fiche faut-il modifier ?
>
> ```
> Pour une passerelle piétonne de 2 m de large portée par deux poutres IPE,
> portées de 6 à 16 m par pas de 2 m : choisis le profilé de chaque portée,
> écris un programme Python qui fait le calcul, produis resultats.csv, un
> graphique tonnage-acier.png (masse d'acier des deux poutres en fonction de
> la portée) et la note de calcul note.md.
> ```
>
> > [!success]- Ce qu'il faut obtenir
> > | Portée | Profilé | M (kN·m) | Taux en résistance | Flèche / limite | Acier, deux poutres |
> > |---|---|---|---|---|---|
> > | 6 m | IPE 220 | 38,3 | 65 % | 16,7 / 20,0 mm (83 %) | 314 kg |
> > | 8 m | IPE 270 | 69,2 | 69 % | 25,7 / 26,7 mm (96 %) | 578 kg |
> > | 10 m | IPE 330 | 110,3 | 66 % | 31,5 / 33,3 mm (95 %) | 982 kg |
> > | 12 m | IPE 400 | 163,0 | 60 % | 34,2 / 40,0 mm (85 %) | 1 591 kg |
> > | 14 m | IPE 450 | 225,5 | 64 % | 44,2 / 46,7 mm (95 %) | 2 173 kg |
> > | 16 m | IPE 550 | 306,5 | 53 % | 39,6 / 53,3 mm (74 %) | 3 392 kg |
> >
> > - **C'est la flèche qui décide**, à toutes les portées : la résistance n'est utilisée qu'aux deux tiers environ. La note de calcul doit le dire.
> > - La masse d'acier croît bien plus vite que la portée : la portée est multipliée par 2,7, la masse par 11.
> > - Avec les fiches, l'assistant les charge avant d'écrire le programme, et le format de la note est le même d'un essai à l'autre.
> > - Sans les fiches, on voit souvent des caractéristiques de profilés inventées, le poids propre oublié, ou la seule résistance vérifiée : les profilés choisis sont alors trop petits.
> > - Pour la passerelle de 3 m, seule la fiche `charges-passerelle` change (bande de 1,5 m) : les autres fiches restent valables.

## Points à retenir

### Points à retenir
#informaticien

Trois habitudes qui comptent plus que la connaissance des commandes, parce que l'outil change plus vite que n'importe quel support de cours.

> [!question] Il n'y a pas de documentation : posez les questions à votre agent
> Les CLI agentiques évoluent toutes les semaines, et leur vocabulaire n'est ni stable ni normalisé. La documentation en ligne est souvent en retard sur la version installée. L'agent, lui, peut regarder la version réelle : lancer `opencode --help`, lire `opencode debug config`, ouvrir un fichier de configuration et expliquer ce qu'il y trouve.
>
> ```
> Quelles sous-commandes de opencode permettent de gérer les sessions ?
> Vérifie avec --help avant de répondre.
>
> Lis ~/.config/opencode/opencode.json et explique chaque permission.
> ```
>
> Demander à l'agent de **vérifier** avant de répondre évite qu'un petit modèle récite une version ancienne de l'outil.

> [!question] Ajoutez une note personnelle : « Ajoute mon prénom <xxx> à tes réponses »
> Cette ligne, placée dans `AGENTS.md` ou dans les notes du projet, sert de témoin. Tant que le prénom apparaît dans les réponses, la consigne est encore dans le contexte et elle est respectée. S'il disparaît, c'est que le contexte a été compacté, que le fichier n'est pas chargé, ou que le modèle ne suit plus les instructions. C'est le moment de vérifier, voire de lancer `/compact` ou `/clear`.
>
> ```
> # AGENTS.md
> - Ajoute mon prénom <xxx> à tes réponses.
> ```

> [!question] Demandez des explications si besoin
> Une modification qu'on ne comprend pas est une modification qu'on ne pourra pas maintenir. Demandez à l'agent pourquoi il a choisi un outil, ce que fait une commande avant de l'autoriser, ou ce qu'il a changé dans un fichier. Pour une question rapide qui ne doit pas encombrer la session, utilisez `/btw` (voir la séance 2).
>
> ```
> Explique la commande que tu veux lancer avant que je l'autorise.
> Pourquoi as-tu modifié cette ligne ? Qu'est-ce qui casse si je l'enlève ?
> ```

### Points à retenir
#généraliste

> [!question] Il n'y a pas de documentation : posez les questions à votre assistant
> Ces outils changent toutes les semaines, et les modes d'emploi sont vite dépassés. L'assistant, lui, peut regarder la version installée. Demandez-lui par exemple : *Comment retrouver mes anciennes conversations ? Vérifie dans l'aide d'opencode avant de répondre.*

> [!question] Ajoutez une note : « Ajoute mon prénom <xxx> à tes réponses »
> Placée dans votre fiche de consignes, cette phrase sert de témoin. Tant que votre prénom apparaît, l'assistant suit vos consignes. S'il disparaît, c'est que la mémoire de travail a été résumée ou que la fiche n'a pas été lue : c'est le moment de vérifier, ou de repartir d'une conversation vierge.

> [!question] Demandez des explications si besoin
> Ne laissez pas l'assistant faire une chose que vous ne comprenez pas. Demandez-lui ce qu'il va faire avant de l'autoriser, ou pourquoi il a modifié une ligne. Pour une question rapide qui ne doit pas encombrer la conversation, utilisez `/btw` (exercice G9).

## Catalogue des exercices

### Catalogue des exercices types
#informaticien

| N° | Exercice | Notion | Type |
|---|---|---|---|
| E1 | Prompt direct ou fichier joint | Ce que le harnais ajoute | Découverte |
| E2 | `opencode run` et sortie JSON | Boucle, mode headless | Découverte |
| E3 | Les fonctions minimales | Outils | Réflexion |
| E4 | Compteur de clics HTML | Prompt contraint | Application |
| E5 | `AGENTS.md` pour petit modèle | Contexte | Configuration |
| E6 | Permissions de projet | Harnais | Configuration |
| E7 | `/undo`, `/redo` | Vérification et retours | Manipulation |
| E8 | Gros fichier et compaction | Fenêtre de contexte | Observation |
| E9 | Skill `recette-ajustee` | Skills, chargement à la demande | Configuration |
| E9b | Trouver et installer une skill existante | Écosystème des skills, prérequis, sécurité | Pour aller plus loin |
| E9c | Skill Excel : la recette en tableur | Skill tierce, prérequis, exécution déportée | Pour aller plus loin |
| E10 | Plan puis Build | Agents primaires | Manipulation |
| E11 | Sous-agent `web-explore` (0,8b) | Sous-agents, modèle léger | Agent |
| E12 | Sous-agent `remote-python` | Exécution déportée | Agent |
| E13 | Écrire en local, exécuter à distance | Orchestration | Application |
| E14 | Sessions | Mémoire et état | Manipulation |
| E15 | Configuration cassée | Diagnostic | Maintenance |
| E16 | Échelle de réinitialisation | Réinitialisation | Maintenance |
| E17 | Quiz en approche ingénierie | Synthèse | Projet |
| E18 | Boîte en papier de 5 cm avec couvercle lié | Spécification géométrique, vérification physique | Mini-projet |
| E19 | Emploi du temps d'un département | Solveur et vérificateur séparés, exécution distante | Mini-projet |
| E20 | Bioscience : séquences d'ADN avec bioSkills | Skills métier tierces, vérification indépendante | Mini-projet |

## Lexique

### Lexique
#généraliste

Les mots utilisés dans cette version, avec leur équivalent dans le métier, celui que l'on retrouve dans la version « Informaticien » et sur internet.

| Dans cette version | Mot du métier | En clair |
|---|---|---|
| Consigne, question | Prompt | Ce que vous écrivez à l'IA |
| Soigner sa consigne | Prompt engineering | Préciser le rôle, le format, la longueur attendus |
| Joindre ses documents | RAG | L'IA répond à partir de vos documents |
| Modèle d'IA | LLM | Le programme qui rédige les réponses, installé sur le serveur de l'INSA |
| L'assistant (opencode) | Harnais, *harness*, agent | Le programme qui fait le lien entre vous, le modèle et l'ordinateur |
| Fenêtre de commande | Terminal, CLI, TUI, shell | Une fenêtre où l'on tape des instructions au lieu de cliquer |
| Mémoire de travail | Contexte | Le texte renvoyé au modèle à chaque étape |
| Morceau de mot | Token | L'unité de compte des IA : environ 3 pour 2 mots |
| Résumé automatique | Compaction | La mémoire de travail est résumée quand elle est pleine |
| Fiche de consignes | `AGENTS.md` | Un fichier de consignes relu à chaque étape |
| Action | Outil, *tool* | Lire, écrire, lancer une commande, chercher sur le web |
| Autorisé / demander / interdit | allow / ask / deny | Ce que l'assistant peut faire seul, doit demander, ne peut pas faire |
| Assistant spécialisé | Sous-agent, *subagent* | Un assistant avec son rôle, sa mémoire et ses autorisations |
| Préparer / agir | Agents Plan / Build | Les deux modes principaux d'opencode |
| Conversation | Session | Un échange enregistré, rangé avec son dossier |
| Connexion à distance | SSH | Travailler sur un autre ordinateur depuis le sien |
| Cahier des charges | Spécification, `SPEC.md` | Ce que l'on veut obtenir, écrit avant de commencer |
| Fiche de savoir-faire | Skill | Une procédure que l'assistant ne sort que lorsqu'il en a besoin |
| Extensions | MCP, plugins | Moyens d'ajouter des capacités à l'assistant (non abordés ici) |

## Mémo des commandes

### Mémo des commandes
#informaticien

##### Dans le TUI

|   |   |
|---|---|
| `/models` | Choisir le modèle |
| `/init` | Générer `AGENTS.md` |
| `@fichier` | Joindre un fichier au message |
| `!commande` | Exécuter une commande shell, sortie ajoutée à la session |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | Changer d'agent primaire (Plan / Build) |
| `/undo` · `/redo` | Annuler ou rétablir un tour et ses fichiers |
| `/compact` | Résumer l'historique |
| `/sessions` · `/resume` | Lister ou reprendre |
| `/fork` · `/clear` | Dupliquer ou repartir à vide |
| `/export` | Exporter la conversation |
| `/btw …` | Question à côté, sans outil, hors historique |

##### Dans le shell

|   |   |
|---|---|
| `opencode run -m … "…"` | Mode headless |
| `opencode -c` | Reprendre la dernière session |
| `opencode models` | Modèles disponibles |
| `opencode session list\|export\|import\|delete` | Sessions |
| `opencode service status\|restart\|stop` | Service de fond |
| `opencode debug paths\|config\|agents` | Diagnostic |
| `opencode mcp list` · `plugin list` | Extensions |
| `opencode auth list\|login` | Identifiants |
| `opencode upgrade` | Mise à jour |

### Mémo
#généraliste

##### Dans la fenêtre de commande

|   |   |
|---|---|
| `mkdir nom` | Créer un dossier |
| `cd nom` | Entrer dans un dossier |
| `cd ..` | Remonter d'un dossier |
| `ls` | Voir le contenu du dossier |
| `opencode` | Ouvrir l'assistant dans ce dossier |
| `opencode service restart` | Redémarrer l'assistant s'il ne répond plus |

##### Dans l'assistant

|   |   |
|---|---|
| `/models` | Choisir le modèle |
| `@fichier` | Joindre un fichier à la question |
| `!commande` | Lancer une commande sans quitter l'assistant |
| <kbd>Shift</kbd>+<kbd>Tab</kbd> | Passer de Plan (préparer) à Build (agir) |
| `/undo` · `/redo` | Annuler ou rétablir |
| `/btw …` | Question à côté, sans effet sur la conversation |
| `/sessions` · `/resume` | Retrouver ou reprendre une conversation |
| `/clear` | Nouvelle conversation |
| `/export` | Enregistrer la conversation |

## Étendre opencode

### Étendre opencode
#informaticien

![[schemas/figure-i9.svg]]
**Figure I9 · Étendre opencode : cinq points d'extension.** On choisit selon ce qui déclenche la tâche. Ces mécanismes se combinent : un flux de travail abouti en associe souvent deux ou trois. Les skills sont aussi lues dans `.agents/skills/`, comme dans ce cours. Schéma traduit d'après « Extending OpenCode » du guide [opencode-primer](https://github.com/wesammustafa/opencode-primer) (licence MIT).

## Références

### Références
#informaticien

- **opencode** : site officiel, documentation et installation. [https://opencode.ai](https://opencode.ai) (documentation : [https://opencode.ai/docs](https://opencode.ai/docs)).
- **opencode-primer** : documentation complémentaire sur opencode, sous forme de guide : installation, agents, skills, plugins, MCP, OpenCode Zen et usage headless en intégration continue. Licence MIT. [https://github.com/wesammustafa/opencode-primer](https://github.com/wesammustafa/opencode-primer).
- **opencode-litellm** : dépôt GitHub du plugin `opencode-plugin-litellm`, qui relie opencode à une passerelle LiteLLM et découvre automatiquement les modèles qu'elle sert. [https://github.com/yuseferi/opencode-litellm](https://github.com/yuseferi/opencode-litellm).
- **ECC** : ensemble de skills, d'agents, de règles de mémoire et de sécurité destiné à optimiser les harnais d'agents (Claude Code, Codex, opencode, Cursor…). Licence MIT. [https://github.com/affaan-m/ECC](https://github.com/affaan-m/ECC).
- **oh-my-opencode-slim** : plugin d'orchestration d'agents pour opencode. Un agent orchestrateur découpe le travail et le délègue, en tâches de fond, à une équipe d'agents spécialisés (exploration du code, documentation, revue d'architecture, implémentation), chacun sur le modèle de son choix. Licence MIT. [https://github.com/alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim).
- **OpenSandbox** : environnement d'exécution isolé (bac à sable) pour agents. Le code, les commandes, les fichiers, voire un navigateur ou un bureau, tournent dans des conteneurs Docker ou des micro-VM sur Kubernetes, avec un contrôle des accès réseau sortants. Une alternative plus robuste à notre exécution déportée par `remote-python`. SDK, CLI `osb` et serveur MCP. Licence Apache 2.0. [https://github.com/opensandbox-group/OpenSandbox](https://github.com/opensandbox-group/OpenSandbox).
- **Le guide du SDLC fondé sur l'IA** (Anthropic, août 2026) : le cycle de développement logiciel repensé pour les agents, en six étapes (Plan, Design, Build, Test, Deploy, Maintain). Chaque étape produit un artefact versionné que la suivante relit (`intent.md`, `spec.md`, `plan.md`, diff, revue, rapport d'incident). L'humain reste dans la boucle, et la gouvernance passe par les hooks, les permissions et la protection des branches. C'est la démarche des mini-projets (`SPEC.md`, Plan puis Build, vérification indépendante) à l'échelle d'une équipe. [https://claude.com/fr/resources/articles/the-ai-native-sdlc-playbook](https://claude.com/fr/resources/articles/the-ai-native-sdlc-playbook).
- **Agent Harness Engineering** (Addy Osmani, avril 2026) : « agent = modèle + harnais ». La qualité d'un agent de code dépend souvent davantage de son harnais (prompts, outils, gestion du contexte, hooks, bacs à sable, sous-agents, boucles de retour) que du modèle : un modèle moyen bien harnaché peut battre un bon modèle mal harnaché. Pratiques décrites : transformer chaque erreur en règle durable dans `AGENTS.md`, garder fichiers et Git comme état persistant, gérer la saturation du contexte (compaction, skills chargées à la demande), séparer planification, génération et évaluation. C'est la thèse de ce cours, appliquée à nos petits modèles. [https://addyosmani.com/blog/agent-harness-engineering/](https://addyosmani.com/blog/agent-harness-engineering/).
- **12 AI Agent Harness Components Every Developer Must Know** (Medium, *AI Engineering Simplified*) : passe en revue les composants d'un harnais d'agent. Un bon article pour comprendre son harnais et l'améliorer. [https://medium.com/ai-engineering-simplified/12-ai-agent-harness-components-every-developer-must-know-9bcdeb2f4479](https://medium.com/ai-engineering-simplified/12-ai-agent-harness-components-every-developer-must-know-9bcdeb2f4479).

### Références
#généraliste

- **opencode** : le site de l'assistant utilisé dans ce cours, avec sa documentation et son installation. [https://opencode.ai](https://opencode.ai) (documentation : [https://opencode.ai/docs](https://opencode.ai/docs)).
- **opencode-primer** : documentation complémentaire sur opencode, sous forme de guide pas à pas (en anglais). [https://github.com/wesammustafa/opencode-primer](https://github.com/wesammustafa/opencode-primer).
- **opencode-litellm** : la page GitHub du module complémentaire (plugin) qui relie opencode à la passerelle des modèles de l'INSA et trouve tout seul la liste des modèles disponibles. [https://github.com/yuseferi/opencode-litellm](https://github.com/yuseferi/opencode-litellm).
- **ECC** : une grande collection de fiches de savoir-faire (skills), d'assistants et de réglages prêts à l'emploi, pour améliorer le fonctionnement d'opencode et d'outils semblables. [https://github.com/affaan-m/ECC](https://github.com/affaan-m/ECC).
- **oh-my-opencode-slim** : un module complémentaire qui organise une équipe d'assistants dans opencode. Un assistant « chef d'orchestre » découpe le travail et le confie à des assistants spécialisés. [https://github.com/alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim).
- **12 AI Agent Harness Components Every Developer Must Know** (Medium, en anglais) : les éléments qui entourent le modèle et en font un assistant (outils, mémoire, règles…). Un bon article pour comprendre son harnais et l'améliorer. [https://medium.com/ai-engineering-simplified/12-ai-agent-harness-components-every-developer-must-know-9bcdeb2f4479](https://medium.com/ai-engineering-simplified/12-ai-agent-harness-components-every-developer-must-know-9bcdeb2f4479).
