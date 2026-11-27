# Exercice 3 — DHCP : obtenir une adresse IP automatiquement

**Niveau :** ⭐⭐ · **Durée :** ~1 h
**📖 Fiche théorique à lire avant :** `https://<votre-site>.pythonanywhere.com/dhcp`

## 🎯 Objectifs

- Constater qu'une machine **sans adresse IP** ne peut pas communiquer.
- Capturer les **4 messages DHCP** (Discover, Offer, Request, ACK = « DORA »).
- Retrouver dans ces messages la configuration reçue : IP, masque, passerelle, DNS, durée du bail.

> 🖥️ Préparation : lab démarré. Ouvrez **deux terminaux client** 💻 et gardez un terminal Codespace 🖥️
> (à la racine du dépôt).

---

## Partie A — Un client sans adresse

### Étape 1 — État de départ

💻 **Terminal client n°1** — notez l'adresse actuelle du client :

```bash
ip -br addr show eth0
```

👀 Vous voyez `172.20.1.50/24`. Cette adresse a été fixée **à la main** (par la configuration
du lab) : c'est une adresse **statique**.

### Étape 2 — Supprimer l'adresse

💻 **Terminal client n°1** — retirez l'adresse IP et faites oublier au client tout bail DHCP précédent :

```bash
ip addr flush dev eth0
rm -f /var/lib/dhcp/dhclient.leases
ip -br addr show eth0
```

💻 Essayez de joindre le routeur :

```bash
ping -c 2 172.20.1.254
```

**Question A.1.** Quel message obtenez-vous ? Pourquoi le client ne peut-il plus rien envoyer ?

> 💬 **Votre réponse :**
>
> _Le message est ping: connect: Network is unreachable. Après le flush, le client n'a plus d'adresse IP, donc plus de route ni de passerelle. Il ne sait pas par où envoyer les paquets et ne peut plus rien envoyer._

---

## Partie B — Capturer l'échange DORA

### Étape 3 — Lancer la capture

💻 **Terminal client n°1** — enregistrez les paquets DHCP (ports UDP 67 et 68) :

```bash
rm -f /tmp/dhcp.pcap
tcpdump -i eth0 -U -nn -c 4 -w /tmp/dhcp.pcap port 67 or port 68
```

👀 `listening on eth0…` puis attente.

### Étape 4 — Demander une adresse

💻 **Terminal client n°2** — lancez le client DHCP en mode bavard (`-v`) :

```bash
dhclient -v eth0
```

👀 Vous devez voir les 4 étapes, dans cet ordre :

```
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 ...
DHCPOFFER of 172.20.1.1xx from 172.20.1.2
DHCPREQUEST for 172.20.1.1xx on eth0 to 255.255.255.255 port 67
DHCPACK of 172.20.1.1xx from 172.20.1.2
bound to 172.20.1.1xx -- renewal in ... seconds.
```

Et dans le terminal n°1, tcpdump s'arrête : `4 packets captured`.

**Question B.1.** Recopiez les 5 lignes affichées par `dhclient`. Quelle adresse IP avez-vous obtenue ?
Qui vous l'a donnée ?

> 💬 **Votre réponse :**
>
> _DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 7
DHCPOFFER of 172.20.1.118 from 172.20.1.2
DHCPREQUEST for 172.20.1.118 on eth0 to 255.255.255.255 port 67
DHCPACK of 172.20.1.118 from 172.20.1.2
bound to 172.20.1.118 -- renewal in 17927 seconds.
> J'ai obtenu l'adresse 172.20.1.118. Elle m'a été donnée par le serveur DHCP dhcp-server (172.20.1.2)._

### Étape 5 — Analyser les 4 messages

🖥️ **Terminal Codespace** — listez les paquets capturés :

```bash
./lab/exercises/osi_inspect.py --pcap /tmp/dhcp.pcap
```

🖥️ Puis détaillez chacun d'eux (paquets 1 à 4) :

```bash
./lab/exercises/osi_inspect.py 1 --pcap /tmp/dhcp.pcap
./lab/exercises/osi_inspect.py 2 --pcap /tmp/dhcp.pcap
./lab/exercises/osi_inspect.py 3 --pcap /tmp/dhcp.pcap
./lab/exercises/osi_inspect.py 4 --pcap /tmp/dhcp.pcap
```

