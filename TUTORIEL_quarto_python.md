# Tutoriel : document dynamique Quarto en Python

Ce tutoriel accompagne `template.qmd`. Il couvre l'installation, la structure d'un fichier `.qmd`, le rendu et les fonctions les plus utiles.

---

## 1. Principe

Un fichier `.qmd` mélange :

- du **texte** en Markdown (titres, listes, liens, formules) ;
- des **blocs de code** Python, exécutés au moment du rendu ;
- un **en-tête YAML** qui règle la mise en forme.

Au rendu, Quarto exécute le code avec Jupyter, insère les résultats (tableaux, graphiques, chiffres) dans le texte, puis produit un fichier HTML. Si les données changent, il suffit de relancer le rendu pour mettre le document à jour.

---

## 2. Installation (une seule fois)

### 2.1 Quarto

Téléchargez Quarto sur <https://quarto.org/docs/get-started/> et installez-le.

Si vous n'avez pas les droits administrateur, vous pouvez aussi l'installer via pip, dans l'environnement virtuel décrit au point 2.3 :

```bash
pip install quarto-cli
```

### 2.2 Python

Il faut Python 3.10 ou plus récent. Vérifiez la version installée :

```bash
python --version
```

### 2.3 Environnement virtuel et paquets

Placez-vous dans le dossier du projet, celui qui contient `template.qmd` et `requirements.txt`.

Créez l'environnement virtuel :

```bash
python -m venv .venv
```

Activez-le sous Windows :

```bash
.venv\Scripts\activate
```

Ou activez-le sous macOS / Linux :

```bash
source .venv/bin/activate
```

Installez ensuite les paquets :

```bash
pip install -r requirements.txt
```

Le fichier `requirements.txt` contient :

| Paquet       | Rôle                                                   |
|--------------|--------------------------------------------------------|
| `jupyter`    | Exécute le code Python pour Quarto                     |
| `pandas`     | Manipulation de tableaux de données                    |
| `openpyxl`   | Lecture et écriture de fichiers Excel                  |
| `itables`    | Tableaux interactifs (équivalent de `DT` en R)         |
| `matplotlib` | Graphiques                                             |

### 2.4 Vérification

```bash
quarto check jupyter
```

La sortie doit indiquer la version de Python de l'environnement `.venv` et `Jupyter: OK`.

---

## 3. Éditeur

Trois éditeurs conviennent :

- **VS Code** avec l'extension *Quarto* : bouton **Preview** (`Ctrl+Shift+K`) et aperçu en direct.
- **Positron**, l'éditeur de Posit (RStudio) pensé pour Python : Quarto y est intégré.
- **RStudio** : fonctionne aussi, à condition de lui indiquer le Python de `.venv` (*Tools → Global Options → Python*).

Dans tous les cas, vérifiez que l'éditeur utilise bien l'environnement `.venv`.

---

## 4. Rendu du document

Toutes les commandes se lancent dans le dossier du `.qmd`, avec l'environnement activé.

Pour produire le fichier HTML :

```bash
quarto render template.qmd
```

Pour un aperçu qui se recompile à chaque enregistrement :

```bash
quarto preview template.qmd
```

Le fichier `template.html` est créé à côté du `.qmd`. Grâce à `embed-resources: true`, c'est un **fichier unique et autonome** : images, styles et tableaux sont inclus. Vous pouvez l'envoyer par e-mail ou le déposer tel quel.

> Le premier rendu doit avoir accès à Internet : Quarto télécharge certaines ressources (polices des formules, jQuery) pour les intégrer au fichier.

---

## 5. Structure du fichier `.qmd`

### 5.1 En-tête YAML

Le bloc placé entre les deux lignes `---` en haut du fichier. Les réglages principaux :

| Clé                             | Effet                                                   |
|---------------------------------|---------------------------------------------------------|
| `title`, `subtitle`, `author`   | Bloc de titre                                           |
| `date: today`                   | Date du rendu, au format `date-format`                  |
| `lang: fr`                      | Libellés en français (table des matières, etc.)         |
| `jupyter: python3`              | Exécute le code avec Python                             |
| `crossref`                      | Libellés « Tableau », « figure » des renvois            |
| `execute: echo: false`          | Masque le code dans le document (résultats seuls)       |
| `toc`, `toc-location: left`     | Table des matières à gauche                             |
| `number-sections: true`         | Numérotation des titres                                 |
| `code-fold`, `code-tools`       | Code consultable via le bouton « Code » en haut à droite |
| `include-in-header`             | Feuille de style DGE-DIREN (couleurs des titres)        |

