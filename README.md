# Relais · Déploiement multi-dépôts

Karim El Ouahabi · EMSI Tanger · DevOps · 2026/2027

L’application conserve un journal des livraisons. Le navigateur appelle le serveur Node.js, qui relaie les requêtes /api vers Python. Seul le frontend écoute sur la boucle locale de l’hôte. PostgreSQL 15 conserve les données dans le volume data.

## Essai local

Placer frontend-repo, backend-repo et infra-deploy-repo dans le même dossier. Depuis infra-deploy-repo, avec Docker Desktop en mode Linux et Compose v2 récent ou v5, exécuter sous PowerShell les commandes suivantes. Conserver le même mot de passe pour réutiliser le volume.

~~~powershell
$env:HUB = 'local'
$env:RELEASE = 'dev'
if (!(Test-Path .env)) { "DB_PASSWORD=$([guid]::NewGuid().ToString('N'))" | Set-Content -Encoding ascii .env }
docker compose -f docker-compose.yml -f local.yml up -d --build --wait
docker compose ps
Invoke-RestMethod http://127.0.0.1:8181/api/health
~~~

Ouvrir http://127.0.0.1:8181, ajouter une livraison et actualiser la page. Arrêter avec `docker compose down`. Le volume reste présent. Pour activer le test facultatif, copier integration.yml.example dans .github/workflows/integration.yml puis commiter le fichier. Le workflow GitHub Actions répète l’essai sur un agent temporaire en vérifiant la lecture après redémarrage de l’API. Il suppose que les deux dépôts applicatifs sont publics et sous le même compte.

## Jenkins et Docker Hub

1. Préparer deux dépôts publics Docker Hub, relais-frontend et relais-backend. Dans Jenkins, ajouter un identifiant de type utilisateur/mot de passe nommé dockerhub (nom Docker Hub et jeton lecture/écriture) et un texte secret relais-db (mot de passe stable PostgreSQL).
2. Installer Pipeline, Pipeline Build Step, Git et Credentials Binding. Affecter le label docker à un agent Linux équipé de Git et Docker. Affecter docker-deploy à la machine cible Linux équipée de Docker Compose et curl. Les deux labels peuvent désigner le même hôte. Utiliser un agent dédié aux dépôts de confiance.
3. Créer trois jobs Pipeline script from SCM sur */main, chemin Jenkinsfile. Associer relais-frontend à frontend-repo, relais-backend à backend-repo et relais-infra à infra-deploy-repo. Déclarer le paramètre texte RELEASE vide sur les deux premiers jobs avant la première exécution.
4. Lancer relais-infra. Les deux builds reçoivent release-tp-N où N désigne le numéro du build parent. Éviter de remettre le compteur à zéro. Chaque build archive son artifact et version.txt avec le commit complet. Si l’un échoue, le déploiement est ignoré.
5. Consulter images.txt et services.txt dans les archives du parent. Vérifier les tags sur Docker Hub et tester /api/health sur l’hôte cible. Pour rétablir une version précédente, définir HUB, DB_PASSWORD et RELEASE avec les valeurs de la livraison retenue, puis lancer `docker compose pull` et `docker compose up -d --wait` sur le même hôte. Le retour arrière concerne les images applicatives. Le volume reste inchangé.

