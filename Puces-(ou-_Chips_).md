Les joueurs peuvent composer un deck de 30 cartes à utiliser en combat, appelées puces, ou _chips_ en anglais.<br/>
Ces chips peuvent avoir plusieurs attributs:<br/>
* Leurs DI, ou Damage Indicator. Un nombre avec un ordre de grandeur entre 10¹ et 10² (ou 0 pour certaines cartes.), qui indique le nombre de dégâts que fera la puce à chaque fois qu'elle doit en faire.<br/>
Par exemple, si une puce à 30 en DI, et correspond a un boomerang qui traverse les ennemis avant de revenir vers nous; le boomerang fera 30 à l'aller **et** 30 au retour.
> Attention: dans certaines cartes, les dégâts entre les ennemis peuvent changer sous certaines conditions, et elles seront précisées.
* Leurs type: Corps à corps, distance ou spécial. Assez explicite, à part pour spécial: c'est simplement les puces qui ne font pas de dégâts, déjà, ou bien les puces dont les dégâts ne rentre dans aucune des deux autre catégories.

Sinon, évidemment, chaque puce à un nom et une description, et dans ce document, il y a également un schéma pour chaque puce.
D'ailleurs, voici toutes les puces du jeu!
Mais avant, une session de Q&A (c'est plus une légende des schémas, du coup.):
* Le rond vert c'est le joueur
* Les ennemis c'est les démons emojis là
* Cases bleus: cases free, cases rouges: cases touchées par l'attaque.
* Des fois, un schéma va que nous embrouiller, une bonne descriptions vaut mieux qu'un schéma parfois. Par conséquent, parfois il n'y a pas de schémas.
* Si jamais y'a une attaque qui se fait en plusieurs temps et pas instantanément (voir la prochaine que je vais mettre, j'ai eu une idée), on peux mettre des cases bleues mais avec des chiffres.
* Si vous voyez deux schémas, c'est que l'attaque est légèrement différente en fonction de la position du joueur.
# Chips: Corps à Corps (ou CaC)
### Nom : Mutation : Sword<br/>
Indicateur de dmg: 90<br/>
Description : transforme ton bras en épée, et tape le bloc devant toi.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932050428387369/unknown.png)<br/>
***
### Nom : Mutation : Cleaver<br/>
Indicateur de dmg: 90<br/>
Description : transforme ton bras en large épée, et tape les trois blocs devant toi.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932136126390300/unknown.png)<br/>
***
### Nom : Mutation : Rapier<br/>
Indicateur de dmg: 110<br/>
Description : transforme ton bras en rapière, une longue épée, et tape les deux blocs devant toi en longueur.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932196885090324/unknown.png)<br/>
***
### Nom : Electric Touch<br/>
Indicateur de dmg: 10
Description : Touche l'ennemi devant toi et électrocute le 3 fois d'affilée, puis le stun 2s<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932050428387369/unknown.png)<br/>
***
### Nom : Wifi punch<br/>
Indicateur de dmg: 100<br/>
Description : donne un coup de paume rapide devant toi. Si l'ennemi touché est en plusieurs exemplaires sur le terrain, réplique les dégâts sur les autres exemplaires.<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932050428387369/unknown.png)<br/>
***
### Nom : Sword Rush<br/>
Indicateur de dmg: 40<br/>
Description : transforme ton bras en rapière, une longue épée, et tape les deux blocs devant toi en longueur. Si ça touche, assaille l'ennemi de pleins de coups. Certains coups font aussi des dégâts sur les cases adjacentes. invincible aux attaques distances pdt ce temps là<br/>
Schéma : (le premier coup)<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932196885090324/unknown.png)<br/>

***


