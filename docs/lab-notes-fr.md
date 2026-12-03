> **Secrets:** no real credential is published here. Router passwords live in Ansible Vault (`group_vars/routeurs/vault.yml`, not committed — see `vault.yml.example`) and the vault password file (`.vault_pass`) is excluded. Router backup hashes are redacted.

# TP2 – Automatisation avec Ansible et Cisco

## 1. Objectif

Dans ce projet, j'ai utilisé Ansible pour automatiser plusieurs tâches :

- Installer et configurer deux sites web avec nginx sur Debian et AlmaLinux.
- Créer les configurations Cisco à l'aide d'un modèle Jinja2.
- Sauvegarder et envoyer les configurations sur deux routeurs Cisco.
- Vérifier que les sites web fonctionnent et que les interfaces des routeurs sont actives.

## 2. Environnement

J'ai travaillé avec quatre machines :

| Machine   | Système / rôle                            | Adresse IP    |
|---        |---                                        |---            |
| vm1       | Debian – Ansible et serveur web           | 192.168.42.11 |
| vm2       | AlmaLinux – serveur web                   | 192.168.42.12 |
| r1        | Routeur Cisco IOS                         | 192.168.42.21 |
| r2        | Routeur Cisco IOS                         | 192.168.42.22 |

J'ai démarré les machines avant de lancer mes playbooks.

## 3. Avant de commencer

J'ai besoin des éléments suivants pour lancer le projet :

- Ansible installé sur vm1.
- Un accès SSH fonctionnel aux machines.
- Les collections `ansible.posix`, `ansible.netcommon` et `cisco.ios`.
- Les identifiants Cisco dans `group_vars/routeurs/vault.yml`.
- Le fichier `.vault_pass` à la racine du projet.

## 4. Les fichiers du projet

Voici les principaux fichiers que j'ai utilisés :

- `inventaire` : contient les groupes web, ntp et routeurs.
- `ansible.cfg` : contient mes paramètres Ansible.
- `site.yml` : installe et configure les deux sites web.
- `reseau.yml` : lance la sauvegarde et la configuration des routeurs dans le bon ordre.
- `sauvegarde.yml` : sauvegarde les configurations Cisco.
- `config.yml` : crée et envoie les configurations aux routeurs.
- `verifier.yml` : vérifie les sites web et les interfaces des routeurs.
- `facts.yml` : récupère des informations sur les routeurs.
- `host_vars/` : contient les paramètres de chaque routeur.
- `group_vars/routeurs/` : contient les paramètres de connexion et les identifiants chiffrés.
- `templates/routeur.j2` : modèle utilisé pour créer les configurations Cisco.
- `genere/` : contient les configurations Cisco créées par Ansible.
- `sauvegardes/` : contient les fichiers de sauvegarde des routeurs.
- `roles/serveur_web/` : contient le rôle nginx que j'ai créé pour les deux serveurs.

## 5. Lancer le projet

J'exécute les commandes depuis le dossier du projet sur vm1.

Pour installer et configurer les deux sites web, je lance :

"ansible-playbook site.yml"

## 6. Les variables

J'ai placé les valeurs par défaut des sites web dans `roles/serveur_web/defaults/main.yml`.

Pour les routeurs, j'ai mis leurs paramètres dans `host_vars/r1.yml` et `host_vars/r2.yml`.

J'ai aussi utilisé Ansible Vault pour protéger les identifiants Cisco dans `group_vars/routeurs/vault.yml`.

## 7. Restaurer une configuration

> Notes historiques : utiliser exclusivement une sauvegarde locale originale, jamais les fichiers anonymisés publiés ici.

### Routeurs Cisco

Historiquement, les sauvegardes étaient dans `sauvegardes/`. Le playbook révisé écrit dans `.local-lab/backups/`.

Les fichiers de sauvegarde commencent par deux lignes qui ne sont pas des commandes Cisco. Je les enlève avant de réutiliser les fichiers.

Pour préparer le fichier de restauration de r1, je lance :

Example only: prepare a restoration file from a secure original backup kept outside Git; never use the redacted historical examples.

Pour envoyer les commandes du fichier dans la configuration actuelle de r1, je lance :

"ansible r1 -m cisco.ios.ios_config -a src=/tmp/r1-restauration.cfg"

Cette commande ajoute les commandes du fichier à la configuration actuelle. Pour r2, je fais la même chose avec son fichier de sauvegarde et `/tmp/r2-restauration.cfg`.

Je peux aussi remplacer toute la configuration du routeur avec `configure replace`, depuis sa console :

"configure replace scp://ansible@192.168.42.11/tmp/r1-restauration.cfg"

Cette commande remplace la configuration actuelle au complet. Si les paramètres réseau ou les identifiants changent, je pourrais perdre la connexion au routeur.

Après la restauration, je sauvegarde la configuration avec :

"copy running-config startup-config"

### Sites web

Si je veux remettre les sites dans l'état prévu par mon projet, je relance :

"ansible-playbook site.yml"

Quand je relance le rôle, Ansible vérifie ce qui est déjà configuré et ne refait pas les tâches si rien n'a changé.

Si je veux retirer un site, je dois supprimer son fichier de configuration nginx et son dossier de fichiers, puis redémarrer nginx.

## 8. Sécurité

J'ai utilisé Ansible Vault pour chiffrer les identifiants des routeurs Cisco.

La procédure actuelle utilise --ask-vault-pass ; un éventuel fichier local de mot de passe doit rester hors Git. Je garde ce fichier protégé pour éviter que quelqu'un d'autre puisse accéder aux mots de passe.

Les sauvegardes Cisco publiées contiennent des secrets masqués. Elles ne sont pas directement restaurables.

## 9. Commandes Cisco et vérifications

Pour sauvegarder et configurer les deux routeurs, je lance :

"ansible-playbook reseau.yml"

Pour vérifier que les sites web et les interfaces des routeurs fonctionnent, je lance :

"ansible-playbook verifier.yml"

Pour tester les deux sites web directement depuis vm1, j'utilise :

"curl http://192.168.42.12:8008"
"curl http://192.168.42.12:8009"
