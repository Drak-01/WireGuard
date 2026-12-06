![Deux machines Linux reliées par un tunnel WireGuard, projet Hakilox](./assets/wireguard.png)

# Relier deux machines Linux avec WireGuard

Comment joindre un VPS depuis un ordinateur portable en utilisant toujours la même adresse privée, même quand le portable change de Wi-Fi ? Dans cet atelier, vous allez construire un tunnel chiffré entre les deux machines. À la fin, vous pourrez envoyer un paquet vers le VPS, vérifier son chemin et observer les octets échangés par WireGuard.

## 1. Comprendre le trajet

| | Machine A · VPS | Machine B · portable ou second serveur |
|---|---|---|
| Adresse à l’intérieur du VPN | 10.8.0.1 | 10.8.0.2 |
| Premier contact | Écoute sur le port UDP 51820 | Envoie le premier paquet à l’adresse joignable de A |
| Destination qui utilise le VPN | 10.8.0.2 | 10.8.0.1 |

Sur B, un paquet destiné à 10.8.0.1 entre dans une carte réseau virtuelle appelée **wg0**. WireGuard le chiffre pour A et le transporte dans un paquet UDP jusqu’à l’adresse réelle de A. A vérifie son origine, le déchiffre et le remet à son système. Le trafic Internet ordinaire conserve son chemin habituel.

Les deux machines sont des **pairs**. Chacune garde sa clé privée et connaît la clé publique de l’autre. Dans ce guide, elles utilisent aussi une PSK, une clé secrète **symétrique** qu’elles partagent et que WireGuard ajoute à l’établissement des clés de session.

## 2. Préparer les deux machines

Utilisez deux machines Debian ou Ubuntu avec systemd, un compte sudo et un accès administratif existant. Gardez votre session SSH ouverte pendant le test. Les commandes supposent une nouvelle interface wg0 et de nouvelles clés.

Sur chaque machine, lancez les commandes suivantes.

```bash
ip -br address
ip route
sudo apt update
sudo apt install wireguard iputils-ping
wg --version
```

Si le réseau 10.8.0.0/24 est déjà utilisé par votre LAN ou un autre VPN, choisissez deux adresses libres dans un autre réseau privé et adaptez les exemples.

Repérez l’adresse IP ou le nom DNS de A que B peut atteindre avant de monter le VPN. Si les machines sont sur le même LAN, l’adresse LAN de A convient. Pour un VPS, autorisez UDP entrant sur le port 51820 dans le pare-feu de l’hébergeur et celui de A. Si UFW est déjà actif, la commande sur A est `sudo ufw allow 51820/udp`. Si A est derrière un routeur et B à l’extérieur, redirigez ce port UDP vers A. Le tunnel relie uniquement les deux hôtes, donc aucune activation du routage IP n’est nécessaire.

## 3. Créer et échanger les clés

Sur **chaque machine**, exécutez ce bloc une fois. La dernière ligne affiche la clé publique à transmettre au pair via votre session SSH authentifiée.

```bash
sudo install -d -m 700 /etc/wireguard
sudo sh -ec '
  cd /etc/wireguard
  umask 077
  set -C
  wg genkey > privatekey
  wg pubkey < privatekey > publickey
'
sudo cat /etc/wireguard/publickey
```

Créez la PSK **sur A uniquement**.

```bash
sudo sh -ec 'umask 077; set -C; wg genpsk > /etc/wireguard/psk.key'
```

Si B est derrière un routeur, le plus simple est de récupérer la PSK **depuis B**. Ouvrez un terminal sur B et adaptez le compte et l’adresse SSH de A. Cette commande suppose que le compte sur A peut lire le secret avec sudo sans invite de mot de passe. Vérifiez l’identité SSH de A avant le transfert.

```bash
sudo -v
(
  set -e
  umask 077
  tmp=$(mktemp)
  trap 'rm -f "$tmp"' EXIT
  ssh utilisateur@ADRESSE_DE_A 'sudo -n cat /etc/wireguard/psk.key' > "$tmp"
  test "$(wc -c < "$tmp")" -eq 45
  sudo install -m 600 "$tmp" /etc/wireguard/psk.key
)
```

Si sudo demande un mot de passe sur A, utilisez une session SSH interactive authentifiée sur A. Affichez la PSK avec `sudo cat /etc/wireguard/psk.key` dans un terminal privé, puis collez-la dans le champ PresharedKey de B à l’étape suivante. Évitez les captures, les journaux partagés et les services de presse-papiers synchronisés.

## 4. Configurer wg0

