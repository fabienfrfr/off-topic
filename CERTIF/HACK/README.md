# Sandbox bwrap pour opencode

Isoler opencode dans un namespace bubblewrap : les dossiers de opencode et le
répertoire courant sont en lecture/écriture, le système est en lecture seule,
tout le reste est invisible.

## Installation

```bash
sudo bash install-opencode-bwrap-sandbox.sh   # sudo requis pour apt + /usr/local/bin
```

Le script :

1. installe `bubblewrap` via apt s'il n'est pas présent ;
2. **installe/met à jour opencode lui-même à chaque lancement** — installer
   officiel via `curl -fsSL https://opencode.ai/v2/install | bash`, repli
   automatique sur `npm install -g @opencode/cli` si curl n'est pas disponible ;
3. remplace `/usr/local/bin/opencode-real` par le binaire fraîchement installé ;
4. écrit le wrapper statique dans `/usr/local/bin/opencode`.

Aucune commande manuelle (npm/curl) n'est nécessaire avant ou après : une seule
exécution suffit. À noter que l'installateur ré-installe ~170 Mo à chaque run —
ne pas lancer pour un simple re-binding.

## Mettre opencode à jour

Ré-exécute simplement ce script : il re-téléverse la dernière version d'opencode,
rafraîchit `/usr/local/bin/opencode-real` et ré-écrit le wrapper. OpenCode se met
normalement à jour tout seul (`opencode upgrade` ou npm) — mais le wrapper figeant
le binaire dans `/usr/local/bin`, re-run ce script est la façon fiable de suivre.

## Ce qui est bound

| Mode | Chemins |
|------|---------|
| lecture/écriture | `~/.config/opencode`, `~/.local/share/opencode`, `~/.local/state/opencode`, `~/.cache/opencode`, `$PWD` |
| lecture seule | `/usr`, `/etc`, `/bin`, `/lib*`, `/sbin`, et le dossier du vrai binaire s'il est en dehors (`/usr`, `/etc`) |
| réseau | partagé (`--share-net`) + `/run/systemd/resolve`, `/run/resolvconf` (resolv.conf) |

## Vérification

```bash
cd ~/my-project && opencode --version
```

Pour déboguer l'inspecte bwrap : voir les logs d'erreur de bubblewrap dans le
terminal, ou lire directement le wrapper généré :

```bash
cat /usr/local/bin/opencode
```

## Dépannage

- **« No permissions to create a new namespace »** : les user namespaces non
  privilégiés sont restreints par AppArmor (Ubuntu 23.10+). Désactiver la
  restriction pour ce cas :

  ```bash
  sudo sysctl kernel.apparmor_restrict_unprivileged_userns=0
  # rendre persistant : echo "kernel.apparmor_restrict_unprivileged_userns=0" | sudo tee /etc/sysctl.d/99-userns.conf
  ```

- **DNS / appels HTTPS qui échouent** : vérifier que `/run` est bien bindé (le
  script le fait déjà via `--ro-bind-try`).