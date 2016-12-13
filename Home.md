get prediction, prédire ce qu'on veut prédire, actuellement ty'a "res", mais rajouter dans l'interface une fonction qui est la liste de ce qu'on peut prédire, puis rajouter une fonctyion qui itere sur tout ce qu'on peut prédire

vuqu'on sait ce qu'on va use dans le modele comme feature, ne construire tous les obkets associés par rapport a ceux ci

placeholder -> remplacement par ptython, ok si petit
variables -> ok si grand, on cré des grands trucs puis on choisi l'assign

pouvoir rajouter une deature dynamiquement 'all features de get data"

a chaque debut de saison, se baser sur les 20 premuers cotes des match des bookmakers afin de determiçner l'elo a priori

par semaine

par jour ca semble trop chaud (ca doçit ,evessiter poeins de trucs chaud numero du match par equipe vs quelle etc)

par jour :

dmodifier slices pour pouvoir creer des smlices quis ont les plus grosses possibles telles
 que il 'y a pas deux matchs de la meme equipe a l'interieur d'une meme slice

delta t dans get data
compter le numero du match de tel team vs tel team

creer modele bookmaker

creer variable qui empeche de creer neod ou build apres un run (genre finish init)

coder algo gen en mode propre



Goal IN FINE ->  Faire un regresseur sur plusieurs modèles 

Le "elosplit" est-il compris dans le multidimElo ? Les coder quand meme ?

Modèles :

EloSTDBasic 
EloSTD (Current)
EloSplit ? / EloMultiDim 
EloByPlayer (Many datas)
MarkovChain (Many many datas)

Pseudo-modèles / artefacts : 

"Je veux égaliser" -> Stats sur les buts etc
Importance des matchs !
(Saison-x)*EloSTD (On est meilleurs en fin de saison)
Valeur Marchande des équipes (pour elo debut saison)
Biais Sentimentaux pour chaque équipe
Suivi Elo équipes online ?
