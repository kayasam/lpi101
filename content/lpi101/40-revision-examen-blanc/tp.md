---
title: "TP 15. Examen blanc LPI 101"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/40-revision-examen-blanc"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="html" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/html/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 28 32"><path d="M2 2h24l-2 25-10 3-10-3Z" fill="#e44d26"/><path d="M14 5v22l7-2 2-20Z" fill="#f16529"/><path d="M7 8h15l-.3 3H11l.3 3h10l-.8 9-6.5 2-6.5-2-.4-5h3l.2 2.6 3.7 1 3.7-1 .3-3.6H8Z" fill="#fff"/></svg>
</span><span class="resource-label">HTML</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/40-revision-examen-blanc/tp/tp-15-examen-blanc.md">↓ Télécharger le TP (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>
<nav class="exercise-resources" aria-label="Ressources du TP"><a href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp" aria-current="page">Énoncé</a><a class="exercise-correction" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp-corrigev2">Afficher les corrections</a></nav>

> Durée : 90 minutes — 60 questions

> Chapitres associés : [40. Réviser et passer un examen blanc](https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/)

---

## Objectifs

- Se mettre dans les conditions de l'examen LPI 101 : 60 questions, 90 minutes
- Repérer les objectifs à retravailler
- S'habituer aux trois types de questions : choix unique, choix multiples, saisie libre

> [!warning] Conditions
> - **90 minutes**, chronomètre lancé ;
> - **sans** notes, **sans** machine, **sans** Internet ;
> - réponds à **toutes** les questions : une mauvaise réponse ne retire pas de points ;
> - « Choisissez **deux** réponses » : exactement deux.
>
> Le numéro d'objectif est indiqué pour la correction ; le jour de l'examen, il ne l'est pas.
> Les questions sont regroupées par objectif ; à l'examen, elles sont mélangées.

---

## Sujet 101 — Architecture système

**Q1.** *(101.1)* Quelle commande affiche la liste des modules actuellement chargés dans le noyau ?

- **A.** `modinfo`
- **B.** `lsmod`
- **C.** `lspci -k`
- **D.** `modprobe -l`

**Q2.** *(101.1)* Saisissez la commande (sans chemin ni option) qui charge un module **avec ses dépendances**.

- Réponse : `______________`

**Q3.** *(101.2)* Dans quel fichier lit-on les paramètres passés au noyau lors du démarrage en cours ?

- **A.** `/etc/default/grub`
- **B.** `/boot/grub/grub.cfg`
- **C.** `/proc/cmdline`
- **D.** `/var/log/boot.log`

**Q4.** *(101.2)* Quel est l'ordre correct des étapes du démarrage ?

- **A.** chargeur → BIOS/UEFI → noyau → init
- **B.** BIOS/UEFI → chargeur → noyau → initramfs → init
- **C.** BIOS/UEFI → noyau → chargeur → init
- **D.** BIOS/UEFI → init → chargeur → noyau

**Q5.** *(101.2)* Quelles commandes affichent les messages du noyau ? (Choisissez **deux** réponses.)

- **A.** `dmesg`
- **B.** `journalctl -k`
- **C.** `lsmod`
- **D.** `uname -a`
- **E.** `systemctl status`

**Q6.** *(101.3)* Quelle commande fait passer le système **immédiatement** en mode multi-utilisateur sans interface graphique ?

- **A.** `systemctl set-default multi-user.target`
- **B.** `systemctl isolate multi-user.target`
- **C.** `systemctl start graphical.target`
- **D.** `systemctl enable multi-user.target`

**Q7.** *(101.3)* Quel niveau d'exécution SysVinit correspond au **redémarrage** ?

- **A.** 0
- **B.** 1
- **C.** 5
- **D.** 6

**Q8.** *(101.3)* Un arrêt a été programmé avec `shutdown -h +30`. Quelle commande l'annule ?

- **A.** `shutdown -a`
- **B.** `shutdown -c`
- **C.** `shutdown -k`
- **D.** `kill -9 1`

---

## Sujet 102 — Installation et gestion de paquets

**Q9.** *(102.1)* Quel répertoire ne doit **pas** être placé sur une partition séparée de la racine ?

- **A.** `/home`
- **B.** `/var`
- **C.** `/etc`
- **D.** `/boot`

**Q10.** *(102.1)* Avec LVM, quelle commande crée un **groupe de volumes** ?

- **A.** `pvcreate`
- **B.** `vgcreate`
- **C.** `lvcreate`
- **D.** `mkfs.lvm`

**Q11.** *(102.2)* Sur Debian, après avoir modifié `/etc/default/grub`, quelles commandes régénèrent la configuration de GRUB ? (Choisissez **deux** réponses.)

