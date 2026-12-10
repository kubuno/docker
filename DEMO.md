# Déployer une démo Kubuno isolée (Docker rootless + nginx)

Objectif : héberger une démo publique en **n'exposant pas l'hôte**. Stratégie de
défense en profondeur :

- **VPS dédié** à la démo (rien d'autre dessus).
- **Docker rootless** : le `root` du conteneur = un utilisateur **non-privilégié**
  de l'hôte → une évasion ne donne pas root sur la machine.
- **Durcissement conteneur** (`docker-compose.demo.yml`) : `cap_drop: ALL`,
  `no-new-privileges`, rootfs en lecture seule + `tmpfs`, limites mém/CPU/PIDs.
- **Réseau** : app bindée en **loopback** (jamais sur l'IP publique), Postgres
  interne ; seul **nginx** (sur l'hôte) y accède et termine le TLS.
- **Hygiène démo** : petits quotas, limite de débit, reset périodique optionnel.

---

## Installation automatisée (recommandé)

Sur un VPS **dédié**, en root, une seule commande met tout en place :

```bash
curl -fsSL https://raw.githubusercontent.com/kubuno/docker/main/install-demo.sh | sudo bash
# options : --port 8090 --cap-mb 1024 --quota-mb 100 --ttl-hours 24 --tag latest
```

`install-demo.sh` applique automatiquement les garanties :

| Contrainte | Mécanisme |
|---|---|
| **≤ 1 Go disque (total)** | volumes posés sur un **loopback ext4** de `--cap-mb` Mo (plafond physique) |
| **≤ 100 Mo / compte** | défaut `quota_bytes` fixé en base à `--quota-mb` Mo (appliqué au boot) |
| **comptes supprimés après 24 h** | cron horaire `demo-cleanup.sh` → suppression via l'API admin (nettoyage des fichiers) |
| isolation hôte | Docker **rootless** + `cap_drop`/`read-only`/limites + bind **loopback** |
| à jour | **auto-update** quotidien (cron) ; relancer le script met aussi à jour |

Il reste juste à **brancher ton nginx** devant `http://127.0.0.1:<port>` (§4).

> Les sections ci-dessous décrivent les mêmes étapes **manuellement** (pour
> comprendre/ajuster).

---

## Mode démo : aucune connexion externe réelle

`docker-compose.demo.yml` positionne `KV__SERVER__DEMO_MODE=true`. Ce seul
interrupteur (`server.demo_mode` du core) fait que :

- **le core refuse côté serveur** (HTTP 403, code `DEMO_DISABLED`, message
  « Disabled in the demo ») toute configuration d'une connexion vers un tiers :
  fournisseurs OAuth, annuaires LDAP, relais de courrier sortant (SMTP), certificats /
  ACME, bascule ou connexion de bases externes, migration de données depuis un autre
  serveur, catalogue et installation de modules (marketplace), clé de support,
  sauvegarde / restauration, vérification DNS des domaines, montages de stockage
  distants (`/internal/storage/mounts`, `/internal/storage/smb-shares`) et connexion
  à un compte lié. Les écrans correspondants de la console admin sont remplacés par
  une explication ;
- **un bandeau « Demo »** s'affiche dans l'interface (données fictives, comptes
  supprimés après 24 h) et `GET /api/v1/config` expose `demo: true` ;
- **chaque module reçoit `KUBUNO_DEMO_MODE=1`** dans son environnement (variable posée
  par le superviseur du core, uniquement quand le mode est actif). Un module doit la
  lire au démarrage et désactiver ses propres connecteurs ; `1`, `true`, `yes` et `on`
  sont acceptés.

Le module **mail** applique la règle : aucun compte réel (IMAP/SMTP/OAuth), pas de
serveurs SMTP/IMAP/POP3 ni de file d'envoi, pas de transfert ni de réponse
automatique ; chaque utilisateur reçoit à sa première visite une boîte **fictive**
pré-remplie (adresses `example.com` / `example.org` / `demo.example.org`) et un
message envoyé n'est livré qu'à l'intérieur de la démo (dossier « Envoyés » et boîte
des autres utilisateurs de la démo). L'inventaire des fonctions des **autres** modules
qui contactent l'extérieur est dans [`DEMO-EXTERNAL-INVENTORY.md`](DEMO-EXTERNAL-INVENTORY.md) :
tant qu'un module n'a pas son propre mode démo, **le pare-feu de sortie (§6) est la
seule protection** contre ses connecteurs (webhooks, import par URL, clone git, etc.).

## 1. Préparer l'hôte (en root, une fois)

```bash
# Paquets requis pour le rootless
apt-get update && apt-get install -y uidmap dbus-user-session slirp4netns fuse-overlayfs

# Utilisateur dédié, non-privilégié, sans sudo
adduser --disabled-password --gecos "" kubuno-demo
# Autorise ses services systemd à tourner hors session (au boot)
loginctl enable-linger kubuno-demo
```

## 2. Installer Docker rootless (en tant que `kubuno-demo`)

```bash
sudo -iu kubuno-demo
# (désormais dans le shell de kubuno-demo)
curl -fsSL https://get.docker.com/rootless | sh

# Ajoute à ~/.bashrc puis recharge :
export PATH=$HOME/bin:$PATH
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock

systemctl --user enable --now docker
docker version    # doit répondre, sans sudo
```

> Limites mém/CPU/PIDs : nécessitent cgroup v2 délégué (standard sur les distros
> systemd récentes). Si `docker info` signale « No cpu/memory limit support »,
> active la délégation cgroup pour l'utilisateur (doc Docker rootless).

## 3. Déployer la démo (toujours en `kubuno-demo`)

```bash
cd ~
curl -fsSL https://github.com/kubuno/docker/archive/refs/heads/main.tar.gz \
  | tar xz && mv docker-main kubuno && cd kubuno

# Secrets + config
cat > .env <<EOF
POSTGRES_USER=kubuno
POSTGRES_PASSWORD=$(openssl rand -hex 16)
POSTGRES_DB=kubuno
KUBUNO_JWT_SECRET=$(openssl rand -base64 48)
KUBUNO_INTERNAL_SECRET=$(openssl rand -hex 32)
KUBUNO_TAG=latest
KUBUNO_PORT=8090
EOF

# Lancement durci (base + image publiée + durcissement)
docker compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.demo.yml pull
docker compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.demo.yml up -d
```

L'app écoute alors sur **`127.0.0.1:8090`** (loopback) - invisible depuis l'extérieur.

## 4. Reverse-proxy nginx (sur l'hôte, en root) + TLS

```nginx
server {
    listen 443 ssl http2;
    server_name demo.kubuno.com;

    ssl_certificate     /etc/letsencrypt/live/demo.kubuno.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/demo.kubuno.com/privkey.pem;

    client_max_body_size 100m;            # uploads démo

    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;   # → cookies Secure côté core
        # WebSocket (/ws) :
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        "upgrade";
    }
}
```

Firewall : n'ouvre que **80/443**. Le port `8090` reste sur la loopback, donc
inaccessible de l'extérieur même sans règle dédiée.

## 5. Hygiène de démo (recommandé)

- **Quotas** : dans la console admin, baisse le quota par défaut (ex. 200 Mo) et la
  taille max d'upload.
- **Admin** : le mot de passe de `admin` n'est **jamais public**. `install-demo.sh` le tire au
  hasard (`KUBUNO_ADMIN_PASSWORD` dans `.env`, mode 600) et en garde une copie dans
  `~/kubuno/.admin-password` (mode 600) que seul le cron `demo-cleanup.sh` lit
  (`KUBUNO_ADMIN_PASSWORD_FILE`). Pour te connecter : `sudo cat /home/kubuno-demo/kubuno/.admin-password`.
  À la main, génère-le (`openssl rand -hex 16`) dans `.env` ; ne publie jamais un identifiant admin.
  Une ancienne installation avec le mot de passe public `kubuno` doit le changer dans la console admin.
- **Reset périodique** (repartir propre chaque nuit) - cron de `kubuno-demo` :
  ```bash
  # crontab -e (utilisateur kubuno-demo)
  0 4 * * *  cd ~/kubuno && docker compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.demo.yml down -v && docker compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.demo.yml up -d
  ```
  (`down -v` efface les volumes → base + fichiers remis à zéro, admin re-seedé.)

## 6. Pare-feu de sortie de l'utilisateur de démo (indispensable)

Le mode démo (ci-dessus) protège le core et le module mail ; il ne peut pas empêcher un
module qui ouvre une URL fournie par un visiteur (webhook, import par URL, clone git,
flux radio...) de le faire. On ferme donc **aussi** la porte au niveau du réseau :
tout le trafic sortant de Docker rootless (conteneurs compris, via `slirp4netns`)
porte l'UID de `kubuno-demo`, on le filtre avec `-m owner --uid-owner`.

Politique appliquée, dans cet ordre :

1. autoriser la boucle locale utile : DNS (`127.0.0.53` / `127.0.0.1` port 53) et
   `127.0.0.1:<port de l'app>` (utilisé par le cron de purge) ;
2. **rejeter tout autre trafic sur `lo`** (ports des modules, base de données...) ;
3. **rejeter les plages privées / VPN / lien-local** (`10.0.0.0/8`, `172.16.0.0/12`,
   `192.168.0.0/16`, `100.64.0.0/10`, `169.254.0.0/16`...) **et les adresses de l'hôte
   lui-même** (un visiteur ne doit joindre ni le LAN, ni les services de l'hôte via son IP
   publique) ;
4. n'autoriser que **TCP 80/443** vers le reste ; rejeter tout le reste (UDP, SMTP 25/587,
   IMAP 993, SSH...).

`install-demo.sh --egress-firewall` écrit ce bloc (`# BEGIN/END kubuno-demo-egress`) dans
`/etc/ufw/before.rules` et `/etc/ufw/before6.rules` puis recharge ufw ; `--uninstall`
le retire. Il est idempotent (relancer le script le régénère, par exemple si l'IP de
l'hôte change). Équivalent manuel, en tête de la table `filter` de `before.rules`
(`<uid>` = `id -u kubuno-demo`, `<port>` = port de l'app) :

```
-I ufw-before-output 1 -m owner --uid-owner <uid> -o lo -p udp -d 127.0.0.53 --dport 53 -j ACCEPT
-I ufw-before-output 2 -m owner --uid-owner <uid> -o lo -p tcp -d 127.0.0.53 --dport 53 -j ACCEPT
-I ufw-before-output 3 -m owner --uid-owner <uid> -o lo -p tcp -d 127.0.0.1 --dport <port> -j ACCEPT
-I ufw-before-output 4 -m owner --uid-owner <uid> -o lo -j REJECT
-I ufw-before-output 5 -m owner --uid-owner <uid> -d 192.168.0.0/16 -j REJECT   # idem 10/8, 172.16/12, 100.64/10, 169.254/16, IP de l'hôte
-I ufw-before-output 6 -m owner --uid-owner <uid> -p tcp -m multiport --dports 80,443 -j ACCEPT
-I ufw-before-output 7 -m owner --uid-owner <uid> -j REJECT
```

Points d'attention : le DNS doit passer par un résolveur local (`systemd-resolved` sur
`127.0.0.53`) ; avec un résolveur sur le LAN, la règle 3 le coupera - ajoute alors
une exception ciblée avant elle. Les mises à jour d'images (ghcr.io) et le téléchargement
du dépôt passent en 443. Vérifie depuis `kubuno-demo` :
`curl -m5 http://192.168.0.1` doit échouer, `curl -m5 https://example.com` doit réussir.

> Le bloc n'a pas été validé sur un hôte réel par l'auteur du changement : teste-le sur
> le VPS (et garde une session root ouverte) avant d'ouvrir la démo au public.

---

## Notes

- `read_only: true` est la mesure la plus stricte ; si un module a besoin d'écrire
  hors des volumes (ex. transcodage `media`), retire **uniquement** `read_only`
  pour `kubuno` - le reste du durcissement reste valable.
- Le core lance ses modules en sous-processus : compatible avec `cap_drop: ALL` +
  `no-new-privileges` (aucune capability nécessaire pour `fork`/`exec`).
- Mises à jour : modifie `KUBUNO_TAG` dans `.env` puis relance `pull` + `up -d`.