**Question B.2.** Complétez le tableau DORA avec **votre** capture :

| Étape       | IP source | IP destination    | MAC destination   | Type DHCP (opt 53) | Transaction ID |
| ----------- | --------- | ----------------- | ----------------- | ------------------ | -------------- |
| 1. Discover | `0.0.0.0` | `255.255.255.255` | ff:ff:ff:ff:ff:ff               | 1                 | 0x86dfef46              |
| 2. Offer    | 172.20.1.2	      | 172.20.1.118             | aa:56:ed:68:6e:d7               | 2                  | 0x86dfef46              |
| 3. Request  | 0.0.0.0      | 255.255.255.255              | ff:ff:ff:ff:ff:ff               | 3                  | 0x86dfef46              |
| 4. ACK      | 172.20.1.2	     | 172.20.1.118              | aa:56:ed:68:6e:d7             | 5                  | 0x86dfef46              |

**Question B.3.** Dans le paquet **Offer** (n°2), relevez la configuration proposée par le serveur :

| Information              | Option DHCP | Valeur |
| ------------------------ | ----------- | ------ |
| Adresse IP proposée      | (yiaddr)    | 172.20.1.118      |
| Masque de sous-réseau    | 1           | 255.255.255.0      |
| Passerelle (routeur)     | 3           | 172.20.1.254      |
| Serveurs DNS             | 6           | 1.1.1.1 et 8.8.8.8      |
| Durée du bail (secondes) | 51          | 43200      |

Convertissez la durée du bail en heures.

> 💬 **Votre réponse (conversion) :**
>
> _Conversion : 43200 s ÷ 3600 = 12 heures._

---

## Partie C — Vérifier la configuration reçue

### Étape 6 — Le client est configuré

💻 **Terminal client n°2** :

```bash
ip -br addr show eth0
ip route
cat /etc/resolv.conf
ping -c 2 172.20.1.254
```

**Question C.1.** Retrouvez-vous dans `ip addr`, `ip route` et `resolv.conf` les valeurs de la
question B.3 ? Le ping vers le routeur fonctionne-t-il à nouveau ?

> 💬 **Votre réponse :**
>
> _Oui. ip addr montre 172.20.1.118/24, ip route montre la route par défaut via 172.20.1.254, et resolv.conf contient les serveurs DNS 1.1.1.1 et 8.8.8.8. Ce sont les valeurs reçues dans l'Offer. Le ping vers le routeur fonctionne de nouveau (0 % de perte)._

### Étape 7 — Le point de vue du serveur

🖥️ **Terminal Codespace** — lisez le journal du serveur DHCP, en ne gardant que les lignes des 4 étapes :

```bash
docker logs lab_dhcp_server 2>&1 | grep -E "DHCP(DISCOVER|OFFER|REQUEST|ACK)"
```

👀 Chaque ligne contient le *transaction ID* (en décimal), l'étape (`DHCPDISCOVER`, `DHCPOFFER`…),
l'adresse IP et l'adresse MAC concernées.

> 💡 Pour voir **tout** le journal (options envoyées, etc.) : `docker logs --tail 40 lab_dhcp_server`.

**Question C.2.** Retrouvez les 4 étapes DORA dans le journal. Quelle **adresse MAC** le serveur
a-t-il associée à l'IP attribuée ?

> 💬 **Votre réponse :**
>
> _Dans le journal, je retrouve les 4 étapes avec le même identifiant 2262822726 : DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, DHCPACK. Le serveur a associé l'IP 172.20.1.118 à l'adresse MAC aa:56:ed:68:6e:d7, celle du client._

---

## Partie D — Comprendre

**Question D.1.** Pourquoi le client utilise-t-il `0.0.0.0` comme **IP source** dans le Discover ?

> 💬 **Votre réponse :**
>
> _Au moment du Discover, le client n'a encore aucune adresse IP. Il utilise donc 0.0.0.0, qui signifie « je n'ai pas d'adresse »._

**Question D.2.** Pourquoi le Discover est-il envoyé à `255.255.255.255` et à la MAC `ff:ff:ff:ff:ff:ff` ?
Que signifient ces adresses ?

