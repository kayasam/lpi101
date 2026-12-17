---
title: "TP 15. Examen blanc LPI 101 — Correction"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/40-revision-examen-blanc"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="html" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/html/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 28 32"><path d="M2 2h24l-2 25-10 3-10-3Z" fill="#e44d26"/><path d="M14 5v22l7-2 2-20Z" fill="#f16529"/><path d="M7 8h15l-.3 3H11l.3 3h10l-.8 9-6.5 2-6.5-2-.4-5h3l.2 2.6 3.7 1 3.7-1 .3-3.6H8Z" fill="#fff"/></svg>
</span><span class="resource-label">HTML</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/40-revision-examen-blanc/tp/tp-15-examen-blanc-correction.md">↓ Télécharger le corrigé (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>
<nav class="exercise-resources" aria-label="Ressources du TP"><a href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp">Énoncé</a><a class="exercise-correction" href="https://kayasam.github.io/lpi101/lpi101/40-revision-examen-blanc/tp-corrigev2" aria-current="page">Corrigé</a></nav>

> Essaie chaque question avant d’ouvrir **Afficher la correction**. Chaque réponse se replie indépendamment.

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

> [!success]- Afficher la correction — Q1
> **Réponse : B — `lsmod`**
>
> `lsmod` met en forme `/proc/modules`. `modinfo` décrit **un** module, `lspci -k` montre le pilote de chaque carte PCI.
>
> *À revoir : chapitre 33.*

**Q2.** *(101.1)* Saisissez la commande (sans chemin ni option) qui charge un module **avec ses dépendances**.

- Réponse : `______________`

> [!success]- Afficher la correction — Q2
> **Réponse : `modprobe`**
>
> `modprobe` lit `modules.dep` et charge les dépendances dans l'ordre. `insmod` charge un seul fichier, sans dépendances.
>
> *À revoir : chapitre 33.*

**Q3.** *(101.2)* Dans quel fichier lit-on les paramètres passés au noyau lors du démarrage en cours ?

- **A.** `/etc/default/grub`
- **B.** `/boot/grub/grub.cfg`
- **C.** `/proc/cmdline`
- **D.** `/var/log/boot.log`

> [!success]- Afficher la correction — Q3
> **Réponse : C — `/proc/cmdline`**
>
> Les deux fichiers GRUB contiennent la configuration **prévue** ; `/proc/cmdline` montre ce que le noyau a **réellement** reçu.
>
> *À revoir : chapitre 35.*

**Q4.** *(101.2)* Quel est l'ordre correct des étapes du démarrage ?

- **A.** chargeur → BIOS/UEFI → noyau → init
- **B.** BIOS/UEFI → chargeur → noyau → initramfs → init
- **C.** BIOS/UEFI → noyau → chargeur → init
- **D.** BIOS/UEFI → init → chargeur → noyau

> [!success]- Afficher la correction — Q4
> **Réponse : B**
>
> Le micrologiciel lance le chargeur (GRUB), qui charge le noyau et l'initramfs ; l'initramfs monte la racine puis passe la main à `init` (PID 1).
>
> *À revoir : chapitre 35.*

**Q5.** *(101.2)* Quelles commandes affichent les messages du noyau ? (Choisissez **deux** réponses.)

- **A.** `dmesg`
- **B.** `journalctl -k`
- **C.** `lsmod`
- **D.** `uname -a`
- **E.** `systemctl status`

> [!success]- Afficher la correction — Q5
> **Réponse : A et B**
>
> `dmesg` lit le tampon du noyau ; `journalctl -k` filtre les messages du noyau dans le journal systemd.
>
> *À revoir : chapitres 34, 37.*

**Q6.** *(101.3)* Quelle commande fait passer le système **immédiatement** en mode multi-utilisateur sans interface graphique ?

- **A.** `systemctl set-default multi-user.target`
- **B.** `systemctl isolate multi-user.target`
- **C.** `systemctl start graphical.target`
- **D.** `systemctl enable multi-user.target`

> [!success]- Afficher la correction — Q6
> **Réponse : B**
>
> `isolate` change de cible **maintenant** ; `set-default` agit au **prochain** démarrage.
>
> *À revoir : chapitre 35.*

**Q7.** *(101.3)* Quel niveau d'exécution SysVinit correspond au **redémarrage** ?

- **A.** 0
- **B.** 1
- **C.** 5
- **D.** 6

