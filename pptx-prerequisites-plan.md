# Plan : Installation des prérequis du skill PPTX

## Vue d'ensemble

Installer toutes les dépendances nécessaires pour utiliser pleinement le skill PPTX sur Windows :
extraction de texte, miniatures visuelles, édition de templates, création depuis zéro (pptxgenjs),
et QA visuelle (LibreOffice + Poppler).

**Périmètre** : installation et vérification uniquement — aucune modification du skill lui-même.

**Dossier de dev** : `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV`

### Stratégie d'installation

- **Python et Node.js** : installés globalement via `winget` (gestionnaire de paquets Windows) s'ils sont absents — c'est la méthode standard sur Windows.
- **Packages pip** : installés globalement via `pip install` (liés à l'installation Python système).
- **Packages npm (pptxgenjs, react-icons, sharp…)** : installés **localement** dans le dossier de dev (`C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\node_modules`) via `npm install` (sans `-g`). Un fichier `package.json` sera créé dans ce dossier. Les scripts `.js` de création de slides seront lancés depuis ce dossier.
- **LibreOffice** : installé globalement via `winget` (pas d'option portable simple) — son répertoire `program` sera ajouté au PATH utilisateur.
- **Poppler** : téléchargé et extrait dans `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\tools\poppler` — son répertoire `bin` sera ajouté au PATH utilisateur.

---

## Dépendances requises

| Dépendance | Rôle | Méthode |
|------------|------|---------|
| Python 3.10+ | Exécution des scripts Python | winget (global) |
| `markitdown[pptx]` | Extraction texte depuis .pptx | pip (global) |
| `Pillow` | Génération de grilles de miniatures | pip (global) |
| `defusedxml` | Parsing XML sécurisé (thumbnail.py) | pip (global) |
| `lxml` | Parsing XML (validateurs) | pip (global) |
| Node.js 18+ | Exécution de pptxgenjs | winget (global) |
| `pptxgenjs` | Création de slides depuis zéro | npm local dans DEV/ |
| `react`, `react-dom`, `react-icons`, `sharp` | Icônes SVG → PNG | npm local dans DEV/ |
| LibreOffice | Conversion PPTX → PDF | winget (global) + PATH |
| Poppler (`pdftoppm`) | Conversion PDF → images JPG | extrait dans DEV/tools/poppler + PATH |

---

## Sous-tâche 1 — Vérifier l'état actuel de l'environnement

**Intent** : Savoir ce qui est déjà installé avant d'agir, pour ne pas réinstaller inutilement.

**Expected Outcomes** : Un rapport clair indiquant la version de chaque outil ou son absence.

**Todo List** :
1. Vérifier Python : `python --version`
2. Vérifier pip : `pip --version`
3. Vérifier Node.js : `node --version`
4. Vérifier npm : `npm --version`
5. Vérifier LibreOffice : `soffice --version`
6. Vérifier Poppler : `pdftoppm -v`
7. Vérifier les packages Python déjà installés : `pip list`
8. Vérifier si un `package.json` existe déjà dans `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV`

**Relevant Context** : Environnement Windows 10/11, shell PowerShell.

**Status** : [x] done

---

## Sous-tâche 2 — Installer Python (si absent)

**Intent** : S'assurer que Python 3.10+ est disponible en ligne de commande.

**Expected Outcomes** : `python --version` retourne `Python 3.10.x` ou supérieur.

**Todo List** :
1. Si Python absent : `winget install Python.Python.3.12`
2. Vérifier que Python est dans le PATH : `python --version`
3. Mettre à jour pip : `python -m pip install --upgrade pip`

**Relevant Context** : Sur Windows, l'exécutable s'appelle `python` (pas `python3`). L'option `Add to PATH` doit être cochée à l'installation.

**Status** : [x] done

---

## Sous-tâche 3 — Installer les packages Python

**Intent** : Installer toutes les dépendances Python du skill.

**Expected Outcomes** : `pip show markitdown Pillow defusedxml lxml` retourne les 4 packages installés.

**Todo List** :
1. Exécuter : `pip install "markitdown[pptx]" Pillow defusedxml lxml`
2. Vérifier : `pip show markitdown Pillow defusedxml lxml`

**Relevant Context** :
- [`thumbnail.py`](.bob/skills/pptx/scripts/thumbnail.py) importe `defusedxml` et `PIL`
- Les validateurs dans [`scripts/office/validators/`](.bob/skills/pptx/scripts/office/validators/) utilisent `lxml`
- `markitdown[pptx]` active le support PPTX de markitdown

**Status** : [x] done

---

## Sous-tâche 4 — Installer Node.js (si absent)

**Intent** : S'assurer que Node.js 18+ et npm sont disponibles.

**Expected Outcomes** : `node --version` retourne `v18.x` ou supérieur, `npm --version` fonctionne.

**Todo List** :
1. Si Node.js absent : `winget install OpenJS.NodeJS.LTS`
2. Vérifier : `node --version` et `npm --version`

**Relevant Context** : Node.js LTS (v20 recommandé). Nécessaire uniquement pour pptxgenjs.

**Status** : [x] done

---

## Sous-tâche 5 — Initialiser le dossier npm et installer les packages

**Intent** : Créer un `package.json` dans le dossier de dev et y installer pptxgenjs + dépendances d'icônes **localement** (pas globalement). Les scripts JS de création de slides seront exécutés depuis ce dossier.

**Expected Outcomes** :
- `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\package.json` existe
- `node_modules/pptxgenjs` présent dans ce dossier
- `node -e "require('pptxgenjs')"` fonctionne depuis ce dossier

**Todo List** :
1. Se placer dans le dossier : `cd "C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV"`
2. Initialiser npm : `npm init -y`
3. Installer les packages : `npm install pptxgenjs react react-dom react-icons sharp`
4. Vérifier : `npm list --depth=0`

**Relevant Context** :
- [`pptxgenjs.md`](.bob/skills/pptx/pptxgenjs.md) montre l'usage de `react-icons` + `sharp` pour icônes SVG → PNG
- Les scripts `.js` devront être placés et exécutés depuis `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV` pour accéder à `node_modules`

**Status** : [x] done

---

## Sous-tâche 6 — Installer LibreOffice (si absent)

**Intent** : Permettre la conversion PPTX → PDF nécessaire pour la QA visuelle et les miniatures.

**Expected Outcomes** : `soffice --version` retourne la version de LibreOffice depuis PowerShell.

**Todo List** :
1. Si absent : `winget install TheDocumentFoundation.LibreOffice`
2. Ajouter le répertoire `program` au PATH utilisateur :
   `[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\Program Files\LibreOffice\program", "User")`
3. Redémarrer PowerShell et vérifier : `soffice --version`

**Relevant Context** :
- [`soffice.py`](.bob/skills/pptx/scripts/office/soffice.py) appelle `soffice` en subprocess — il doit être dans le PATH
- Le shim `LD_PRELOAD` dans `soffice.py` est Linux-only, ignoré automatiquement sur Windows

**Status** : [x] done

---

## Sous-tâche 7 — Installer Poppler dans le dossier de dev

**Intent** : Permettre la conversion PDF → images JPG avec `pdftoppm`, installé localement dans le dossier de dev.

**Expected Outcomes** : `pdftoppm -v` fonctionne depuis PowerShell.

**Todo List** :
1. Créer le dossier : `New-Item -ItemType Directory -Force "C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\tools\poppler"`
2. Télécharger la dernière release Poppler pour Windows depuis `https://github.com/oschwartz10612/poppler-windows/releases` (fichier `.zip`)
3. Extraire le contenu dans `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\tools\poppler`
4. Ajouter le répertoire `bin` au PATH utilisateur :
   `[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV\tools\poppler\Library\bin", "User")`
5. Redémarrer PowerShell et vérifier : `pdftoppm -v`

**Relevant Context** : Poppler n'est pas natif sur Windows. La commande `pdftoppm` est utilisée dans [`thumbnail.py`](.bob/skills/pptx/scripts/thumbnail.py) et dans le workflow QA de [`SKILL.md`](.bob/skills/pptx/SKILL.md).

**Status** : [x] done

---

## Sous-tâche 8 — Vérification finale de bout en bout

**Intent** : Confirmer que tous les outils fonctionnent ensemble avant de déclarer le skill opérationnel.

**Expected Outcomes** : Toutes les commandes retournent un résultat valide, aucun outil manquant.

**Todo List** :
1. `python -m markitdown --help` — confirme markitdown opérationnel
2. `python -c "from PIL import Image; print('Pillow OK')"` — confirme Pillow
3. `python -c "import defusedxml; print('defusedxml OK')"` — confirme defusedxml
4. `python -c "import lxml; print('lxml OK')"` — confirme lxml
5. Depuis `C:\Users\ANTHONYLUGAN\OneDrive - IBM\Documents\HOME\DEV` : `node -e "require('pptxgenjs'); console.log('pptxgenjs OK')"` — confirme pptxgenjs
6. `soffice --version` — confirme LibreOffice
7. `pdftoppm -v` — confirme Poppler
8. Résumer ce qui fonctionne et noter toute action manuelle restante (ex : redémarrage de session Windows si PATH non rechargé)

**Status** : [x] done
