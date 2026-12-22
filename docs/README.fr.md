# STingerLab-SN Store

[English](../README.md) | [العربية](README.ar.md) | **Français** | [日本語](README.ja.md) | [Polski](README.pl.md) | [Português (Brasil)](README.pt-BR.md) | [简体中文](README.zh-CN.md)

📋 [Versions suivies](Tracked_Release.md)

`modules.json` est généré par GitHub Actions à partir de `repos.txt`. Ajoutez ce lien une seule fois dans l'application :

`https://github.com/dnascorpionofficial/STingerLab-SN-Store`

## Ajouter un module

- `owner/name`
- `https://github.com/owner/name`
- `https://github.com/owner/name.git`
- l'un des formats ci-dessus, suivi de `| Category`

## Proposer un module

Vous voulez un module dans le store ? Envoyez une pull request.

1. Faites un fork de ce dépôt.
2. Ajoutez une ligne à `repos.txt` avec l'un des formats ci-dessus, par exemple `owner/name | Category`.
3. Ouvrez une pull request qui ne modifie que `repos.txt`.

Une fois la pull request fusionnée, GitHub Actions reconstruit automatiquement `modules.json` et l'icône. Ne modifiez pas `modules.json` ni `icons/` à la main. La liste est numérotée et triée automatiquement : votre ligne peut être placée n'importe où.

### Prérequis

- Le module se trouve dans un dépôt GitHub public.
- Sa dernière version (préversions incluses, brouillons ignorés) comporte un `.zip` de module en pièce jointe.
- `module.prop` se trouve à la racine de ce zip.
- Si une version contient plusieurs zips, ceux dont le nom ressemble à source, src, symbols, mapping ou sample sont ignorés.
- Facultatif : ajoutez un `icon.png` (ou `.jpg` / `.webp`, jusqu'à 1,5 Mo) à la racine du zip, ou définissez `icon=` dans `module.prop`, pour afficher une icône dans le store.

## Arrêter la vérification d'un module

- Ajoutez `frozen - ` devant le lien dans `repos.txt`, par exemple `12. frozen - https://github.com/owner/name | Category`. Le store garde le module tel quel et n'interroge plus GitHub à son sujet : les nouvelles versions, le nombre d'étoiles et les changements de nom ne sont pas pris en compte tant que vous ne retirez pas `frozen`. Un module qui n'est pas encore dans le store est d'abord construit une fois.
- Les dépôts que GitHub marque comme archivés reçoivent automatiquement `archived - ` dans `modules/tracked.json` et sont conservés tels quels, à l'exception du nombre d'étoiles, qui reste à jour. Seul le dépôt lui-même est vérifié : s'il est désarchivé, l'étiquette est retirée et le module est de nouveau mis à jour. N'ajoutez pas cette étiquette à la main, elle suit toujours GitHub.
- Le numéro est ajouté automatiquement : `frozen - owner/name` suffit.

## Plusieurs zips par version

Si une version fournit plusieurs fichiers `.zip` (arm64 / arm7, lite / stable, ...), chacun d'eux est listé
sous `assets` dans `modules.json` :

```json
"versions": [{
  "version": "v1.0",
  "versionCode": 100,
  "zipUrl": ".../module-arm64.zip",
  "assets": [
    { "name": "module-arm64.zip", "zipUrl": ".../module-arm64.zip", "size": 123, "sha256": "..." },
    { "name": "module-arm7.zip",  "zipUrl": ".../module-arm7.zip",  "size": 120, "sha256": "..." }
  ]
}]
```

`zipUrl`, `size` et `sha256` décrivent toujours le premier zip, les anciennes versions de l'application continuent donc de fonctionner.
L'application affiche un sélecteur lorsque `assets` contient plus d'une entrée. Les dépôts écrits à la main peuvent utiliser le même format.
