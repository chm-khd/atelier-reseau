# Exercice 1 — Adresses IP, adresses MAC et ping

**Niveau :** ⭐ · **Durée :** ~45 min
**📖 Fiche théorique à lire avant :** `https://<votre-site>.pythonanywhere.com/bases`

## 🎯 Objectifs

- Lire l'adresse IP, le masque et l'adresse MAC d'une machine.
- Comprendre le rôle de la **passerelle** (le routeur).
- Voir **ARP** remplir la table des voisins.
- Tester la connectivité avec `ping` et `traceroute`.

> 📍 Tout cet exercice se fait dans le **terminal du client** 💻.
> 🖥️ Si besoin : `cd /workspaces/*/lab && docker compose up -d && docker exec -it lab_client bash`

---

## Partie A — Qui suis-je ?

### Étape 1 — Mes adresses

💻 Affichez vos interfaces réseau :

```bash
ip addr
```

👀 Repérez l'interface **`eth0`**. Sur la ligne `link/ether` se trouve l'**adresse MAC** ;
sur la ligne `inet` se trouvent l'**adresse IP** et le **masque** (après le `/`).

> 💡 L'interface `lo` (*loopback*, `127.0.0.1`) est une interface virtuelle qui permet à la
> machine de se parler à elle-même. On l'ignore dans cet exercice.

**Question A.1.** Complétez le tableau pour le client :

| Information        | Valeur pour le client |
| ------------------ | --------------------- |
| Nom de l'interface | eth0                    |
| Adresse MAC        | aa:56:ed:68:6e:d7                   |
| Adresse IP         | 172.20.1.50                 |
| Masque (notation `/`) | /24               |
| Adresse du réseau  |172.20.1.0/24                 |