Sur A, ouvrez le [modèle A](exemples/machine-a.conf.example). Sur B, ouvrez le [modèle B](exemples/machine-b.conf.example). Sur chaque hôte, créez le fichier local si aucune configuration wg0 n’existe déjà.

```bash
sudo sh -ec 'umask 077; set -C; : > /etc/wireguard/wg0.conf'
sudoedit /etc/wireguard/wg0.conf
```

Copiez le modèle correspondant dans l’éditeur. Remplacez chaque valeur en majuscules par sa valeur réelle. Si le fichier existe déjà, examinez sa configuration avant toute modification.

| Champ | Valeur à utiliser |
|---|---|
| Address | Adresse privée de cette machine sur wg0. Le suffixe /32 désigne une seule adresse IPv4. |
| PrivateKey | Contenu de privatekey sur cette machine. Lisez-le localement dans un terminal privé avec sudo cat. |
| PublicKey | Clé publique de l’autre machine, relevée à l’étape 3. |
| PresharedKey | Même valeur secrète sur A et B. |
| AllowedIPs | Adresse VPN du pair en /32. En sortie, elle sélectionne le pair pour cette destination. En entrée, elle limite les adresses sources acceptées de ce pair. |
| Endpoint | Sur B, adresse réelle de A suivie de :51820. A apprend l’adresse de B dès son premier paquet authentifié. |
| PersistentKeepalive | Sur B, 25 secondes maintiennent la correspondance du routeur lorsque B est derrière un NAT. Cette ligne est facultative si B peut recevoir directement les paquets. |

## 5. Démarrer et prouver que le tunnel fonctionne

Sur A puis sur B, lancez le service. L’option enable le réactive au prochain démarrage.

```bash
sudo chmod 600 /etc/wireguard/wg0.conf
sudo systemctl enable --now wg-quick@wg0
ip -br address show wg0
```

Sur **B**, réalisez les trois vérifications dans cet ordre.

```bash
ip route get 10.8.0.1
ping -c 3 10.8.0.1
sudo wg show wg0
```

Machine B vers Machine A
![ping test](./assets/03.png)


Machine  A vers Machine B
![ping test](./assets/04.png)

1. La route doit afficher **dev wg0** et la source **10.8.0.2**. Cela vérifie le choix de l’interface.
2. Les réponses au ping vérifient l’aller-retour IP si le pare-feu autorise ICMP sur wg0.
3. Après le ping, cherchez **latest handshake** et des octets reçus et envoyés sous **transfer**. Cela confirme que les pairs ont établi des clés de session et échangé du trafic.

Sur **A**, lancez ensuite `ping -c 3 10.8.0.2`. Si SSH écoute sur l’adresse VPN de A et que le pare-feu l’autorise, essayez aussi `ssh utilisateur@10.8.0.1` depuis B.

## 6. Diagnostiquer un problème

| Observation | Première vérification |
|---|---|
| Le service échoue au démarrage | Consultez `sudo journalctl -u wg-quick@wg0 -b -n 30`. Vérifiez la syntaxe et les valeurs restées en majuscules. Certains messages peuvent reprendre une ligne invalide contenant un secret. |
| Aucun handshake après le ping depuis B | Vérifiez Endpoint, le port UDP côté hébergeur et côté A, puis les clés publiques croisées et la PSK identique. |
| Handshake récent mais ping sans réponse | Contrôlez les deux AllowedIPs, la route de retour sur A et les règles ICMP sur wg0. |
| B devient injoignable après une période d’inactivité | Si B est derrière un NAT, vérifiez PersistentKeepalive sur B. |

Après une correction, appliquez-la sur la machine modifiée avec `sudo systemctl restart wg-quick@wg0` depuis votre accès administratif initial. Pour arrêter le lab et désactiver le démarrage automatique, exécutez `sudo systemctl disable --now wg-quick@wg0` sur les deux machines. Retirez la règle UDP dédiée si vous avez terminé.

## Présenter le projet

La couverture se trouve dans `assets/couverture.jpg`. Pour l’aperçu du lien GitHub, choisissez **Settings → Social preview → Edit**. Pour documenter un essai réel, ajoutez la date, les versions Linux et WireGuard et une capture du ping accompagnée de la route et du handshake. Masquez les adresses publiques, identifiants et clés. Les fichiers exemples peuvent être publiés avec leurs marqueurs. Conservez les configurations réelles sur les machines.

## Références

- [WireGuard · fonctionnement et sélection du pair](https://www.wireguard.com/)
- [WireGuard · clés et maintien de la connexion derrière un NAT](https://www.wireguard.com/quickstart/)
- [Manuel wg](https://git.zx2c4.com/wireguard-tools/about/src/man/wg.8)
