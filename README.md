# EMA BIBLE

**Lire, méditer, confesser et vivre la Parole de Dieu.**

EMA BIBLE est une application chrétienne Android destinée à la lecture biblique et à l’édification spirituelle, autour de la Sainte Bible Louis Segond 1910 et du Livre des Confessions de l’Église Ministère des Anges (EMA).

## Contenus et fonctionnalités

L’archive de développement comprend les deux XML originaux, la Bible convertie en module MyBible et les confessions converties en EPUB 2 pour les moteurs de lecture existants.

Fonctionnalités visées, à valider sur appareil :

- Lecture hors connexion, navigation par livres, chapitres et versets.
- Recherche, signets, favoris, notes et surlignage.
- Espaces de travail et lecture multifenêtre.
- Personnalisation typographique, thèmes clair et sombre, lecture vocale.
- Partage de passages et historique de lecture.
- Identité visuelle EMA et écran de démarrage personnalisé.

## Architecture technique

| Élément | Configuration |
|---|---|
| Application standard | `com.ema.bible` |
| Android minimum (standard) | API 23 |
| SDK de compilation et cible | API 36 |
| Gradle Wrapper | 9.1.0 |
| JDK prévu | 17 |
| Node.js prévu | 24 |
| Technologies | Kotlin, Java, XML, JavaScript, Vue.js |
| Moteurs de lecture | JSword, MyBible, EPUB |

## Compilation locale

Après importation intégrale des sources, installer les outils ci-dessus, initialiser Git si nécessaire et restaurer le sous-module JSword à une révision compatible.

```bash
git submodule update --init --recursive
chmod +x gradlew
./gradlew :app:assembleStandardGithubDebug
```

Sous Windows, utiliser `gradlew.bat :app:assembleStandardGithubDebug`.

La révision exacte de JSword reste à déterminer : un clone de sa branche par défaut ne garantit pas la compatibilité.

## Compilation GitHub Actions

1. Ouvrir [Actions](https://github.com/Code9797/Ema-Bible-/actions).
2. Sélectionner **EMA Bible APK**, puis **Run workflow** après importation des sources.
3. Après réussite, télécharger l’artefact **EMA-Bible-APK**.

Chemin de sortie attendu : `app/build/outputs/apk/standardGithub/debug/*.apk`.

## État du projet

- [x] Documentation et workflow de compilation publiés.
- [x] Archive native préparée avec les contenus convertis.
- [ ] Importation intégrale des sources dans ce dépôt.
- [ ] Restauration et validation des dépendances.
- [ ] Compilation APK et tests sur appareil.
- [ ] Vérification du rendu, de la versification et des droits de redistribution.

Aucun APK validé n’est actuellement annoncé. Une version debug ne constitue pas une version de production signée.

## Licence et crédits

EMA BIBLE est une adaptation du projet libre [AndBible](https://github.com/AndBible/and-bible), distribué sous **GNU GPL v3 ou ultérieure (GPL-3.0-or-later)**. Les avis de copyright, les attributions aux auteurs et le fichier LICENSE.txt doivent être conservés lors de la redistribution. Le logiciel est fourni sans garantie. Voir https://www.gnu.org/licenses/gpl-3.0.html.

Le logo EMA et le Livre des Confessions relèvent de droits distincts de la licence du logiciel ; leurs autorisations de redistribution doivent être vérifiées avant publication.

## Notre vision

Accompagner chaque croyant dans la connaissance des Écritures, la méditation et la proclamation quotidienne de la Parole de Dieu.

> Que ce livre de la loi ne s'éloigne point de ta bouche ; médite-le jour et nuit. — Josué 1:8, Louis Segond 1910