> [!success]- Afficher la correction — Q7
> **Réponse : D — 6**
>
> 0 = arrêt, 1 = mono-utilisateur, 5 = graphique, 6 = redémarrage.
>
> *À revoir : chapitre 35.*

**Q8.** *(101.3)* Un arrêt a été programmé avec `shutdown -h +30`. Quelle commande l'annule ?

- **A.** `shutdown -a`
- **B.** `shutdown -c`
- **C.** `shutdown -k`
- **D.** `kill -9 1`

> [!success]- Afficher la correction — Q8
> **Réponse : B — `shutdown -c`**
>
> `-c` (*cancel*). `-k` envoie le message sans arrêter. Tuer le PID 1 provoquerait un *kernel panic*.
>
> *À revoir : chapitre 35.*

---

## Sujet 102 — Installation et gestion de paquets

**Q9.** *(102.1)* Quel répertoire ne doit **pas** être placé sur une partition séparée de la racine ?

- **A.** `/home`
- **B.** `/var`
- **C.** `/etc`
- **D.** `/boot`

> [!success]- Afficher la correction — Q9
> **Réponse : C — `/etc`**
>
> `/etc` contient `/etc/fstab` et toute la configuration nécessaire **pour monter** les autres partitions : il doit être disponible dès le début.
>
> *À revoir : chapitres 24, 25.*

**Q10.** *(102.1)* Avec LVM, quelle commande crée un **groupe de volumes** ?

- **A.** `pvcreate`
- **B.** `vgcreate`
- **C.** `lvcreate`
- **D.** `mkfs.lvm`

> [!success]- Afficher la correction — Q10
> **Réponse : B — `vgcreate`**
>
> PV (`pvcreate`) → **VG** (`vgcreate`) → LV (`lvcreate`).
>
> *À revoir : chapitre 26 et complément C02.*

**Q11.** *(102.2)* Sur Debian, après avoir modifié `/etc/default/grub`, quelles commandes régénèrent la configuration de GRUB ? (Choisissez **deux** réponses.)

- **A.** `update-grub`
- **B.** `grub-mkconfig -o /boot/grub/grub.cfg`
- **C.** `grub-install /dev/sda`
- **D.** `vi /boot/grub/grub.cfg`
- **E.** `update-initramfs -u`

> [!success]- Afficher la correction — Q11
> **Réponse : A et B**
>
> `update-grub` est un raccourci Debian de `grub-mkconfig -o /boot/grub/grub.cfg`. `grub-install` installe le **chargeur**, pas le menu.
>
> *À revoir : chapitre 38.*

**Q12.** *(102.2)* Dans GRUB **Legacy**, à quelle partition correspond `(hd0,1)` ?

- **A.** `/dev/sda0`
- **B.** `/dev/sda1`
- **C.** `/dev/sda2`
- **D.** `/dev/sdb1`

> [!success]- Afficher la correction — Q12
> **Réponse : C — `/dev/sda2`**
>
> En GRUB Legacy, disques **et** partitions sont comptés à partir de 0. En GRUB 2, `(hd0,1)` serait `sda1`.
>
> *À revoir : chapitre 38.*

**Q13.** *(102.3)* Quelle variable d'environnement indique des répertoires supplémentaires où chercher les bibliothèques partagées ?

- **A.** `PATH`
- **B.** `LD_LIBRARY_PATH`
- **C.** `LIBPATH`
- **D.** `LD_PRELOAD`

> [!success]- Afficher la correction — Q13
> **Réponse : B — `LD_LIBRARY_PATH`**
>
> `LD_LIBRARY_PATH` est consulté **avant** le cache `/etc/ld.so.cache`. Pour une configuration durable : `/etc/ld.so.conf.d/` + `ldconfig`.
>
> *À revoir : chapitre 32.*

**Q14.** *(102.4)* Quelle commande indique quel paquet installé a fourni le fichier `/usr/bin/passwd` ?

- **A.** `dpkg -L /usr/bin/passwd`
- **B.** `dpkg -S /usr/bin/passwd`
- **C.** `apt-cache show /usr/bin/passwd`
- **D.** `dpkg -s /usr/bin/passwd`

> [!success]- Afficher la correction — Q14
> **Réponse : B — `dpkg -S`**
>
> `-S` (*search*) : fichier → paquet. `-L` : paquet → fichiers. `-s` : état d'un paquet.
>
> *À revoir : chapitre 30.*

