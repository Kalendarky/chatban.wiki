# Ako pouzit chatban API ?


(stiahneme si chatban.inc a dáme do zložky include)
Potom do pluginu na začiatok dáme:

`#include <chatban>`

# Odomknú sa funkcie:
* `chatban_isbanned(id) //zisti cim je hrac zabanovany`
* `chatban_getban_time_seconds(id) //Zisti na kolko sekund dostal hrac ban.`
* `chatban_getban_time_minutes(id) //Zisti na kolko minut dostal hrac ban.`
* `chatban_getban_time_remain(id) //zisti kolko sekund ostava do konca banu.`

# Chatban_isbanned(id)
`Vrati cisla 1 (ak ma hrac ban) 0 ak nema hrac ban.`
# Chatban_getban_time_seconds
`Vrati na kolko sekund dostal hrac ban.`
# Chatban_getban_time_minutes
`Vrati na kolko minut dostal hrac ban.`
# Chatban_getban_time_remain(id)
`Vrati kolko sekund zostava do vyprsania banu.`