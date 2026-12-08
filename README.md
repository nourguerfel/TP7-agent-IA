@'
# TP7 Spring AI : Microservices « Calculatrice » agentiques avec MCP et Groq
# Guerfel Nour

Faculté des Sciences de Sfax, MPSRCC1, Architecture MicroServices.

## Description

Suite du TP6 : un **assistant-service** (Spring AI + Groq) utilise les outils MCP exposés par `calcul-service` et `historique-service` pour répondre en langage naturel.

| Service | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Registre de services |
| config-service | 8888 | Configuration centralisée (dépôt git) |
| calcul-service | 8081 / 8083 | Calculs + serveur MCP (2 instances) |
| historique-service | 8082 | Historique + serveur MCP |
| assistant-service | 9999 | Agent IA (ChatClient, mémoire, outils MCP) |
| gateway-service | 8090 | Passerelle |

## Contenu du dépôt

- `calculatrice-spring-cloud/` : projet Maven multi-modules
- `calculatrice-config-repo/` : fichiers de configuration (lecture simple)
- `calculatrice-config-repo.zip` : le même dépôt avec son historique `.git`
- `images/` : captures d'écran

## Lancement

Clé Groq : variable d'environnement `GROQ_API_KEY` (jamais dans le dépôt).

Ordre : eureka, config, calcul (2 instances), historique, assistant, gateway.

Config Server : `spring.cloud.config.server.git.uri` pointe vers le dossier `calculatrice-config-repo` (dézipper le zip pour avoir le `.git`).

Modèle Groq : `openai/gpt-oss-120b`, API compatible OpenAI `https://api.groq.com/openai/v1`.

## Résultats

**1. Services enregistrés dans Eureka**

![1](images/1 (2).png)

**2. Outils MCP découverts (7 outils)**

![2](images/2 (2).png)

**3. Dialogue avec l'agent**

![3](images/3 (2).png)

**4. Rafraîchissement de la configuration (traces DEBUG)**

![4](images/4(2).png)

**5. Alternance entre les instances**

![5](images/5(2).png)


## 3. Réponses aux questions

### Partie A
*A.4.1* Le LLM ne connaît l'outil que par son nom et ses descriptions : vide ou trompeuse, il ne sait pas quand l'utiliser ou en choisit un mauvais (ex. appeler division pour additionner).
*A.4.2* Fiabilité : un LLM peut halluciner ou se tromper même sur un calcul simple. Rôle des microservices : le calcul appartient à calcul-service (testé, traçable) ; l'agent ne fait que converser et appeler des outils.
*A.4.3* Non : REST et gRPC sont inchangés, MCP est un point d'entrée en plus (/mcp). Avantage : on ajoute un type de client sans toucher aux clients existants.
*A.4.4* C'est *historique-service* (outil enregistrerOperation) qui appelle calcul-service avec le mécanisme du TP6 : CalculGrpcClient (annuaire + grpc.port). Sans Groq, il resterait une API et un client MCP, mais l'agent ne comprendrait plus les questions ni ne choisirait d'outil (les outils MCP resteraient utilisables par un autre client).
*A.4.5* Dans le dépôt : nom du serveur MCP, URL des serveurs MCP, nom du modèle, adresse de l'API, température. *Jamais* la clé d'API Groq : c'est un secret, et le dépôt est lisible par quiconque atteint config-service.

### Partie B
*B.1* Points communs : les trois classes délèguent à Calculatrice. Différences : protocole et format (HTTP/texte, Protobuf, JSON-RPC de MCP), annotations (@GetMapping, @GrpcService, @McpTool), traitement des erreurs. On ne met pas @McpTool sur le contrôleur pour séparer les responsabilités (chaque classe traduit un protocole vers Java).
*B.2* Le message est lu par le *LLM*, qui l'explique à l'utilisateur ; retourner -1 ou 0 serait pris pour un vrai résultat et donnerait une réponse fausse.
*B.3* <!-- À VÉRIFIER avec votre observation --> Avec la limite à 5000 et un refresh sur 8081, REST, gRPC et MCP acceptent 3000 + 1 sans redémarrage (chacun relit la limite). Pour ne l'écrire qu'une fois : déplacer la vérification dans Calculatrice, ou dans une classe @ConfigurationProperties partagée.

