# Andantino en jeu

Carnet de défis pour travailler l'étude n°3 en la majeur (Andantino), op. 60 de Matteo Carcassi, à la guitare classique.

## Contenu

- **Pré-étude** : six échauffements tirés de l'étude (gamme, triolets à vide, chant sur l'arpège, enchaînement la, ré, mi7, basses tenues, passage difficile de B). Chacun rapporte des points et déverrouille les phrases qui l'utilisent.
- **Quiz** sur les armures et sur les accords de l'étude.
- **Exemples sonores** : les 24 mesures de l'étude, note pour note (édition Mutopia), jouées par une guitare synthétisée dans le navigateur. Choix du passage ou d'une mesure seule, tempo de ♩ = 30 à 90 (paliers 40 à 72, montée automatique de 2 par tour de boucle), variantes rythmiques de travail (long-court-court, court-court-long, court-long-court, groupé avec arrêt, accords plaqués), plans sonores (équilibre visé, chant exagéré, tout au même niveau, chant seul, chant et basse, sans le chant), clic du métronome.
- **Bouton « Écouter »** sous chaque portée des fiches (exercices, gammes et accords, passages de la valse), avec tempo et variante rythmique.
- **Manche interactif** pour rejouer la gamme de la majeur sur deux octaves.
- **Métronome** avec triolets et paliers à débloquer (♩ = 40 à 72), règle des trois exécutions sans faute.
- **Sections** notées en étoiles, **séance du jour**, rangs et badges.

## Onglet « Audition valse »

Préparation d'une audition sur une valse (mardi 15 décembre 2026) : compte à rebours, plan de bataille jour par jour avec la dernière partie en priorité, notes d'aisance de 1 à 5 par partie et par jonction, test de filage complet (prêt après trois filages sans arrêt), points de reprise tirés au hasard, métronome 3/4. Accessible aussi par l'adresse `#valse`.

## Onglet « Gammes et accords »

Huit fiches de gammes et d'accords travaillés musicalement (mesure, tempo, nuance et main droite des pièces), dans les positions et les doigtés de la valse et de l'Andantino : la bascule sol majeur → do majeur (m32 → m33), trois fiches en sol majeur (parties A et B), deux en do majeur (trio, dont la sortie de la mesure 38), deux en la majeur (Andantino). Routine de 12 minutes avant le morceau. Accessible par l'adresse `#gammes`.

## Synchronisation

La progression est gardée dans le navigateur, et synchronisée sur Supabase (projet « Music Noel », table `andantino_progress`) grâce à un code de synchronisation saisi sur chaque appareil. La table n'est pas lisible directement : l'accès passe uniquement par les fonctions `andantino_get(p_code)` et `andantino_save(p_code, p_state)`. La clé publiable incluse dans la page est prévue pour un usage côté navigateur.

## Publication

`index.html`, servi par GitHub Pages depuis la racine de la branche par défaut. `sw.js` (service worker) garde la page et VexFlow en cache : après une première ouverture en ligne, la page et ses exemples sonores fonctionnent sans réseau. La synchronisation Supabase reprend au retour du réseau.

## Journal

- 19/12/2026 : exemples sonores (lecteur de l'étude, boutons « Écouter » sous les portées), mode hors connexion, mesure 23 corrigée dans la carte (chant fa♮ – mi, pas fa♯).
