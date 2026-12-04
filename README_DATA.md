# DATA

**Les divinités païennes dans la patristique latine : une approche computationnelle**

Ce dépôt contient les textes et les annotations du projet. Il est le point d'entrée de l'ensemble : les trois autres dépôts (`workflow`, `latincy`, `distant-reading`) y renvoient.

## Le projet

[À compléter : 3 à 5 lignes. Question de recherche, corpus, méthode, état d'avancement.]

Question directrice : quelle est la place d'Isis dans la littérature chrétienne latine par rapport aux autres divinités païennes, avec quelles figures divines est-elle associée, et quelles thématiques entourent ses mentions ?

## Les quatre dépôts

| Dépôt | Contenu |
|---|---|
| **DATA** (ici) | textes XML, CSV corrigés, conventions d'annotation |
| [workflow](https://github.com/[utilisateur]/workflow) | feuille XSLT qui ajoute un identifiant à chaque mot du XML |
| [latincy](https://github.com/[utilisateur]/latincy) | reconnaissance d'entités nommées avec LatinCy, lu directement dans le XML ; sorties CSV et HTML |
| [distant-reading](https://github.com/[utilisateur]/distant-reading) | analyses en R : réseaux, co-occurrences, visualisations |

## Pipeline

1. **Ajout d'un identifiant à chaque mot du XML** (XSLT) : dépôt `workflow`
2. **Reconnaissance automatique** avec LatinCy, qui lit les mots directement dans le XML (sans passer par un fichier texte brut) ; sorties CSV (une ligne par mot où une entité est reconnue) et HTML (lecture et vérification) : dépôt `latincy`
3. **Phase manuelle** : enrichissement du XML avec les catégories d'entités nommées, puis report des modifications dans le CSV : dépôt `DATA`
4. **Exploitation statistique** en R, analyse de réseaux et modélisation des co-occurrences : dépôt `distant-reading`

Les quatre dépôts sont à cloner côte à côte dans un même dossier, pour que les scripts trouvent les données par des chemins relatifs.

## Corpus

- Source des textes : Corpus Corporum (Université de Zurich), date de téléchargement : [à compléter]
- Œuvres et auteurs retenus : [à compléter]
- Licence des textes : [à vérifier avant publication. Si la redistribution n'est pas autorisée, ne publier que les annotations et indiquer comment récupérer les textes.]

## Organisation du dépôt

```
DATA/
  xml/
    original/      textes tels que téléchargés
    xml_pos_corr/  textes avec xml:id sur chaque mot (point de départ de LatinCy ; ne plus modifier les mots)
    annote/        textes annotés (balises d'entités)
  csv/             tableaux LatinCy et versions corrigées
  metadonnees.csv  informations sur chaque œuvre (voir plus bas)
  docs/            documents complémentaires
```

## Conventions d'annotation

### Étiquettes dans le CSV

| Étiquette | Usage |
|---|---|
| `PERSON` | être humain |
| `DEITY` | divinité (nom, épithète, périphrase) |
| `DEITY_DER` | dérivé d'un nom divin (adjectif, fête, adeptes) |
| `LOC` | lieu, y compris les temples (Serapeum, Capitolium) |
| `NORP` | groupe défini par nationalité, religion ou politique (Christiani, Aegyptii) |
| `O` | hors entité |

Les étiquettes de LatinCy (`NORP`, `PERSON`, `GPE`, `LOC`…) sont conservées quand elles sont correctes. `DEITY` et `DEITY_DER` sont ajoutées par ce projet.

### Notation BIO

Dans le CSV, une entité de plusieurs mots est marquée mot par mot :

- `B-` : premier mot de l'entité
- `I-` : mots suivants, dans la même entité
- `O` : mot hors entité

Exemple : « Bona Dea » est `B-DEITY` puis `I-DEITY`. Deux divinités voisines (« Isis Serapis ») sont `B-DEITY` puis `B-DEITY`.

### Correspondance avec le XML

En XML, ce sont les balises qui marquent les limites : un seul élément entoure toute l'entité.

| CSV | XML |
|---|---|
| `B-DEITY`, `I-DEITY` | `<persName type="deity">` autour des mots |
| `B-DEITY_DER` | `<rs type="deity_derived">` |
| `B-LOC` (temple) | `<placeName type="temple">` |
| `B-PERSON` | `<persName type="human">` |
| `O` | mot hors de toute balise |

Un élément `<cc:w>` par mot, avec son propre `lemma` et son propre `xml:id`. Exemple :

```xml
<persName type="deity" subtype="theonym" ref="#dis_pater">
  <cc:w xml:id="w000101" lemma="Dis" pos="N:nom">Dis</cc:w>
  <cc:w xml:id="w000102" lemma="pater" pos="N:nom">Pater</cc:w>
</persName>
```

### Valeurs de `subtype` (divinités)

| `subtype` | Colonne Désignation du CSV | Quand |
|---|---|---|
| `theonym` | nom | nom propre de la divinité (Isis, Dis Pater) |
| `epithet` | épithète | surnom, seul ou accolé au nom (Cynocephalus, Cythereia) |
| `periphrasis` | périphrase | expression qui désigne le dieu sans le nommer (regina caeli) |

Quand l'épithète suit le nom dans la même entité (« Iuppiter Optimus Maximus »), l'ensemble reste dans un seul `persName`, et l'épithète est entourée de `<addName type="epithet">`.

### Valeurs de `subtype` (dérivés, `<rs type="deity_derived">`)

| `subtype` | Exemples |
|---|---|
| `adjective` | isiaca, Herculeum |
| `festival` | Saturnalia, Isia |
| `followers` | Isiaci |

### Référent

L'attribut `ref` (XML) et la colonne **Référent** (CSV) désignent la divinité visée, jamais le surnom ou le dérivé. Un identifiant sans espace, en minuscules avec tiret bas (`#dis_pater`, `#isis`). Il permet de compter ensemble toutes les désignations d'une même divinité.

### Cas limites et règles

À compléter et à ajuster au fil de l'annotation. Règles actuelles :

- **Noms communs génériques** (`deus`, `dea`, `numen`) qui ne désignent pas une divinité précise : `O`, aucune balise.
- **Caelus et Terra** : annotés `DEITY` (`theonym`) seulement quand le texte les traite comme des dieux (généalogie, culte). Au sens physique (« sub caelo », « in terra »), `O`. Lemme du dieu avec majuscule (`Coelus`, `Terra`), du nom commun avec minuscule (`caelum`, `terra`). Même règle pour Sol, Luna, Oceanus, Mars.
- **Temples et sanctuaires** (Serapeum, Capitolium) : `B-LOC`. La colonne Référent est remplie seulement quand le texte parle du temple et du culte de la divinité (Serapeum : `Serapis`). Pour la colline du Capitole sans lien avec le culte : Référent vide.
- **Onocoetes** : [à trancher après vérification du passage. S'il désigne le Dieu des chrétiens, ne pas le placer sous `type="deity"` avec un référent païen ; utiliser une valeur distincte, par exemple `type="deity_christian"`.]
- **Faux positifs de LatinCy** (mot présent dans le CSV, mais qui n'est pas une entité) : `Entity corr` vaut `O`.
- **Entités manquées par LatinCy** : le CSV ne contient que les mots où LatinCy a reconnu une entité, donc ces mots n'y figurent pas. Ils sont ajoutés à la main, soit comme nouvelles lignes du CSV (colonne `Entity LatinCy` laissée vide, `ID_XML` copié depuis le XML), soit directement par balisage dans le XML. Le XML reste la source de référence.

## Colonnes du CSV

| Colonne | Contenu |
|---|---|
| `ID` | position du mot dans l'ensemble du texte (pas le numéro de ligne du CSV : les mots sans entité n'apparaissent pas) |
| `ID_XML` | `xml:id` du `<cc:w>` correspondant (ne jamais modifier à la main) |
| `Token` | forme du mot dans le texte |
| `Lemma` | lemme |
| `Entity LatinCy` | étiquette proposée par LatinCy (`B-` ou `I-` suivi de la catégorie) ; vide pour une entité ajoutée à la main |
| `Entity corr` | étiquette après relecture manuelle (vide = non relu) |
| `Désignation` | nom, épithète ou périphrase |
| `Référent` | divinité visée |
| `Category` | précision libre (déesse égyptienne, temple, apôtre…) |

Le statut de chaque ligne (non relu, confirmé, corrigé, ajouté, faux positif) est calculé dans R, il n'est pas saisi dans le fichier.

## Métadonnées des œuvres (`metadonnees.csv`)

Un fichier à part décrit chaque œuvre, une ligne par texte. Séparateur : virgule.

| Colonne | Contenu |
|---|---|
| `texte` | nom du fichier XML sans l'extension (relie le tableau au XML) |
| `oeuvre` | titre complet (Ad nationes, Apologeticum) |
| `auteur` | auteur |
| `region` | région de production |
| `date_debut`, `date_fin` | fourchette de datation, en années (nombres seulement) |
| `genre` | genre textuel |

Les périodes (IIe, IIIe, IVe siècle) ne sont pas saisies : elles sont calculées dans R à partir des dates.

## Versions

Les états stables du corpus annoté sont marqués par des *releases* (v0.1, v0.2…). Les autres dépôts indiquent avec quelle version de DATA leurs résultats ont été obtenus.

## Citer ce travail

[À compléter : auteure, institution, année, licence du code et des données, DOI si le dépôt est déposé sur Zenodo.]
