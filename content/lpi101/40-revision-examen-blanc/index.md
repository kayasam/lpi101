---
title: "40. Réviser et passer un examen blanc"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/40-revision-examen-blanc"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="html" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/html/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 28 32"><path d="M2 2h24l-2 25-10 3-10-3Z" fill="#e44d26"/><path d="M14 5v22l7-2 2-20Z" fill="#f16529"/><path d="M7 8h15l-.3 3H11l.3 3h10l-.8 9-6.5 2-6.5-2-.4-5h3l.2 2.6 3.7 1 3.7-1 .3-3.6H8Z" fill="#fff"/></svg>
</span><span class="resource-label">HTML</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/40-revision-examen-blanc/40-revision-examen-blanc.md">↓ Télécharger le cours (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>

> [!note] Objectif
> Connaître le déroulement de l’examen LPI 101, réviser objectif par objectif et passer un examen blanc en conditions réelles.

**Repères LPI 101 :** tous les objectifs du 101-500 ([objectifs officiels](https://www.lpi.org/our-certifications/exam-101-objectives/)).

---

## L'examen LPI 101

| | |
|---|---|
| nombre de questions | **60** |
| durée | **90 minutes** |
| score | de 200 à 800, réussite à **500** |
| langues | dont le français (traduction parfois approximative : l'anglais reste disponible) |
| lieu | centre Pearson VUE ou en ligne (surveillé par webcam) |
| validité | 5 ans ; LPIC-1 = 101 **et** 102 |

### Les types de questions

| Type | Exemple | Piège |
|------|---------|-------|
| **choix unique** | « Quelle commande… ? » A, B, C, D | deux réponses semblent justes : la plus **précise** l'emporte |
| **choix multiples** | « Choisissez **deux** réponses » | le nombre est imposé : ni plus, ni moins |
| **saisie libre** | « Saisissez la commande qui… (sans chemin ni option) » | l'orthographe exacte : `umount`, pas `unmount` |

> [!tip] Le poids de chaque objectif
> Chaque objectif a un **poids** (de 1 à 4). La somme fait **60**, comme le nombre de questions : un poids de 4 ≈ 4 questions. Les quatre objectifs de poids 4 (103.1, 103.3, 103.4, 103.5) pèsent à eux seuls **16 questions**.

### La méthode le jour J

1. **Un premier passage rapide** : répondre à tout ce qui est évident, **marquer** les questions douteuses (l'interface le permet).
2. **Un second passage** sur les questions marquées.
3. **Ne jamais laisser de question vide** : une mauvaise réponse ne retire pas de points.
4. Lire **chaque mot** : « **ne** … pas », « **deux** réponses », « sans option ».
5. 90 minutes pour 60 questions = **1 min 30** par question. Une question qui bloque plus de 3 minutes : marquer et passer.

---

## Révision par objectif

Les points ci-dessous sont **ceux qui tombent le plus** ; le détail est dans le chapitre indiqué, et chaque chapitre se termine par sa section « À retenir » (C02, C07 : compléments).

### Sujet 101 — Architecture système (8 questions)

| Objectif | Poids | À savoir absolument | Ch. |
|----------|:-----:|--------------------|:---:|
| **101.1** Matériel | 2 | `lspci -k`, `lsusb`, `lsmod`, `modprobe` (dépendances) ≠ `insmod` ; `/sys` matériel, `/proc` processus, `/dev` udev ; `blacklist` dans `/etc/modprobe.d/` | 33 |
| **101.2** Démarrage | 3 | BIOS/UEFI → GRUB → noyau → initramfs → init ; `dmesg`, `journalctl -b` / `-k` ; `/proc/cmdline` ; SysVinit, Upstart, systemd | 34, 35 |
| **101.3** Cibles, arrêt | 3 | runlevels 0, 1, 3, 5, 6 ; `systemctl isolate` / `set-default` / `get-default` ; `telinit`, `/etc/inittab` ; `shutdown -h +10 "msg"`, `-c` ; `wall` | 35 |

### Sujet 102 — Installation et paquets (12 questions)

| Objectif | Poids | À savoir absolument | Ch. |
|----------|:-----:|--------------------|:---:|
| **102.1** Partitionnement | 2 | `/`, `/boot`, `/home`, `/var`, swap ; `/etc` **sur la racine** ; partition EFI ; LVM : PV → VG → LV | 25, 26, C02 |
| **102.2** GRUB | 2 | `/etc/default/grub` → `update-grub` / `grub-mkconfig -o` ; `grub-install` ; Legacy : `menu.lst`, `(hd0,0)` = `sda1` | 38 |
| **102.3** Bibliothèques | 1 | `ldd`, `ldconfig`, `/etc/ld.so.conf(.d)`, `/etc/ld.so.cache`, `LD_LIBRARY_PATH` | 32 |
| **102.4** Debian | 3 | `apt-get`, `apt-cache`, `dpkg -i/-r/-P/-l/-L/-S/-s`, `dpkg-reconfigure`, `/etc/apt/sources.list` | 30 |
| **102.5** RPM | 3 | `rpm -ivh/-Uvh/-e`, `rpm -qa/-qi/-ql/-qf/-qpi`, `rpm2cpio`, `yum`/`dnf`, `zypper`, `/etc/yum.repos.d/` | 31 |
| **102.6** Virtualisation | 1 | VM vs conteneur, IaaS, outils invités, régénérer `machine-id` et clés SSH, `cloud-init` | 05, C07 |

### Sujet 103 — Commandes GNU et Unix (26 questions)

| Objectif | Poids | À savoir absolument | Ch. |
|----------|:-----:|--------------------|:---:|
| **103.1** Ligne de commande | 4 | `type`, `which`, `PATH`, `export`, `env`, `set`, `unset`, `history`, `!!`, `'…'` vs `"…"`, `man` (sections) | 14 |
| **103.2** Filtres | 2 | `cut -d -f`, `sort -n -k -t`, `uniq -c` (après `sort`), `tr`, `wc`, `head`/`tail -n +N`, `nl`, `paste`, `split`, `od`, `zcat`/`bzcat`/`xzcat`, `sha256sum` | 16 |
| **103.3** Fichiers | 4 | `cp -r/-p/-a`, `mv`, `rm -r`, `mkdir -p`, `touch`, `file`, `find -name/-type/-mtime/-size/-exec`, `tar -c/-x/-t -z/-j/-J`, `cpio`, `dd`, `gzip`/`bzip2`/`xz` | 10, 11, 13 |
| **103.4** Flux | 4 | `>`, `>>`, `2>`, `> f 2>&1` (ordre !), `&>`, `<`, `<<`, `<<<`, `\|`, `tee`, `xargs`, `$( )` | 15 |
| **103.5** Processus | 4 | `ps aux`/`-ef`, `top`, `kill` (15 par défaut, 9), `killall`, `pkill`, `&`, `jobs`, `bg`, `fg`, `nohup`, `screen`/`tmux`, `free`, `uptime` | 22 |
| **103.6** Priorités | 2 | `nice -n`, `renice`, de **−20** (prioritaire) à **19** ; seul root baisse la valeur | 23 |
| **103.7** Regex | 3 | `^ $ . * [ ] [^ ]`, ERE `+ ? \| ( ) { }` avec `grep -E`, `grep -v -i -c -n -l -r -w`, `sed 's///g'`, `sed -n '/x/p'`, `sed -i` | 17 |
| **103.8** Édition | 3 | `vi` : modes, `i a o`, `Échap`, `:w :q :q! :wq ZZ`, `dd yy p`, `/motif n`, `u` ; `EDITOR` ; `nano` | 18 |

### Sujet 104 — Disques, systèmes de fichiers, FHS (14 questions)

| Objectif | Poids | À savoir absolument | Ch. |
|----------|:-----:|--------------------|:---:|
| **104.1** Partitions, FS | 2 | `fdisk` (MBR+GPT, `w`), `gdisk` (GPT), `parted` (immédiat), `mkfs -t`, `mkfs.ext4 -L`, `mkfs.vfat -n`, `mkswap`, Btrfs (sous-volumes, instantanés) | 26 |
| **104.2** Intégrité | 2 | `df -h/-i`, `du -sh`, `fsck`/`e2fsck` (démonté !), `tune2fs`, `xfs_repair`, `xfs_db`, `xfs_fsr`, `mke2fs -n` | 28, 29 |
| **104.3** Montage | 3 | `mount`, `umount`, `mount -a`, `/etc/fstab` (6 colonnes, `defaults`, `noauto`, `user`, `nofail`), `blkid`, `lsblk`, UUID/LABEL, `/media`, unités `.mount` | 27 |
| **104.5** Permissions | 3 | `chmod` (octal, symbolique), `chown`, `chgrp`, `umask` (masque), SUID 4, SGID 2, sticky 1, `ls -l` | 20, 21 |
| **104.6** Liens | 2 | `ln` (physique : même inode, même FS, pas de répertoire) / `ln -s` (symbolique) ; `ls -li` | 12 |
| **104.7** FHS, recherche | 2 | `/etc`, `/var`, `/usr`, `/usr/local`, `/opt`, `/srv`, `/tmp`, `/proc`, `/sys` ; `find`, `locate`/`updatedb`, `which`, `whereis`, `type` | 11, 24 |

---

## Les vingt pièges les plus fréquents

> [!warning]
> 1. **`umount`**, pas `unmount`.
> 2. `> f 2>&1` met tout dans `f` ; `2>&1 > f` laisse les erreurs à l'écran.
> 3. `uniq` n'agit que sur des lignes **consécutives** : `sort` d'abord.
> 4. `kill` sans option envoie **SIGTERM (15)**, pas SIGKILL (9).
> 5. `nice` : **−20** = le plus prioritaire ; un utilisateur ne peut pas descendre sous sa valeur.
> 6. `dpkg -i` ne résout pas les dépendances ; `rpm -e` (pas `-r`) supprime.
> 7. `dpkg -L` / `rpm -ql` : fichiers d'un paquet ; `dpkg -S` / `rpm -qf` : paquet d'un fichier.
> 8. `apt update` met à jour la **liste**, pas les logiciels.
> 9. Ne pas éditer `grub.cfg` ; `/etc/default/grub` puis `update-grub` / `grub-mkconfig`.
> 10. GRUB Legacy compte les partitions à partir de **0**, GRUB 2 à partir de **1**.
> 11. Runlevel **0** = arrêt, **6** = redémarrage.
> 12. `fsck` sur un système de fichiers **démonté** ; `xfs_repair` pour XFS.
> 13. Colonne 6 de `fstab` : `1` racine, `2` autres, `0` jamais.
> 14. `umask` 022 → fichiers **644**, répertoires **755**.
> 15. Lien **physique** : pas de répertoire, pas d'autre système de fichiers.
> 16. `locate` ne voit rien de plus récent que le dernier `updatedb`.
> 17. `.` en regex = un caractère quelconque ; `*` = répétition du caractère **précédent**.
> 18. Variable visible par les programmes lancés = `export`.
> 19. `ldconfig` après tout ajout de bibliothèque.
> 20. `modprobe` gère les dépendances, `insmod` non.

---

## Préparer les dernières heures

- refaire les **TP** marqués difficiles, en tapant les commandes (la mémoire des doigts compte) ;
- relire uniquement les sections **« À retenir »** des 39 chapitres, puis la fiche [C09. Repères pour poursuivre la préparation LPI 101](https://kayasam.github.io/lpi101/complements/09-reperes-certification/) ;
- passer l'**examen blanc** de ce chapitre en conditions réelles : 90 minutes, sans notes, sans machine ;
- corriger, puis revoir le chapitre indiqué pour **chaque** erreur ;
- les ressources officielles gratuites : [Learning LPI 101](https://learning.lpi.org/fr/learning-materials/101-500/).

> [!tip] Au-delà de l'examen
> L'examen vérifie que tu **connais** les commandes. La pratique vérifie que tu **sais t'en servir**. Garde ta VM : tout ce que tu as fait cette semaine se refait en quelques minutes, et c'est la meilleure révision.
