# L'Epopée Textuelle : Cahier des charges (27/10/23)  

## Présentation de la cliente
Emilie Ludo est une entrepreneuse spécialisée dans le domaine des jouets et des jeux de société de réflexion, tels que les Lego. Elle peut être contactée via l'adresse e-mail [v.vandenschrieck@ephec.be](mailto:v.vandenschrieck@ephec.be) et via Teams.  
  
## Présentation du projet
L'idée serait de numériser, sous forme de logiciel, le concept du "livre dont vous êtes le héros". Le concept implique qu'une aventure est narrée au joueur, mais contrairement à un livre de fiction, le joueur choisit après chaque événement quelles seront les actions de son personnage. Au-delà de la simple numérisation de ces aventures, la cliente souhaite la conception d'un outil permettant une certaine automatisation de l'implémentation de nouveaux scénarios et de nouvelles histoires. Le fait d'offrir plusieurs choix doit donc garantir une forte rejouabilité.  
  
À terme, l'idée serait de rendre ces aventures multijoueurs, avec plusieurs héros confrontés au même scénario. Par conséquent, il serait nécessaire de prendre en charge la maintenance et la continuité du logiciel en plus de son développement initial. Il est important de noter que ce n'est pas le projet principal de la cliente, elle attend donc des prestataires qu'ils apportent de nouvelles idées. Le logiciel devrait être prêt pour être déployé auprès du public d'ici la mi-décembre 2023.  

## Objectif de la cliente  
L'objectif de la cliente est de maximiser le nombre de joueurs et, par conséquent, la visibilité du jeu, en se basant sur plusieurs arguments, parmi lesquels les plus importants sont l'immersion et la rejouabilité. À terme, le système économique choisi par la cliente pourrait nécessiter de fidéliser les joueurs en leur proposant du nouveau contenu, qu'il s'agisse de mises à jour techniques du logiciel ou de contenu scénaristique. De plus, elle envisage de permettre aux joueurs de partager leurs créations.  

## Intervenants  
- **la cliente** : LUDO Emilie, spécialiste du jeu de société et des jouets
- **les prestataires** : l’équipe 2TL1-5 composée de DETILLEUX Bruno ; HUYBRECHTS Louis et VERVAEREN Lucien, étudiants de 2e année en Technologie de l’informatique à l’EPHEC.

## Cible / Utilisateurs 
Dans ce contexte, on distingue deux types d'utilisateurs :  
  
- **Le Joueur** : Il s'agit de l'utilisateur qui souhaite créer un personnage et s'immerger dans un scénario existant. Le joueur interagit avec le jeu en prenant des décisions pour son personnage, ce qui influe sur le déroulement de l'histoire.  
  
- **Le Maître du Jeu (ou Administrateur)** : Il s'agit de l'utilisateur qui a le rôle de créer, implémenter et gérer des scénarios au sein du système de jeu. Le maître du jeu est responsable de l'administration du jeu, de la création de nouvelles histoires, et peut décider de les jouer lui-même ou de les partager avec d'autres joueurs.  
  
En fonction des scénarios et des envies de l'utilisateur, celui-ci pourra être Joueur ou Maître du jeu.

## Demandes fonctionnelles
### Les aventures et la jouabilité
- L'implémentation de plusieurs types (patterns) d'événements scénaristiques au sein d'un scénario gérable par le Maître du jeu qui construira le scénario comprend les éléments suivants :  
   1. **La création du personnage** : Le joueur a le choix, en fonction du scénario, soit de sélectionner parmi plusieurs archétypes de personnages (magicien, guerrier, pirate, etc.), soit de créer son propre personnage en spécifiant des détails tels que son espèce, son sexe, sa classe/métier, son arme, ses atouts et ses faiblesses.  
   2. **La réunion de l'équipe** : C'est le moment du scénario où les joueurs se rassemblent (en mode multijoueur) et découvrent les éléments initiaux du scénario, y compris les événements fondateurs du monde, des personnages et de la situation actuelle.  
   3. **La gestion du matériel** : Les joueurs peuvent gérer leur inventaire, qui inclut leur équipement et leurs objets. Ils ont la possibilité de vendre ou d'acheter des ressources, ainsi que de partager leurs ressources entre les personnages.
   4. **Les épreuves** : Il s'agit des différentes situations et aventures auxquelles les joueurs sont confrontés, étroitement liées au scénario. Chaque épreuve est spécifique au contexte de l'histoire.
   5. **La situation finale** : Il représente le point culminant de l'aventure, souvent synonyme de la plus grande difficulté. Après l'épreuve finale, l'histoire se clôture avec une fin qui résout l'intrigue.

