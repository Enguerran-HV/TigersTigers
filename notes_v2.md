# TigersTigers - Notes V2

Cette version reprend tout le contenu de `notes.txt` et y ajoute les idées discutées le 22/12/2026.

Repères :
- **[Décidé]** : idée validée
- **[Proposé]** : suggestion, à garder ou à jeter
- **[À décider]** : question ouverte

---

## 1. Objectifs

- Créer un jeu dans le style de Tiger! Tiger! (Xenoblade Chronicles 2)
- Apprendre les bases de Godot
- Réaliser un projet jusqu'au bout
- Développer des compétences de gestion de projet
- Développer des compétences de programmation et de jeu vidéo : code, logique, design

**[Décidé]** Le jeu n'a pas vocation à être vendu ni publié : c'est un entraînement.

## 2. Étapes générales

1. Apprendre les bases du logiciel
2. Faire un premier prototype simple
3. Ajouter la boucle rogue-lite (boutique, upgrades, niveaux)
4. Ajouter sprites, animations, détails
5. GG

---

## 3. Le concept

### Idée centrale

**[Décidé]** Une sorte de rogue : les points et les coffres servent à acheter des upgrades, et de nouveaux niveaux apportent plus de difficulté et de diversité.

C'est plus précisément un **rogue-lite** : on perd la partie, mais on garde de quoi s'améliorer pour la suivante.

### Ce qu'on garde de Tiger! Tiger! [Décidé]

La rejouabilité : obtenir des upgrades pour le personnage. Aucune frustration à corriger dans l'original.

### Boucle de jeu [Décidé]

1. Plonger : le défilement est forcé jusqu'en bas du niveau
2. Ramasser pièces et coffres en chemin
3. En bas, le défilement s'arrête jusqu'à la récupération de l'objet important
4. Remonter avec le butin
5. Acheter des upgrades
6. Replonger, dans le même niveau ou dans le suivant

On ne peut pas remonter avant d'avoir pris l'objet important.

### Vie et mort

- **[Décidé]** Une seule vie par plongée, avec des PV qui baissent quand un ennemi touche le joueur.
- **[Décidé]** Pas de chrono.
- **[Décidé]** À la mort, on perd 80 % du butin. Une upgrade chère permet d'en garder plus.
- **[Proposé]** Découper cette upgrade en paliers (perte de 80 %, puis 60 %, puis 40 %), avec un premier palier abordable.

### Prise de risque

- **[Décidé]** Porter des trésors ne ralentit pas le joueur : ce serait frustrant.
- **[Proposé]** Comme on ne peut pas rentrer plus tôt, le risque vient du placement : les coffres les plus riches sont dans les endroits dangereux, à côté d'un chemin plus sûr.
- **[Proposé]** La remontée est plus tendue que la descente.

### Combat

- **[Décidé]** Pas d'attaque dans le premier prototype.
- **[Décidé]** Ensuite, sans doute une petite attaque dès le début, avec des upgrades de dégâts et de portée.
- **[Décidé]** Les ennemis tués rapportent des points, la même monnaie que celle ramassée sur le terrain.

### Upgrades

**[Décidé]** Un mélange d'upgrades permanentes et d'upgrades valables pour une seule plongée.

**[Proposé]** Viser 4 ou 5 upgrades au début, de préférence celles qui changent la façon de jouer. La répartition ci-dessous est aussi une proposition.

| Upgrade | Durée | Statut |
|---|---|---|
| Garder plus de butin à la mort | Permanente | Décidé |
| Dégâts de l'attaque | Permanente | Décidé |
| Portée de l'attaque | Permanente | Décidé |
| Plus de PV | Permanente | Proposé |
| Plus de vitesse | Permanente | Proposé |
| Dash | Permanente | Proposé |
| Aimant à pièces | Une plongée | Proposé |
| Bouclier qui absorbe un coup | Une plongée | Proposé |
| Remontée d'urgence qui sacrifie la moitié du butin | Une plongée | Proposé |

### Niveaux

- **[Décidé]** Réussir un niveau débloque le suivant, sans rien payer.
- **[Décidé]** Chaque nouveau niveau est plus dur, mais rapporte plus.
- **[Décidé]** La monnaie sert uniquement aux upgrades.
- **[Proposé]** Chaque zone apporte une idée nouvelle, pas seulement des ennemis plus forts : zone sombre, courants qui poussent le joueur, passages étroits.

### Génération aléatoire des niveaux