- **A.** `update-grub`
- **B.** `grub-mkconfig -o /boot/grub/grub.cfg`
- **C.** `grub-install /dev/sda`
- **D.** `vi /boot/grub/grub.cfg`
- **E.** `update-initramfs -u`

**Q12.** *(102.2)* Dans GRUB **Legacy**, à quelle partition correspond `(hd0,1)` ?

- **A.** `/dev/sda0`
- **B.** `/dev/sda1`
- **C.** `/dev/sda2`
- **D.** `/dev/sdb1`

**Q13.** *(102.3)* Quelle variable d'environnement indique des répertoires supplémentaires où chercher les bibliothèques partagées ?

- **A.** `PATH`
- **B.** `LD_LIBRARY_PATH`
- **C.** `LIBPATH`
- **D.** `LD_PRELOAD`

**Q14.** *(102.4)* Quelle commande indique quel paquet installé a fourni le fichier `/usr/bin/passwd` ?

- **A.** `dpkg -L /usr/bin/passwd`
- **B.** `dpkg -S /usr/bin/passwd`
- **C.** `apt-cache show /usr/bin/passwd`
- **D.** `dpkg -s /usr/bin/passwd`

**Q15.** *(102.4)* Dans la sortie de `dpkg -l`, que signifie l'état `rc` ?

- **A.** installé et configuré
- **B.** supprimé, mais ses fichiers de configuration sont restés
- **C.** à installer, dépendances manquantes
- **D.** bloqué (*hold*)

**Q16.** *(102.4)* Saisissez la commande (sans chemin ni option) qui relance les questions de configuration d'un paquet Debian **déjà installé**.

- Réponse : `______________`

**Q17.** *(102.5)* Quelle commande liste les fichiers installés par le paquet RPM `bash` ?

- **A.** `rpm -qi bash`
- **B.** `rpm -ql bash`
- **C.** `rpm -qf bash`
- **D.** `rpm -qpl bash`

**Q18.** *(102.5)* Dans quel répertoire sont décrits les dépôts utilisés par `yum` et `dnf` ?

- **A.** `/etc/apt/sources.list.d/`
- **B.** `/etc/yum.repos.d/`
- **C.** `/etc/zypp/repos.d/`
- **D.** `/var/lib/rpm/`

**Q19.** *(102.5)* Comment extraire le contenu d'un paquet `.rpm` **sans l'installer** ?

- **A.** `rpm -e paquet.rpm`
- **B.** `rpm2cpio paquet.rpm | cpio -idm`
- **C.** `rpm -Uvh --test paquet.rpm`
- **D.** `tar -xf paquet.rpm`

**Q20.** *(102.6)* Après le **clonage** d'une machine virtuelle Linux, quel fichier faut-il régénérer pour que le clone ait un identifiant système unique ?

- **A.** `/etc/hostname`
- **B.** `/etc/machine-id`
- **C.** `/etc/fstab`
- **D.** `/boot/grub/grub.cfg`

---

## Sujet 103 — Commandes GNU et Unix

**Q21.** *(103.1)* Quelle variable contient la liste des répertoires où le shell cherche les commandes ?

- **A.** `HOME`
- **B.** `PATH`
- **C.** `SHELL`
- **D.** `PWD`

**Q22.** *(103.1)* Quelle commande indique si `ls` est un alias, une commande interne ou un programme ?

- **A.** `which ls`
- **B.** `whereis ls`
- **C.** `type ls`
- **D.** `file ls`

**Q23.** *(103.1)* Qu'affiche `echo '$HOME'` ?

- **A.** `/home/stagiaire`
- **B.** `$HOME`
- **C.** une ligne vide
- **D.** une erreur

**Q24.** *(103.1)* Saisissez la commande interne (sans option) qui rend une variable visible par les programmes lancés depuis le shell.

- Réponse : `______________`

**Q25.** *(103.2)* Quelle commande affiche les lignes 11 à 20 du fichier `f` ?

- **A.** `head -n 20 f | tail -n 10`
- **B.** `tail -n 20 f | head -n 10`
- **C.** `head -n 11-20 f`
- **D.** `cut -n 11-20 f`

**Q26.** *(103.2)* Quelle chaîne compte le nombre d'occurrences de chaque ligne différente d'un fichier ?

- **A.** `uniq -c f`
- **B.** `sort f | uniq -c`
- **C.** `wc -l f | uniq`
- **D.** `sort -c f`

**Q27.** *(103.3)* Quelle option de `cp` conserve les droits, le propriétaire et les dates des fichiers copiés ?

- **A.** `-r`
- **B.** `-p`
- **C.** `-f`
- **D.** `-i`

**Q28.** *(103.3)* Quelle commande trouve les fichiers de `/var/log` modifiés **depuis moins de 7 jours** ?