- Le système doit permettre au joueur, après chaque événement scénaristique, de choisir les actions de son personnage et d'influencer ainsi la suite du scénario, qui est structurée en utilisant un arbre prédéfini par le créateur du scénario. De plus, ces variations de scénario pourront également être influencées de manière aléatoire en fonction des caractéristiques du personnage. 

- Le personnage joué par le joueur doit être doté de caractéristiques liées à ses traits de caractère et à ses capacités physiques, telles que la force, l'agilité, l'endurance, l'intelligence, la perspicacité, le charisme, etc. Ces différentes caractéristiques auront un impact sur les scénarios en offrant au joueur des choix supplémentaires qui dépendent de ces caractéristiques.

- La composante aléatoire qui accompagne les choix du joueur sera présentée sous forme d'un lancer de dés auxquels s'ajouteront de potentiels bonus ou malus. Ces derniers seront calculés en fonction des caractéristiques et capacités du personnage.

### La gestion technique du logiciel
- Le jeu comprendra plusieurs modes de jeu :
   - **Mode Solitaire** : Le joueur crée son personnage et entreprend une aventure en gérant son personnage et en prenant des décisions.  
   - **Mode Multijoueur** : Chaque joueur crée son propre personnage pour former une équipe. Les différents joueurs choisissent ensuite les actions de leur personnage au tour par tour et peuvent voter pour les décisions du groupe. [Les fonctionnalités précises de ce mode seront définies en collaboration avec la cliente et ne seront pas prioritaires en début de développement.]
   - **Mode Multijoueur avec Maître du Jeu** : Ce mode propose un gameplay asymétrique où les joueurs interagissent de la même manière qu'en multijoueur, mais le scénario et les différentes étapes peuvent être modifiés en temps réel par le Maître du Jeu. [Les fonctionnalités précises de ce mode seront définies en collaboration avec la cliente et ne seront pas prioritaires en début de développement.]

- Le jeu nécessitera un système de sauvegarde et de chargement permettant de conserver les personnages et leur position dans le scénario en cours, en tenant compte des joueurs propriétaires de la partie. Chaque joueur doit disposer d'un compte regroupant ses parties, ses personnages et la progression de ces personnages au sein des scénarios joués.

- Le Maître du jeu doit avoir la capacité d'intégrer ses propres histoires dans le système de jeu en utilisant des patterns d'événements pour créer des scénarios personnalisés.

- Une fois leurs scénarios terminés, les Maîtres du jeu doivent les pouvoir partager, via un lien ou un fichier, à d'autres utilisateurs afin que ceux-ci jouent ces aventures.

- Les utilisateurs doivent avoir accès à une liste d'amis pour qu'ils puissent se partager des scénarios et se rejoindre pour jouer en multijoueur.

- Chaque client doit avoir un compte personnel où il pourra accéder à ses différentes parties, y compris ses personnages, les sauvegardes de ces personnages au sein des scénarios, ainsi que les scénarios qu'il a créés. Ce système de gestion de compte assure une expérience de jeu personnalisée et la possibilité pour les joueurs de créer et de gérer leurs propres aventures.

## Contraintes  
Afin de faciliter la connexion multijoueur, d'assurer une gestion cross-plateforme (compatibilité entre différentes interfaces, comme un ordinateur et un téléphone portable), et d'offrir une interface familière à la majorité de la population, le logiciel sera accessible via une page web dédiée sur un site spécifique. Cela permettra aux joueurs d'accéder au jeu depuis divers appareils tout en utilisant une interface web familière.

## Exigences non-fonctionnelles
- Le système devrait offrir la possibilité aux Maîtres du jeu d'imposer ou de recommander des couleurs spécifiques pour l'arrière-plan de la page web et les différents éléments de celle-ci dans le cadre de leurs scénarios.

- Le système devra permettre aux joueurs de personnaliser les couleurs de l'arrière-plan de la page web et des différents éléments via un menu de paramètres de préférence.

