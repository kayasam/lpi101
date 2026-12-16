---
title: "TP 11. Se connecter et transférer avec SSH — Correction"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/39-ssh"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/39-ssh/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/39-ssh/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/39-ssh/tp/tp-11-ssh-correction.md">↓ Télécharger le corrigé (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>
<nav class="exercise-resources" aria-label="Ressources du TP"><a href="https://kayasam.github.io/lpi101/lpi101/39-ssh/tp">Énoncé</a><a class="exercise-correction" href="https://kayasam.github.io/lpi101/lpi101/39-ssh/tp-corrigev2" aria-current="page">Corrigé</a></nav>

> Essaie chaque question avant d’ouvrir **Afficher la correction**. Chaque réponse se replie indépendamment.

> Durée estimée : 45 min

> Chapitres associés : [39. Se connecter à distance avec SSH](https://kayasam.github.io/lpi101/lpi101/39-ssh/)

---

## Objectifs

- Distinguer client, serveur et clé d’hôte.
- Installer une clé publique puis tester l’authentification.
- Transférer un fichier et vérifier le résultat.

## Avant de commencer

Pour être autonome avec une seule VM, cet atelier utilise d’abord la VM comme client et comme serveur via 127.0.0.1. Le compte doit avoir un mot de passe connu pour ssh-copy-id. Le dernier exercice transpose au poste physique. La clé sans phrase de passe créée ici est dédiée à ce laboratoire ; en usage habituel, protéger la clé privée. Ne désactive pas l’authentification par mot de passe du serveur pendant cet atelier.

**Préparation fournie :**

```bash
sudo apt update
sudo apt install openssh-client openssh-server
sudo systemctl start ssh
mkdir -p ~/lpi101-tp/tp11
cd ~/lpi101-tp/tp11
```

---

## Partie A — Identifier les interlocuteurs (10 min)

**A1.** Affiche l’état du serveur et l’empreinte de sa clé d’hôte Ed25519. Quel secret ne doit pas être partagé ?

> [!success]- Afficher la correction — A1
> ```bash
> systemctl is-active ssh
> sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
> ```
>
> La clé publique et son empreinte servent à vérifier le serveur. Sa clé privée ne se partage pas. 127.0.0.1 désigne ici la VM elle-même.

**A2.** Établis une première connexion locale et compare l’empreinte affichée avant de l’accepter. Quitte ensuite la session distante.

> [!success]- Afficher la correction — A2
> ```bash
> ssh -o UserKnownHostsFile="$HOME/lpi101-tp/tp11/known_hosts" "$(id -un)@127.0.0.1"
> ```
>
> Vérifier la même clé d’hôte Ed25519, puis accepter et fournir le mot de passe du compte. Taper exit dans la session ouverte. La clé d’hôte identifie le serveur, pas l’utilisateur.

---

## Partie B — Installer une clé utilisateur (20 min)

**B1.** Génère une clé Ed25519 dédiée `cle_labo` dans le dossier du TP. Identifie la clé privée et la clé publique.

> [!success]- Afficher la correction — B1
> ```bash
> ssh-keygen -t ed25519 -f "$HOME/lpi101-tp/tp11/cle_labo" -N ''
> ls -l "$HOME/lpi101-tp/tp11/cle_labo"*
> ```
>
> La clé privée est cle_labo ; la publique se termine en .pub. `-N` vide est choisi uniquement pour la clé jetable de ce laboratoire. Si ces fichiers existent déjà, choisir un autre nom plutôt que les écraser.

**B2.** Installe uniquement la clé publique sur le compte serveur avec ssh-copy-id, puis vérifie une commande distante sans mot de passe du compte.

> [!success]- Afficher la correction — B2
> ```bash
> ssh-copy-id -i "$HOME/lpi101-tp/tp11/cle_labo.pub" -o UserKnownHostsFile="$HOME/lpi101-tp/tp11/known_hosts" "$(id -un)@127.0.0.1"
> ssh -i "$HOME/lpi101-tp/tp11/cle_labo" -o IdentitiesOnly=yes -o UserKnownHostsFile="$HOME/lpi101-tp/tp11/known_hosts" "$(id -un)@127.0.0.1" whoami
> ```
>
> ssh-copy-id demande normalement le mot de passe pour ajouter la clé publique à authorized_keys. La seconde commande doit afficher ton compte. La copie de la clé privée sur le serveur n’est jamais nécessaire.

**B3.** Teste explicitement l’authentification par clé en interdisant le dialogue de mot de passe du client.

> [!success]- Afficher la correction — B3
> ```bash
> ssh -i "$HOME/lpi101-tp/tp11/cle_labo" -o BatchMode=yes -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -o UserKnownHostsFile="$HOME/lpi101-tp/tp11/known_hosts" "$(id -un)@127.0.0.1" 'printf "Cle-LPI101-OK\n"'
> ```
>
> BatchMode provoque un échec plutôt qu’un dialogue si la clé ne suffit pas. La confiance dans la clé d’hôte doit avoir été établie à la partie A.

---

## Partie C — Transférer et transposer (15 min)

**C1.** Crée un fichier local `message.txt`, transfère-le vers `/tmp/lpi101-message.txt` du serveur et compare les deux contenus.

> [!success]- Afficher la correction — C1
> ```bash
> printf 'Transfert SSH LPI101\n' > message.txt
> scp -i "$HOME/lpi101-tp/tp11/cle_labo" -o IdentitiesOnly=yes -o UserKnownHostsFile="$HOME/lpi101-tp/tp11/known_hosts" message.txt "$(id -un)@127.0.0.1:/tmp/lpi101-message.txt"
> cmp message.txt /tmp/lpi101-message.txt
> ```
>
> Le client et le serveur sont ici la même VM : les deux fichiers restent distincts. Avec deux machines, la comparaison se ferait après lecture ou récupération du fichier distant.

**C2.** Depuis le poste physique, comment adapter la première connexion ? Quelles informations changent ?

> [!success]- Afficher la correction — C2
> Utiliser `ssh compte@adresse_de_la_VM` depuis PowerShell ou un terminal Linux avec un client installé. Le compte et l’adresse viennent de la VM et du réseau de la salle. Le fichier de clés du poste client est distinct de celui de la VM ; la clé privée reste sur le client qui l’utilise.

**C3.** Retire seulement la clé publique de laboratoire d’authorized_keys et le fichier temporaire transféré.

> [!success]- Afficher la correction — C3
> ```bash
> cle_publique=$(cat "$HOME/lpi101-tp/tp11/cle_labo.pub")
> awk -v cle="$cle_publique" '$0 != cle' "$HOME/.ssh/authorized_keys" > "$HOME/lpi101-tp/tp11/authorized_keys.nettoye"
> cat "$HOME/lpi101-tp/tp11/authorized_keys.nettoye" > "$HOME/.ssh/authorized_keys"
> chmod 600 "$HOME/.ssh/authorized_keys"
> rm /tmp/lpi101-message.txt
> ```
>
> Le filtrage retire la ligne exacte ajoutée par ce TP et conserve les autres clés. Les fichiers cle_labo restent dans le dossier du TP ; ne les réutilise pas pour un autre usage.