**[Décidé]** Dessiner environ 10 morceaux de niveau (layouts) à la main, d'environ 10 cases de large sur 20 de haut. Le jeu en tire au hasard et les empile.

Règles **[Proposé]** :
1. **Raccords :** le bas d'un morceau colle toujours avec le haut du suivant. Le plus simple : la même ouverture partout, par exemple les 4 cases du milieu.
2. **Toujours un passage :** chaque morceau se traverse à la descente comme à la remontée.
3. **Pas de doublon :** un morceau déjà tiré ne revient pas dans la même plongée.
4. **Début et fin fixes :** un départ calme, et un fond avec l'objet important. Seul le milieu est aléatoire.

Pour varier sans dessiner plus **[Proposé]** :
- **Effet miroir :** inverser gauche et droite, 10 morceaux en donnent 20.
- **Contenu aléatoire :** plusieurs emplacements pour ennemis et coffres, le jeu choisit lesquels sont remplis.
- **Difficulté :** classer les morceaux en facile, moyen et dur. Les premiers niveaux piochent surtout dans les faciles.

Ordre de grandeur : 5 morceaux tirés parmi 10, sans répétition, donnent 30 240 enchaînements.


### Ennemis

- Statique
- Déplacement constant selon un chemin
- Suit le joueur
- Se déplace seulement s'il repère le joueur

### Univers et style

- **[Décidé]** Univers, héros et graphismes sont secondaires pour le moment.
- **[Décidé]** Plutôt du pixel art, fait avec GIMP ou Inkscape.
- **[Proposé]** GIMP plutôt qu'Inkscape : Inkscape fait du dessin vectoriel, peu adapté au pixel art.

### Histoire

Optionnelle. **[Proposé]** Une phrase de contexte suffit.

---

## 4. Feuille de route

### Phase A - Premier prototype (la plongée)

But : une plongée amusante, sans aucune upgrade.

- [ ] Déplacements
  - [ ] Entrées clavier ZQSD
  - [ ] Fonction de déplacement, avec diagonales
- [ ] Collision avec le décor
  - [ ] Ne pas entrer dans les objets fixes
  - [ ] Bruit de collision
