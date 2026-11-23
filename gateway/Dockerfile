# On utilise une image officielle Node.js (version 18, légère "alpine")
FROM node:18-alpine

# On se place dans le dossier /app à l'intérieur du conteneur
WORKDIR /app

# On copie d'abord les fichiers qui listent les dépendances
COPY package*.json ./

# On installe les dépendances
RUN npm install

# On copie tout le reste du code source
COPY . .

# On indique sur quel port l'application va tourner (le port 3000 pour la gateway)
EXPOSE 3000

# La commande pour lancer l'application au démarrage du conteneur
CMD ["npm", "start"]