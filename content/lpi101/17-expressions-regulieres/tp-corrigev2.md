---
title: "TP 04. Analyser un petit journal de support — Correction"
---

<nav class="chapter-resources" aria-label="Ressources du chapitre" data-course-key="lpi101/17-expressions-regulieres"><div class="resource-buttons"><a class="resource-button" data-resource-kind="markdown" href="https://kayasam.github.io/lpi101/lpi101/17-expressions-regulieres/"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 24"><rect x="1" y="1" width="30" height="22" rx="3" fill="none" stroke="#34495e" stroke-width="2"/><path d="M5 18V6h3l4 5 4-5h3v12h-3v-7l-4 5-4-5v7Z" fill="#34495e"/><path d="M23 6h3v7h3l-4.5 5-4.5-5h3Z" fill="#34495e"/></svg>
</span><span class="resource-label">Cours</span></a><a class="resource-button" data-resource-kind="tp" href="https://kayasam.github.io/lpi101/lpi101/17-expressions-regulieres/tp"><span class="resource-icon"><svg class="resource-symbol" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><rect x="2" y="4" width="28" height="24" rx="5" fill="#237b60"/><path d="m8 12 5 4-5 4m9 0h7" fill="none" stroke="#fff" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
</span><span class="resource-label">TP</span></a></div><div class="resource-actions"><a class="resource-download" download href="https://kayasam.github.io/lpi101/telechargements/lpi101/cours/17-expressions-regulieres/tp/tp-04-flux-filtres-regex-correction.md">↓ Télécharger le corrigé (.md)</a><button type="button" class="support-focus-toggle" aria-pressed="false">Masquer les menus</button></div></nav>
<nav class="exercise-resources" aria-label="Ressources du TP"><a href="https://kayasam.github.io/lpi101/lpi101/17-expressions-regulieres/tp">Énoncé</a><a class="exercise-correction" href="https://kayasam.github.io/lpi101/lpi101/17-expressions-regulieres/tp-corrigev2" aria-current="page">Corrigé</a></nav>

> Essaie chaque question avant d’ouvrir **Afficher la correction**. Chaque réponse se replie indépendamment.

> Durée estimée : 75 min

