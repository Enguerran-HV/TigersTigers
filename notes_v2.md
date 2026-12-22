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

**[Décidé]** Une sorte de rogue : les points et les coffres servent à acheter des upgrades et de nouveaux niveaux, pour plus de difficulté et de diversité.

C'est plus précisément un **rogue-lite** : on perd la partie, mais on garde de quoi s'améliorer pour la suivante.

### Boucle de jeu [Proposé]

1. Plonger
2. Ramasser pièces et coffres
3. Remonter avec le butin (ou mourir)
4. Acheter des upgrades ou un niveau
5. Replonger plus loin

### Prise de risque [Proposé]

- Seul ce qu'on remonte est vraiment gagné.
- Chaque coffre pose un choix : rentrer maintenant ou continuer ?
- Plus on porte de trésors, plus on est lent.
- Le retour est plus tendu que l'aller.

### Upgrades [Proposé]

Viser 4 ou 5 upgrades au début, de préférence celles qui changent la façon de jouer.

| Upgrade | Type |
|---|---|
| Plus de vie | Classique |
| Plus de vitesse | Classique |
| Sac plus grand | Classique |
| Dash | Change le jeu |
| Aimant à pièces | Change le jeu |
| Bouclier qui absorbe un coup | Change le jeu |
| Remontée d'urgence qui sacrifie la moitié du butin | Change le jeu |

### Niveaux [Proposé]

Chaque zone apporte une idée nouvelle, pas seulement des ennemis plus forts :
- Zone sombre où l'on voit mal
- Zone avec des courants qui poussent le joueur
- Zone avec des passages étroits

Pour la variété : dessiner des morceaux de niveau à la main et les enchaîner dans un ordre aléatoire, plutôt que tout générer.

### Ennemis

- Statique
- Déplacement constant selon un chemin
- Suit le joueur
- Se déplace seulement s'il repère le joueur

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
- [ ] Défilement forcé de la caméra (travelling, suivi d'un chemin)
- [ ] Un premier ennemi
- [ ] Dégâts : collision avec un ennemi et perte de vie
- [ ] Game over
- [ ] Collectables : pièces et coffre
  - [ ] Bruit de récupération
  - [ ] Affichage du score / logo si récupéré
- [ ] Remontée avec le butin
- [ ] Écran de départ et écran de fin

### Phase B - Boucle rogue-lite

- [ ] Garder les points et trésors gagnés entre les parties
- [ ] Sauvegarde
- [ ] Boutique
- [ ] 4 ou 5 upgrades
- [ ] Sélection et achat de niveaux
- [ ] Autres types d'ennemis
- [ ] Projectile d'attaque, orienté selon le déplacement
- [ ] Élimination des ennemis (collision projectile-ennemi)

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
- **Hasard :** des niveaux entièrement générés seraient difficiles pour un premier projet.
- **Temps :** graphismes, animations et équilibrage prendront sans doute plus de temps que les mécaniques.

## 6. À décider

- [ ] À la mort, perd-on tout le butin, la moitié ou rien ? (Proposition : la moitié)
- [ ] Que se passe-t-il si le défilement coince le joueur contre un mur : dégâts, mort ou poussée ?
- [ ] Qu'est-ce qui plaisait le plus dans Tiger! Tiger!, et qu'est-ce qui agaçait ?
- [ ] Quel univers et quel héros ?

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
