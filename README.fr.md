# ansible-ezproxy

[![Licence : EUPL-1.2](https://img.shields.io/badge/Licence-EUPL--1.2-blue.svg)](LICENSE)

Rôle Ansible pour installer, mettre à jour et configurer **EZproxy (self-hosted)** sur un serveur Linux.

[EZproxy](https://help.oclc.org/Library_Management/EZproxy) est un serveur proxy développé par OCLC permettant aux bibliothèques de fournir un accès distant à leurs ressources électroniques.

> **[English version](README.md)**

## Fonctionnalités

- Installation et mise à jour automatique du binaire EZproxy (avec vérification SHA256)
- Configuration de la WSKey (Web Services Key)
- Création du service systemd
- Déploiement de la configuration (`config.txt`, `user.txt`)
- Gestion externe des stanzas (fichiers de configuration des bases de données fournis par l'utilisateur)
- Authentification locale, CAS ou Shibboleth (SAML 2.0)

## Prérequis

- Ansible >= 2.10
- Serveur cible sous Linux avec systemd. Le rôle cible EL 7 à 10, Ubuntu 20.04/22.04/24.04 et Debian 11/12.
- Pour RHEL 10 et AlmaLinux 10, utilisez une version maintenue d’ansible-core compatible avec Python 3.12 sur les nœuds gérés (par exemple 2.21) et le Python système de la cible. La cible doit accéder à ses dépôts pour installer `acl` et `python3-libselinux`, ainsi qu’aux URL de téléchargement d’EZproxy. Utilisez un binaire OCLC EZproxy compatible avec le système et l’architecture de la cible.
- Accès root (`become: true`)
- Une WSKey OCLC valide ([obtenir une WSKey](https://help.oclc.org/Library_Management/EZproxy/Install_and_update_EZproxy))

## Installation

Le rôle gère les nouvelles installations et leurs mises à jour via l’unité systemd native `/etc/systemd/system/ezproxy.service`. En cas de défaillance, systemd attend trois secondes avant de relancer EZproxy. La migration depuis SysV n’est pas prise en charge.

```bash
ansible-galaxy install gmanaud.ezproxy
```

Ou ajouter à votre `requirements.yml` :

```yaml
roles:
  - name: gmanaud.ezproxy
```

Puis exécuter :

```bash
ansible-galaxy install -r requirements.yml
```

## Structure du rôle

```
ansible-ezproxy/
├── defaults/main.yml         # Variables par défaut
├── handlers/main.yml         # Handler (restart EZproxy)
├── meta/main.yml             # Métadonnées Galaxy
├── tasks/
│   ├── main.yml              # Orchestration des tâches
│   ├── preflight.yml         # Vérifications préalables
│   ├── setup_prepare.yml     # Préparation (utilisateur, répertoires, SHA256)
│   ├── setup_binary.yml      # Installation/mise à jour du binaire
│   ├── setup_wskey.yml       # Configuration de la WSKey
│   ├── setup_service.yml     # Création du service systemd
│   ├── configure_ssl.yml     # Déploiement facultatif du certificat HTTPS
│   └── configure.yml         # Déploiement config et stanzas
├── templates/
│   ├── ezproxy.service.j2    # Unité systemd native
│   ├── config.txt.j2         # Template config.txt
│   └── user.txt.j2           # Template user.txt
├── examples/
│   ├── playbook.yml          # Playbook d'exemple
│   └── inventory/            # Inventaire d'exemple
├── tests/
│   ├── inventory             # Inventaire de test
│   └── test.yml              # Playbook de test
├── LICENSE                   # EUPL-1.2
└── README.md
```

## Variables du rôle

Toutes les variables sont définies dans `defaults/main.yml` avec leurs valeurs par défaut. Surchargez-les dans vos `group_vars` ou `host_vars`.

Un inventaire d'exemple complet est disponible dans `examples/inventory/`.

### Réseau / identité

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_url` | URL publique de l'instance (directive `Name`) | `ezproxy.example.com` |
| `ezproxy_ip` | Adresse IP d'écoute (directive `Interface`) | `127.0.0.1` |
| `ezproxy_port_http` | Port HTTP (directive `LoginPort`) | `80` |
| `ezproxy_port_https` | Port HTTPS (directive `LoginPortSSL`) | `443` |

### Certificat HTTPS

Par défaut, le rôle laisse intact le répertoire `ssl/` d’EZproxy. Pour gérer HTTPS, choisissez une des configurations d’inventaire suivantes. Les deux nécessitent un certificat serveur PEM et la clé privée correspondante sans phrase secrète PEM.

#### Utiliser des fichiers déjà présents sur le serveur EZproxy

Indiquez les trois chemins absolus sur chaque serveur géré. Le rôle vérifie les fichiers sur ce serveur puis les copie dans le répertoire des certificats d’EZproxy. La clé privée reste sur le serveur. Ansible doit pouvoir lire les fichiers, y compris les cibles des liens symboliques.

```yaml
ezproxy_ssl_remote_src: true
ezproxy_ssl_cert_src: /etc/letsencrypt/live/proxy.uni.edu/cert.pem
ezproxy_ssl_key_src: /etc/letsencrypt/live/proxy.uni.edu/privkey.pem
ezproxy_ssl_chain_src: /etc/letsencrypt/live/proxy.uni.edu/chain.pem
ezproxy_ssl_certificate_number: 2
```

#### Envoyer les fichiers depuis le contrôleur Ansible

Avec `ezproxy_ssl_remote_src: false` (valeur par défaut), les chemins désignent des fichiers du contrôleur. Protégez la clé privée avec Ansible Vault (`ansible-vault encrypt ssl/privkey.pem`). La chaîne de certificats intermédiaires est facultative pour l’envoi. Si vous l’omettez, le rôle supprime le fichier `.ca` du numéro choisi.

```yaml
ezproxy_ssl_remote_src: false
ezproxy_ssl_cert_src: "{{ playbook_dir }}/ssl/cert.pem"
ezproxy_ssl_key_src: "{{ playbook_dir }}/ssl/privkey.pem"
ezproxy_ssl_chain_src: "{{ playbook_dir }}/ssl/chain.pem"
ezproxy_ssl_certificate_number: 2
```

#### Activation et renouvellement

Au premier déploiement, choisissez un numéro de certificat libre (par défaut `1`). Le rôle remplace les fichiers du numéro choisi dans `{{ ezproxy_install_dir }}/ssl/` (`00000002.crt`, `.key` et `.ca` dans ces exemples), applique le mode `0600` et inscrit le numéro dans `ssl/active`. Pour le proxy par nom d’hôte, couvrez le nom public et ses sous-domaines, par exemple `proxy.uni.edu` et `*.proxy.uni.edu`.

Relancez le rôle après chaque renouvellement, y compris les renouvellements automatiques sur le serveur. EZproxy utilise des copies des fichiers. En cas de changement, le rôle redémarre EZproxy. Pour arrêter la gestion des certificats sans les supprimer ni les désactiver, définissez `ezproxy_ssl_remote_src: false` et videz les trois chemins.

### Répartition de charge avec F5 BIG-IP

Activez `ezproxy_f5_enabled`, utilisez le nom DNS public du serveur virtuel pour `ezproxy_url` et l’adresse locale du membre du pool pour `ezproxy_ip`. Pour un relais TCP qui conserve l’adresse du client, laissez `ezproxy_f5_proxy_addresses` vide. Pour un pont TLS, indiquez les adresses self ou SNAT individuelles de BIG-IP vues par EZproxy, configurez BIG-IP pour remplacer `X-Forwarded-For` par l’adresse réelle du client et limitez l’accès au serveur EZproxy à BIG-IP.

Configurez la persistance des sessions sur BIG-IP, par exemple selon l’adresse source. Les cookies de connexion EZproxy habituels restent utilisés. Le routage BIG-IP ne requiert pas `ExtraLoginCookie`.

### Répertoires et fichiers

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_install_dir` | Répertoire d'installation | `/opt/ezproxy` |
| `ezproxy_log_dir` | Répertoire des logs | `/var/log/ezproxy` |
| `ezproxy_pid_file` | Emplacement du fichier PID | `/var/run/ezproxy.pid` |
| `ezproxy_user` | Utilisateur système | `ezproxy` |

### Binaire

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_bin_url` | URL de téléchargement du binaire | URL OCLC |
| `ezproxy_sha_url` | URL du fichier de checksum SHA256 | URL OCLC |
| `ezproxy_sha256` | Checksum SHA256 attendu (vide = récupération automatique) | `""` |

### Authentification

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_wskey` | WSKey OCLC (à chiffrer avec Ansible Vault) | `""` |
| `ezproxy_wskey_update` | Forcer la mise à jour de la WSKey | `false` |
| `ezproxy_admin_users` | Liste des administrateurs locaux | `[]` |
| `ezproxy_cas_enabled` | Activer l'authentification CAS | `false` |
| `ezproxy_cas_login_url` | URL de login CAS | `https://cas.example.com/cas/login` |
| `ezproxy_cas_service_validate_url` | URL de validation CAS | `https://cas.example.com/cas/serviceValidate` |

### Options EZproxy

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_options` | Liste des directives `Option` | `[ProxyByHostname, SafariCookiePatch, ...]` |
| `ezproxy_max_lifetime` | Durée de vie max des sessions (minutes) | `120` |
| `ezproxy_max_sessions` | Nombre max de sessions simultanées | `500` |
| `ezproxy_max_virtual_hosts` | Nombre max de virtual hosts | `2800` |

### Audit et sécurité

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_audit` | Niveau d'audit | `Most` |
| `ezproxy_audit_purge` | Purge de l'audit (jours) | `7` |
| `ezproxy_intruder_ip_attempts` | Détection d'intrusion par IP | `-interval=5 -expires=15 20` |
| `ezproxy_intruder_user_attempts` | Détection d'intrusion par utilisateur | `-interval=5 -expires=15 10` |
| `ezproxy_usage_limit` | Limites d'utilisation | `-enforce -interval=15 -expires=120 -MB=300 Global` |

### Logs

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_log_format` | Format des logs | `%h %l %u %t "%r" %s %b` |
| `ezproxy_log_filters` | Liste des filtres de logs | `[*.gif*, *.jpg*, *.png*, *.ico*, *robots.txt*]` |

### Stanzas

| Variable | Description | Défaut |
|----------|-------------|--------|
| `ezproxy_stanzas_dir` | Chemin vers les fichiers stanza sur le noeud de contrôle Ansible | `""` |
| `ezproxy_includefiles` | Liste des noms de fichiers stanza à inclure dans `config.txt` | `[]` |

> **Note :** Ce rôle ne fournit aucun fichier stanza. Vous devez fournir vos propres fichiers stanza et configurer `ezproxy_stanzas_dir` vers le répertoire les contenant. Les stanzas pour la plupart des fournisseurs sont disponibles sur la [base de stanzas OCLC](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas).

### Shibboleth (SAML 2.0)

Pour activer Shibboleth, définissez `ezproxy_shibboleth_enabled: true`, `ezproxy_shibboleth_idp_url` (l’identifiant exact de l’émetteur), `ezproxy_shibboleth_metadata_url` (l’URL HTTPS des métadonnées) et `ezproxy_shibboleth_sp_entity_id` (l’identifiant d’EZproxy). Enregistrez les métadonnées du SP auprès de l’IdP et configurez l’IdP pour signer les assertions SAML.

Par défaut, EZproxy utilise `eduPersonPrincipalName`, puis `uid`, comme identifiant de connexion dans les journaux. Pour ajouter des attributs ou changer leur priorité, définissez `ezproxy_shibboleth_login_attributes` avec leurs valeurs SAML `Name` dans l’ordre souhaité. L’IdP doit transmettre ces attributs à EZproxy. Consultez l’inventaire d’exemple pour les OID.

#### Journalisation d’un attribut SAML à des fins statistiques

Activez cette option pour journaliser les unités organisationnelles transmises par l’IdP. Pour choisir un autre attribut, indiquez son `Name` SAML dans `ezproxy_shibboleth_log_groups_attribute`.

```yaml
ezproxy_shibboleth_log_groups: true
ezproxy_shibboleth_log_groups_attribute: "urn:mace:dir:attribute-def:ou"
ezproxy_shibboleth_log_groups_max_values: 5
```

À la connexion, EZproxy compte les valeurs de l’attribut et stocke les cinq premières dans `session:shibgroups` dans l’ordre reçu. Si l’attribut est absent, le champ reste vide. Une valeur unique apparaît telle quelle. Plusieurs valeurs sont séparées par `|`, par exemple `"Faculté des sciences|Bibliothèque universitaire"`.

Pour modifier la limite, donnez à `ezproxy_shibboleth_log_groups_max_values` une valeur entière strictement positive. Le rôle génère une condition par valeur et ignore les valeurs au-delà de cette limite.

Le rôle ajoute `"%{session:shibgroups}e"` à `LogFormat` et à `LogSPU` si le champ est absent de `ezproxy_log_format`. Cet attribut facultatif ne modifie aucun droit d’accès. Les sessions Shibboleth restent membres de `Default` et le rôle conserve les règles de groupe des bases de données.

**Mise à jour** — Supprimez `ezproxy_shibboleth_log_group_map` de votre inventaire. Les journaux peuvent désormais contenir des valeurs qui ne figuraient pas dans cette correspondance. Si vous avez ajouté `%{ezproxy-groups}i` à un format personnalisé pour ces statistiques, remplacez-le par `%{session:shibgroups}e`.

## Utilisation

### 1. Installer le rôle

```bash
ansible-galaxy install gmanaud.ezproxy
```

### 2. Préparer l'inventaire

Copiez l'inventaire d'exemple et adaptez-le :

```bash
cp -r examples/inventory/ inventories/production/
```

Éditez `inventories/production/hosts.yml` et `inventories/production/group_vars/ezproxy/main.yml` avec vos valeurs.

### 3. Préparer les stanzas

Créez un répertoire pour vos fichiers stanza et téléchargez ceux dont vous avez besoin depuis la [base de stanzas OCLC](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas) :

```bash
mkdir stanzas/
# Téléchargez/créez vos fichiers stanza dans ce répertoire
```

Puis configurez les variables dans votre inventaire :

```yaml
ezproxy_stanzas_dir: "{{ playbook_dir }}/stanzas"
ezproxy_includefiles:
  - "jstor.txt"
  - "springerlink.txt"
  - "sciencedirect.txt"
```

### 4. Chiffrer les données sensibles

Utilisez Ansible Vault pour protéger la WSKey et les mots de passe :

```bash
# Chiffrer la WSKey
ansible-vault encrypt_string --prompt --name ezproxy_wskey

# Chiffrer un mot de passe admin
ansible-vault encrypt_string --prompt --name vault_ezproxy_admin_password
```

### 5. Créer un playbook

```yaml
---
- name: EZproxy
  hosts: ezproxy
  become: true
  roles:
    - gmanaud.ezproxy
```

### 6. Lancer le playbook

```bash
ansible-playbook -i inventories/production/hosts.yml playbook.yml --ask-vault-pass
```

## Mettre à jour EZproxy

Le rôle compare le SHA256 du binaire installé avec celui de la version disponible :

- Si `ezproxy_sha256` est renseigné, cette valeur est utilisée comme référence.
- Sinon, le checksum est récupéré automatiquement depuis `ezproxy_sha_url`.
- Si le checksum diffère, le rôle télécharge et vérifie le nouveau binaire avant d’arrêter EZproxy. Il remplace ensuite le binaire et rétablit le service.

Il suffit de relancer le playbook pour déclencher la mise à jour.

## Licence

[EUPL-1.2](LICENSE)

## Auteur

[gmanaud](https://galaxy.ansible.com/ui/standalone/roles/gmanaud/ezproxy/)

## Documentation

- [Documentation officielle EZproxy (OCLC)](https://help.oclc.org/Library_Management/EZproxy)
- [Stanzas par fournisseur](https://help.oclc.org/Library_Management/EZproxy/Database_stanzas)
- [Installation et mise à jour](https://help.oclc.org/Library_Management/EZproxy/Install_and_update_EZproxy)
- [Directives config.txt](https://help.oclc.org/Library_Management/EZproxy/Configure_resources)
