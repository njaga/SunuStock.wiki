# Wiki SunuStock

## Page d'accueil

Bienvenue sur le wiki officiel de SunuStock, votre solution complète de gestion de stock.

### Qu'est-ce que SunuStock ?

SunuStock est un logiciel de gestion de stock innovant, conçu pour répondre aux besoins des entreprises de toutes tailles. Notre plateforme offre une solution complète pour gérer efficacement vos inventaires, suivre vos commandes et optimiser votre chaîne d'approvisionnement.

### Fonctionnalités principales

- Gestion des stocks en temps réel
- Suivi des commandes
- Gestion des fournisseurs
- Rapports et analyses détaillés
- Interface utilisateur intuitive

### Navigation dans le wiki

- [Guide de démarrage rapide](Guide-de-démarrage-rapide)
- [Manuel de l'utilisateur](Manuel-de-l'utilisateur)
- [FAQ](FAQ)
- [Guide du développeur](Guide-du-développeur)
- [Politique de confidentialité](Politique-de-confidentialité)

---

## Guide de démarrage rapide

Ce guide vous aidera à commencer rapidement avec SunuStock.

### 1. Création de compte

1. Visitez [app-stock.ndiagandiaye.com](https://app-stock.ndiagandiaye.com/)
2. Cliquez sur "S'inscrire"
3. Remplissez le formulaire d'inscription
4. Vérifiez votre email et activez votre compte

### 2. Configuration initiale

1. Connectez-vous à votre compte
2. Complétez votre profil d'entreprise
3. Ajoutez vos premiers produits
4. Configurez vos emplacements de stockage

### 3. Premières étapes

- Ajoutez vos fournisseurs
- Créez votre première commande
- Générez un rapport de stock

Pour plus de détails, consultez notre [Manuel de l'utilisateur](Manuel-de-l'utilisateur).

---

## Manuel de l'utilisateur

### Gestion des stocks

#### Ajouter un produit

1. Allez dans "Produits" > "Ajouter un produit"
2. Remplissez les détails du produit (nom, description, prix, etc.)
3. Définissez les niveaux de stock initial et minimal
4. Attribuez une catégorie et un emplacement de stockage
5. Enregistrez le produit

#### Gérer les niveaux de stock

- Utilisez la fonction "Ajustement de stock" pour mettre à jour les quantités
- Configurez des alertes de stock bas dans les paramètres du produit

### Gestion des commandes

#### Créer une commande

1. Allez dans "Commandes" > "Nouvelle commande"
2. Sélectionnez le client ou créez-en un nouveau
3. Ajoutez les produits à la commande
4. Définissez les quantités et appliquez les remises éventuelles
5. Choisissez le mode de livraison et finalisez la commande

#### Suivi des commandes

- Utilisez le tableau de bord des commandes pour voir l'état de chaque commande
- Mettez à jour le statut de la commande au fur et à mesure de son traitement

### Rapports et analyses

- Accédez aux rapports via le menu "Rapports"
- Générez des rapports personnalisés en sélectionnant les métriques souhaitées
- Exportez les rapports en PDF ou CSV pour un partage facile

---

## FAQ

### Q: Comment puis-je réinitialiser mon mot de passe ?

R: Sur la page de connexion, cliquez sur "Mot de passe oublié ?". Suivez les instructions envoyées à votre adresse e-mail pour réinitialiser votre mot de passe.

### Q: Comment ajouter un nouvel utilisateur à mon compte ?

R: Dans les paramètres du compte, allez dans "Gestion des utilisateurs" et cliquez sur "Ajouter un utilisateur". Remplissez les informations requises et définissez les permissions appropriées.

### Q: SunuStock peut-il s'intégrer à mon système de comptabilité ?

R: Oui, SunuStock offre des intégrations avec plusieurs logiciels de comptabilité populaires. Consultez la section "Intégrations" dans les paramètres pour plus d'informations.

### Q: Comment gérer les retours de produits ?

R: Dans le module "Commandes", vous trouverez une option "Gérer les retours". Suivez le processus pour enregistrer le retour et ajuster votre stock en conséquence.

---

## Guide du développeur

### Configuration de l'environnement de développement

1. Clonez le dépôt : `git clone https://github.com/njaga/SunuStock.git`
2. Installez les dépendances : `composer install` et `npm install`
3. Configurez votre fichier `.env`
4. Générez une clé d'application : `php artisan key:generate`
5. Exécutez les migrations : `php artisan migrate`

### Structure du projet

- `app/` - Contient les modèles, contrôleurs et autres classes PHP
- `resources/` - Vues Blade, fichiers CSS et JavaScript
- `database/` - Migrations et seeders
- `routes/` - Définitions des routes de l'application

### Contribution

1. Forkez le projet
2. Créez votre branche de fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Poussez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

### Normes de codage

- Suivez les [PSR-12](https://www.php-fig.org/psr/psr-12/) pour le code PHP
- Utilisez ESLint pour le JavaScript
- Commentez votre code de manière claire et concise

---

## Politique de confidentialité

### Collecte et utilisation des données

SunuStock collecte uniquement les informations nécessaires au bon fonctionnement du service, notamment :

- Informations de compte (nom, email, entreprise)
- Données de stock et de commandes
- Informations de facturation

Ces données sont utilisées pour fournir et améliorer nos services, et ne sont jamais vendues à des tiers.

### Sécurité des données

Nous mettons en œuvre des mesures de sécurité robustes pour protéger vos données, incluant :

- Chiffrement SSL/TLS
- Stockage sécurisé des mots de passe
- Sauvegardes régulières
- Contrôles d'accès stricts

### Vos droits

Vous avez le droit d'accéder à vos données, de les modifier ou de les supprimer. Pour exercer ces droits, contactez-nous à [sunu-stock@ndiagandiaye.com](mailto:sunu-stock@ndiagandiaye.com).

Pour plus de détails, consultez notre politique de confidentialité complète sur [www.sunu-stock.ndiagandiaye.com/privacy](https://www.sunu-stock.ndiagandiaye.com/privacy).