### Partie C
*C.1* Communs : vérification de l'opérateur, appel à CalculGrpcClient, ajout dans OperationService, gestion des StatusRuntimeException. Pour ne pas les écrire deux fois : déplacer « vérifier + calculer + ajouter » dans OperationService, le contrôleur et l'outil MCP ne faisant que présenter le résultat.
*C.2* C'est l'historique qui doit garantir que le résultat enregistré est *juste*. Si l'agent (LLM) calculait puis enregistrait, un résultat erroné pourrait être stocké ; ici le service calcule lui-même avant d'enregistrer.

### Partie D
*D.1* Question 5 : Swagger → passerelle → assistant-service → HTTPS Groq (prompt + 7 outils) → demande d'appel enregistrerOperation → MCP tools/call (POST :8082/mcp) → CalculGrpcClient (Eureka : getInstances("calcul-service"), lecture de grpc.port) → gRPC vers calcul-service (trace) → résultat → OperationService.ajouter → résultat de l'outil renvoyé à Groq (HTTPS) → réponse finale remontée. Question 6 : *3* allers-retours vers Groq (un par appel d'outil, ici 2, plus un pour la réponse finale).
*D.2* <!-- À VÉRIFIER avec votre observation --> Question 2 six fois : traces MCP somme *uniquement dans 8081* (URL en dur localhost:8081 dans assistant-service.properties, le client MCP ne consulte pas Eureka). Question 5 six fois : traces gRPC somme qui *alternent* entre 8081 et 8083 (CalculGrpcClient interroge l'annuaire et fait un tour de rôle), comme à l'étape D.4 du TP6.
*D.3* <!-- À VÉRIFIER avec votre observation --> Avec conversation=autre, l'agent ne retrouve pas « le résultat de la première » : la mémoire est rangée par conversationId et celle-ci est neuve. Pour que la mémoire survive à un redémarrage : un ChatMemoryRepository persistant (JDBC) au lieu de la mémoire vive.
*D.4* <!-- À VÉRIFIER avec votre observation --> Sans la consigne « tu ne calcules jamais toi-même », le LLM peut répondre « 10 » seul : plus de trace dans calcul-service. La consigne remise, l'appel d'outil redevient systématique.

### Partie E
*E.1* Question 2 : *2* requêtes HTTP vers Groq (la demande d'outil, puis la réponse finale). Question 1 : *1* requête. La seconde requête de la question 2 contient en plus la demande d'appel de l'assistant et le *résultat de l'outil*.
*E.2* Avec des centaines d'outils, la définition envoyée à chaque question rend le prompt énorme (jetons, coût, latence, quotas) et dégrade la qualité du choix du LLM.

### Partie F
*F.1* D.4 : http://localhost:8081 (adresse en dur, comme E.2 du TP4). F.2 : http://localhost:8888/calcul-service (via la passerelle, comparable à lb://CALCUL-SERVICE). C'est la *passerelle* (Gateway + Eureka + LoadBalancer) qui joue, pour MCP, le rôle de LoadBalancer (TP4) et de CalculGrpcClient (TP6).
*F.2* Une *affinité de session* (sticky session) dans la passerelle : renvoyer toujours un client vers la même instance. Inconvénients : répartition inégale, perte de session si l'instance tombe, configuration plus complexe.
*F.3* Un refresh ne change que ce qui est recréé ou re-lié (beans @RefreshScope, @ConfigurationProperties, niveaux de log). Les objets créés *une seule fois au démarrage* (serveur MCP, connexions du client MCP, protocole) demandent un redémarrage.