**Q15.** *(102.4)* Dans la sortie de `dpkg -l`, que signifie l'état `rc` ?

- **A.** installé et configuré
- **B.** supprimé, mais ses fichiers de configuration sont restés
- **C.** à installer, dépendances manquantes
- **D.** bloqué (*hold*)

> [!success]- Afficher la correction — Q15
> **Réponse : B**
>
> `r` = *remove* demandé, `c` = seuls les fichiers de **c**onfiguration restent. Un `purge` termine le ménage.
>
> *À revoir : chapitre 30.*

**Q16.** *(102.4)* Saisissez la commande (sans chemin ni option) qui relance les questions de configuration d'un paquet Debian **déjà installé**.

- Réponse : `______________`

> [!success]- Afficher la correction — Q16
> **Réponse : `dpkg-reconfigure`**
>
> Exemple : `sudo dpkg-reconfigure tzdata`.
>
> *À revoir : chapitre 30.*

**Q17.** *(102.5)* Quelle commande liste les fichiers installés par le paquet RPM `bash` ?

- **A.** `rpm -qi bash`
- **B.** `rpm -ql bash`
- **C.** `rpm -qf bash`
- **D.** `rpm -qpl bash`

> [!success]- Afficher la correction — Q17
> **Réponse : B — `rpm -ql`**
>
> `-qi` : informations ; `-qf` : paquet d'un **fichier** ; `-qpl` : contenu d'un **fichier `.rpm`**.
>
> *À revoir : chapitre 31.*

**Q18.** *(102.5)* Dans quel répertoire sont décrits les dépôts utilisés par `yum` et `dnf` ?

- **A.** `/etc/apt/sources.list.d/`
- **B.** `/etc/yum.repos.d/`
- **C.** `/etc/zypp/repos.d/`
- **D.** `/var/lib/rpm/`

> [!success]- Afficher la correction — Q18
> **Réponse : B — `/etc/yum.repos.d/`**
>
> `/etc/zypp/repos.d/` est celui de `zypper` (SUSE) ; `/var/lib/rpm/` contient la base des paquets installés.
>
> *À revoir : chapitre 31.*

**Q19.** *(102.5)* Comment extraire le contenu d'un paquet `.rpm` **sans l'installer** ?

- **A.** `rpm -e paquet.rpm`
- **B.** `rpm2cpio paquet.rpm | cpio -idm`
- **C.** `rpm -Uvh --test paquet.rpm`
- **D.** `tar -xf paquet.rpm`

> [!success]- Afficher la correction — Q19
> **Réponse : B**
>
> `rpm2cpio` convertit le paquet en archive `cpio`, que `cpio -i` extrait dans le répertoire courant.
>
> *À revoir : chapitre 31.*

**Q20.** *(102.6)* Après le **clonage** d'une machine virtuelle Linux, quel fichier faut-il régénérer pour que le clone ait un identifiant système unique ?

- **A.** `/etc/hostname`
- **B.** `/etc/machine-id`
- **C.** `/etc/fstab`
- **D.** `/boot/grub/grub.cfg`

> [!success]- Afficher la correction — Q20
> **Réponse : B — `/etc/machine-id`**
>
> Le nom d'hôte, les clés SSH et l'adresse MAC sont aussi à changer, mais l'**identifiant de machine** est dans `/etc/machine-id`.
>
> *À revoir : chapitre 05.*

---

## Sujet 103 — Commandes GNU et Unix

**Q21.** *(103.1)* Quelle variable contient la liste des répertoires où le shell cherche les commandes ?

- **A.** `HOME`
- **B.** `PATH`
- **C.** `SHELL`
- **D.** `PWD`

> [!success]- Afficher la correction — Q21
> **Réponse : B — `PATH`**
>
> Répertoires séparés par `:`, parcourus dans l'ordre.
>
> *À revoir : chapitre 14.*

**Q22.** *(103.1)* Quelle commande indique si `ls` est un alias, une commande interne ou un programme ?

- **A.** `which ls`
- **B.** `whereis ls`
- **C.** `type ls`
- **D.** `file ls`

> [!success]- Afficher la correction — Q22
> **Réponse : C — `type`**
>
> `which` ne voit pas les alias et les commandes internes ; `type` connaît tous les cas.
>
> *À revoir : chapitres 14, 11.*

