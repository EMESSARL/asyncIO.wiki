Welcome to the asyncIO wiki!
Dans ce wiki, nous allons expliquer quelques concepts clés.
## select
**select** est une fonction du noyau qui permet à un programme de sureveiller un ou plusieurs descripteurs de fichiers, jusqu'à ce qu'ils soient prêts pour des opérations d'entrée/sorties (ex: lecture clavier, affichage à l'écran...). On peut surveiller trois descripteurs principalement:

- Ceux listés dans **readfds** pour voir si il n'y a pas des caractères à lire (si on peut émettre l'appel système *read*)
- Ceux listés dans **writefds** pour voir si il n'y a pas des données en attente d'écriture (si on peut émettre l'appel système write) puis enfin
- Ceux listés dans **exceptfds** pour la gestion des exceptions
Il existe quatre macros qui permettent de gérer les ensembles:
* *FD_ZERO()* : cette macro permet de vider un ensemble (mettre l'ensemble à 0). Il est bien de l'utiliser en tant que première étape de l'initilalisation
* *FD_SET()* : cette macro permet d'ajouter un élément à un ensemble
* *FD_CLR()* : Permet d'enlever un élément d'un ensemble 
* *FD_ISSET()* : Permet de tester qu'un descripteur de fichier appartient à un ensemble.

La syntaxe d'un select se présente ainsi comme suit:

       __int select(int nfds, fd_set *restrict readfds,
                  fd_set *restrict writefds, fd_set *restrict exceptfds,
                  struct timeval *restrict timeout);__
Où **ndfs** représente le plus grand nombre des descripteurs de fichiers définis dans chaque set
et **timeout** est un timer qui spécifie le temps pendant lequel select doit attendre qu'un descripteurs de fichier soit prêt


## pselect
## Différences entre select et pselect