> L'indentation compte en YAML : utilisez **des espaces, jamais de tabulations**.

### 5.2 Blocs de code

````markdown
```{python}
#| label: nom-unique
#| include: false

x = 42
```
````

Les lignes `#|` sont des **options du bloc**. Les plus utiles :

| Option                  | Effet                                                      |
|-------------------------|------------------------------------------------------------|
| `label: nom`            | Nom du bloc (obligatoirement unique)                       |
| `include: false`        | Exécute le code mais n'affiche **rien** (ni code ni résultat) |
| `echo: true`            | Affiche le code de ce bloc                                 |
| `output: false`         | Affiche le code mais pas le résultat                       |
| `eval: false`           | N'exécute pas le bloc                                      |
| `fig-cap: "..."`        | Légende de figure                                          |
| `tbl-cap: "..."`        | Légende de tableau                                         |

**Point important :** les blocs s'exécutent dans l'ordre, dans une **même session Python**. Une variable créée dans un bloc reste disponible dans tous les blocs suivants.

### 5.3 Valeurs dans le texte

Pour insérer un résultat dans une phrase :

```markdown
Les besoins totaux s'élèvent à `{python} round(total_gwh)` GWh.
```

L'expression doit renvoyer une valeur simple : nombre, texte ou f-string. Pour formater un nombre avec l'apostrophe suisse :

```markdown
`{python} f"{total_gwh:,.0f}".replace(",", "'")`
```

---

## 6. Organisation du modèle

| Bloc / section        | Contenu                                                          |
|-----------------------|------------------------------------------------------------------|
| `setup`               | Imports, options pandas, réglages des tableaux et graphiques, fonction `dt_table()` |
| `itables-init`        | Chargement de la librairie des tableaux (**ne pas masquer**)     |
| `read-files`          | Lecture des données : **à adapter en premier**                   |
| Contexte              | Objet, sources, méthode résumée                                  |
| Données               | Catalogue des variables, une sous-section par variable           |
| Résultats             | Calculs, figures, tableaux, chiffres dans le texte               |
| Versions / Problèmes / Développements / Contact / Annexes | Sections rédactionnelles |

### Remplacer les données d'exemple

Dans le bloc `read-files`, supprimez les `pd.DataFrame(...)` d'exemple et décommentez les lectures :

```python
dict_vars = pd.read_excel("../RegEner_dictionnaire.xlsx", sheet_name=0)
```

Les chemins sont **relatifs au dossier du fichier `.qmd`**. Autres formats courants :

```python
pd.read_csv("donnees.csv", sep=";", encoding="utf-8")
pd.read_parquet("donnees.parquet")
```

---

## 7. Tableaux interactifs

La fonction `dt_table()`, définie dans `setup`, crée un tableau avec recherche, pagination et boutons Copier / CSV / Excel, le tout en français :

```python
dt_table(data)
dt_table(data, caption="Légende")
dt_table(df_avec_liens, allow_html=True)   # si une colonne contient du HTML
```

Pour un tableau numéroté avec renvoi, utilisez un label qui commence par `tbl-` :

````markdown
```{python}
#| label: tbl-besoins
#| tbl-cap: "Besoins de chaleur par affectation"
dt_table(data)
```

Voir @tbl-besoins.
````

Pour un tableau statique, par exemple destiné à l'impression, affichez simplement le DataFrame en dernière ligne du bloc :

```python
data
```

---

## 8. Graphiques

````markdown
```{python}
#| label: fig-besoins
#| fig-cap: "Besoins de chaleur par affectation (GWh)"

fig, ax = plt.subplots()
ax.barh(data["AFFECTATION"], data["BESOINS_GWH"], color=VERT_DIREN)
ax.set_xlabel("GWh")
plt.show()
```

Voir @fig-besoins.
````

- Un label qui commence par `fig-` numérote la figure et permet le renvoi `@fig-...`.
- Les couleurs `VERT_DIREN` et `BLEU_TITRE` sont définies dans `setup`.
- Pour une taille particulière : `#| fig-width: 10` et `#| fig-height: 5` (en pouces).

---

## 9. Mise en forme du texte