- En ce qui concerne la gestion des données,  
   - Un historique de toutes les parties terminées par les joueurs, y compris les choix qui ont été faits au cours de ces parties.
   - Un historique statistique pour les Maîtres du jeu, qui regroupera toutes les décisions prises par les joueurs qui ont joué à leurs scénarios. Cela aidera les Maîtres du jeu à analyser la manière dont les joueurs ont interagi avec leurs histoires et à ajuster leurs scénarios en conséquence.

## Charte graphique / Ergonomie
La cliente n'a pas encore défini de direction artistique précise pour le moment. Une idée pourrait être de permettre la personnalisation des couleurs de l'arrière-plan et des différents éléments de la page web, soit par le Maître du jeu qui a conçu le scénario, soit directement par le joueur via ses paramètres de préférence. Cela offrirait une flexibilité en termes d'apparence visuelle.  
  
En ce qui concerne l'ergonomie de la page du logiciel, voici les éléments qui la composeront :  
- Un historique de l'histoire de l'aventure, qui présente l'ensemble de la narration et des actions du joueur.
- Un champ de texte où le joueur pourra préciser ses choix ou ses actions.
- Une zone affichant l'ensemble des caractéristiques du personnage ainsi que son inventaire.
- Une zone réservée à l'illustration de l'aventure au moyen d'images.

## Enveloppe budgétaire
Nous nous basons sur le salaire moyen du développeur en Belgique (selon le site be.talent.com) à 21,87 €/h.  
  
Nous estimons la répartition du travail comme suit :  
- 30 heures pour l'identification des besoins de la cliente.
- 45 heures pour l'analyse et la conception de la plateforme.
- 90 heures pour le développement du logiciel.
- 60 heures pour les tests et le déploiement du logiciel.
- 45 heures pour la maintenance et la gestion d'itérations supplémentaires.  
  
Nous estimons la durée totale de travail à 270 heures, réparties entre l'équipe des 3 prestataires. Cela nous amène à un total HTVA de 5904,90 €.  
Ces estimations sont susceptibles de varier au fur et à mesure de l'avancement du projet.

## Planification
Le projet doit être déployé pour mi-décembre 2023. Suivant le mode de fonctionnement Agile, une réunion sera organisée avec la cliente toutes les 3 à 4 semaines.  
  
Selon notre estimation, la planification des contacts avec la cliente devrait suivre ce plan :  
- Pour le 26 octobre, rendre une première définition du MVP, premier prototype du projet.
- Pour le 27 octobre, fournir à la cliente un premier cahier des charges suite à la réunion du 23 octobre.
- Semaine du 6 novembre, 
   - réunion de feedback avec la cliente.
   - démonstration du MVP à la cliente.
   - présentation des schémas UML et analytiques du projet.
- Semaine du 20 novembre, 
   - remise de la totalité des fonctionnalités du projet final à la cliente.
   - mise au point avec la cliente.
- Semaine du 27 novembre, démonstration de la première version fonctionnelle du logiciel.
- Semaine du 4 décembre, lancement des tests unitaires et des tests par les bêta-testeurs.
- Semaine du 11 décembre, déploiement du logiciel final fonctionnel.
- Semaine du 18 décembre, maintenance et amélioration du logiciel.

## Prototype / MVP
La première itération, constituant le Minimum Viable Product, consistera en une aventure tutorielle du logiciel définitif.  
  
L'aventure sera en solitaire et présentera au joueur différentes étapes parmi celles-ci :
1. La création de son personnage
2. La prise en main de l'interface et la mise en contexte du scénario
3. Différentes épreuves que le joueur devra parcourir
4. Un dénouement final présentant un boss de fin d'aventure  
  
Le logiciel sera accessible via des lignes de commandes. Chaque segment de narration sera interrompu par les choix du joueur, présentés sous forme d'une liste numérotée. En fonction de la réponse du joueur, qui est considérée comme valide si elle correspond à un numéro de la liste, un texte de narration spécifique s'affichera. Ce processus se répétera jusqu'à la conclusion de l'histoire du personnage. Après cela, le joueur aura la possibilité de recommencer une nouvelle partie.  
  
Le MVP sera mis à la disponibilité de la cliente la semaine du 6 novembre 2023.  
  