- **A.** `find /var/log -mtime 7`
- **B.** `find /var/log -mtime +7`
- **C.** `find /var/log -mtime -7`
- **D.** `find /var/log -atime -7`

**Q29.** *(103.3)* Quelle commande crée l'archive `sauv.tar.bz2` du répertoire `docs`, compressée avec **bzip2** ?

- **A.** `tar -czf sauv.tar.bz2 docs`
- **B.** `tar -cjf sauv.tar.bz2 docs`
- **C.** `tar -cJf sauv.tar.bz2 docs`
- **D.** `tar -xjf sauv.tar.bz2 docs`

**Q30.** *(103.3)* Quelle commande crée en une seule fois l'arborescence `a/b/c`, même si `a` n'existe pas ?

- **A.** `mkdir a/b/c`
- **B.** `mkdir -p a/b/c`
- **C.** `mkdir -r a/b/c`
- **D.** `touch a/b/c`

**Q31.** *(103.4)* Quelles écritures envoient la sortie standard **et** la sortie d'erreur dans `log` ? (Choisissez **deux** réponses.)

- **A.** `cmd > log 2>&1`
- **B.** `cmd &> log`
- **C.** `cmd 2>&1 > log`
- **D.** `cmd | log`
- **E.** `cmd 2> log`

**Q32.** *(103.4)* Quelle commande lit l'entrée standard et l'écrit **à la fois** dans un fichier et sur la sortie standard ?

- **A.** `cat`
- **B.** `tee`
- **C.** `xargs`
- **D.** `split`

**Q33.** *(103.4)* Dans `find . -name '*.tmp' | xargs rm`, quel est le rôle de `xargs` ?

- **A.** filtrer les noms qui contiennent `.tmp`
- **B.** transformer les lignes reçues en **arguments** de `rm`
- **C.** supprimer les fichiers vides
- **D.** demander confirmation avant chaque suppression

**Q34.** *(103.4)* Après `ls /inexistant 2>&1 > f`, où apparaît le message d'erreur ?

- **A.** dans `f`
- **B.** à l'écran
- **C.** nulle part
- **D.** dans `/dev/null`

**Q35.** *(103.5)* Quel signal `kill` envoie-t-il quand aucun n'est précisé ?

- **A.** SIGKILL (9)
- **B.** SIGHUP (1)
- **C.** SIGTERM (15)
- **D.** SIGSTOP (19)

**Q36.** *(103.5)* Saisissez la commande (sans chemin ni option) qui lance un programme insensible à la déconnexion du terminal (signal SIGHUP).

- Réponse : `______________`

**Q37.** *(103.5)* Quelle commande ramène au **premier plan** la tâche numéro 2 du shell courant ?

- **A.** `bg %2`
- **B.** `fg %2`
- **C.** `jobs 2`
- **D.** `kill -CONT 2`

**Q38.** *(103.5)* Quelles commandes affichent les processus sous forme d'**arbre** parent/enfant ? (Choisissez **deux** réponses.)

- **A.** `pstree`
- **B.** `ps --forest`
- **C.** `top -t`
- **D.** `pgrep -t`
- **E.** `jobs -l`

**Q39.** *(103.6)* Quelle valeur de *nice* donne au processus la **plus haute** priorité ?

- **A.** 19
- **B.** 0
- **C.** −20
- **D.** 20

**Q40.** *(103.6)* Un utilisateur ordinaire lance `renice -n -5 -p 1234` sur l'un de ses processus, de valeur *nice* 0. Que se passe-t-il ?

- **A.** la priorité passe à −5
- **B.** la commande est refusée
- **C.** la priorité passe à 5
- **D.** le processus est redémarré

**Q41.** *(103.7)* Quelle option de `grep` affiche les lignes qui **ne** contiennent **pas** le motif ?

- **A.** `-i`
- **B.** `-v`
- **C.** `-c`
- **D.** `-n`

**Q42.** *(103.7)* Quelle expression régulière correspond à une ligne **vide** ?

- **A.** `^$`
- **B.** `$^`
- **C.** `.*`
- **D.** `^ $`

**Q43.** *(103.7)* Quelle commande remplace **toutes** les occurrences de `http` par `https` dans chaque ligne de `f`, sans modifier le fichier ?

- **A.** `sed 's/http/https/' f`
- **B.** `sed 's/http/https/g' f`
- **C.** `sed -i 's/http/https/g' f`
- **D.** `tr 'http' 'https' < f`

**Q44.** *(103.8)* Dans `vi`, en mode commande, quelles saisies enregistrent le fichier et quittent ? (Choisissez **deux** réponses.)

- **A.** `:wq`
- **B.** `ZZ`
- **C.** `:q!`
- **D.** `:w!`
- **E.** `Ctrl+X`

**Q45.** *(103.8)* Dans `vi`, quelle commande supprime la ligne courante ?

