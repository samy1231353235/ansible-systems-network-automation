# Rôle serveur_web

## Description

J'ai créé ce rôle Ansible pour installer et configurer nginx afin d'héberger plusieurs sites web sur les machines du groupe `web`.

## Variables par défaut

| Variable | Valeur par défaut | Description |
|---|---|---|
| `port_ecoute` | `8008` | Port TCP utilisé par le site |
| `nom_serveur` | `{{ inventory_hostname }}` | Nom du serveur affiché |
| `racine_documents` | `/var/www/site1` | Répertoire des fichiers du site |
| `delai_keepalive` | `65` | Délai keepalive nginx en secondes |
| `nom_site` | `site1` | Nom du site et du fichier de configuration |

## Fonctionnement

Dans ce rôle, j'ai utilisé les tâches suivantes :
1. Installer nginx avec le module `package`.
2. Démarrer nginx et activer son démarrage automatique.
3. Ouvrir le port TCP avec firewalld sur les systèmes RedHat. Sur AlmaLinux, firewalld doit déjà être installé et actif : mon rôle ouvre le port, mais ne l'installe pas.
4. Créer le répertoire des documents.
5. Générer la page d'accueil avec `index.html.j2`.
6. Générer la configuration nginx avec `site.conf.j2`.

J'ai configuré le gestionnaire `redémarrer nginx` pour qu'il soit déclenché uniquement lorsque la configuration du site change.

## Utilisation

J'appelle le rôle deux fois dans `site.yml` :

- Site 1 : port 8008, répertoire `/var/www/site1`.
- Site 2 : port 8009, répertoire `/var/www/site2`.

## Exécution

Depuis la racine du projet, je lance :

"ansible-playbook site.yml"
