# TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

**Chekkouri Amine** · EMSI Marrakech · 5IIR · 2026–2027  
Architecture Microservices · Conception, déploiement et orchestration

## 1. Aperçu du TP

Le 22 décembre 2026, un push sur `main` a déclenché le build Jenkins nº 2. GitHub a reçu **HTTP 200** et Jenkins a déployé le commit [e63f7ff](https://github.com/AminecheK11/TP30-Pipeline-CICD-Jenkins-GitHub-Docker-ngrok/commit/e63f7ff127198dc657efe5d3029b66cea0ad540e) dans un nouveau conteneur. Les deux versions de l’application sont restées accessibles simultanément.

| Exécution | Origine | Révision | Image Docker | Port local | Résultat |
|---|---|---|---|---|---|
| nº 1 | Lancement manuel | `8cf5e56` | `tp30-amine/pos:1` | 8585 | SUCCESS |
| nº 2 | Push GitHub | `e63f7ff` | `tp30-amine/pos:2` | 32768 | SUCCESS |

## 2. Objectifs pédagogiques

- Relier une révision Git au JAR testé puis à l’image exécutée.
- Vérifier le déploiement avec une requête HTTP dans le pipeline.
- Distinguer la réception du webhook de la réussite du build correspondant.

## 3. Prérequis

| Composant | Configuration utilisée |
|---|---|
| Contrôleur | Jenkins 2.580.3 dans Docker Desktop avec JDK 21 |
| Agent | Windows, Git, JDK 21, Maven 3.10.0 et client Docker |
| Application | Spring Boot 3.2.1, cible Java 17, port interne 8282 |
| Webhook | GitHub, ngrok 3.39.17 et relais Node.js local |

## 4. Intégration et déploiement continus

L’intégration continue récupère le code, compile le projet et exécute les tests. Le déploiement local construit ensuite une image versionnée et démarre un conteneur. Le pipeline attend que `GET /user` renvoie `Users` avant de valider le déploiement.

## 5. Partie A — Mise en service de Jenkins

L’image `jenkins/jenkins:lts-jdk21` était déjà présente. Le contrôleur utilise le volume `jenkins-tp30-home` et écoute sur la boucle locale. La commande de création initiale était la suivante, à exécuter uniquement en l’absence du conteneur.

```powershell
docker run --pull=never -d --name jenkins-tp30 -p 127.0.0.1:8080:8080 -v jenkins-tp30-home:/var/jenkins_home jenkins/jenkins:lts-jdk21
```

### Capture 1 — Tableau de bord Jenkins

![Tableau de bord du contrôleur Jenkins](captures/jenkins.png)

Le tableau de bord affiche le job TP30 et sa dernière exécution réussie. La file vide indique qu’aucun autre build n’attendait au moment de la capture.

### Capture 2 — Agent Windows connecté

![État de la connexion de tp30-win](captures/agent.png)

Jenkins indique que l’agent `tp30-win` est connecté. Cet agent rejoint le contrôleur par WebSocket et exécute les commandes Windows avec les outils du poste. Le contrôleur fonctionne sans montage du socket Docker.

## 6. Partie B — Configuration de Maven

### Capture 3 — Outils de compilation dans Jenkins

![Outils et installation Maven déclarée dans Jenkins](captures/tools.png)

La rubrique **Maven installations** recense une installation. Le nom `maven` du [Jenkinsfile](Jenkinsfile) désigne Maven 3.10.0 déjà installé sur l’agent Windows. La compilation du premier build confirme que Jenkins a résolu cet outil.

## 7. Partie C — Préparation du projet Spring Boot

Le module [POV-JAVA](POV-JAVA) provient du [dépôt du professeur](https://github.com/lachgar/jenkins/tree/df026bc5822baf70fa261e28164826c6a9ef2f26/POV-JAVA). Depuis la racine du dépôt personnel, les commandes suivantes permettent de reproduire le test local avec Maven dans le PATH et un nom de conteneur disponible.

```powershell
Set-Location POV-JAVA
mvn clean install
docker build -t tp30-amine/pos:local .
docker run -d --name tp30-amine-local -p 127.0.0.1:18585:8282 tp30-amine/pos:local
Invoke-RestMethod http://127.0.0.1:18585/user
```

Le build local a produit `Point-of-sale-0.0.1-SNAPSHOT.jar`. Le [Dockerfile](POV-JAVA/Dockerfile) copie le JAR dans une image Eclipse Temurin 17. Le conteneur local a répondu `Users` avec le statut 200.

## 8. Partie D — Création du pipeline CI/CD

### Capture 4 — Dépôt et déclencheur du job TP30

![Configuration du projet GitHub et du script Pipeline](captures/config.png)

La configuration associe le job au dépôt GitHub personnel et active **GitHub hook trigger for GITScm polling**. Jenkins exécute le script déclaratif enregistré dans **Pipeline script**. Toute modification du [Jenkinsfile](Jenkinsfile) doit donc aussi être reportée dans le job.

## 9. Partie E — Exécution manuelle et contrôles

### Capture 5 — Origine du build nº 1

![Détail du build manuel et de la révision Git](captures/build.png)

Jenkins identifie un lancement par l’utilisateur et affiche la révision extraite de la branche principale. Le symbole vert confirme la réussite de cette première exécution.

### Capture 6 — Étapes du pipeline

![Stage View du premier build](captures/job.png)

La vue **Stage View** montre la préparation des outils, puis les quatre étapes du TP. Les cellules vertes confirment le clonage, la compilation, la construction de l’image et le démarrage du service.

### Capture 7 — Rapport de tests

![Rapport JUnit du premier build](captures/tests.png)

Jenkins a collecté le rapport Surefire de Maven. Le test de chargement du contexte Spring a réussi, avec zéro échec. Le contrôle des routes HTTP complète ce test après le déploiement.

### Capture 8 — Journal du build

[![Console Jenkins du premier build](captures/console.png)](captures/console.png)

Le journal retrace les commandes Git et Maven, la création de l’image et le lancement du conteneur. La ligne finale confirme le statut SUCCESS. Cliquer sur la capture permet de lire le journal en taille réelle.

### Capture 9 — Réponse de l’application sur le port 8585

![Message de la page racine de Spring Boot](captures/app.png)

La page racine affiche le texte renvoyé par le contrôleur Spring Boot. Cette réponse a été obtenue sur le port hôte 8585, redirigé vers le port 8282 du conteneur `tp30-amine-pos-1`.

## 10. Partie F — ngrok et webhook GitHub

### Capture 10 — Tunnel HTTPS actif

![État en ligne et destination du tunnel ngrok](captures/ngrok.png)

L’interface locale de ngrok indique que le tunnel est en ligne et cible `127.0.0.1:18085`. Le [relais Node.js](ci/github-webhook.cjs) vérifie la signature HMAC SHA-256 et le nom du dépôt avant de transmettre les événements à Jenkins sur le port 8080. Cette configuration garde le tableau de bord Jenkins hors du tunnel.

Le webhook est actif pour les événements **push** au format `application/json`, avec vérification TLS. Son URL HTTPS se termine par `/github-webhook/`. Pour redémarrer le relais, définir localement `TP30_HOOK` avec le même secret que dans GitHub, ou renouveler le secret des deux côtés, puis exécuter `node ci/github-webhook.cjs` et `ngrok http 127.0.0.1:18085` dans deux terminaux. Actualiser le webhook si l’adresse publique change.

### Capture 11 — Livraison GitHub du push

![Enregistrement de livraison renvoyé par l’API GitHub](captures/delivery.png)

La capture montre l’enregistrement du push exporté depuis l’API GitHub des livraisons du webhook. GitHub indique `status_code: 200` et une durée de 2,73 secondes. L’identifiant de livraison correspond à celui reçu par le relais local.

### Capture 12 — Build nº 2 déclenché par GitHub

![Cause du deuxième build et révision e63f7ff](captures/auto.png)

Jenkins attribue le démarrage du build nº 2 au push GitHub d’AminecheK11. La révision affichée correspond au commit `e63f7ff` reçu dans le webhook, ce qui relie la livraison au code exécuté.

### Capture 13 — Comparaison des deux exécutions

![Deux lignes vertes dans la vue Stage View](captures/after.png)

Les deux lignes de la vue par étapes montrent la réussite du lancement manuel et du lancement automatique. Le second build a créé `tp30-amine-pos-2` avec un port libre attribué par Docker. Le premier conteneur est resté actif.

## 11. Résumé et vérification finale

Les requêtes suivantes ont été vérifiées sur la seconde instance, accessible sur `127.0.0.1:32768` lors du test.

| Route | Statut HTTP | Réponse obtenue |
|---|---|---|
| `GET /` | 200 | `Hello from spring boot application :)` |
| `GET /user` | 200 | `Users` |
| `GET /presentation` | 200 | `presentation` |

Pour connaître le port d’une exécution ultérieure, remplacer le numéro du build dans la commande suivante.

```powershell
docker port tp30-amine-pos-2 8282/tcp
```

Les ports publiés restent locaux. Chaque exécution conserve son conteneur et son image, ce qui augmente progressivement la consommation de ressources. Après un redémarrage du poste, vérifier le contrôleur, l’agent Windows, le relais et le tunnel avant de tester un nouveau push.

