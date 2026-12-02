# GOLtore — Conway, matière vivante

Une expérience interactive du **Jeu de la vie de Conway**, représentée sur un tore en 3D. Observez les cellules évoluer, dessinez sur la surface et explorez un monde sans bord.

La simulation utilise une grille **2D périodique**, enroulée visuellement sur un tore : les bords opposés sont voisins. Il ne s’agit pas d’un automate cellulaire volumique en 3D.

## Démarrer

Téléchargez [conway-tore.html](conway-tore.html) puis ouvrez-le dans un navigateur récent disposant de **WebGL 2** et de l’accélération graphique.

Le projet tient dans un seul fichier HTML, avec ses styles, son JavaScript et ses shaders. Aucune installation, compilation, clé API ou connexion à un service externe n’est nécessaire. Le fichier téléchargé fonctionne hors ligne.

Pour le servir localement, depuis le dossier du dépôt avec Python 3 :

```sh
python -m http.server 4173 --bind 127.0.0.1
```

Ouvrez ensuite [http://127.0.0.1:4173/conway-tore.html](http://127.0.0.1:4173/conway-tore.html).

## Explorer et créer

- **Observer** : faites tourner le tore en glissant ; zoomez à la molette ou par pincement à deux doigts.
- **Créer** : la simulation se met en pause. Dessinez, effacez ou posez un planeur, un oscillateur ou un canon à planeurs de Gosper.
- **Pinceaux** : 1 cellule, 3 × 3, 9 × 9 ou 21 × 21.
- **Annuler** : restaure l’état précédant le dernier geste sauvegardé ; un seul niveau d’annulation.
- **Réglages** : capacité, densité du prochain réensemencement, rythme, grille, rotation lente et fond granulaire.
- **Thèmes** : Pigment, Abysses et Épure.
- **Immersion** : masque progressivement les commandes et demande le plein écran lorsque le navigateur l’autorise.

Revenez à **Observer**, puis lancez **Lecture** pour faire évoluer votre création.

| Commande | Action |
| --- | --- |
| Espace | Lecture / pause |
| Flèche droite | Avancer d’une génération et rester en pause |
| R | Resemer une population aléatoire |
| Ctrl / ⌘ + Z | Annuler le dernier geste sauvegardé |
| I | Activer / quitter l’immersion |
| Échap | Fermer le panneau actif ou quitter l’immersion |
| Double-clic en observation | Recentrer le tore |

Les raccourcis de lecture et de navigation ne s’appliquent pas lorsqu’un champ ou un bouton a le focus ; les boutons restent utilisables au clavier.

## Règles et couleurs

La simulation suit **B3/S23** :

- une cellule morte naît si elle possède exactement trois voisines vivantes ;
- une cellule vivante survit avec deux ou trois voisines ;
- dans les autres cas, elle meurt.

Les couleurs indiquent l’âge : naissance à 1 génération, jeune de 2 à 7, mature de 8 à 31, ancienne à partir de 32.

La capacité va de **32 768 à 8 388 608 cellules**, avec **524 288 cellules par défaut**. Le compteur « cellules » indique la capacité totale de la grille, pas le nombre de cellules vivantes. Le rythme demandé varie de 1 à 30 générations par seconde ; la cadence réelle dépend de l’appareil.

## Publier sur GitHub Pages

Dans les [réglages Pages du dépôt](https://github.com/ZhuGG/GOLtore/settings/pages) :

1. Choisissez **Deploy from a branch**.
2. Sélectionnez **main** et **/(root)**.
3. Enregistrez et attendez la fin du déploiement.

Une fois Pages activé et le déploiement réussi, l’expérience sera accessible à cette adresse :

**https://zhugg.github.io/GOLtore/conway-tore.html**

Cette adresse est la cible de publication, pas une confirmation que Pages est déjà activé. Le fichier conserve son nom actuel : utilisez le chemin complet `/conway-tore.html` pour ouvrir l’expérience directement.

[Documentation officielle GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Technique et limites

- Calcul des générations sur le GPU, avec deux textures R8 alternées.
- Rendu WebGL 2 sur un maillage fixe, sans objet JavaScript par cellule.
- Commandes à la souris, au clavier et tactiles ; interface adaptée aux petits écrans.
- Simulation suspendue lorsque l’onglet est masqué, sans rattrapage des générations au retour.
- **Aucune sauvegarde persistante** : recharger la page réinitialise l’expérience.
- Les grandes capacités peuvent ralentir ou dépasser la mémoire graphique disponible. Réduisez la capacité sur un appareil limité.
- En cas de perte du contexte WebGL, rechargez la page.
- Le mode immersion reste utilisable même si le plein écran est refusé.

## Vérification

Contrôles effectués sur le fichier du dépôt : syntaxe JavaScript valide, absence d’identifiants HTML dupliqués, présence des éléments référencés par les appels `$('…')`, absence de ressources externes chargées par le fichier.

Ces contrôles statiques ne valident pas le rendu GPU. Avant diffusion, vérifier dans un navigateur : démarrage, pause et pas à pas, édition et annulation, motifs sur grille vide, thèmes, immersion, rotation et zoom sur téléphone.
