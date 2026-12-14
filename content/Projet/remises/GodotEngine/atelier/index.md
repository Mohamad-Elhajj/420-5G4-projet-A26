+++
title = "Atelier"
weight = 3
+++

### 1. Préparer le projet à partir du dossier de départ

* Extraire le [dossier de départ](2d-project-assets.zip) contenant `project.godot`, les scènes (`happy_boo.tscn`, `slime.tscn`, `gun.tscn`, `bullet.tscn`, `mob.tscn`, `pine_tree.tscn`, `survivors_game.tscn`) et les scripts de base.
* Ouvrir le gestionnaire de projet Godot, cliquer sur **Import** une fois la coche verte affichée, puis sur **Edit** pour ouvrir l'éditeur.
* Repérer l'arbre de scène (*Scene dock*) en haut à gauche et l'inspecteur sur la droite.

![Alt text](godotA1.png)

![Alt text](godotA2.png)

---

### 2. Créer le personnage et les collisions

* Partir de la scène visuelle du personnage (*Happy Boo*) et ajouter un nœud `CharacterBody2D` pour gérer les déplacements et les collisions.
* Sélectionner `CharacterBody2D`, ouvrir le menu d'ajout de nœud (`Ctrl + A` ou `Cmd + A` sur Mac), ajouter un `CollisionShape2D` puis valider avec `Entrée`.
* Assigner une ressource `CircleShape2D` dans l'inspecteur et régler son rayon via la poignée du *viewport* (avec l'outil de sélection actif) ou la propriété `Radius`.

---

### 3. Déplacement, animations et dégâts du joueur (`player.gd`)

* Déclarer le signal `health_depleted` et la variable `health = 100.0` sur le nœud `CharacterBody2D` du joueur.
* Configurer les actions d'entrée `move_left`, `move_right`, `move_up` et `move_down` dans les paramètres du projet via le bouton **`+`**.
* Dans `_physics_process(delta)`, calculer le vecteur de direction avec `Input.get_vector(...)`, déplacer le joueur à `SPEED = 600.0` avec `move_and_slide()`, et déclencher `play_walk_animation()` ou `play_idle_animation()` sur `%HappyBoo`.
* Vérifier les ennemis présents dans `%HurtBox` via `get_overlapping_bodies()`, réduire `health` selon `DAMAGE_RATE = 6.0` et `delta`, mettre à jour `%HealthBar.value`, puis émettre `health_depleted` lorsque `health <= 0.0`.

```gdscript
extends CharacterBody2D

signal health_depleted

var health = 100.0


func _physics_process(delta):
	const SPEED = 600.0
	var direction = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	velocity = direction * SPEED

	move_and_slide()
	
	if velocity.length() 0.0:
		%HappyBoo.play_walk_animation()
	else:
		%HappyBoo.play_idle_animation()
	
	# Taking damage
	const DAMAGE_RATE = 6.0
	var overlapping_mobs = %HurtBox.get_overlapping_bodies()
	if overlapping_mobs:
		health -= DAMAGE_RATE * overlapping_mobs.size() * delta
		%HealthBar.value = health
		if health <= 0.0:
			health_depleted.emit()
```

**Explication du code :**
* **En-tête et état initial (`extends CharacterBody2D`, `signal health_depleted`, `var health = 100.0`)** : le script hérite de `CharacterBody2D` (nœud adapté aux déplacements contrôlés par code et aux collisions). Il déclare un signal personnalisé `health_depleted` (qui préviendra la scène principale lorsque la vie tombe à zéro) et initialise `health` à `100.0`.
* **Déplacement (`_physics_process(delta)`)** : à chaque étape physique, `Input.get_vector("move_left", "move_right", "move_up", "move_down")` lit les quatre directions d'entrée sous forme d'un vecteur normalisé. Multiplié par `SPEED = 600.0` et assigné à `velocity`, il est appliqué par `move_and_slide()`, qui gère automatiquement la vitesse et les glissements contre les obstacles.
* **Animations (`%HappyBoo`)** : selon que la longueur de `velocity` est supérieure à `0.0` ou non, le joueur déclenche `play_walk_animation()` ou `play_idle_animation()` sur le nœud unique `%HappyBoo`.
* **Réception de dégâts et mort (`# Taking damage`)** : `%HurtBox.get_overlapping_bodies()` récupère les ennemis en contact avec la zone de dégâts du joueur. S'il y en a, la vie diminue proportionnellement à `DAMAGE_RATE = 6.0`, au nombre d'ennemis présents (`overlapping_mobs.size()`) et à `delta` (pour que la cadence reste indépendante du *framerate*). La barre de vie `%HealthBar.value` est mise à jour en continu, et si `health <= 0.0`, le signal `health_depleted.emit()` est émis.

