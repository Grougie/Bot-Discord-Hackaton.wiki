**Documentation Wiki météo**

***


**Manuel d'utilisateur**

**Utilisation du programme :**

Ce programme est un bot Discord conçu pour fournir des informations météorologiques sur une ville spécifique. Lorsqu'il est ajouté à un serveur Discord et correctement configuré, les utilisateurs peuvent invoquer le bot en utilisant une commande spécifique pour obtenir des informations météorologiques actualisées sur la ville spécifiée.

**Commande d'utilisation :**

Pour utiliser ce bot, les utilisateurs doivent simplement invoquer la commande suivante dans un canal Discord :

``/meteo``

Le bot répondra alors avec des informations météorologiques actualisées pour la ville configurée.

Pour afficher le planning du jour lancer la commande suivante : 
``/planning``

Si vous faite la commande : ``/quoi`` le bot répondra par **coubeh**, en réference avec un vidéo tik tok drôle.

**Documentation technique**

**Structure du code :**
 
Le code est écrit en JavaScript et utilise la bibliothèque Discord.js pour interagir avec l'API Discord et récupérer les informations météorologiques via une API gratuite sur le site de Weatherstak.

**Configuration :**
Avant d'utiliser ce bot, assurez-vous de configurer les paramètres nécessaires dans le fichier config.js. Ces paramètres incluent le jeton Discord (token) et d'autres informations d'identification pour l'API météo utilisée.

**Lancement du projet :**

Pour lancer ce projet, assurez-vous d'avoir Node.js installé sur votre système. Exécutez ensuite la commande suivante dans votre terminal pour installer les dépendances :

1. ``npm install discord.js`` 
2. ``npm install node-fetch``
3. ``npm install node-cron``

Une fois les dépendances installées, vous pouvez démarrer le bot en exécutant la commande suivante : 

``node index.js``

Assurez-vous que le bot est correctement ajouté à votre serveur Discord et qu'il a les autorisations nécessaires pour envoyer des messages dans les canaux appropriés.