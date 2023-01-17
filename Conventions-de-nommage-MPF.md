# **Conventions de nommage MPF**

*Sous-répertoires de crazyPinball*
---
* config 
* fonts
* images
* modes
* shows
* sounds

*Nommage des modes "standards"*
---
* attract 
* base
* bonus
* high_scores
* _...à compléter_

*Nommage des modes du jeu*
---
Utilisation d'un préfixe : mission / multi / super / journey. Exemple pour mission :
* mission_steam_targets
* mission_steam_machine_easy
* mission_steam_machine_medium
* mission_steam_machine_hard
* mission_scoop_start
* mission_mushroom
* mission_volcano
* mission_tunnels
* mission_vernes_achievements
* mission_wizard

*Nommage des sous répertoires shows des modes*
---
* Utilisation du préfixe du nom du mode. Ex : attract_
* Puis du type de show comme _slides / _lights / _sounds...
* Et compléter avec un nom significatif. Ex complet : attract_slides_highscore / 
* Est-ce qu'on suffixe par show ?

*Nommage des éléments de configuration des modes*
---
* events / event_player / 
* variable_player / show_player / slide_player / widget_player 
* accruals / counters / timers / shots / shot_profiles / multiballs