---

### 4. Assembler la scène de jeu et le suivi caméra

* Créer ou ouvrir la scène principale de jeu et y placer le joueur.
* Ajouter les éléments de décor et leurs collisions pour délimiter l'aire de jeu.
* Configurer la caméra pour qu'elle suive les déplacements du joueur.

---

### 5. Arme, visée et tir (`gun.gd`)

* Attacher le script à un nœud `Area2D` représentant l'arme sur le personnage.
* Dans `_process(_delta)`, récupérer les corps à portée avec `get_overlapping_bodies()` et orienter l'arme vers le premier ennemi détecté avec `look_at(target_enemy.global_position)`.
* Dans `shoot()` (déclenchée par le signal `timeout` d'un `Timer`), instancier `res://bullet_2d.tscn`, aligner `global_transform` sur `%ShootingPoint.global_transform` et ajouter le projectile à `%ShootingPoint`.

```gdscript
extends Area2D


func _process(_delta):
	var enemies_in_range = get_overlapping_bodies()
	if enemies_in_range.size() 0:
		var target_enemy = enemies_in_range.front()
		look_at(target_enemy.global_position)


func shoot():
	const BULLET = preload("res://bullet_2d.tscn")
	var new_bullet = BULLET.instantiate()
	new_bullet.global_transform = %ShootingPoint.global_transform
	%ShootingPoint.add_child(new_bullet)


func _on_timer_timeout() -void:
	shoot()
```

**Explication du code :**
* **Visée vers l'ennemi (`_process(_delta)`)** : à chaque image, `get_overlapping_bodies()` retourne les corps physiques entrés dans la zone de détection de l'arme (`Area2D`). S'il y a au moins un ennemi (`size() 0`), l'arme sélectionne le premier (`front()`) et tourne vers lui avec `look_at(target_enemy.global_position)`.
* **Création d'un projectile (`shoot()`)** : la scène `res://bullet_2d.tscn` est préchargée et instanciée. Son `global_transform` (position, rotation et échelle globales) est copié sur celui de `%ShootingPoint` afin que la balle parte exactement de l'extrémité de l'arme et dans la bonne orientation, puis elle est ajoutée comme enfant de `%ShootingPoint`.
* **Cadence de tir (`_on_timer_timeout()`)** : cette fonction réagit au signal `timeout` d'un nœud `Timer` et appelle `shoot()` à intervalles réguliers.

---

### 6. Projectiles et dégâts (`bullet_2d.gd`)

* Attacher le script à la scène `Area2D` du projectile.
* Dans `_physics_process(delta)`, déplacer le projectile vers la droite selon sa `rotation` à `SPEED = 1000` et supprimer le nœud (`queue_free()`) si `travelled_distance` dépasse `RANGE = 1200`.
* Connecter `_on_body_entered(body)` pour détruire le projectile (`queue_free()`) et appeler `body.take_damage()` si la méthode existe sur la cible touchée.

```gdscript
extends Area2D


var travelled_distance = 0


func _physics_process(delta):
	const SPEED = 1000
	const RANGE = 1200

	position += Vector2.RIGHT.rotated(rotation) * SPEED * delta
	
	travelled_distance += SPEED * delta
	if travelled_distance RANGE:
		queue_free()


func _on_body_entered(body):
	queue_free()
	if body.has_method("take_damage"):
		body.take_damage()
```

**Explication du code :**
* **Suivi de distance (`var travelled_distance = 0`)** : variable accumulant la distance parcourue par le projectile depuis son apparition.
* **Déplacement et limite de portée (`_physics_process(delta)`)** : le projectile avance vers la droite locale (`Vector2.RIGHT`) tournée selon sa `rotation`, à la vitesse `SPEED = 1000` par seconde (`* delta`). À chaque étape, `travelled_distance` augmente de `SPEED * delta` ; dès qu'elle dépasse `RANGE = 1200`, `queue_free()` détruit proprement le projectile pour éviter qu'il ne continue indéfiniment hors écran.
* **Collision avec une cible (`_on_body_entered(body)`)** : dès que la balle (`Area2D`) entre en contact avec un corps (`body`), elle se détruit avec `queue_free()`. Elle vérifie ensuite `if body.has_method("take_damage"):` et appelle `body.take_damage()`, ce qui permet d'infliger des dégâts à tout ennemi disposant de cette méthode sans provoquer d'erreur sur un décor qui n'en a pas.

---

### 7. Ennemis, poursuite, santé et explosion (`mob.gd`)

* Attacher le script au nœud `CharacterBody2D` de l'ennemi, avec une vitesse aléatoire (`randf_range(200, 300)`), `health = 3` et une référence vers `/root/Game/Player`.
* Lancer l'animation de marche (`%Slime.play_walk()`) dans `_ready()`, puis diriger l'ennemi vers le joueur à chaque étape physique avec `global_position.direction_to(player.global_position)` et `move_and_slide()`.
* Dans `take_damage()`, jouer l'animation de blessure (`%Slime.play_hurt()`), décrémenter `health` et, lorsque `health == 0`, instancier `res://smoke_explosion/smoke_explosion.tscn` à la position de l'ennemi avant d'appeler `queue_free()`.

```gdscript
extends CharacterBody2D

signal died


var speed = randf_range(200, 300)
var health = 3

@onready var player = get_node("/root/Game/Player")


func _ready():
	%Slime.play_walk()


func _physics_process(_delta):
	var direction = global_position.direction_to(player.global_position)
	velocity = direction * speed
	move_and_slide()


func take_damage():
	%Slime.play_hurt()
	health -= 1

	if health == 0:
		var smoke_scene = preload("res://smoke_explosion/smoke_explosion.tscn")
		var smoke = smoke_scene.instantiate()
		get_parent().add_child(smoke)
		smoke.global_position = global_position
		queue_free()
```

**Explication du code :**
* **Propriétés et référence au joueur** : le script déclare `signal died`, tire une vitesse aléatoire (`randf_range(200, 300)`) pour varier le rythme des ennemis, fixe `health = 3`, et récupère le nœud joueur via `@onready var player = get_node("/root/Game/Player")`.
* **Initialisation et poursuite (`_ready()` et `_physics_process(_delta)`)** : au démarrage de l'ennemi, `%Slime.play_walk()` lance l'animation de marche. Dans `_physics_process`, `global_position.direction_to(player.global_position)` calcule le vecteur unitaire pointant vers le joueur ; multiplié par `speed` dans `velocity` puis passé à `move_and_slide()`, il fait avancer l'ennemi vers le joueur.
* **Dégâts et explosion (`take_damage()`)** : chaque coup reçu joue l'animation `%Slime.play_hurt()` et retire `1` point de vie. Quand `health == 0`, le script instancie `res://smoke_explosion/smoke_explosion.tscn`, l'ajoute au parent de l'ennemi (`get_parent().add_child(smoke)`) — afin que l'animation d'explosion survive à la destruction de l'ennemi —, la positionne à `global_position` puis supprime l'ennemi avec `queue_free()`.

---

### 8. Apparition des ennemis et écran de Game Over (`game.gd`)

* Attacher le script à la racine `Node2D` de la scène de jeu (`Game`).
* Dans `spawn_mob()`, choisir une position aléatoire le long du chemin (`%PathFollow2D.progress_ratio = randf()`), instancier `res://mob.tscn`, copier `%PathFollow2D.global_position` et ajouter l'ennemi à la scène via `_on_timer_timeout()`.
* Préparer l'écran de fin de partie (centrage du `Label` dans son conteneur, masquage par défaut et accès unique `%GameOver`), puis connecter `health_depleted` du joueur à `_on_player_health_depleted()` pour afficher `%GameOver.show()` et mettre le jeu en pause (`get_tree().paused = true`).

```gdscript
extends Node2D


func spawn_mob():
	%PathFollow2D.progress_ratio = randf()
	var new_mob = preload("res://mob.tscn").instantiate()
	new_mob.global_position = %PathFollow2D.global_position
	add_child(new_mob)


func _on_timer_timeout():
	spawn_mob()


func _on_player_health_depleted():
	%GameOver.show()
	get_tree().paused = true
```

**Explication du code :**
* **Génération aléatoire d'ennemis (`spawn_mob()` et `_on_timer_timeout()`)** : `%PathFollow2D.progress_ratio = randf()` place le point le long d'un chemin (`Path2D` / `PathFollow2D`) à une proportion aléatoire entre `0.0` et `1.0`. Le script instancie `res://mob.tscn`, copie `%PathFollow2D.global_position` sur `new_mob.global_position` et l'ajoute à la scène (`add_child(new_mob)`). `_on_timer_timeout()` déclenche cette fonction à chaque fin de minuteur.
* **Écran de Game Over et pause (`_on_player_health_depleted()`)** : lorsque le joueur émet `health_depleted`, cette fonction affiche l'interface `%GameOver.show()` et met le jeu en pause via `get_tree().paused = true`.

### 9.Corriger de l'atelier

> [!TIP]-Dépôt de correction
> Consultez le dépôt GitHub de l'atelier pour comparer ou corriger votre projet : [Mohamad-Elhajj/godot-atelier](https://github.com/Mohamad-Elhajj/godot-atelier).