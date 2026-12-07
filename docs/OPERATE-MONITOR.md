# Étapes 7 et 8 : OPERATE et MONITOR

Prérequis : l'image devopsquiz:latest est construite et le dossier des scores dans le conteneur est /app/data. Le volume devopsquiz-scores est celui utilisé par le Jenkinsfile.

Le pipeline Jenkins lance un conteneur en arrière-plan nommé devopsquiz-app, consultable avec docker ps, docker logs devopsquiz-app et docker stop devopsquiz-app.

## Étape 7 : OPERATE (exploitation)

### Afficher les conteneurs et leur état

```bash
docker ps
docker ps -a
docker images
```

### Lancer, arrêter, redémarrer l'application

Le quiz est interactif, il faut donc -it et un nom de conteneur :

```bash
docker run -it --name quiz -v devopsquiz-scores:/app/data devopsquiz:latest
docker stop quiz
docker start -ai quiz
```

### Recréer le conteneur et vérifier que les scores sont toujours là

Après avoir joué une partie et quitté (choix 4), on supprime le conteneur puis on en recrée un nouveau sur le même volume :

```bash
docker rm quiz
docker run -it --name quiz2 -v devopsquiz-scores:/app/data devopsquiz:latest
```

En choisissant 3 (Afficher les meilleurs scores), la partie précédente apparaît toujours car les scores sont écrits dans le volume /app/data et non à l'intérieur du conteneur. On peut aussi lire directement le fichier :

```bash
docker run --rm -v devopsquiz-scores:/app/data --entrypoint cat devopsquiz:latest /app/data/scores.csv
```

### Différence entre une image et un conteneur

Une image est un modèle figé et en lecture seule : elle contient le système de fichiers de base, Java et l'application compilée. On la construit une fois avec docker build et on peut la partager. Un conteneur est une instance en cours d'exécution (ou arrêtée) de cette image : Docker ajoute une fine couche modifiable par-dessus. Avec une seule image on peut lancer autant de conteneurs qu'on veut. Quand on supprime un conteneur, tout ce qu'il a écrit dans sa couche modifiable disparaît, d'où l'intérêt du volume pour les scores.

## Étape 8 : MONITOR (supervision)

### Les logs de l'application

Le quiz écrit un log au démarrage, à la fermeture et à chaque erreur de saisie (format [date] [NIVEAU] message). Les logs ERROR partent sur la sortie d'erreur et sont visibles avec Docker :

```bash
docker logs devopsquiz-app
docker logs -f devopsquiz-app
docker logs --tail 20 devopsquiz-app
docker logs devopsquiz-app 2>&1 | grep ERROR
```

### Provoquer et identifier une erreur

Dans le menu, saisir du texte au lieu d'un chiffre (par exemple abc), puis un nombre hors limites (par exemple 9). Version non interactive rejouable dans le pipeline :

```bash
printf 'abc\n9\n4\n' | docker run --rm -i devopsquiz:latest
```

### Analyse de l'incident

| Élément | Contenu |
|---|---|
| Symptôme observé | Message « Entrez un chiffre entre 1 et 4 » affiché au joueur. |
| Ce que disent les logs | [2026-11-19 11:36:44] [ERROR] Saisie incorrecte : abc |
| Cause | Saisie non numérique ou hors de la plage 1 à 4 dans le menu. |
| Impact | Aucun plantage : l'application redemande la saisie et continue normalement. |
| Correction possible | Déjà gérée par lireChoix(). Pistes d'amélioration : limiter le nombre d'essais et réafficher les choix valides après plusieurs erreurs. |

Un deuxième incident géré concerne un fichier de scores corrompu : si une ligne invalide est présente dans scores.csv, elle est tracée dans les logs (Ligne de score ignorée) et écartée sans empêcher l'affichage du classement.

### Vérification automatique dans le pipeline

Le script scripts/verify-docker.sh rejoue ces contrôles automatiquement (démarrage, saisie invalide, persistance du volume). Il renvoie un code différent de 0 en cas d'échec, ce qui bloque le stage Jenkins qui l'appelle.
