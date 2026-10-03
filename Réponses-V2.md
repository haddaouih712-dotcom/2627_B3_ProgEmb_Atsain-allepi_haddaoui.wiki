Questions 1 : Notez le hostname et le nom d'utilisateur choisis. Pourquoi est-il nécessaire de définir ces informations avant le premier démarrage d'une Raspberry Pi utilisée sans écran ?

Notre hostname est : C106-MH-WA
Notre identifiant est : userwm.
MDP : 1234@

Définir ces informations permet de configurer la carte SD. En configurant la carte SD, on donne un identifiant et un mot de passe pour s’identifier. Ce qui permet de ne pas laisser n’importe qui se connecter surtout quand plusieurs Raspberry sont connectés. D'ailleurs en configurant, on pourra connecter le Raspberry à un appareil via le même Wifi que notre ordinateur. Ce qui permettra de connecter via SSH ou UART plus facilement à notre ordinateur et notre Raspberry.

Question 2 : Expliquez pourquoi TX est relié à RX et RX à TX. 

Dans notre cas on a une communication série asynchrone par 2 appareils (Le pcb et la Raspberry). Les deux appareils un moment devront échanger des données.  Lorsqu'un appareil envoie un signal en même temps et que TX est relié avec RX et RX à TX, cela évite que des signaux entrent en conflit. Ce qui évite la perte de données. On est sûr de l’avoir bien reçue. TX (transmit) correspond en effet au transmetteur et RX(receive) au récepteur.
TX relié à RX et RX à TX permet une communication entre les émetteurs TX et récepteur RX. Ce qu’on appelle full-duplex.

Le second appareil va devoir envoyer un signal pour confirmer la réception du signal du premier appareil. 

Question 3 : Expliquez le rôle de GND dans cette liaison. 

Le GND est la masse du circuit, la référence applicable pour tous les signaux. Il ferme le circuit électrique par un retour du courant. Il permet de conserver la stabilité et le bon fonctionnement du circuit électrique.
Les signaux UART ont besoin du GND pour être bien interprétés par les cartes électroniques.

Question 4 : Que signifie le réglage 115200 8N1 ? 

Le réglage 115200 8N1 est appelé BAUD rate. Il correspond à la vitesse de transmission en bits par seconde. Baud est une unité de mesure pour quantifier l'envoi de données sous des bits soit des 0 ou des 1.

Le 8 signifie que les données sont découpées en groupes de 8 morceaux (par paquet de 8 bits)
Le N signifie qu'il n'y a pas de vérification pour savoir si l'information a été déformée.
Le 1 sert à indiquer la fin de la transmission d'un caractère. Cela est très souvent utilisé pour l’UART.


Question 5 : Pourquoi ne faut-il pas connecter la broche 5 V de l'adaptateur aux GPIO de la Raspberry Pi ?
Il ne faut pas connecter la broche 5 V de l'adaptateur aux GPIO de la Raspberry Pi car cela risque d’endommager la Raspberry Pi , il ne peut pas supporter 5V. Il peut supporter au maximum 3,3 V.

Question 6 : Que se passe-t-il si le terminal série est configuré à une autre vitesse que la Raspberry Pi ?

Lorsqu'on envoie des instructions de la Raspberry PI au PCB la communication ne va pas se faire et les données peuvent être corrompues.

Question 7 : Dessinez un schéma de câblage représentant le shield utilisé. 

Comparez la connexion UART et la connexion SSH : quels équipements et quelles configurations sont nécessaires dans chaque cas ? Donnez un avantage et une limite à chaque méthode. 

Pour l'UART
Les équipements nécessaires sont : 
Une Raspberry Pi 
Une carte microSD 
Un adaptateur UART-USB 3,3V 
Un terminal série minicom

Les configurations nécessaires sont :
La connexion physique (TX/RX/GND)
L’ajout des paramètres de baud rate
L’écriture de la carte microSD 
L’installation de Minicom sur le terminal 

Un avantage est que tu as accès directement à la Raspberry sans devoir passer un réseau vu que la connexion UART est physique.

Il est donc limitée par la distance physique des câbles qui ne peut pas dépasser quelques mètres pour ne pas perdre le signal. 
 

Tandis que pour le SSH 
Les équipements nécessaires sont :
Une Raspberry Pi 
Un routeur ou un réseau Wifi fonctionnel
Un terminal classique (par exemple : l’invite de commandes)

Les configurations nécessaires sont pour le SSH :
Un réseau fonctionnel
Une authentification par clé SSH ou par mot de passe 
La connexion SSH est une connexion via réseau. On n’a pas besoin d’un cable de plusieurs mètres, très utile pour l’embarquée. 

Néanmoins la connexion SSH est donc totalement dépendante du réseau informatique. Si le Wi-Fi ou le routeur tombe en panne, le réseau est inutilisable et donc la connexion SSH ne peut pas se faire.



Question 8 : Notez l'adresse IP obtenue. Avez-vous accès à internet ? 

en attente de résoudre le problème.  
Notre Raspberry semble avoir accès à internet.(à clarifier)



Question 9 : Pourquoi la commande sudo fonctionne ici ?

La commande Sudo marche sur la Raspberry parce qu'on est un super utilisateur (un utilisateur qui a tous les droits) sur la Raspberry.

Avant la connexion avec la Raspberry 
Lorsqu'on envoie une commande, la commande atteint uniquement la zone accessible par défaut mais n'atteint pas les autres même si la commande sudo existe. C'est à ce moment-là que tu trouves comme réponse une “commande introuvable ou ‘permission denied”.

Avant la connexion avec la raspberry notre terminal pouvait exécuter des commandes pour notre ordinateur Linux. Le moment où on s'est connecté les commandes suivantes s'envoyaient à notre Raspberry dans laquelle on est le super utilisateur. On remarque que le terminal envoie des commandes à partir du moment où on observe myuser@myhost~   avant l'endroit où on commence à écrire.