**Q23.** *(103.1)* Qu'affiche `echo '$HOME'` ?

- **A.** `/home/stagiaire`
- **B.** `$HOME`
- **C.** une ligne vide
- **D.** une erreur

> [!success]- Afficher la correction — Q23
> **Réponse : B — `$HOME`**
>
> Entre apostrophes, **rien** n'est interprété. Entre guillemets doubles, `$HOME` serait remplacé.
>
> *À revoir : chapitre 14.*

**Q24.** *(103.1)* Saisissez la commande interne (sans option) qui rend une variable visible par les programmes lancés depuis le shell.

- Réponse : `______________`

> [!success]- Afficher la correction — Q24
> **Réponse : `export`**
>
> Une variable non exportée reste propre au shell courant.
>
> *À revoir : chapitre 14.*

**Q25.** *(103.2)* Quelle commande affiche les lignes 11 à 20 du fichier `f` ?

- **A.** `head -n 20 f | tail -n 10`
- **B.** `tail -n 20 f | head -n 10`
- **C.** `head -n 11-20 f`
- **D.** `cut -n 11-20 f`

> [!success]- Afficher la correction — Q25
> **Réponse : A**
>
> `head -n 20` garde les 20 premières, `tail -n 10` les 10 dernières de celles-ci. Autre forme : `sed -n '11,20p' f`.
>
> *À revoir : chapitre 16.*

**Q26.** *(103.2)* Quelle chaîne compte le nombre d'occurrences de chaque ligne différente d'un fichier ?

- **A.** `uniq -c f`
- **B.** `sort f | uniq -c`
- **C.** `wc -l f | uniq`
- **D.** `sort -c f`

> [!success]- Afficher la correction — Q26
> **Réponse : B**
>
> `uniq` ne fusionne que les doublons **consécutifs** : il faut trier d'abord.
>
> *À revoir : chapitre 16.*

**Q27.** *(103.3)* Quelle option de `cp` conserve les droits, le propriétaire et les dates des fichiers copiés ?

- **A.** `-r`
- **B.** `-p`
- **C.** `-f`
- **D.** `-i`

> [!success]- Afficher la correction — Q27
> **Réponse : B — `-p`**
>
> `-p` (*preserve*). `-a` (archive) = `-p` + récursif + liens. `-r` : récursif seulement.
>
> *À revoir : chapitre 10.*

**Q28.** *(103.3)* Quelle commande trouve les fichiers de `/var/log` modifiés **depuis moins de 7 jours** ?

- **A.** `find /var/log -mtime 7`
- **B.** `find /var/log -mtime +7`
- **C.** `find /var/log -mtime -7`
- **D.** `find /var/log -atime -7`

> [!success]- Afficher la correction — Q28
> **Réponse : C**
>
> `-7` = moins de 7 jours, `+7` = plus de 7 jours, `7` = exactement. `-atime` porte sur le dernier **accès**.
>
> *À revoir : chapitre 11.*

**Q29.** *(103.3)* Quelle commande crée l'archive `sauv.tar.bz2` du répertoire `docs`, compressée avec **bzip2** ?

- **A.** `tar -czf sauv.tar.bz2 docs`
- **B.** `tar -cjf sauv.tar.bz2 docs`
- **C.** `tar -cJf sauv.tar.bz2 docs`
- **D.** `tar -xjf sauv.tar.bz2 docs`

> [!success]- Afficher la correction — Q29
> **Réponse : B — `-j`**
>
> `-z` gzip, **`-j` bzip2**, `-J` xz ; `-c` créer, `-x` extraire.
>
> *À revoir : chapitre 13.*

**Q30.** *(103.3)* Quelle commande crée en une seule fois l'arborescence `a/b/c`, même si `a` n'existe pas ?

- **A.** `mkdir a/b/c`
- **B.** `mkdir -p a/b/c`
- **C.** `mkdir -r a/b/c`
- **D.** `touch a/b/c`

> [!success]- Afficher la correction — Q30
> **Réponse : B — `mkdir -p`**
>
> `-p` (*parents*) crée les répertoires intermédiaires et ne se plaint pas s'ils existent.
>
> *À revoir : chapitre 10.*

**Q31.** *(103.4)* Quelles écritures envoient la sortie standard **et** la sortie d'erreur dans `log` ? (Choisissez **deux** réponses.)

