# Dockerfile pour le client
FROM ubuntu:24.04

# Installer gcc et les outils nécessaires
RUN apt-get update && apt-get install -y gcc

# Copier l'exécutable compilé client dans le conteneur
COPY client /app/client

# Définir le répertoire de travail
WORKDIR /app

# Le client ne nécessite pas d'exposer de port car il initie la connexion
# Commande pour lancer le client (à adapter avec l'IP ou le nom du service serveur)
CMD ["./client", "serveur-service", "6000"]
