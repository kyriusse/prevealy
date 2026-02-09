# Architecture matériel — Privealy Economy

> Document de référence (version « economy »). Ce document décrit une architecture matérielle minimale et évolutive
> adaptée à un déploiement de petite à moyenne taille. Les paramètres sont indicatifs et doivent être ajustés selon
> la charge réelle (nombre d’utilisateurs, volume de données, fréquence des traitements, etc.).

## 1) Hypothèses de dimensionnement

- **Contexte** : application web servie via HTTP (ex. CGI/serveur Python).
- **SLA** : disponibilité standard (heures ouvrées) ou 24/7 selon besoin.
- **Montée en charge** : croissance progressive, possibilité d’ajouter des nœuds.

## 2) Vue d’ensemble (bloc logique)

- **Postes clients** : navigateurs web (PC/portable/tablette) via HTTP/HTTPS.
- **Réseau d’accès** : Internet ou réseau local (LAN) selon déploiement.
- **Serveur applicatif** : héberge l’application web et ses scripts.
- **Stockage** : fichiers statiques et données applicatives.
- **Sauvegarde** : snapshots réguliers et copie hors site.
- **Supervision** : métriques système et alertes.

## 3) Architecture matérielle “economy” (1 à 10 utilisateurs simultanés)

### 3.1 Serveur principal (mononœud)

- **CPU** : 2 à 4 vCPU (x86_64).
- **RAM** : 4 à 8 Go.
- **Stockage** : 40 à 100 Go SSD (OS + assets + logs).
- **Réseau** : 1 Gbps (ou 100 Mbps minimum).
- **OS** : Linux (Ubuntu/Debian).

### 3.2 Sauvegarde locale

- **Disque externe** : 200 Go (ou plus) pour backups quotidiens.
- **Rotation** : rétention 7–30 jours.

## 4) Architecture matérielle “economy+” (10 à 100 utilisateurs simultanés)

### 4.1 Serveur applicatif

- **CPU** : 4 à 8 vCPU.
- **RAM** : 8 à 16 Go.
- **Stockage** : 100 Go SSD.

### 4.2 Serveur de fichiers / stockage

- **CPU** : 2 vCPU.
- **RAM** : 4 Go.
- **Stockage** : 200 Go SSD (ou NAS local).

### 4.3 Réseau

- **Switch** : 1 Gbps.
- **Pare-feu** : règle dédiée (port HTTP/HTTPS).

## 5) Évolutivité et haute disponibilité (optionnel)

- **Répartition de charge** : 1 petit load balancer (2 vCPU / 2 Go RAM).
- **Réplication** : stockage répliqué ou sauvegarde distante.
- **Second nœud applicatif** : ajout d’un serveur identique pour la montée en charge.

## 6) Sécurité matérielle minimale

- **Pare-feu** : filtrage des ports entrants.
- **Mises à jour** : firmware/OS réguliers.
- **Accès** : SSH restreint (clé, IP allowlist).

## 7) Supervision et logs

- **Collecte** : CPU/RAM/Disque, trafic réseau, disponibilité.
- **Alerting** : email/Slack selon infrastructure.

## 8) Schéma simplifié

```
[ Clients ]
     |
     v
[ Routeur / Pare-feu ]
     |
     v
[ Serveur applicatif ]----[ Stockage / Backups ]
```

## 9) Checklist de mise en production (economy)

- [ ] Dimensionner CPU/RAM selon le nombre d’utilisateurs.
- [ ] Valider l’espace disque nécessaire aux assets et aux logs.
- [ ] Configurer les sauvegardes automatiques.
- [ ] Mettre en place la supervision (au minimum CPU/RAM/Disque).
- [ ] Tester un plan de restauration.

## 10) Inventaire des fichiers et explication

### 10.1 Racine du dépôt