- **A.** `cmd > log 2>&1`
- **B.** `cmd &> log`
- **C.** `cmd 2>&1 > log`
- **D.** `cmd | log`
- **E.** `cmd 2> log`

> [!success]- Afficher la correction — Q31
> **Réponse : A et B**
>
> `2>&1 > log` laisse les erreurs à l'écran : `2>&1` copie la destination de 1 **avant** qu'elle ne change.
>
> *À revoir : chapitre 15.*

**Q32.** *(103.4)* Quelle commande lit l'entrée standard et l'écrit **à la fois** dans un fichier et sur la sortie standard ?

- **A.** `cat`
- **B.** `tee`
- **C.** `xargs`
- **D.** `split`

> [!success]- Afficher la correction — Q32
> **Réponse : B — `tee`**
>
> Comme un raccord en T. `tee -a` ajoute au lieu d'écraser.
>
> *À revoir : chapitre 15.*

**Q33.** *(103.4)* Dans `find . -name '*.tmp' | xargs rm`, quel est le rôle de `xargs` ?

- **A.** filtrer les noms qui contiennent `.tmp`
- **B.** transformer les lignes reçues en **arguments** de `rm`
- **C.** supprimer les fichiers vides
- **D.** demander confirmation avant chaque suppression

> [!success]- Afficher la correction — Q33
> **Réponse : B**
>
> `rm` ne lit pas l'entrée standard : `xargs` construit la ligne de commande. Avec des espaces dans les noms : `find -print0 | xargs -0`.
>
> *À revoir : chapitre 15.*

**Q34.** *(103.4)* Après `ls /inexistant 2>&1 > f`, où apparaît le message d'erreur ?

- **A.** dans `f`
- **B.** à l'écran
- **C.** nulle part
- **D.** dans `/dev/null`

> [!success]- Afficher la correction — Q34
> **Réponse : B — à l'écran**
>
> Au moment de `2>&1`, la sortie standard pointe encore vers l'écran : l'erreur y reste. Ensuite seulement, 1 est redirigé vers `f`.
>
> *À revoir : chapitre 15.*

**Q35.** *(103.5)* Quel signal `kill` envoie-t-il quand aucun n'est précisé ?

- **A.** SIGKILL (9)
- **B.** SIGHUP (1)
- **C.** SIGTERM (15)
- **D.** SIGSTOP (19)

> [!success]- Afficher la correction — Q35
> **Réponse : C — SIGTERM (15)**
>
> SIGTERM demande poliment au processus de se terminer ; SIGKILL (9) l'arrête de force.
>
> *À revoir : chapitre 22.*

**Q36.** *(103.5)* Saisissez la commande (sans chemin ni option) qui lance un programme insensible à la déconnexion du terminal (signal SIGHUP).

- Réponse : `______________`

> [!success]- Afficher la correction — Q36
> **Réponse : `nohup`**
>
> La sortie est envoyée dans `nohup.out` si elle n'est pas redirigée. `screen` et `tmux` sont d'autres solutions.
>
> *À revoir : chapitre 22.*

**Q37.** *(103.5)* Quelle commande ramène au **premier plan** la tâche numéro 2 du shell courant ?

- **A.** `bg %2`
- **B.** `fg %2`
- **C.** `jobs 2`
- **D.** `kill -CONT 2`

> [!success]- Afficher la correction — Q37
> **Réponse : B — `fg %2`**
>
> `jobs` liste les tâches, `bg` relance en arrière-plan, `fg` au premier plan. `%2` = tâche 2 (pas le PID 2).
>
> *À revoir : chapitre 22.*

**Q38.** *(103.5)* Quelles commandes affichent les processus sous forme d'**arbre** parent/enfant ? (Choisissez **deux** réponses.)

- **A.** `pstree`
- **B.** `ps --forest`
- **C.** `top -t`
- **D.** `pgrep -t`
- **E.** `jobs -l`

> [!success]- Afficher la correction — Q38
> **Réponse : A et B**
>
> `pstree` et `ps --forest` (souvent `ps -ef --forest` ou `ps axf`).
>
> *À revoir : chapitre 22.*

**Q39.** *(103.6)* Quelle valeur de *nice* donne au processus la **plus haute** priorité ?

- **A.** 19
- **B.** 0
- **C.** −20
- **D.** 20