# Chips: Distance
### Nom : Ondulation<br/>
Indicateur de dmg: 30<br/>
Description : envoie une onde de choc lente sur les ennemis.<br/>
Schéma:<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931749445120020/unknown.png)
***
### Nom : Brise air<br/>
Indicateur de dmg: 30<br/>
Description : frappe l'air avec ta paume tellement vite que l'onde de choc repousse les ennemis.<br/>
Schéma:<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931845381423174/unknown.png)
***
### Nom : Ex-Slash<br/>
Indicateur de dmg: 30<br/>
Description :  transforme ton bras en épée, et tranche le sol devant toi, afin d'envoyer un projectile de sol genre (c'est clair?). Puis, si le projectile touche, ça projette l'ennemi en l'air, le rendant vulnérable, et tu lui fonces dessus et l'assaille de 5 coups (invincible pdt que tu le frappes, et t'es en l'air.). (l'attaque fait donc 30 + (30*5 = 150) = 180 dégâts totaux.)
Attention: les ennemis invincibles aux projectiles sont donc invincibles à cette attaque.
Inversement, les ennemis invincibles aux CaC seront vulnérables à cette attaque.<br/>
Schéma: (projectile)<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931749445120020/unknown.png)
***
### Nom : Blaster<br/>
Indicateur de dmg: 40<br/>
Description : transforme ton bras en canon et tire un projectile de lumière qui fait des dégâts au premier ennemi touché sur la ligne où tu es (c'est tout)<br/>
(au niveau du code, même pas besoin de faire de projectile, juste des FX sur le canon quand il tire et sur l'ennemi touché le cas échéant)<br/>
***
### Nom : Crow<br/>
Indicateur de dmg: 50<br/>
Description : Lance un corbeau à tête chercheuse. Il se déplace case par case vers l'avant. A chaque fois qu'il va vers l'avant, il peux aussi choisir d'aller a droite ou a gauche en fonction des ennemis qu'il y a.<br/>
***
### Nom : Shock<br/>
Indicateur de dmg: 20<br/>
Description : Comme le canon, moins de dégats, mais stun l'ennemi pendant X secondes (moins de 5 ça c'est sur, mais idk cb)<br/>
***
### Nom : Spear of Justice<br/>
Indicateur de dmg: 30<br/>
Description : Envoie une lance qui transperce les ennemis. A chaque ennemi touché, double les dégâts au prochain ennemi.<br/>
Schéma:<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931749445120020/unknown.png)
***
### Nom : Shockgun<br/>
Indicateur de dmg: 60<br/>
Description : Envoie un petit éclair d'électricité tout droit. Quand il touche un ennemi, repars en direction de l'ennemi le plus proche (derrière cet ennemi touché. L'éclair ne peux pas revenir vers nous genre. clair? ). Les dégats se divisent par 2 à chaque ennemi touché.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931749445120020/unknown.png)
***
### Nom : Kunaïs<br/>
Indicateur de dmg: 10<br/>
Description : lance deux cônes de kunais.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932270222479370/unknown.png)<br/>
***
### Nom : Tsunami<br/>
Indicateur de dmg: 30<br/>
Description : plante tes mains dans le sol, et déclenche un tsunami avec le terrain (pas d'eau, mais avec du BETON genre, parce que tu peux rendre le béton liquide, réarrangement moléculaire)<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928932392209645578/unknown.png)
***
### Nom : Bluetooth Wave<br/>
Indicateur de dmg: 80<br/>
Description : Envoie une onde modérément lente, qui, quand elle touche un ennemi, lui fait des dégâts. Si l'ennemi touché est en plusieurs exemplaires sur le terrain, réplique les dégâts sur les autres exemplaires.<br/>
Schéma :<br/>
![](https://cdn.discordapp.com/attachments/927847696969130004/928931749445120020/unknown.png)
***
### Nom : Open Fire!<br/>
Indicateur de dmg: 40<br/>
Description : transforme ton bras en canon et tire un projectile de lumière qui fait des dégats au premier ennemi touché sur la ligne où tu es (comme le Blaster). Si ça touche, mitraille l'ennemi de pleins de coups. (invincible au CaC pendant ce temps là)<br/>


***




# Chips: Spécial
### Nom : Shock Fiber
Indicateur de dmg: 0/aucun<br/>
Description : ajoute un effet de stun a ta prochaine carte (à chaque fois qu'elle fait des dégats. Si elle fait des dégats plusieurs fois, le stun se cumule)<br/>
***
### Nom : Shield<br/>
Indicateur de dmg: 0/aucun<br/>
Description : crée un bouclier/champ de force/quoi, pour annuler les dégats du prochain coup (et déclenche les frames d'invincibilité après)<br/>
***
### Nom : Harden<br/>
Indicateur de dmg: 0/aucun<br/>
Description : durcis le corps de Suizen. Divise par 2 les dégâts reçus. <br/>
Type : spécial<br/>
***
### Nom : Attack++<br/>
Indicateur de dmg: 20<br/>
Description : augmente l'indicateur de dégâts de la puce précédente choisie de 20<br/>
***
### Nom : Voodoo strike<br/>
Indicateur de dmg: 40<br/>
Description : Fais 30 de dégâts sur le dernier ennemi touché. Si il y en avait plusieurs, alors les touche tous.<br/>