- [ ] Limites de l'écran
- [ ] Défilement forcé de la caméra vers le bas (travelling, suivi d'un chemin)
- [ ] Arrêt du défilement en bas du niveau
- [ ] Un premier ennemi
- [ ] Dégâts : collision avec un ennemi et perte de PV
- [ ] Game over
- [ ] Collectables : pièces et coffre
  - [ ] Bruit de récupération
  - [ ] Affichage du score / logo si récupéré
- [ ] 3 morceaux de niveau pour tester : un facile, un avec un coffre risqué, un avec plus d'ennemis
- [ ] Objet important en bas, qui déclenche la remontée
- [ ] Remontée avec le butin
- [ ] Écran de départ et écran de fin

### Phase B - Boucle rogue-lite

- [ ] Garder les points et trésors gagnés entre les parties
- [ ] Perte de 80 % du butin à la mort
- [ ] Sauvegarde
- [ ] Boutique
- [ ] 4 ou 5 upgrades (permanentes et pour une plongée)
- [ ] Sélection des niveaux, débloqués en réussissant le précédent
- [ ] Tirage aléatoire des morceaux de niveau
- [ ] Passer à environ 10 morceaux, classés par difficulté
- [ ] Autres types d'ennemis
- [ ] Projectile d'attaque, orienté selon le déplacement
- [ ] Élimination des ennemis (collision projectile-ennemi), qui rapporte des points

### Phase C - Sprites et animations

- [ ] Personnage : 2D de base, animations de déplacement et de dégâts
- [ ] Ennemis : 2D de base, animations idle et/ou de déplacement selon le type, de destruction
- [ ] Décors : 2D de base, variantes aléatoires

### Phase D - Bonus

- [ ] Histoire ?

---

## 5. Points de vigilance

- **Taille du prototype :** s'en tenir à la phase A avant d'ajouter le reste.
- **Équilibrage :** des upgrades trop fortes rendent le jeu trop facile ; trop chères, elles le rendent répétitif.
- **Récompenses :** si un niveau facile rapporte presque autant qu'un dur, le joueur le refera en boucle au lieu d'avancer.
- **Hasard :** des niveaux entièrement générés seraient difficiles pour un premier projet.
- **Temps :** graphismes, animations et équilibrage prendront sans doute plus de temps que les mécaniques.

## 6. À décider

À trancher en testant le prototype :
- [ ] Que se passe-t-il si le défilement coince le joueur contre un mur ? (De mémoire, dans l'original, on traversait.)
- [ ] Combien de temps dure une plongée ?
- [ ] Quelle largeur pour les morceaux ? 10 cases, ou plutôt 14 à 16 pour avoir un chemin sûr et un passage risqué côte à côte ?

Avant la phase B :
- [ ] Y a-t-il une vraie fin, ou un jeu sans fin au score ?

Plus tard :
- [ ] Quel univers, quel héros, et pourquoi descend-il ?

---

## 7. Mémo Godot

Principe : orienté objet, on ajoute des fonctions aux objets.

### Corps et zones

| Node | Rôle | Exemples |
|---|---|---|
| Node2D | Polyvalent : regroupe des nodes, sert de groupe ou de racine sans besoin particulier | Racine de scène |
| CharacterBody2D | Déplacement par script, gestion des collisions, détection sol et murs | Joueur, ennemis, PNJ |
| RigidBody2D | Objet physique : gravité, force, rebond | Projectile, objet qui chute |
| StaticBody2D | Possède une collision, pas de physique | Mur, sol, plateforme fixe |
| AnimatableBody2D | Contrôlé ou piloté par animation, interagit avec les autres corps physiques | Plateforme mobile, porte, décor mobile |
| Area2D | Détecte les corps entrants et sortants (signal `body_entered`), sans blocage physique | Collectable, zone de dégâts, checkpoint, déclencheur |

### Collision et détection

| Node | Rôle | Exemples |
|---|---|---|
| CollisionShape2D | Forme physique au choix, enfant d'un corps physique | Dès qu'une collision simple est nécessaire |
| CollisionPolygon2D | Forme de collision personnalisée | Terrain irrégulier, forme particulière |
| RayCast2D | Lance un rayon dans une direction, donne l'objet touché et permet de connaître la distance | Vérifier si quelque chose est devant |
| ShapeCast2D | Projette une forme dans une direction, détecte les objets | Vérifier une largeur, un espace |

### Affichage

| Node | Rôle | Exemples |
|---|---|---|
| Sprite2D | Affiche une image | Décors, icônes |
| AnimatedSprite2D | Succession d'images, plusieurs animations (idle, run, jump...) | Personnage 2D animé |
| GPUParticles2D | Particules calculées par la carte graphique | Feu, fumée, explosion |
| CPUParticles2D | Comme GPUParticles2D mais avec le processeur, plus simple | Petits effets |

### Caméra, trajets et monde

| Node | Rôle | Exemples |
|---|---|---|
| Camera2D | Ce que voit le joueur, peut suivre le personnage | Vue du jeu |
| Path2D | Chemin courbe, trajectoire personnalisée | Suivi de trajet, rails |
| PathFollow2D | Fait avancer un objet sur un Path2D | Ennemi ou caméra sur un trajet |
| TileMapLayer | Construction de niveau avec des tuiles | Murs, décors |
| Parallax2D | Défilement du décor indépendant de la caméra | Arrière-plan |
| CanvasModulate | Teinte globale | Cycle jour/nuit, ambiance |

### Son

| Node | Rôle | Exemples |
|---|---|---|
| AudioStreamPlayer2D | Son placé dans le monde 2D, volume selon la distance | Explosion, ennemis |
| AudioStreamPlayer | Son non spatialisé | Musique, interface |

### Navigation

| Node | Rôle | Exemples |
|---|---|---|
| NavigationRegion2D | Zone dans laquelle un PNJ peut se déplacer, sert au calcul de chemin | Zone de déplacement |
| NavigationAgent2D | Calcule le chemin vers une destination, donne le prochain point, évite d'autres agents au besoin | Ennemi qui poursuit, PNJ en ville |

### Éléments de base

- **Personnage :** CharacterBody2D
- **Input :** Projet -> Paramètres du projet -> Contrôles (Input Map) -> donner un nom à l'action, puis associer une touche
- **Collision :** ajouter un enfant CollisionShape2D au node
- **HUD :** à compléter
- **Déplacement :** dans un script

```gdscript
extends CharacterBody2D

@export var speed := 200.0

func _physics_process(_delta):
	var direction := Input.get_vector("gauche", "droite", "haut", "bas")
	velocity = direction * speed
	move_and_slide()
```

La V1 utilisait `velocity.x/y +/-= 1` : la vitesse s'accumule à chaque frame et le personnage ne s'arrête plus.

---

## 8. Conclusion

À compléter.