- **A.** `x`
- **B.** `dd`
- **C.** `dw`
- **D.** `D`

**Q46.** *(103.8)* Dans `vi`, comment rechercher `erreur` **vers l'avant** dans le fichier ?

- **A.** `?erreur`
- **B.** `/erreur`
- **C.** `:find erreur`
- **D.** `*erreur`

---

## Sujet 104 — Disques, systèmes de fichiers, FHS

**Q47.** *(104.1)* Quelles commandes créent un système de fichiers ext4 sur `/dev/sdb1` ? (Choisissez **deux** réponses.)

- **A.** `mkfs.ext4 /dev/sdb1`
- **B.** `mkfs -t ext4 /dev/sdb1`
- **C.** `fdisk -t ext4 /dev/sdb1`
- **D.** `mount -t ext4 /dev/sdb1`
- **E.** `tune2fs -j /dev/sdb1`

**Q48.** *(104.1)* Quel outil de partitionnement ne gère **que** les tables GPT ?

- **A.** `fdisk`
- **B.** `parted`
- **C.** `gdisk`
- **D.** `sfdisk`

**Q49.** *(104.2)* Quelle commande vérifie et répare un système de fichiers **XFS** démonté ?

- **A.** `fsck.xfs`
- **B.** `e2fsck`
- **C.** `xfs_repair`
- **D.** `xfs_fsr`

**Q50.** *(104.2)* Un disque n'accepte plus de nouveaux fichiers alors que `df -h` indique 40 % d'utilisation. Quelle commande vérifier en priorité ?

- **A.** `du -sh /`
- **B.** `df -i`
- **C.** `fsck -n`
- **D.** `lsblk -f`

**Q51.** *(104.3)* Que représente la **sixième** colonne d'une ligne de `/etc/fstab` ?

- **A.** les options de montage
- **B.** l'ordre de vérification par `fsck` au démarrage
- **C.** le type de système de fichiers
- **D.** la fréquence de sauvegarde par `dump`

**Q52.** *(104.3)* Quelle commande monte tous les systèmes de fichiers de `/etc/fstab` qui ne le sont pas encore (sauf ceux marqués `noauto`) ?

- **A.** `mount -a`
- **B.** `mount --all-fstab`
- **C.** `fsck -A`
- **D.** `systemctl mount`

**Q53.** *(104.3)* Quelle option de `/etc/fstab` permet à un utilisateur ordinaire de monter ce système de fichiers ?

- **A.** `defaults`
- **B.** `auto`
- **C.** `user`
- **D.** `rw`

**Q54.** *(104.5)* Quels droits donne `chmod 750 fichier` ?

- **A.** `rwxr-x---`
- **B.** `rwxrw----`
- **C.** `rw-r-x---`
- **D.** `rwxr-xr--`

**Q55.** *(104.5)* Avec un `umask` de `027`, quels droits reçoit un **fichier** nouvellement créé ?

- **A.** `rwxr-x---` (750)
- **B.** `rw-r-----` (640)
- **C.** `rw-r--r--` (644)
- **D.** `rw-rw----` (660)

**Q56.** *(104.5)* À quoi sert le **sticky bit** sur `/tmp` ?

- **A.** les fichiers créés appartiennent au groupe du répertoire
- **B.** seul le propriétaire d'un fichier peut le supprimer ou le renommer
- **C.** les programmes s'exécutent avec les droits de leur propriétaire
- **D.** les fichiers sont supprimés au redémarrage

**Q57.** *(104.6)* Quelle commande crée un lien **symbolique** nommé `raccourci` vers `/etc/hosts` ?

- **A.** `ln /etc/hosts raccourci`
- **B.** `ln -s /etc/hosts raccourci`
- **C.** `ln -s raccourci /etc/hosts`
- **D.** `cp -l /etc/hosts raccourci`

**Q58.** *(104.6)* Que ne peut **pas** faire un lien **physique** ? (Choisissez **deux** réponses.)

- **A.** pointer vers un répertoire
- **B.** pointer vers un fichier d'un autre système de fichiers
- **C.** survivre à la suppression du nom d'origine
- **D.** partager l'inode du fichier
- **E.** être créé par un utilisateur ordinaire

**Q59.** *(104.7)* Saisissez la commande (sans chemin ni option) qui met à jour la base de données utilisée par `locate`.

- Réponse : `______________`

**Q60.** *(104.7)* Selon le FHS, où installer un logiciel tiers livré en un seul bloc, indépendant de la distribution ?

- **A.** `/usr/bin`
- **B.** `/opt`
- **C.** `/srv`
- **D.** `/var/lib`

---

**Bonus.** Une fois le test corrigé, classe tes erreurs par objectif. Lesquels dois-tu retravailler en priorité ?