> [!success]- Afficher la correction — Q39
> **Réponse : C — −20**
>
> La plage va de −20 (le moins « gentil », donc prioritaire) à 19.
>
> *À revoir : chapitre 23.*

**Q40.** *(103.6)* Un utilisateur ordinaire lance `renice -n -5 -p 1234` sur l'un de ses processus, de valeur *nice* 0. Que se passe-t-il ?

- **A.** la priorité passe à −5
- **B.** la commande est refusée
- **C.** la priorité passe à 5
- **D.** le processus est redémarré

> [!success]- Afficher la correction — Q40
> **Réponse : B**
>
> Seul root peut **diminuer** la valeur *nice* (augmenter la priorité). Un utilisateur peut seulement l'augmenter.
>
> *À revoir : chapitre 23.*

**Q41.** *(103.7)* Quelle option de `grep` affiche les lignes qui **ne** contiennent **pas** le motif ?

- **A.** `-i`
- **B.** `-v`
- **C.** `-c`
- **D.** `-n`

> [!success]- Afficher la correction — Q41
> **Réponse : B — `-v`**
>
> `-i` ignore la casse, `-c` compte, `-n` numérote.
>
> *À revoir : chapitre 17.*

**Q42.** *(103.7)* Quelle expression régulière correspond à une ligne **vide** ?

- **A.** `^$`
- **B.** `$^`
- **C.** `.*`
- **D.** `^ $`

> [!success]- Afficher la correction — Q42
> **Réponse : A — `^$`**
>
> Le début (`^`) suivi immédiatement de la fin (`$`). `.*` correspond à **toutes** les lignes.
>
> *À revoir : chapitre 17.*

**Q43.** *(103.7)* Quelle commande remplace **toutes** les occurrences de `http` par `https` dans chaque ligne de `f`, sans modifier le fichier ?

- **A.** `sed 's/http/https/' f`
- **B.** `sed 's/http/https/g' f`
- **C.** `sed -i 's/http/https/g' f`
- **D.** `tr 'http' 'https' < f`

> [!success]- Afficher la correction — Q43
> **Réponse : B**
>
> Sans `g`, seule la première occurrence de chaque ligne est remplacée. `-i` modifierait le fichier. `tr` remplace des caractères, pas des mots.
>
> *À revoir : chapitre 17.*

**Q44.** *(103.8)* Dans `vi`, en mode commande, quelles saisies enregistrent le fichier et quittent ? (Choisissez **deux** réponses.)

- **A.** `:wq`
- **B.** `ZZ`
- **C.** `:q!`
- **D.** `:w!`
- **E.** `Ctrl+X`

> [!success]- Afficher la correction — Q44
> **Réponse : A et B**
>
> `:q!` quitte **sans** enregistrer ; `:w!` enregistre sans quitter ; `Ctrl+X` est le raccourci de `nano`.
>
> *À revoir : chapitre 18.*

**Q45.** *(103.8)* Dans `vi`, quelle commande supprime la ligne courante ?

- **A.** `x`
- **B.** `dd`
- **C.** `dw`
- **D.** `D`

> [!success]- Afficher la correction — Q45
> **Réponse : B — `dd`**
>
> `x` supprime un caractère, `dw` un mot, `D` la fin de la ligne.
>
> *À revoir : chapitre 18.*

**Q46.** *(103.8)* Dans `vi`, comment rechercher `erreur` **vers l'avant** dans le fichier ?

- **A.** `?erreur`
- **B.** `/erreur`
- **C.** `:find erreur`
- **D.** `*erreur`

> [!success]- Afficher la correction — Q46
> **Réponse : B — `/erreur`**
>
> `?` cherche vers l'arrière ; `n` passe à l'occurrence suivante.
>
> *À revoir : chapitre 18.*

---

## Sujet 104 — Disques, systèmes de fichiers, FHS

**Q47.** *(104.1)* Quelles commandes créent un système de fichiers ext4 sur `/dev/sdb1` ? (Choisissez **deux** réponses.)

- **A.** `mkfs.ext4 /dev/sdb1`
- **B.** `mkfs -t ext4 /dev/sdb1`
- **C.** `fdisk -t ext4 /dev/sdb1`
- **D.** `mount -t ext4 /dev/sdb1`
- **E.** `tune2fs -j /dev/sdb1`