> Chapitres associés : [15. Flux, redirections et tubes](https://kayasam.github.io/lpi101/lpi101/15-flux-redirections/), [16. Filtrer et transformer du texte](https://kayasam.github.io/lpi101/lpi101/16-filtres-textuels/), [17. Rechercher avec les expressions régulières](https://kayasam.github.io/lpi101/lpi101/17-expressions-regulieres/)

---

## Objectifs

- Séparer sortie standard et erreur.
- Combiner les filtres pour produire un rapport.
- Distinguer recherche simple, regex et joker.

## Avant de commencer

Le jeu de données est volontairement petit pour pouvoir vérifier les résultats à la main. La ligne d’en-tête ne compte pas comme un ticket.

**Préparation fournie :**

```bash
mkdir -p ~/lpi101-tp/tp04
cd ~/lpi101-tp/tp04
cat > tickets.csv <<'EOF'
id;service;niveau;etat
101;web;INFO;clos
102;ssh;ERROR;ouvert
103;web;WARNING;ouvert
104;dns;ERROR;ouvert
105;ssh;INFO;clos
106;web;ERROR;ouvert
EOF
```

---

## Partie A — Comprendre les flux (20 min)

**A1.** Enregistre les noms de `/etc` dans `liste.txt`, puis ajoute les noms de `/var/log` à la fin. Vérifie quelques lignes.

> [!success]- Afficher la correction — A1
> ```bash
> ls /etc > liste.txt
> ls /var/log >> liste.txt
> head liste.txt
> ```
>
> `>` crée ou écrase le fichier ; `>>` ajoute à la fin.

**A2.** Provoque une erreur avec `ls` sur `absent-lpi101`, sépare les résultats et erreurs dans deux fichiers, puis vérifie le code retour immédiatement.

> [!success]- Afficher la correction — A2
> ```bash
> ls tickets.csv absent-lpi101 > sortie.txt 2> erreurs.txt
> code_retour=$?
> echo "$code_retour"
> cat sortie.txt
> cat erreurs.txt
> ```
>
> Un code non nul est attendu. `$?` doit être lu avant qu’une autre commande ne remplace ce code. La commande `ls` échoue volontairement ; la suite permet d’observer le résultat.

**A3.** Envoie cette fois la sortie et l’erreur dans `ensemble.txt`. Pourquoi l’ordre des redirections compte-t-il ?

> [!success]- Afficher la correction — A3
> ```bash
> ls tickets.csv absent-lpi101 > ensemble.txt 2>&1
> cat ensemble.txt
> ```
>
> Après `> ensemble.txt`, `2>&1` relie stderr à la destination actuelle de stdout. L’erreur de ls reste volontaire.

---

## Partie B — Construire le rapport (30 min)

**B1.** Affiche seulement les tickets de niveau ERROR et compte-les, sans compter l’en-tête.

> [!success]- Afficher la correction — B1
> ```bash
> grep ';ERROR;' tickets.csv
> grep -c ';ERROR;' tickets.csv
> ```
>
> Il y a 3 tickets ERROR. Les séparateurs rendent la recherche plus précise qu’un mot isolé.

**B2.** Affiche les services sans l’en-tête, trie-les et compte les occurrences de chacun.

> [!success]- Afficher la correction — B2
> ```bash
> tail -n +2 tickets.csv | cut -d ';' -f 2 | sort | uniq -c
> ```
>
> Résultat : dns 1, ssh 2 et web 3. `uniq -c` regroupe les lignes consécutives ; il faut donc trier avant.

**B3.** Enregistre les tickets ouverts dans `ouverts.csv` tout en les affichant à l’écran.

> [!success]- Afficher la correction — B3
> ```bash
> grep ';ouvert$' tickets.csv | tee ouverts.csv
> ```
>
> `tee` écrit vers la sortie standard et vers le fichier. Les 4 tickets ouverts sont sélectionnés par une fin de ligne.

**B4.** Avec awk, affiche seulement le numéro et le service des tickets ERROR.

> [!success]- Afficher la correction — B4
> ```bash
> awk -F';' '$3 == "ERROR" {print $1, $2}' tickets.csv
> ```
>
> Résultat : `102 ssh`, `104 dns`, `106 web`. `-F` définit le séparateur de champs.

---

## Partie C — Motifs et transformations (25 min)

**C1.** Avec une expression étendue, affiche les tickets web ou ssh. Pourquoi `web*` n’exprime-t-il pas « tout le texte qui commence par web » dans une regex ?

> [!success]- Afficher la correction — C1
> ```bash
> grep -E '^[0-9]+;(web|ssh);' tickets.csv
> ```
>
> Il y a 5 lignes. En regex, `*` répète l’élément précédent ; le joker du shell suit d’autres règles.

**C2.** Remplace `ouvert` par `a_traiter` à l’affichage, sans modifier le fichier source. Vérifie ensuite que le fichier contient toujours `ouvert`.

> [!success]- Afficher la correction — C2
> ```bash
> sed 's/;ouvert$/;a_traiter/' tickets.csv
> grep -c ';ouvert$' tickets.csv
> ```
>
> Sans `-i`, sed écrit le résultat sur stdout. Les 4 lignes du fichier original sont conservées.

**C3.** Transmets les deux noms `sortie.txt` et `erreurs.txt` à `wc -l` avec xargs. Quel est son rôle par rapport au tube ?

> [!success]- Afficher la correction — C3
> ```bash
> printf '%s\0' sortie.txt erreurs.txt | xargs -0 wc -l
> ```
>
> Le tube transporte des données ; xargs transforme son entrée en arguments de wc. Le séparateur nul permet de conserver les noms contenant des espaces.
