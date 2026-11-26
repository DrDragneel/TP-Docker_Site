# TP Docker - Site statique avec Apache

Site statique (HTML/CSS) servi par Apache dans un conteneur Docker, déployé sur AWS EC2 (Ubuntu).

## Construire l'image
```bash
docker build -t mon-site .
```

## Lancer le conteneur
```bash
docker run -d --name mon-site -p 80:80 --restart unless-stopped mon-site
```

## Accès
`http://<IP-publique-EC2>`
