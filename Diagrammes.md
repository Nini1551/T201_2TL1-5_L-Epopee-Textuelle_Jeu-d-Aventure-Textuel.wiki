# Diagrammes du projet - Epopée textuelle
## Diagramme UML
![Diagramme UML](https://github.com/Nini1551/T201_2TL1-5_L-Epopee-Textuelle_Jeu-d-Aventure-Textuel/blob/main/rsc/diagram/Diagramme%20UML%20-%20Epop%C3%A9e%20textuelle.png)  
  
Chaque utilisateur a un nom d'utilisateur et un mot de passe protégé. Ses données peuvent être affichées sous un certain format.  
Un joueur est un utilisateur qui a un identifiant de joueur. Chaque joueur peut avoir plusieurs personnage-joueurs. Il peut ainsi en ajouter ou en effacer à sa guise.  
  
Un personnage-joueur a un nom, certaines compétences et un inventaire. Un inventaire répertorie la quantité de chaque type d'objet du personnage. Ses informations peuvent être affichées sous un certain format.  
  
Une aventure est jouée par au moins un personnage-joueur. Un personnage-joueur peut jouer plusieurs aventures. Une aventure garde en mémoire le chemin de son fichier de sauvegarde d'où elle pourra tirer sa progression. La progression d'un joueur dans une aventure consiste au choix actuel dans lequel son personnage se situe. Le joueur peut sauvegarder la partie. Si le joueur est perdu dans l'histoire, il peut toujours demander d'afficher l'entièreté de la narration qu'il a parcouru à ce moment-là. Une aventure est lié à un scénario.  
  
Une aventure peut être lancée. En lançant une partie, le joueur pourra choisir de nouveaux choix jusqu'à la fin de l'aventure. lancé Une aventure peut être lancée sous forme de lignes de commandes ou via une interface utilisateur.
  
Un scénario contient son premier choix, le choix d'introduction, ainsi qu'un nom et un identifiant de scénario. L'entièreté du scénario peut être affiché sous un certain format.  
  
Un choix est un embranchement du scénario. Il a un numéro de choix qui sert d'indice par rapport à son scénario, un libellé qui le définit en une phrase, un texte de narration qui explique pleinement son contenu et une liste des sous-choix auxquels il mène. Un choix est final quand il n'a aucun sous-choix.    

## Diagramme d'architecture
![Diagramme d'architecture](https://github.com/Nini1551/T201_2TL1-5_L-Epopee-Textuelle_Jeu-d-Aventure-Textuel/blob/main/rsc/diagram/Diagramme%20architecture%20-%20Epop%C3%A9e%20textuelle.png)  
  
L'Epopée Textuelle est jouable sur smartphone, tablette et ordinateur via une page web. Les données de sauvegarder seront stockées sur un serveur externe à la machine des utilisateurs.  