| Besoin                  | Syntaxe                                                        |
|-------------------------|----------------------------------------------------------------|
| Titre de section        | `# Titre {#identifiant}`                                       |
| Titre non numéroté      | `## Titre {.unnumbered}`                                       |
| Lien interne            | `[texte](#identifiant)`                                        |
| Lien externe            | `[texte](https://...)`                                         |
| Gras / italique         | `**gras**`, `*italique*`                                       |
| Nom de variable         | `` `GEBF` ``                                                   |
| Exposant                | `m^2^`                                                         |
| Formule en ligne        | `$IBC_{ch}$`                                                   |
| Formule centrée         | `$$IBC = \frac{a}{b}$$`                                        |
| Image                   | `![Légende](chemin/image.svg){#fig-nom}`                       |
| Ligne de séparation     | `---` (ligne seule, précédée d'une ligne vide)                 |

**Onglets :**

```markdown
::: {.panel-tabset .nav-pills}
#### Onglet 1
Contenu 1

#### Onglet 2
Contenu 2
:::
```

**Encadrés** (`callout-note`, `callout-warning`, `callout-important`, `callout-tip`) :

```markdown
::: callout-warning
Ces résultats sont approximatifs.
:::
```

**Identifiants de section :** ils servent aux liens internes, par exemple depuis le catalogue des variables. N'utilisez que des lettres, des chiffres et des tirets, sans accent ni `_` : `{#BESOINS-CH}`.

---

## 10. Pour aller plus loin

### Paramètres

Un même modèle peut produire plusieurs versions, par exemple une par commune ou par année. Ajoutez un bloc de paramètres en tête du document :

````markdown
```{python}
#| tags: [parameters]
annee = 2024
```
````

Puis lancez le rendu avec une autre valeur :

```bash
quarto render template.qmd -P annee:2025 --output rapport_2025.html
```

Le paquet `papermill` doit être installé :

```bash
pip install papermill
```

### Accélérer les rendus

Si certains calculs sont longs, ajoutez dans l'en-tête :

```yaml
execute:
  cache: true
```

Seuls les blocs modifiés sont alors réexécutés. Cette option nécessite le paquet `jupyter-cache` :

```bash
pip install jupyter-cache
```

### Autres formats de sortie

Ajoutez sous `format:` :

```yaml
format:
  html: ...
  docx: default
```

Pour un PDF, il faut une installation LaTeX :

```bash
quarto install tinytex
```

> Les tableaux interactifs ne fonctionnent qu'en HTML. Pour Word ou PDF, affichez le DataFrame directement.

---

## 11. Problèmes fréquents

| Symptôme                                                        | Cause / solution |
|-----------------------------------------------------------------|------------------|
| `Jupyter kernel 'python3' not found`                            | L'environnement n'est pas activé, ou Jupyter n'y est pas installé. Activez `.venv`, puis `pip install jupyter`. |
| `ModuleNotFoundError: No module named 'xxx'`                    | `pip install xxx` dans l'environnement activé. |
| Tableau bloqué sur « Loading ITables… »                         | Le bloc `itables-init` a été masqué (`include: false`) ou supprimé. |
| Couleurs des titres absentes                                    | Le bloc `include-in-header` du YAML a été modifié, ou l'indentation est cassée. |
| `FileNotFoundError` sur un fichier de données                   | Chemin incorrect : il est relatif au dossier du `.qmd`. |
| `Duplicate label`                                               | Deux blocs portent le même `label`. |
| Erreur YAML (`bad indentation`, `mapping values`)               | Tabulation ou indentation incorrecte dans l'en-tête. |
| Une erreur Python arrête le rendu                               | Le message indique le bloc concerné. Pour laisser passer les erreurs pendant la mise au point : `#| error: true` sur le bloc. |

---

## 12. Correspondance avec la version R

| R (knitr)                          | Python (Jupyter)                                   |
|------------------------------------|----------------------------------------------------|
| `` ```{r} ``                       | `` ```{python} ``                                  |
| `` `r expr` ``                     | `` `{python} expr` ``                              |
| `pacman::p_load(...)`              | `import ...` + `requirements.txt`                  |
| `read_excel()`                     | `pd.read_excel()`                                  |
| `dplyr` (`filter`, `mutate`, `select`) | `df.query()`, `df.assign()`, `df[[...]]`       |
| `DT::datatable()`                  | `itables.show()` / `dt_table()`                    |
| `ggplot2`                          | `matplotlib` (ou `plotnine`, syntaxe proche de ggplot) |
| Bloc `{css}`                       | `include-in-header` dans le YAML                   |

---

## Documentation

- Quarto : <https://quarto.org/docs/guide/>
- Quarto + Python : <https://quarto.org/docs/computations/python.html>
- ITables : <https://mwouts.github.io/itables/>
- pandas : <https://pandas.pydata.org/docs/user_guide/>
