# TP 30 — Pipeline CI/CD avec Jenkins, GitHub, Docker et ngrok

**Chekkouri Amine** · EMSI Marrakech · 5IIR · 2026–2027

Le pipeline doit livrer une application Spring Boot après chaque push sur `main`. Le contrôle final interroge le service HTTP dans le conteneur et vérifie que `/user` renvoie `Users`.

## Origine du projet

Le module [POV-JAVA](POV-JAVA) provient du [dépôt du cours](https://github.com/lachgar/jenkins/tree/df026bc5822baf70fa261e28164826c6a9ef2f26/POV-JAVA). Il utilise Spring Boot 3.2.1, cible Java 17 et écoute sur le port 8282.

## Exécution locale sous Windows

Avec un JDK 17 ou 21, Maven et Docker Desktop en mode Linux, lancer depuis la racine du dépôt dans PowerShell, sur des noms et ports disponibles.

```powershell
Set-Location POV-JAVA
mvn clean install
docker build -t tp30-amine/pos:local .
docker run -d --name tp30-amine-local -p 127.0.0.1:18585:8282 tp30-amine/pos:local
Invoke-RestMethod http://127.0.0.1:18585/user
```

## Configuration prévue dans Jenkins

Créer un outil Maven nommé `maven` dans **Manage Jenkins → Tools**. Utiliser un agent Windows ayant accès à Docker Desktop et à Git. Dans un job Pipeline, renseigner le projet GitHub, activer **GitHub hook trigger for GITScm polling** et copier le [Jenkinsfile](Jenkinsfile) dans **Pipeline script**.

| Étape | Contrôle |
|---|---|
| Git Clone | Le commit extrait correspond à la branche main du dépôt personnel. |
| Build | Maven produit le JAR et Jenkins collecte les rapports Surefire. |
| Create Docker Image | Docker construit une image identifiée par le numéro du build. |
| Run | Le service répond sur la boucle locale dans le délai prévu. |

Le build nº 1 utilise le port 8585. Pour conserver chaque conteneur sans conflit, les builds suivants demandent un port libre à Docker. La console affiche l’adresse à tester. Les conteneurs restent sur la machine et consomment des ressources.

## Déclenchement automatique

Après le premier build manuel, le webhook GitHub doit envoyer les événements **push** au chemin `/github-webhook/` de l’adresse HTTPS ngrok, au format `application/json`. Ne jamais publier le jeton ngrok. Vérifier la livraison dans **Recent Deliveries**, puis comparer le SHA du push à celui du nouveau build dans Jenkins.

## État des vérifications

Le dépôt source a été cloné et le dépôt personnel créé en visibilité publique. Les commandes ci-dessus décrivent la procédure. La compilation, le déploiement et le déclenchement automatique restent à confirmer.
