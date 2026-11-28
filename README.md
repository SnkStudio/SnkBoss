<p align="center"><img src="images/banniere.png" alt="SnkBoss" width="100%"></p>

<p align="center"><b>8 boss en 3D, des combats à phases et des attaques annoncées au sol.</b><br>
Plugin Minecraft pour serveurs <b>Paper 1.21.4 à 26.3</b>, par <b>SnkAlex</b>.</p>

<p align="center">
<a href="#-fonctions">Fonctions</a> •
<a href="#-les-8-boss">Les boss</a> •
<a href="#-captures">Captures</a> •
<a href="#-commandes">Commandes</a> •
<a href="#-compatibilité">Compatibilité</a> •
<a href="#-lobtenir">L'obtenir</a>
</p>

---

## ✨ Fonctions

### 👹 De vrais boss en 3D
- **8 boss** avec leur modèle et leurs **animations** : marche, attaques, cri, saut, mort
- Une **barre de vie** en haut de l'écran, avec le nom du boss et sa phase
- Le boss ne casse aucun bloc et reste dans son **arène**

### ⚔️ Des combats à phases
- **3 phases** : à 60 % puis à 25 % de vie, le boss crie, accélère et gagne de **nouvelles attaques**
- **Toutes les attaques sont annoncées** : une zone rouge se dessine au sol et se remplit avant le coup
- Ondes de choc à sauter, bonds, charges, souffles, pluies de projectiles, pics qui sortent du sol, flaques, toiles, serviteurs, boucliers, téléportations, soins à interrompre…
- La **vie s'adapte** au nombre de joueurs présents

### 🗿 Autels et sceaux
- Un **autel** posé par un admin ; on y pose le **sceau** du boss pour le réveiller
- Les sceaux se donnent comme on veut : quêtes, boutique, votes, butin d'un autre boss…
- **Apparitions programmées** : le boss se réveille seul, par exemple chaque samedi à 21 h, avec un compte à rebours pour tout le serveur

### 🏆 Classement et récompenses
- À la fin, le **classement des dégâts** s'affiche
- Récompenses **selon la place** : argent, objets, expérience, sceaux, commandes
- Chacun reçoit son butin : **pas de vol**
- **Records** : le combat le plus rapide, les meilleurs chasseurs de chaque boss

### 📖 Le bestiaire
- `/boss` ouvre un **menu dessiné** avec les 8 boss
- Pour chacun : ses phases et ses attaques, ses récompenses, son record, le prochain réveil et ses autels

---

## 👑 Les 8 boss

| Boss | Ce qu'il fait |
|---|---|
| **Golem de lave** | Frappes, onde de choc, rochers de lave, flaques de lave |
| **Reine araignée** | Venin, toiles qui ralentissent, petites araignées |
| **Roi squelette** | Épée, volées de flèches, bouclier tant que ses squelettes vivent |
| **Dragon de glace** | Souffle glacé qui gèle, glaçons, pics de glace |
| **Arbre maudit** | Racines qui sortent du sol, spores, esprits, il se soigne |
| **Kraken des marais** | Tentacules, encre qui aveugle, marais empoisonné |
| **Chevalier noir** | Se protège de face : il faut le frapper dans le dos |
| **Seigneur du Néant** | Orbes d'ombre, téléportation, le plus redoutable |

<p align="center"><img src="images/boss.png" width="900" alt="Les 8 boss"><br><sub>Les 8 modèles (aperçu dessiné hors du jeu)</sub></p>

Tout se règle dans un fichier : vie, dégâts, vitesse, phases, attaques et récompenses de chaque boss.

---

## 📸 Captures

<table>
<tr>
<td align="center" width="50%"><img src="images/golem.png" width="400" alt="Golem de lave"><br><sub>Le Golem de lave</sub></td>
<td align="center" width="50%"><img src="images/reine.png" width="400" alt="Reine araignée"><br><sub>La Reine araignée</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="images/roi.png" width="400" alt="Roi squelette"><br><sub>Le Roi squelette</sub></td>
<td align="center" width="50%"><img src="images/autels.png" width="400" alt="Les autels"><br><sub>Les autels</sub></td>
</tr>
</table>

<p align="center"><img src="images/bestiaire.png" width="560" alt="Le bestiaire"><br><sub>Le bestiaire (/boss)</sub></p>

---

## ⌨️ Commandes

| Commande | Effet |
|---|---|
| `/boss` | Le bestiaire |
| `/boss liste` | Les boss en texte |
| `/boss admin autel <boss> [rayon]` | Pose un autel sur le bloc visé |
| `/boss admin sceau <joueur> <boss> [nombre]` | Donne des sceaux |
| `/boss admin invoquer <boss> [rayon]` | Réveille un boss devant soi |
| `/boss admin autels` · `retirer` · `arreter` · `tuer` · `vie` · `reload` | Gestion |

**Permissions :** `snkboss.invoquer` (tout le monde), `snkboss.admin`.

---

## 🧩 Compatibilité

| | |
|---|---|
| **Versions** | 1.21.4 à 26.3, un seul fichier pour toutes |
| **Testé sur** | Paper 1.21.4, 1.21.11, 26.2 et 26.3 |
| **Serveur** | Paper |
| **Java** | 21 ou plus (celui de ta version de Paper) |
| **Pack de ressources** | Obligatoire (fourni) : les joueurs sans le pack ne voient pas les boss |
| **Conseillé** | Vault et une économie |

**Va plus loin avec les autres plugins Snk** (facultatifs) :
- **[SnkQuetes](https://github.com/SnkStudio/SnkQuetes)** : des quêtes « vaincre un boss »
- **[SnkPass](https://github.com/SnkStudio/SnkPass)** : des missions de boss dans le pass de saison
- **[SnkClans](https://github.com/SnkStudio/SnkClans)** : de l'XP de clan pour chaque boss vaincu

---

## 📦 Ce que tu reçois
- Le plugin (`.jar`)
- Le pack de ressources : les 8 boss, leurs attaques et le bestiaire dessiné
- Le guide d'installation et le guide complet, en français

Aucune connaissance en code n'est nécessaire : tout se règle dans des fichiers de texte, expliqués ligne par ligne.

---

## 📩 L'obtenir

Le plugin n'est pas en téléchargement libre. Pour le prix, une question ou une démonstration :

➡️ **[Écris-moi ici](../../issues/new/choose)** (il faut un compte GitHub, c'est gratuit)

> Les messages sont **publics** : n'écris ni adresse e-mail, ni mot de passe, ni information de paiement. On passe ensuite en privé.

---

<p align="center"><sub>© SnkAlex. Tous droits réservés. Voir <a href="LICENSE.md">la licence</a>.<br>
Ce plugin n'est pas un produit officiel Minecraft. Il n'est ni approuvé par Mojang ou Microsoft, ni associé à eux.</sub></p>