> 💬 **Votre réponse :**
>
> _Le client ne connaît pas le serveur DHCP, donc il envoie sa demande en broadcast. 255.255.255.255 est l'adresse de broadcast IP (tout le réseau local) et ff:ff:ff:ff:ff:ff est l'adresse de broadcast Ethernet (toutes les machines du segment). Ainsi, tout serveur DHCP présent reçoit la demande._

**Question D.3.** À quoi sert le **Transaction ID**, identique dans les 4 messages ?
(Imaginez 30 PC qui démarrent en même temps sur le même réseau.)

> 💬 **Votre réponse :**
>
> _Le Transaction ID identifie un échange précis (ici 0x86dfef46). Si 30 PC démarrent en même temps, chacun a son propre ID. Cela permet à chaque client de reconnaître la réponse qui lui est destinée, et au serveur de relier les 4 messages d'une même demande._

**Question D.4.** Que se passe-t-il quand le **bail expire** ? Pourquoi les baux ont-ils une durée
limitée plutôt qu'infinie ?

> 💬 **Votre réponse :**
>
> _Quand le bail expire, le client doit le renouveler auprès du serveur, sinon il perd son adresse. Il essaie d'ailleurs de le renouveler à la moitié du bail (ici « renewal in 17927 seconds »). Les baux sont limités pour récupérer les adresses des machines parties et éviter d'épuiser le pool d'adresses._

---

## 🚀 Pour aller plus loin (facultatif)

**P.1 — Rendre son adresse.** 💻 Libérez le bail puis redemandez-en un :

```bash
dhclient -r -v eth0
ip -br addr show eth0
dhclient -v eth0
```

Quel message est envoyé par `dhclient -r` ? Obtenez-vous la même adresse ensuite ? Pourquoi, d'après vous ?

> 💬 **Votre réponse :**
>
> _dhclient -r envoie un DHCPRELEASE pour rendre l'adresse au serveur (« DHCPRELEASE of 172.20.1.118 »). J'ai ensuite obtenu la même adresse, 172.20.1.118. Le serveur tend à redonner la même adresse à la même MAC quand elle est libre._

**P.2 — Panne du serveur DHCP.** 🖥️ Arrêtez le serveur, puis 💻 redemandez une adresse :

```bash
# 🖥️ Terminal Codespace (dans le dossier lab)
docker compose stop dhcp-server
```

```bash
# 💻 Terminal client
dhclient -r eth0
rm -f /var/lib/dhcp/dhclient.leases
timeout 30 dhclient -v -1 eth0
```

Que se passe-t-il ? Quelles conséquences dans une entreprise si le serveur DHCP tombe en panne ?
**Pensez à le redémarrer** : 🖥️ `docker compose start dhcp-server`.

> 💬 **Votre réponse :**
>
> _Le client envoie des DHCPDISCOVER mais ne reçoit aucune réponse, donc il n'obtient pas d'adresse. En entreprise, si le serveur DHCP tombe, les nouvelles machines ne peuvent plus se connecter et celles dont le bail expire perdent leur réseau._

---

## ✅ Ce qu'il faut retenir

- Sans adresse IP, une machine ne peut pas communiquer : DHCP la configure **automatiquement**.
- L'échange se fait en 4 messages : **D**iscover, **O**ffer, **R**equest, **A**CK.
- Le client commence en **broadcast** (il ne connaît encore personne) depuis `0.0.0.0`.
- Le serveur fournit IP, masque, passerelle, DNS, et une **durée de bail**.

## 🆘 En cas de problème

| Problème | Solution |
| -------- | -------- |
| Seulement 2 paquets (REQUEST/ACK), pas de Discover | Le client se souvenait d'un ancien bail. 💻 `dhclient -r eth0; rm -f /var/lib/dhcp/dhclient.leases` puis recommencez l'étape 3 |
| `hostname: you must be root to change the host name` | Message sans importance, ignorez-le |
| `dhclient` attend sans fin | Le serveur DHCP est-il démarré ? 🖥️ `docker compose ps` |
| Remettre le client dans son état initial (`172.20.1.50`) | 🖥️ `docker compose restart client` |
