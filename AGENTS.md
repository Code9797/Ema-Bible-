# AGENTS.md — EMA BIBLE

Instructions communes aux agents de développement (Codex, Claude Code et autres assistants). Consulter également [CLAUDE.md](CLAUDE.md) pour les conventions techniques détaillées et [README.md](README.md) pour la documentation du projet.

## Mission

Finaliser une application Android de lecture et d’étude biblique pour l’Église Ministère des Anges, adaptée du projet libre AndBible. Privilégier la fiabilité, la fidélité des textes et la lecture hors connexion.

## Identité et architecture

- Nom affiché : EMA BIBLE ; applicationId standard attendu : `com.ema.bible`.
- Français prioritaire ; utiliser les ressources de traduction, sans chaînes utilisateur codées en dur.
- Splash screen noir, grand logo EMA original centré et non déformé.
- Conserver Kotlin, Java, Room, Dagger, JSword et BibleView-JS (Vue.js 3, TypeScript, Vite).
- Préserver les activités, menus et fenêtres Android natifs ainsi que le rendu hybride existant. Ne pas substituer une application WebView autonome.
- Distinguer applicationId et namespace historique ; éviter les renommages massifs.
- Préserver les thèmes clair, sombre, monochrome et le réglage sans animations.

## Contenus embarqués

- Bible Louis Segond 1910 : module MyBible.
- Livre des Confessions EMA : EPUB 2.
- Conserver les XML originaux ; vérifier l’intégralité des textes, références, accents, titres et ordre.
- Numéroter les paragraphes des confessions sauf l’introduction ; ne pas omettre de contenu.
- Vérifier la navigation et la lecture des deux ouvrages en mode avion.
- Préserver signets, notes, favoris, surlignages, historique, lecture vocale et espaces de travail.

## Procédure de développement

1. Inspecter la branche, git status, les fichiers concernés et les instructions locales avant toute modification.
2. Vérifier les configurations Gradle et la présence des dépendances ; identifier une révision JSword compatible, sans supposer que sa branche par défaut convient.
3. Effectuer des modifications ciblées, sans écraser les travaux existants ni supprimer les fonctionnalités utiles.
4. Ajouter des tests pertinents pour les changements ; vérifier les migrations Room et les interfaces Kotlin/TypeScript si concernées.
5. Exécuter les tests adaptés, analyser les erreurs et corriger leurs causes.
6. Documenter les modifications, commandes réellement exécutées, résultats et blocages.

## Compilation Android

Configuration attendue, à confirmer dans les fichiers du projet :

| Outil | Version |
|---|---|
| JDK | 17 |
| Gradle Wrapper | 9.1.0 |
| Node.js | 24 |
| compileSdk / targetSdk | 36 |
| minSdk standard | 23 |

```bash
./gradlew :app:assembleStandardGithubDebug
```

Sous Windows : `gradlew.bat :app:assembleStandardGithubDebug`.

Pour les modifications Vue.js, depuis `app/bibleview-js`, utiliser les scripts existants : `npm run test:ci`, `npm run lint`, `npm run type-check`.

## GitHub Actions et livraison

- Dépôt : Code9797/Ema-Bible-, branche cible main.
- Workflow : `.github/workflows/ema-apk.yml`, EMA Bible APK.
- Artefact attendu : EMA-Bible-APK.
- Sortie attendue : `app/build/outputs/apk/standardGithub/debug/*.apk`.
- Vérifier la présence des sources, du wrapper Gradle et de JSword avant de lancer le workflow.
- Contrôler les journaux et l’existence effective de l’APK ; tester installation, démarrage, lecture hors connexion, navigation, recherche, thèmes et persistance.
- Ne pas annoncer une compilation réussie sans preuve. Un APK debug ne constitue pas une version de production signée.

## Sécurité, licence et intégrité

- Respecter GPL-3.0-or-later et conserver les licences, copyrights et crédits du projet d’origine.
- Adapter les marques visibles à EMA sans supprimer les attributions légales.
- Vérifier les droits de redistribution du logo et du Livre des Confessions.
- Ne jamais publier de secrets, jetons ou clés de signature.
- Ne pas contourner les restrictions de sécurité de l’environnement ni désactiver les tests pour masquer des erreurs.
- Ne pas inventer de fichiers, résultats, tests ou artefacts.

## Critères de finalisation

La livraison est complète uniquement lorsque les sources et dépendances sont présentes, le build réussit, l’APK est effectivement disponible et les tests essentiels sont validés. Signaler séparément tout contrôle non exécuté ou échoué.
