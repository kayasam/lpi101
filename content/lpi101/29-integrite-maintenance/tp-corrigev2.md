---
title: "TP 08. Préparer et monter un espace de données — Correction"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/29-integrite-maintenance"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/29-integrite-maintenance/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/29-integrite-maintenance/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/29-integrite-maintenance/tp/tp-08-stockage-correction.md">↓ Télécharger le corrigé (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>
<nav class="exercise-resources" aria-label="Ressources du TP"><a href="https://kayasam.github.io/lpi101/lpi101/29-integrite-maintenance/tp">Énoncé</a><a class="exercise-correction" href="https://kayasam.github.io/lpi101/lpi101/29-integrite-maintenance/tp-corrigev2" aria-current="page">Corrigé</a></nav>

> Essaie chaque question avant d’ouvrir **Afficher la correction**. Chaque réponse se replie indépendamment.

> Durée estimée : 90 min

> Chapitres associés : [24. Se repérer dans l’arborescence Linux](https://kayasam.github.io/lpi101/lpi101/24-arborescence-fhs/), [25. Concevoir un partitionnement simple](https://kayasam.github.io/lpi101/lpi101/25-concevoir-partitionnement/), [26. Créer des partitions et des systèmes de fichiers](https://kayasam.github.io/lpi101/lpi101/26-partitions-formatage/), [27. Monter un système de fichiers et utiliser fstab](https://kayasam.github.io/lpi101/lpi101/27-montage-fstab/), [28. Mesurer l’espace, la mémoire et les inodes](https://kayasam.github.io/lpi101/lpi101/28-espace-disque-inodes/), [29. Vérifier et entretenir les systèmes de fichiers](https://kayasam.github.io/lpi101/lpi101/29-integrite-maintenance/)

---

## Objectifs

- Distinguer disque, partitions, système de fichiers et point de montage.
- Formater et monter une partition ext4 de laboratoire.
- Tester une entrée fstab et vérifier un volume démonté.

## Avant de commencer

Pour travailler sur une VM neuve sans ajouter de matériel dans l’hyperviseur, la préparation fournie transforme un fichier de 2 Gio en disque de laboratoire `/dev/loopN`. Le formateur explique cette préparation ; les objectifs portent sur les partitions et montages. Conserve le même terminal et les variables de ce TP. Ne remplace pas DISQUE_TP par le disque système. Ne rejoue pas truncate si une image de ce nom est encore attachée ou montée. Le TP se termine par le nettoyage de fstab et le détachement de ce disque.

**Préparation fournie :**

```bash
sudo apt update
sudo apt install fdisk e2fsprogs util-linux
mkdir -p ~/lpi101-tp/tp08
cd ~/lpi101-tp/tp08
truncate -s 2G disque-labo.img
DISQUE_TP=$(sudo losetup --find --show --nooverlap --partscan disque-labo.img)
echo "$DISQUE_TP" > disque-actuel.txt
sudo losetup "$DISQUE_TP"
```

> [!info]- Comprendre la préparation (commandes hors cours)
> | Commande | Rôle |
> |---|---|
> | `sudo apt install fdisk e2fsprogs util-linux` | installe les outils de partitionnement (`fdisk`, `sfdisk`), de formatage ext4 (`mkfs.ext4`, `e2fsck`) et les utilitaires disque (`losetup`, `lsblk`…). Ils sont souvent déjà présents. |
> | `truncate -s 2G disque-labo.img` | crée un fichier de 2 Gio **vide** : la taille est réservée sans écrire 2 Gio de zéros, la création est instantanée. |
> | `losetup` | transforme un fichier en **faux disque** `/dev/loopN`. Linux le traite ensuite comme un vrai disque : on peut le partitionner, le formater, le monter. |
> | `--find` | prend le premier `/dev/loopN` libre. |
> | `--show` | affiche le nom choisi (ex. `/dev/loop3`). |
> | `--nooverlap` | réutilise le loop existant si ce fichier est déjà attaché, au lieu d’en créer un second. |
> | `--partscan` | demande au noyau de détecter les partitions du faux disque (`loop3p1`, `loop3p2`). |
> | `DISQUE_TP=$(…)` | range le résultat de la commande (le nom `/dev/loopN`) dans la variable `DISQUE_TP`. On écrit ensuite `"$DISQUE_TP"` au lieu de retaper le nom. |
> | `echo "$DISQUE_TP" > disque-actuel.txt` | garde le nom du disque dans un fichier, au cas où le terminal serait fermé. |
> | `sudo losetup "$DISQUE_TP"` | sans autre option, affiche à quel fichier ce loop est relié : c’est la preuve qu’on travaille sur `disque-labo.img` et pas sur le disque système. |
>
> Si le terminal a été fermé, récupérer la variable : `DISQUE_TP=$(cat ~/lpi101-tp/tp08/disque-actuel.txt)`.

---

## Partie A — Identifier et partitionner (25 min)

**A1.** Affiche les disques et le système de fichiers de `/`. Quel élément indique que le disque de laboratoire n’est pas le disque système ?

> [!success]- Afficher la correction — A1
> ```bash
> lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS
> findmnt /
> sudo losetup "$DISQUE_TP"
> ```
>
> Le périphérique loop doit correspondre au fichier `disque-labo.img`. Le volume de `/` est identifié séparément ; ne pas le formater.
>
> **Commande nouvelle :** `lsblk -o` choisit les colonnes affichées : nom, taille, type (`disk`, `part`, `loop`) et points de montage. Le disque de laboratoire est de type `loop`, fait 2G et n’a aucun point de montage.

**A2.** Sur le disque de laboratoire, crée une table GPT, une première partition de 512 Mio et une deuxième avec le reste. La correction utilise sfdisk, version pilotable par texte des outils de partitionnement.

> [!success]- Afficher la correction — A2
> ```bash
> sudo sfdisk "$DISQUE_TP" <<'EOF'
> label: gpt
> size=512M, type=L
> type=S
> EOF
> sudo partx -u "$DISQUE_TP"
> sudo udevadm settle
> PARTITION_TP="${DISQUE_TP}p1"
> SWAP_TP="${DISQUE_TP}p2"
> lsblk "$DISQUE_TP"
> ```
>
> Les suffixes p1 et p2 correspondent ici aux périphériques loop. Sur un disque SATA, les noms peuvent être sdb1/sdb2. La syntaxe fournie permet de se concentrer sur le résultat, puis de le comparer à fdisk.
>
> **Commandes nouvelles, ligne par ligne :**
>
> | Ligne | Rôle |
> |---|---|
> | `sfdisk "$DISQUE_TP" <<'EOF'` | `sfdisk` = **fdisk scriptable** : même travail que fdisk, mais on lui donne les partitions en texte au lieu de répondre à un menu. `<<'EOF'` (*here-document*) envoie à la commande toutes les lignes suivantes jusqu’à `EOF`. |
> | `label: gpt` | crée une table GPT (= `g` dans fdisk). |
> | `size=512M, type=L` | partition 1 de 512 Mio, type **L** = Linux filesystem. |
> | `type=S` | partition 2 sans taille, donc sur tout le reste ; type **S** = Linux swap. |
> | `partx -u` | demande au noyau de relire la table de partitions du disque (sinon `p1`/`p2` peuvent ne pas apparaître tout de suite). |
> | `udevadm settle` | attend que le système ait fini de créer les fichiers `/dev/…p1` et `/dev/…p2`. |
> | `PARTITION_TP="${DISQUE_TP}p1"` | fabrique le nom de la partition : `/dev/loop3` + `p1` → `/dev/loop3p1`. Les accolades séparent le nom de la variable du texte collé derrière. |
>
> Équivalent avec fdisk (chapitre 26) : `sudo fdisk "$DISQUE_TP"` puis `g` → `n`, Entrée, Entrée, `+512M` → `n`, Entrée ×3 → `t`, `2`, `swap` → `w`.
>
> `sfdisk` n’est pas au programme LPI 101 : à l’examen, retenir `fdisk`, `gdisk` et `parted`.

**A3.** Avant tout formatage, affiche la table de partitions et explique ce qui manque encore pour stocker des fichiers.

> [!success]- Afficher la correction — A3
> ```bash
> sudo fdisk -l "$DISQUE_TP"
> ```
>
> Une partition décrit une zone du disque ; il reste à y créer un système de fichiers. Le partitionnement n’est pas le montage.

---

## Partie B — Formater et monter (25 min)

**B1.** Formate la première partition en ext4 avec l’étiquette `lpi101-data`, puis affiche son type et son UUID.

> [!success]- Afficher la correction — B1
> ```bash
> sudo mkfs.ext4 -L lpi101-data "$PARTITION_TP"
> sudo blkid "$PARTITION_TP"
> ```
>
> Cette commande détruit le contenu antérieur de cette partition de laboratoire. Son UUID identifie le système de fichiers créé.

**B2.** Crée `/mnt/lpi101-data`, monte la partition et écris un petit fichier `preuve.txt` contenant `Montage réussi`. Vérifie le montage.

> [!success]- Afficher la correction — B2
> ```bash
> sudo mkdir -p /mnt/lpi101-data
> sudo mount "$PARTITION_TP" /mnt/lpi101-data
> echo "Montage réussi" | sudo tee /mnt/lpi101-data/preuve.txt
> findmnt /mnt/lpi101-data
> df -h /mnt/lpi101-data
> ```
>
> Le dossier existait avant le montage ; une fois monté, il présente le contenu du système de fichiers ext4. tee est lancé avec sudo pour écrire dans le volume appartenant à root.

**B3.** Prépare puis active la deuxième partition comme swap. Affiche les espaces d’échange actifs.

> [!success]- Afficher la correction — B3
> ```bash
> sudo mkswap "$SWAP_TP"
> sudo swapon "$SWAP_TP"
> sudo swapon --show
> ```
>
> Le swap n’a pas de point de montage. Il est ajouté à l’espace d’échange déjà présent ; il sera désactivé pendant le nettoyage.

---

## Partie C — Tester fstab (20 min)

**C1.** Démonte la partition, sauvegarde fstab puis ajoute une entrée par UUID avec l’option noauto et le commentaire `lpi101-tp08`.

> [!success]- Afficher la correction — C1
> ```bash
> cd ~/lpi101-tp/tp08
> sudo umount /mnt/lpi101-data
> uuid_tp=$(sudo blkid -s UUID -o value "$PARTITION_TP")
> sudo cp -a /etc/fstab /etc/fstab.lpi101-tp08.bak
> echo "UUID=$uuid_tp /mnt/lpi101-data ext4 noauto 0 2 # lpi101-tp08" | sudo tee -a /etc/fstab
> sudo systemctl daemon-reload
> ```
>
> **Commandes nouvelles :**
>
> - `blkid -s UUID -o value` : `-s UUID` ne garde que l’UUID, `-o value` n’affiche que sa valeur (sans `UUID="…"`). Le résultat est rangé dans `uuid_tp`.
> - `echo "UUID=$uuid_tp …"` : entre guillemets doubles, `$uuid_tp` est remplacé par sa valeur. On obtient une ligne fstab complète, ajoutée en fin de fichier par `tee -a` (`-a` = ajouter sans écraser).
> - `cp -a` : copie en conservant droits et dates, pour pouvoir restaurer fstab à l’identique.
> - Le commentaire `# lpi101-tp08` sert de repère pour retrouver et supprimer cette ligne au nettoyage.
>
> Ici noauto est volontaire : le périphérique loop est temporaire et ne sera pas forcément attaché après un redémarrage. Sur un vrai disque permanent, le formateur montrera une entrée adaptée au démarrage automatique. Ne pas recopier un UUID d’exemple.

**C2.** Monte le volume en ne donnant que son point de montage. Vérifie que la preuve réapparaît. Quelle information mount a-t-il lue ?

> [!success]- Afficher la correction — C2
> ```bash
> sudo mount /mnt/lpi101-data
> cat /mnt/lpi101-data/preuve.txt
> findmnt /mnt/lpi101-data
> ```
>
> mount lit l’entrée correspondante dans fstab. Le fichier doit être conservé malgré le démontage/remontage.

**C3.** Compare la place du volume, celle de ses fichiers et l’utilisation des inodes.

> [!success]- Afficher la correction — C3
> ```bash
> df -h /mnt/lpi101-data
> sudo du -sh /mnt/lpi101-data
> df -i /mnt/lpi101-data
> ```
>
> df et du ne mesurent pas la même chose ; les métadonnées occupent aussi de l’espace. Des inodes épuisés peuvent bloquer des créations sans épuiser tous les octets.

---

## Partie D — Vérifier et nettoyer (20 min)

**D1.** Démonte la partition puis lance une vérification ext4 en lecture seule, sans réparation.

> [!success]- Afficher la correction — D1
> ```bash
> sudo umount /mnt/lpi101-data
> sudo e2fsck -fn "$PARTITION_TP"
> ```
>
> `-f` force la vérification, `-n` refuse les réparations. Le volume est démonté avant cette opération.

**D2.** Retire l’entrée de laboratoire de fstab, désactive son swap et détache seulement son disque loop. Vérifie que l’entrée a disparu.

> [!success]- Afficher la correction — D2
> ```bash
> sudo sed -i '/# lpi101-tp08$/d' /etc/fstab
> sudo systemctl daemon-reload
> sudo swapoff "$SWAP_TP"
> sudo losetup -d "$DISQUE_TP"
> sudo udevadm settle
> if grep -q '# lpi101-tp08$' /etc/fstab; then echo 'Entrée encore présente'; else echo 'Entrée retirée'; fi
> ```
>
> **Commandes nouvelles, ligne par ligne :**
>
> | Ligne | Rôle |
> |---|---|
> | `sed -i '/# lpi101-tp08$/d' /etc/fstab` | supprime (`d`) la ligne qui se termine par le repère `# lpi101-tp08`, directement dans le fichier (`-i`). |
> | `swapoff "$SWAP_TP"` | désactive le swap de laboratoire (inverse de `swapon`). |
> | `losetup -d "$DISQUE_TP"` | détache (`-d`) le faux disque : `/dev/loopN` disparaît, le fichier `.img` reste. |
> | `udevadm settle` | attend que le système ait fini de retirer les périphériques. |
> | `if grep -q … ; then … ; else … ; fi` | `grep -q` cherche sans rien afficher et répond seulement « trouvé / pas trouvé ». `if` affiche un message selon la réponse. |
>
> L’image disque reste dans le dossier TP pour conserver la démonstration. On ne détache pas tous les périphériques loop du système et on ne restaure pas aveuglément un ancien fstab.
