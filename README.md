# UniShop — application Web Java sans Spring

Application pédagogique de vente en ligne construite avec **Jakarta Servlets, JSP/JSTL, JDBC et MySQL**, sans Spring ni Spring Boot.

## Environnement recommandé
- JDK 17 ou supérieur
- Apache Tomcat 11.x (compatible Jakarta Servlet 6.1)
- Maven 3.9+
- MySQL 8.x

## Fonctionnalités
- Consultation du catalogue
- Recherche par nom ou catégorie
- Consultation d'un produit
- Passage d'une commande avec nom, e-mail et quantité
- Enregistrement transactionnel de la commande et de ses lignes
- Vérification et mise à jour du stock

## 1. Créer la base de données
Dans MySQL Workbench ou un client MySQL, exécuter le script `database/unishop_db.sql`.
Le script crée `unishop_db` et insère des produits de démonstration absents. Si la base fonctionne déjà, ne pas la recréer ni réimporter le script : utiliser `database/verification.sql` pour la contrôler. Les fichiers SQL sont en UTF-8. Les descriptions déjà mal encodées en base ne sont pas corrigées automatiquement.

## 2. Configurer la connexion
Modifier `src/main/resources/db.properties` :

```properties
db.url=jdbc:mysql://localhost:3306/unishop_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
db.user=unishop_user
db.password=CHANGE_ME
```

Créer un utilisateur MySQL dédié (recommandé) et lui accorder les droits nécessaires sur `unishop_db`. Ne pas utiliser le compte administrateur root dans une installation réelle.

## 3. Construire le WAR
Depuis le dossier contenant `pom.xml` :

```bash
mvn clean package
```

Le fichier généré est `target/UniShop.war`.
La première construction nécessite une connexion Internet pour télécharger les dépendances Maven si elles ne sont pas déjà en cache.

## 4. Déployer sur Tomcat
Copier `target/UniShop.war` dans le dossier `webapps` de Tomcat, démarrer Tomcat, puis ouvrir :

`http://localhost:8085/UniShop/produits`

Le port 8085 correspond à ton installation actuelle ; adapter si nécessaire. La racine `/UniShop/` utilise le catalogue comme page d’accueil.

Sur Windows, Tomcat peut être démarré avec `bin\startup.bat`. Sur Linux/macOS, utiliser `bin/startup.sh`.

## URL de l'application
- `/produits` : catalogue
- `/recherche?q=portable` : recherche
- `/produit?id=1` : détail d'un produit
- `/commande?id=1` : formulaire de commande
- `POST /commande` : soumission de commande

## Structure
- `model/` : objets métier
- `dao/` : accès SQL avec JDBC
- `web/` : Servlets
- `WEB-INF/views/` : JSP non accessibles directement par URL
- `database/` : script de création et d'initialisation de la base

## Notes techniques
- Les Servlets utilisent les packages `jakarta.servlet.*` (Tomcat 11 pour Servlet 6.1), pas les anciens `javax.servlet.*`.
- Les JSP utilisent JSTL 3 avec l'URI `jakarta.tags.core`.
- Les pages JSP ne contiennent pas de requêtes SQL.
- Pour une vraie boutique, ajouter l'authentification, la protection CSRF, la validation renforcée, la gestion des erreurs et un processus de paiement sécurisé. Cette application est un support pédagogique, pas une boutique prête pour la production.

## Évaluation 1 — préparation de la version source
- Expression régulière de validation e-mail corrigée dans `CommandeServlet.java`.
- `web.xml` ajouté pour la page d’accueil.
- Script de vérification SQL en lecture seule ajouté.
- Identifiants MySQL à adapter localement ; ne jamais publier le mot de passe réel.
- La compilation Maven et le déploiement sur ton Tomcat doivent être validés sur ton poste.
