# Lab 19 — Persistance des données avec Kubernetes

Copie de consultation du [projet publié](https://github.com/KOSYSH/kubernetes-storage). Les captures proviennent de la démonstration de ce projet.

## Stockage éphémère et volume persistant

**Figure 01 — Perte du fichier après recréation du Pod.** Le fichier témoin écrit dans le volume `emptyDir` disparaît après la recréation du Pod. Les commandes `k19` ciblent le namespace `lab19`.

![Perte du fichier après recréation du Pod](captures/l19-01-emptydir.png)

**Figure 02 — Liaison du PV et du PVC statiques de 10 Gi.** Le PV passe de l’état `Available` à `Bound` quand le PVC demande le volume de 10 Gi.

![Liaison du PV et du PVC statiques de 10 Gi](captures/l19-02-pv-pvc.png)

**Figure 03 — Base testdb retrouvée après recréation du Pod.** MariaDB retrouve la base `testdb` après la suppression du premier Pod. Le nouveau Pod monte le même PVC dans `/var/lib/mysql`.

![Base testdb retrouvée après recréation du Pod](captures/l19-03-mysql-test.png)

## MariaDB et Spring Boot

**Figure 04 — Déploiement de MariaDB avec un Secret et un PVC.** Le Deployment MariaDB utilise le PVC et lit ses identifiants depuis le Secret `mysql-pass`. Le Service interne `mysql-service` expose le port 3306.

![Déploiement de MariaDB avec un Secret et un PVC](captures/l19-04-db-secret.png)

**Figure 05 — Construction et déploiement de Spring Boot.** Maven prépare l’application JPA. L’image construite avec Podman est chargée dans kind et le Service expose l’API Spring Boot.

![Construction et déploiement de Spring Boot](captures/l19-05-spring.png)

**Figure 06 — Création d’Alice et remplacement du Pod Spring Boot.** Un appel à `/users` enregistre Alice dans MariaDB. Kubernetes remplace ensuite le Pod Spring Boot.

![Création d’Alice et remplacement du Pod Spring Boot](captures/l19-06-users.png)

**Figure 07 — Alice retrouvée dans Chrome.** Après le remplacement du Pod Spring Boot, `/users` renvoie toujours Alice via la redirection du Service.

![Alice retrouvée dans Chrome](captures/l19-07-users-browser.png)

## Provisionnement dynamique et nettoyage

**Figure 08 — Création automatique d’un PV au démarrage du Pod.** Le PVC de la StorageClass `lab19-local` attend son premier Pod, puis passe à `Bound`. Les événements affichés par `describe` confirment le provisionnement local.

![Création automatique d’un PV au démarrage du Pod](captures/l19-08-dynamic.png)

**Figure 09 — Libération du PV statique et nettoyage des ressources.** La suppression du PVC fait passer le PV statique à l’état `Released`. Les ressources du lab sont ensuite supprimées avant l’exercice final.

![Libération du PV statique et nettoyage des ressources](captures/l19-09-clean.png)

## Exercice final

**Figure 10 — Déploiement de MariaDB et Spring Boot avec un PVC de 3 Gi.** Le PVC de 3 Gi utilise la StorageClass `standard` déjà fournie par kind. MariaDB et Spring Boot démarrent avec les identifiants du Secret.

![Déploiement de MariaDB et Spring Boot avec un PVC de 3 Gi](captures/l19-10-final.png)

**Figure 11 — Deux produits conservés après remplacement du Pod MariaDB.** Les produits Clavier et Souris sont retrouvés après le remplacement du Pod MariaDB. Le nouveau Pod retrouve les données du volume.

![Deux produits conservés après remplacement du Pod MariaDB](captures/l19-11-final-persist.png)

**Figure 12 — API des produits dans Chrome après redéploiement.** L’API `/products` affiche les deux enregistrements conservés après le remplacement du Pod MariaDB.

![API des produits dans Chrome après redéploiement](captures/l19-12-final-browser.png)