> [!success]- Afficher la correction — Q47
> **Réponse : A et B**
>
> `mkfs -t ext4` appelle `mkfs.ext4`. `mount -t` monte, `tune2fs -j` ajoute un journal à un ext2 existant.
>
> *À revoir : chapitre 26.*

**Q48.** *(104.1)* Quel outil de partitionnement ne gère **que** les tables GPT ?

- **A.** `fdisk`
- **B.** `parted`
- **C.** `gdisk`
- **D.** `sfdisk`

> [!success]- Afficher la correction — Q48
> **Réponse : C — `gdisk`**
>
> `fdisk` et `parted` gèrent MBR et GPT.
>
> *À revoir : chapitre 26.*

**Q49.** *(104.2)* Quelle commande vérifie et répare un système de fichiers **XFS** démonté ?

- **A.** `fsck.xfs`
- **B.** `e2fsck`
- **C.** `xfs_repair`
- **D.** `xfs_fsr`

> [!success]- Afficher la correction — Q49
> **Réponse : C — `xfs_repair`**
>
> `fsck.xfs` ne fait rien ; `xfs_fsr` défragmente ; `e2fsck` est pour ext2/3/4.
>
> *À revoir : chapitre 29.*

**Q50.** *(104.2)* Un disque n'accepte plus de nouveaux fichiers alors que `df -h` indique 40 % d'utilisation. Quelle commande vérifier en priorité ?

- **A.** `du -sh /`
- **B.** `df -i`
- **C.** `fsck -n`
- **D.** `lsblk -f`

> [!success]- Afficher la correction — Q50
> **Réponse : B — `df -i`**
>
> Plus d'**inodes** libres : chaque fichier en consomme un, quelle que soit sa taille.
>
> *À revoir : chapitre 28.*

**Q51.** *(104.3)* Que représente la **sixième** colonne d'une ligne de `/etc/fstab` ?

- **A.** les options de montage
- **B.** l'ordre de vérification par `fsck` au démarrage
- **C.** le type de système de fichiers
- **D.** la fréquence de sauvegarde par `dump`

> [!success]- Afficher la correction — Q51
> **Réponse : B**
>
> `1` pour la racine, `2` pour les autres, `0` pour ne jamais vérifier. La 5ᵉ colonne est `dump`.
>
> *À revoir : chapitre 27.*

**Q52.** *(104.3)* Quelle commande monte tous les systèmes de fichiers de `/etc/fstab` qui ne le sont pas encore (sauf ceux marqués `noauto`) ?

- **A.** `mount -a`
- **B.** `mount --all-fstab`
- **C.** `fsck -A`
- **D.** `systemctl mount`

> [!success]- Afficher la correction — Q52
> **Réponse : A — `mount -a`**
>
> À lancer après chaque modification de `fstab`, pour détecter une erreur avant le redémarrage.
>
> *À revoir : chapitre 27.*

**Q53.** *(104.3)* Quelle option de `/etc/fstab` permet à un utilisateur ordinaire de monter ce système de fichiers ?

- **A.** `defaults`
- **B.** `auto`
- **C.** `user`
- **D.** `rw`

> [!success]- Afficher la correction — Q53
> **Réponse : C — `user`**
>
> `user` implique aussi `noexec`, `nosuid` et `nodev`. `users` permet en plus à n'importe qui de le démonter.
>
> *À revoir : chapitre 27.*

**Q54.** *(104.5)* Quels droits donne `chmod 750 fichier` ?

- **A.** `rwxr-x---`
- **B.** `rwxrw----`
- **C.** `rw-r-x---`
- **D.** `rwxr-xr--`

> [!success]- Afficher la correction — Q54
> **Réponse : A — `rwxr-x---`**
>
> 7 = rwx (4+2+1), 5 = r-x (4+1), 0 = ---.
>
> *À revoir : chapitre 20.*

**Q55.** *(104.5)* Avec un `umask` de `027`, quels droits reçoit un **fichier** nouvellement créé ?

- **A.** `rwxr-x---` (750)
- **B.** `rw-r-----` (640)
- **C.** `rw-r--r--` (644)
- **D.** `rw-rw----` (660)

> [!success]- Afficher la correction — Q55
> **Réponse : B — 640**
>
> Les fichiers partent de 666 ; le masque retire w au groupe et tout aux autres : `rw-r-----`. Un répertoire aurait 750.
>
> *À revoir : chapitre 21.*

