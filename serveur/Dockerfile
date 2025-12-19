# Dockerfile pour le serveur
# Choix de l'image de base
FROM ubuntu:24.04

# Mettre à jour les paquets et installer gcc (si nécessaire)
RUN apt-get update && apt-get install -y gcc

# Copier l'exécutable serveur dans le conteneur
COPY serveur /app/serveur

# Définir le répertoire de travail
WORKDIR /app

# Exposer le port sur lequel le serveur écoute
EXPOSE 6000

# Commande pour lancer le serveur
CMD ["./serveur"]
