# Ema Bible 

La Parole de Dieu au cœur de votre quotidien.

EMA Bible est une application chrétienne de lecture, de méditation et d’édification spirituelle, conçue autour du Livre des Confessions de l’Église Ministère des Anges (EMA) et de la Sainte Bible Louis Segond 1910.

Elle a pour vocation d’accompagner chaque croyant dans sa croissance spirituelle, le renouvellement de son intelligence, la connaissance des Saintes Écritures et la proclamation quotidienne de la Parole de Dieu.

Grâce à une interface moderne, intuitive et personnalisable, EMA Bible vise à offrir une expérience de lecture agréable, immersive et accessible.

## Fonctionnalités prévues

- Livre des Confessions de l’Église Ministère des Anges.
- Sainte Bible Louis Segond 1910.
- Navigation par livres, chapitres et versets.
- Recherche rapide dans les textes.
- Lecture et méditation quotidiennes.
- Surlignage des passages bibliques.
- Signets, favoris et notes personnelles.
- Personnalisation de la police et de la taille des caractères.
- Mode clair et mode sombre.
- Historique de lecture.
- Consultation hors connexion.
- Partage des versets et des confessions.

## Notre vision

Permettre à chaque croyant de garder la Parole de Dieu dans son cœur, de la méditer, de la confesser avec foi et de la mettre en pratique dans sa vie quotidienne.

EMA Bible — Lire, méditer, confesser et vivre la Parole de Dieu.

« Que ce livre de la loi ne s'éloigne point de ta bouche ; médite-le jour et nuit. »

Josué 1:8 — Louis Segond 1910

## Configuration technique prévue

- Application Android native : Kotlin, Java, XML et Gradle.
- Identifiant : `com.ema.bible`.
- SDK de compilation : 36 ; JDK : 17 ; Node.js : 24.
- Écran de démarrage noir avec grand logo EMA centré.
- Lecture multifenêtre, espaces de travail et lecture vocale prévus.

## Compilation APK

Après importation complète des sources et restauration des dépendances (dont JSword), lancer :

```bash
./gradlew :app:assembleStandardGithubDebug
```

Sous Windows, utiliser `gradlew.bat` à la place de `./gradlew`.

### GitHub Actions

Le workflow [EMA Bible APK](.github/workflows/ema-apk.yml) est configuré pour un lancement manuel depuis [Actions](https://github.com/Code9797/Ema-Bible-/actions). Après réussite, récupérer l’artefact `EMA-Bible-APK`.

## Licence et attribution

Le projet prévoit une distribution du code sous GNU GPL v3, conformément aux licences des composants d’origine. Les avis de copyright, attributions et textes de licence obligatoires doivent être conservés. Les droits du logo et du Livre des Confessions sont distincts de la licence du logiciel et doivent être vérifiés avant redistribution publique.

## État du développement

- README et workflow publiés.
- Importation des sources Android complète : en attente.
- Compilation et tests Android : non validés.
- APK : non disponible à ce stade.
