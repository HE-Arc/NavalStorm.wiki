/login

/logout qui ramène à /login

/register -> login automatique une fois fait -> redirection /game/connexion automatique

/profile

/game/connexion

/game/<gameId>/1 -> Phase de placement des bateaux

/game/<gameId>/2 -> Phase de jeu

/ ou /home amènent à /login

Dans /login un bouton amène à /register

Une fois Log, /game/connexion avec dans le Header un lien vers /profile, /logout, /game/connexion

Quand phase 1(placement des bateaux) est terminée -> /game/<gameId>/2 redirection automatique

Quand jeu terminé, résultat avec page JS et bouton pour rediriger sur /game/connexion