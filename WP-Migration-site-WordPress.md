## Sur l'ancien ET le nouveau site

Installer les extensions 

* Importateur WordPress
* Widget Importer & Exporter
* Widget Data - Setting Import/Export Plugin

## Sur l'ancien site

* Activer les extensions 
    * Widget Importer & Exporter
    * Widget Data - Setting Import/Export Plugin
* Depuis le backoffice, aller dans Outils > Widget importer exporter, faire "Export widget".
* Depuis le backoffice, aller dans Outils > Widget settings export, cocher les widgets et exporter.
* Depuis le backoffice, aller dans Outils > Exporter, choisir "tout le contenu" et exporter.
* Lister les plugins utilisés par le site


## Sur le nouveau site

1. Créer le nouveau site WordPress sur le nouveau WordPress
1. Ajouter le thème
    * téléverser le theme
    * activer le thème "réseau" uniquement sur le site : 
        * Admin du réseau > Sites
        * Modifier le site, puis onglet Thèmes
        * activer le thème
    * activer le thème depuis le tableau de bord du site : 
        * Aller dans Apparance > Thème
        * activer le thème
1. Ajouter les plugins prédemment listés, ne pas oublier les 3 extensions d'import :
    * Widget Data - Setting Import/Export Plugin
    * Widget Importer & Exporter
    * Importateur WordPress
1. Importer le site
1. Importer les widgets
1. Importer les widgets settings
1. Rsync des contenus téléversés (les vignettes des images ne sont pas transférées p. ex.) :
```bash
rsync -av \
   /var/www-vhosts/$OLD_SITE/wp-content/uploads/sites/$SITE_ID/ \
   $USER@$HOST:/var/www-vhosts/$NEW_SITE/wp-content/uploads/sites/$NEW_SITE_ID/
```



## TODO ne pas oublier

* ajuster le code pour les stats web (Piwik)