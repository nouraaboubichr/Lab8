# Lab d'introduction à Docker

Création, exécution et gestion des conteneurs : Nginx, ports, volumes, environnement, logs et inspection.

## 1. Prérequis et vérification

Sur Windows, installer et démarrer Docker Desktop avec WSL 2. Ouvrir PowerShell ou Git Bash. Sur Linux/macOS, utiliser Docker Engine ou Docker Desktop. Vérifier :

```bash
docker --version
docker info
docker compose version
```

## 2. Images et conteneurs

Une image est un modèle immuable ; un conteneur est une instance de cette image.

```bash
docker search nginx
docker pull nginx:latest
docker images
docker run --rm nginx:latest
```

Ctrl+C pour arrêter l'exécution en premier plan. L'option --rm supprime le conteneur temporaire.

## 3. Mode interactif et détaché

```bash
docker run --rm -it --name test-ubuntu ubuntu:latest /bin/bash
```

Dans Ubuntu : `cat /etc/os-release`, puis `exit`.

```bash
docker run -d --name web-nginx -p 127.0.0.1:8080:80 nginx:latest
docker ps
docker port web-nginx
```

Ouvrir http://localhost:8080 et vérifier la page d'accueil Nginx.

## 4. Cycle de vie

```bash
docker stop web-nginx
docker ps -a
docker start web-nginx
docker ps
docker stop web-nginx
docker rm web-nginx
```

Le démarrage relance le processus du conteneur ; son système de fichiers est conservé. Il ne reprend pas la mémoire du processus.

Pour supprimer l'image après avoir supprimé les conteneurs qui l'utilisent : `docker rmi nginx:latest`. Ne pas supprimer une image utilisée par un autre projet.

## 5. Volume nommé et contenu personnalisé

Depuis le répertoire extrait, dans lequel se trouve site/index.html :

```bash
docker volume create mon-volume
docker run -d --name nginx-perso -p 127.0.0.1:8081:80 -v mon-volume:/usr/share/nginx/html nginx:latest
docker cp site/index.html nginx-perso:/usr/share/nginx/html/index.html
docker volume inspect mon-volume
```

Ouvrir http://localhost:8081 : la page indique Hello from Docker Volume.

Vérifier la persistance après suppression du conteneur :

```bash
docker stop nginx-perso
docker rm nginx-perso
docker run -d --name nginx-perso -p 127.0.0.1:8081:80 -v mon-volume:/usr/share/nginx/html nginx:latest
```

La page doit être conservée.

## 6. Bind mount

Bash (Linux/macOS/Git Bash) :

```bash
docker run -d --name nginx-dev -p 127.0.0.1:8082:80 -v "$(pwd)/site:/usr/share/nginx/html:ro" nginx:latest
```

PowerShell (Windows) :

```powershell
docker run -d --name nginx-dev -p 127.0.0.1:8082:80 --mount "type=bind,source=$($PWD.Path)/site,target=/usr/share/nginx/html,readonly" nginx:latest
```

Ouvrir http://localhost:8082. Modifier site/index.html sur votre machine et actualiser le navigateur.

## 7. Variables, inspect, logs, exec

```bash
docker run -d --name nginx-env -p 127.0.0.1:8083:80 -e NGINX_HOST=example.com -e NGINX_PORT=80 nginx:latest
docker inspect --format '{{json .Config.Env}}' nginx-env
docker logs nginx-env
docker exec nginx-env nginx -t
docker exec -it nginx-env sh
```

Dans le shell : `ls /usr/share/nginx/html`, puis `exit`. Les variables sont présentes dans le conteneur, mais ne changent pas automatiquement le port ou la configuration Nginx.

## 8. Alternative : Dockerfile et Docker Compose

Le ZIP inclut une configuration prête à lancer avec quatre services :

| Service | Port hôte | Rôle |
|---|---|---|
| web | 8080 | Image personnalisée à partir du Dockerfile |
| volume | 8081 | Volume nommé mon-volume |
| dev | 8082 | Bind mount du dossier site |
| env | 8083 | Variables d'environnement |

Avant d'utiliser Compose, arrêter et supprimer les conteneurs du TP créés manuellement qui portent les mêmes noms (uniquement ceux du TP) :

```bash
docker stop nginx-perso nginx-dev nginx-env
docker rm nginx-perso nginx-dev nginx-env
```

Ignorer une erreur de conteneur absent ; si web-nginx existe encore, l'arrêter et le supprimer également.

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose cp site/index.html volume:/usr/share/nginx/html/index.html
docker compose logs web
docker compose exec web nginx -t
```

Ouvrir les ports 8080, 8081, 8082 et 8083 dans le navigateur. Les ports sont exposés uniquement sur la machine locale pour ce TP.

```bash
docker compose down
```

Le volume reste disponible. Pour le supprimer volontairement (efface son contenu), utiliser docker volume rm mon-volume lorsqu'aucun conteneur ne l'utilise.
<img width="331" height="317" alt="image" src="https://github.com/user-attachments/assets/967f923e-dad3-46f0-b195-eb135cbcd0d1" />
<img width="375" height="221" alt="image" src="https://github.com/user-attachments/assets/cac2f40b-0b8a-4598-a45a-4e8aaa7fc603" />
<img width="362" height="287" alt="image" src="https://github.com/user-attachments/assets/90ff1745-0b4f-4da1-ae03-9e5d5cd102b0" />



