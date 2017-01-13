La fabrication est une tache qui compile ou assemble des fichiers sources pour produire les fichiers exécutables (dans le navigateur). Ces fichiers sont enregistrés dans le répertoire /public du répertoire racine de l'application. Ces fichiers sont essentiellement : theme.css et app.js.

Deux taches gulp peuvent être utilisées pour fabriquer l'application. L'une pour les besoins de développement l'autre pour les besoins de la production.

Le fichier app.js comprend les scripts des bibliothèques dont dépendant l'application et les scripts strictement de l'application.

La tache de fabrication utilisée pour l'environnement de production est optimisée pour rechercher une taille minimale alors que la tache de fabrication utilisée pour l'environnement de développement est optimisée pour le mode débogue.

Ainsi le fichier app.js d'une taille de 2 Mo est chargé en 100 ms sur l'environnement de production. Sa taille atteignant 13 Mo demande un temps de chargement de 540 ms sur l'environnement de développement (calcul fait avec chargement en local).

Depuis le serveur H et à travers le réseau, 1.41 s de chargement (avec version 1).