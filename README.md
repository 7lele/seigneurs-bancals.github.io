# Seigneurs Bancals

Jeu de bataille pour téléphone, vue de dessus : on construit son village, on place ses unités sur le champ de bataille avec un budget, puis le combat se joue tout seul avec une physique un peu bancale.

**Jouer :** https://7lele.github.io/seigneurs-bancals.github.io/

## Modes
- **Campagne** : 15 niveaux, 1 à 3 étoiles selon le budget utilisé.
- **Village** : Hôtel de ville, Mine d'or (production hors-ligne), Caserne (déblocage des unités), Forge (améliorations).
- **Bac à sable** : placez les deux armées librement.
- **Duel par codes** : sans serveur. On s'échange des codes (défi puis réponse) et le combat rejoué est identique.
- **Duel en direct** : pair-à-pair WebRTC via PeerJS, placement simultané et combat synchronisé.

## Technique
- Un seul fichier `index.html`, sans build ni dépendance (PeerJS est chargé seulement pour le mode direct).
- Canvas 2D optimisé pour mobile : simulation à pas fixe, grille spatiale, particules en réserve fixe, cadavres dessinés une fois dans le sol, qualité adaptative.
- Simulation déterministe (hasard à graine, trigonométrie maison) : les deux joueurs calculent localement le même combat, seules les armées transitent sur le réseau.

![Village](docs/village.png) ![Direct](docs/direct.png) ![Combat](docs/combat.png)