**Question A.2.** Le masque est `/24`. Combien de machines différentes peut-on placer dans ce réseau ?
(Indice : le dernier nombre de l'adresse peut varier de 0 à 255, mais 2 valeurs sont réservées.)

> 💬 **Votre réponse :**
>
> _Dans un /24 il y a 256 adresses (de 0 à 255), mais 2 sont réservées : l'adresse du réseau (172.20.1.0) et l'adresse de broadcast (172.20.1.255). On peut donc placer 254 machines._

### Étape 2 — Ma passerelle

💻 Affichez la table de routage :

```bash
ip route
```

👀 Deux lignes apparaissent :

- `172.20.1.0/24 dev eth0 …` → « pour joindre mon réseau local, j'envoie directement sur `eth0` » ;
- `default via 172.20.1.254 …` → « pour **tout le reste**, je passe par `172.20.1.254` ».

**Question A.3.** Quelle est l'adresse de la passerelle du client ? À quelle machine du lab correspond-elle ?

> 💬 **Votre réponse :**
>
> _La passerelle du client est 172.20.1.254 (ligne default via 172.20.1.254). C'est le routeur nat-router du lab, côté LAN._

---

## Partie B — Mes voisins (ARP)

### Étape 3 — Table ARP vide

💻 Videz puis affichez la table ARP (la liste des voisins dont le client connaît la MAC) :

```bash
ip neigh flush all
ip neigh
```

👀 La table est vide (ou ne contient que des lignes `FAILED`).

### Étape 4 — Un ping fait apparaître un voisin

💻 Envoyez 3 pings au serveur DHCP, qui est sur le **même réseau** que vous :

```bash
ping -c 3 172.20.1.2
```

👀 Vous devez voir 3 lignes `64 bytes from 172.20.1.2: icmp_seq=… ttl=64 time=… ms`
puis `0% packet loss`.

💻 Affichez à nouveau la table ARP :

```bash
ip neigh
```

**Question B.1.** Quelle nouvelle ligne est apparue ? Que contient-elle ? Pourquoi le client a-t-il
eu besoin de cette information **avant** de pouvoir envoyer le ping ?

> 💬 **Votre réponse :**
>
> _Une nouvelle ligne est apparue : 172.20.1.2 dev eth0 lladdr da:56:f2:aa:e7:c7 REACHABLE. Elle associe l'IP du serveur DHCP à son adresse MAC. Le client en avait besoin car, sur un même réseau, une trame Ethernet s'envoie avec la MAC du destinataire. ARP permet de retrouver cette MAC à partir de l'IP._

### Étape 5 — Joindre une machine d'un autre réseau

💻 Videz la table ARP, puis faites un ping vers le site web `internet`, qui est sur un **autre réseau** :

```bash
ip neigh flush all
ping -c 3 172.20.0.10
ip neigh
```

**Question B.2.** Cette fois, le client n'a **pas** appris la MAC de `172.20.0.10`. De quelle IP
a-t-il appris la MAC ? Expliquez pourquoi, en vous aidant de la fiche théorique.

> 💬 **Votre réponse :**
>
> _Le client a appris la MAC de 172.20.1.254 (f6:79:42:9a:5d:65), c'est-à-dire celle de sa passerelle. 172.20.0.10 est sur un autre réseau : le client ne peut pas lui parler directement, il confie donc le paquet au routeur, et c'est la MAC du routeur qu'il lui faut._

---

## Partie C — Le chemin vers Internet

### Étape 6 — Comparer les TTL

💻 Faites un ping vers le routeur, puis vers le site web, et regardez la valeur `ttl=` :

```bash
ping -c 2 172.20.1.254
ping -c 2 172.20.0.10
```

**Question C.1.** Notez le TTL des réponses dans les deux cas. Sont-ils identiques ? Que signifie
cette différence ? (Indice : chaque routeur traversé diminue le TTL de 1.)

> 💬 **Votre réponse :**
>
> _Vers le routeur (172.20.1.254) le TTL est de 64, vers le site web (172.20.0.10) il est de 63. Ils sont différents car le paquet vers le site traverse un routeur (nat-router), qui diminue le TTL de 1._

### Étape 7 — traceroute

💻 Affichez la liste des routeurs traversés pour atteindre le site web :

```bash
traceroute -n 172.20.0.10
```

👀 Chaque ligne numérotée est un **saut** (*hop*).

**Question C.2.** Combien de sauts y a-t-il ? Quelle est l'adresse du premier saut ?
Dessinez (en texte) le chemin suivi : `client → … → internet`.

> 💬 **Votre réponse :**
>
> _Il y a 2 sauts. Le premier saut est 172.20.1.254. Chemin : client (172.20.1.50) → nat-router (172.20.1.254 / 172.20.0.254) → internet (172.20.0.10)._

### Étape 8 — Le lab est isolé

💻 Essayez de joindre un vrai serveur d'Internet (le DNS de Google) :

```bash
ping -c 2 -W 2 8.8.8.8
```

**Question C.3.** Que se passe-t-il ? Pourquoi, selon vous ? (Pensez à ce qu'il y a derrière le routeur du lab.)

> 💬 **Votre réponse :**
>
> _Le ping échoue : 100 % de paquets perdus, avec le message « Destination Net Unreachable » renvoyé par le routeur 172.20.1.254. Le lab est isolé : derrière le routeur il n'y a que le faux Internet du lab (172.20.0.10), pas de route vers le vrai Internet. Donc 8.8.8.8 est injoignable._

---

## Partie D — Synthèse

**Question D.1.** Complétez avec vos propres mots :

| Notion        | Explication en une phrase |
| ------------- | ------------------------- |
| Adresse IP    | Adresse logique d'une machine sur un réseau, qui permet de la situer et de la joindre.                   |
| Adresse MAC   | Adresse physique de la carte réseau, utilisée pour communiquer sur le réseau local.                   |
| Passerelle    |Le routeur par lequel on passe pour joindre les machines d'un autre réseau.               |
| ARP           | Protocole qui retrouve l'adresse MAC correspondant à une adresse IP sur le réseau local.               |
| TTL           | Compteur du paquet qui diminue de 1 à chaque routeur traversé, pour éviter qu'il tourne indéfiniment.             |

**Question D.2.** Vrai ou faux ? Justifiez : « Pour envoyer un paquet à `172.20.0.10`, le client met
dans la trame la MAC de `172.20.0.10`. »

> 💬 **Votre réponse :**
>
> _Faux. La MAC de 172.20.0.10 n'est pas utilisée, car cette machine est sur un autre réseau. Le client met dans la trame la MAC de la passerelle (le routeur), qui transmet ensuite le paquet. L'adresse IP de destination, elle, reste 172.20.0.10._

---

## ✅ Ce qu'il faut retenir

- `ip addr` → mes adresses ; `ip route` → ma passerelle ; `ip neigh` → mes voisins (ARP).
- Sur le **même réseau**, on parle directement à la machine (on demande sa MAC avec ARP).
- Vers un **autre réseau**, on confie le paquet à la **passerelle** : la MAC utilisée est celle du routeur.
- Le **TTL** diminue de 1 à chaque routeur traversé.

## 🆘 En cas de problème

| Problème | Solution |
| -------- | -------- |
| `ping: connect: Network is unreachable` | Le client n'a plus d'IP ou de route. 🖥️ `docker compose restart client` |
| `ip neigh flush all` affiche une erreur | Sans gravité, continuez |
| `traceroute` affiche des `* * *` | Attendez la fin, ou ajoutez `-w 1` pour accélérer |
