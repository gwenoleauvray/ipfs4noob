# ipfs4noob

Démarrer avec **IPFS** (système de fichiers distribué) sur Linux, sans prise de tête.
Getting started with IPFS on Linux, the easy way.

## Installer
```bash
./install_ipfs             # installe la dernière version de Kubo, vérifie le hash SHA-512, initialise ~/.ipfs
./install_ipfs --service   # + démarrage automatique (service systemd utilisateur)
KUBO_VERSION=v0.43.2 ./install_ipfs   # forcer une version précise
```
Lancez-le en utilisateur normal : il demande `sudo` lui-même pour l'installation (et `--service` refuse de tourner en root).

## Premiers pas
```bash
ipfs daemon &                        # démarre le nœud (inutile si le service est actif)
echo "bonjour" > test.txt
ipfs add test.txt                    # → renvoie un CID (l'identifiant du contenu)
ipfs cat <CID>                       # relit le contenu
ipfs pin ls                          # contenus que votre nœud conserve
ipfs id                              # identité et adresses de votre nœud
```
Interface web : <http://127.0.0.1:5001/webui>

## À savoir
- **Un contenu ajouté est public** : toute personne connaissant le CID peut le récupérer tant qu'un nœud le conserve. Ne publiez pas de données privées.
- Votre nœud annonce son adresse IP aux autres pairs (port 4001) ; sur une connexion personnelle, c'est visible.
- Un contenu non « épinglé » (`ipfs pin add <CID>`) peut être supprimé par le ramasse-miettes.
- Machine peu puissante qui peine : `ipfs config profile apply lowpower`, puis redémarrer le nœud (profil hérité, rarement utile avec un Kubo récent).

Pas de garantie — relisez `install_ipfs` avant de l'exécuter.