**Q56.** *(104.5)* À quoi sert le **sticky bit** sur `/tmp` ?

- **A.** les fichiers créés appartiennent au groupe du répertoire
- **B.** seul le propriétaire d'un fichier peut le supprimer ou le renommer
- **C.** les programmes s'exécutent avec les droits de leur propriétaire
- **D.** les fichiers sont supprimés au redémarrage

> [!success]- Afficher la correction — Q56
> **Réponse : B**
>
> Le droit `w` sur le répertoire permettrait sinon à chacun de supprimer les fichiers des autres. A décrit le SGID sur un répertoire, C le SUID.
>
> *À revoir : chapitre 21.*

**Q57.** *(104.6)* Quelle commande crée un lien **symbolique** nommé `raccourci` vers `/etc/hosts` ?

- **A.** `ln /etc/hosts raccourci`
- **B.** `ln -s /etc/hosts raccourci`
- **C.** `ln -s raccourci /etc/hosts`
- **D.** `cp -l /etc/hosts raccourci`

> [!success]- Afficher la correction — Q57
> **Réponse : B**
>
> L'ordre est toujours **cible, puis nom du lien** (comme `cp source destination`). Sans `-s`, c'est un lien physique.
>
> *À revoir : chapitre 12.*

**Q58.** *(104.6)* Que ne peut **pas** faire un lien **physique** ? (Choisissez **deux** réponses.)

- **A.** pointer vers un répertoire
- **B.** pointer vers un fichier d'un autre système de fichiers
- **C.** survivre à la suppression du nom d'origine
- **D.** partager l'inode du fichier
- **E.** être créé par un utilisateur ordinaire

> [!success]- Afficher la correction — Q58
> **Réponse : A et B**
>
> Un lien physique est un second nom pour le **même inode**, qui n'existe que dans **son** système de fichiers. Il survit à la suppression de l'autre nom.
>
> *À revoir : chapitre 12.*

**Q59.** *(104.7)* Saisissez la commande (sans chemin ni option) qui met à jour la base de données utilisée par `locate`.

- Réponse : `______________`

> [!success]- Afficher la correction — Q59
> **Réponse : `updatedb`**
>
> À lancer avec `sudo`. `locate` ne voit pas les fichiers créés depuis la dernière mise à jour.
>
> *À revoir : chapitre 11.*

**Q60.** *(104.7)* Selon le FHS, où installer un logiciel tiers livré en un seul bloc, indépendant de la distribution ?

- **A.** `/usr/bin`
- **B.** `/opt`
- **C.** `/srv`
- **D.** `/var/lib`

> [!success]- Afficher la correction — Q60
> **Réponse : B — `/opt`**
>
> `/usr/bin` appartient au gestionnaire de paquets ; `/srv` contient les données servies ; `/var/lib` l'état des applications.
>
> *À revoir : chapitre 24.*

---

**Bonus.** Une fois le test corrigé, classe tes erreurs par objectif. Lesquels dois-tu retravailler en priorité ?

> [!success]- Afficher la correction — Bonus
> Utilise le barème ci-dessous et la colonne « Ch. » de la fiche de révision du chapitre 40 :
> chaque objectif y renvoie aux chapitres à relire. Priorité aux objectifs de **poids 4**
> (103.1, 103.3, 103.4, 103.5) : une faiblesse y coûte 4 questions.

## Calculer son score

> [!success]- Afficher le barème
> Compte tes bonnes réponses (une question à choix multiples n'est juste que si **toutes**
> les bonnes réponses, et elles seules, sont cochées).
>
> | Bonnes réponses | Niveau | Conseil |
> |---|---|---|
> | 50 à 60 | prêt | passe l'examen sans attendre |
> | 42 à 49 | presque | revois les chapitres de tes erreurs, puis refais ce test |
> | 35 à 41 | limite | l'examen se joue autour de 40 bonnes réponses : retravaille les objectifs de poids 3 et 4 |
> | moins de 35 | pas encore | reprends les TP des chapitres concernés avant de repasser un examen blanc |
>
> Le score officiel (200 à 800, réussite à 500) n'est pas une simple proportion : environ
> **65 à 70 %** de bonnes réponses suffisent en général, mais vise plus haut pour garder de la
> marge.
>
> Pour chaque erreur, note l'**objectif** : trois erreurs sur le même objectif désignent le
> chapitre à relire en priorité.