- **ARCHITECTURE_MATERIEL.md** : document décrivant l’architecture matérielle et l’inventaire des fichiers.
- **Bouton_menu_statistique.png** : asset graphique du bouton de menu statistique.
- **NON.png** : asset graphique (état « non »/annulation).
- **back_btn_gris.png** : bouton retour (gris).
- **back_btn_jaune.png** : bouton retour (jaune).
- **back_btn_violet.png** : bouton retour (violet).
- **bouton_catégorie_double_recepteur_positif.png** : bouton de catégorie (variante avec récepteur positif).
- **bouton_condition1_mono_recepteur_positif.png** : bouton de condition (mono récepteur positif).
- **bouton_condition_3.png** : bouton de condition (variante 3).
- **bouton_famille_violet_recepteur_positif_negatif.png** : bouton famille (violet) avec récepteur positif/négatif.
- **bouton_prix_moyen_vert.png** : bouton du prix moyen (vert).
- **bouton_retour_page_objet.png** : bouton de retour (page objet).
- **bouton_sous_ensemble_recepteur_positif_recepteur_negatif.png** : bouton sous-ensemble (récepteurs + / -).
- **bouton_valider_condition.png** : bouton de validation de condition.
- **btn_ajouter_situation.png** : bouton d’ajout de situation.
- **btn_filtre_simple.png** : bouton filtre simple.
- **btn_home.png** : bouton d’accueil.
- **btn_page_cree_objet_stats.png** : bouton vers page de création d’objet/statistiques.
- **btn_recherche_gris.png** : bouton de recherche (gris).
- **btn_vert.png** : bouton générique vert.
- **cadre_vert_objet.png** : cadre vert pour objet (variante 1).
- **cadre_vert_objet_2.png** : cadre vert pour objet (variante 2).
- **calcule_classement_recherche_principale.png** : visuel lié au calcul/classement de recherche principale.
- **create_stat_object.png** : visuel lié à la création de statistiques d’objet.
- **filtrage_donne.png** : visuel lié au filtrage de données.
- **filtre_simple_fond_stats.png** : fond/visuel pour filtre simple et statistiques.
- **fond.png** : fond générique.
- **fond_classement.png** : fond/visuel pour classement.
- **fond_filtre_pannel.png** : fond/visuel pour panneau de filtre.
- **fond_galactique_objet_2.png** : fond galactique objet (variante 2).
- **fond_page_objet.png** : fond pour page objet.
- **fond_rouge.png** : fond rouge.
- **fond_violet_page_stats.png** : fond violet (page statistiques).
- **fond_violet_petit.png** : fond violet (petit format).
- **fond_violet_recherche.png** : fond violet (recherche).
- **grand_fond_jaune.png** : grand fond jaune.
- **logo_cube_index.png** : logo (cube) utilisé à l’index.
- **no_image.png** : image de remplacement lorsqu’aucune image n’est disponible.
- **panel_jaune.png** : panneau jaune.
- **panel_jaune_galaxie.png** : panneau jaune (galaxie).
- **panel_jaune_noir.png** : panneau jaune et noir.
- **panel_jaune_stylise.png** : panneau jaune stylisé.
- **pannel_classement.png** : panneau pour le classement.
- **privealy_economy.png** : visuel principal “Privealy Economy”.
- **recherche_par_condition_btn_principale.png** : bouton recherche par condition (principal).
- **recherche_populaire.png** : visuel “recherche populaire”.
- **roblox.png** : visuel/asset “roblox”.
- **récepteur_negatif.png** : icône de récepteur négatif.
- **récepteur_positif.png** : icône de récepteur positif.
- **serveur.py** : serveur HTTP local (CGI) pour exécuter les scripts dans `cgi-bin`.
- **spirale.png** : visuel “spirale”.

### 10.2 Dossier `cgi-bin/` (scripts et données)

- **cgi-bin/__pycache__/** : cache Python (fichiers compilés).
- **cgi-bin/calculs_classements.py** : script CGI de calculs de classements.
- **cgi-bin/climat.py** : script CGI lié aux données/affichages climat.
- **cgi-bin/contacter.py** : script CGI pour page/contact.
- **cgi-bin/create_stat_object.py** : script CGI pour créer des statistiques d’objets.
- **cgi-bin/evenement.py** : script CGI pour gestion d’événements.
- **cgi-bin/event.py** : script CGI lié aux événements (variante ou endpoint spécifique).
- **cgi-bin/events.db** : base de données d’événements.
- **cgi-bin/filtre_simple.py** : script CGI pour filtre simple.
- **cgi-bin/index.py** : script CGI d’index/accueil.
- **cgi-bin/liaison.py** : script CGI de liaison (navigation/connexion entre pages).
- **cgi-bin/liste_objets.py** : script CGI listant les objets.
- **cgi-bin/menu_simulation.py** : script CGI pour le menu de simulation.
- **cgi-bin/menu_statistique.py** : script CGI pour le menu statistique.
- **cgi-bin/no_resultat.py** : script CGI pour l’écran “aucun résultat”.
- **cgi-bin/objet.py** : script CGI pour la page/fiche objet.
- **cgi-bin/objets.db** : base de données des objets.
- **cgi-bin/objets.sqbpro** : fichier de projet/base SQLite (format .sqbpro).
- **cgi-bin/owid-co2-data.csv** : jeu de données CSV (CO2, source OWID).
- **cgi-bin/personnalisation_objet.py** : script CGI de personnalisation d’objet.
- **cgi-bin/recherche.py** : script CGI pour la recherche.
- **cgi-bin/recherche_populaire.py** : script CGI pour la recherche populaire.
- **cgi-bin/sim.py** : script CGI de simulation.
- **cgi-bin/sim_calc.py** : script CGI pour calculs de simulation.
- **cgi-bin/stat_object_engine.py** : moteur de stats d’objets (CGI).
- **cgi-bin/stats_utils.py** : utilitaires de statistiques.
- **cgi-bin/univers_dashboard.py** : script CGI du tableau de bord “univers”.
- **cgi-bin/vrai_index.py** : script CGI de page d’index (version principale).
- **cgi-bin/universes/** : dossier de données d’univers.

### 10.3 Dossier `cgi-bin/universes/`

- **cgi-bin/universes/univers_names.txt** : liste des noms d’univers.
- **cgi-bin/universes/universe_1767907782.db** : base de données d’un univers.
