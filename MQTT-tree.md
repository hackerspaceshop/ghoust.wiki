
/GHOUST/clients/GHOUST_<ID1>-<ID2>/status

/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/
/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/button
/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/accelerometer
/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/gestures

/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/
/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/led
/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/vibro
/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/buzzer
/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/accel_warn
/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/accel_out

erklaerungen:


--

/GHOUST/clients/GHOUST_<ID1>-<ID2>/status

verwende ich derzeit noch nicht.
sollte wohl CONNECTED / DISCONNECTED reinschreiben, villeicht macht das aber auch der server.


--

im events tree werden events am client an den server geschickt


/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/button

da werden diese values reingeschrieben:
CLICK und LONGPRESS


--

/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/accelerometer
derzeit wird da reingeschrieben:
WARNSHOCK (<float>)
OUTSHOCK (<float>)

(<float>) == der wert der zu dem trigger gefuehrt hat
(eine anzahl von shocks ueber einen zeitraum der grosser ist als der threshold)

--

/GHOUST/clients/GHOUST_<ID1>-<ID2>/events/gestures


PORTRAIT_UP
PORTRAIT_DOWN
LANDSCAPE_RIGHT   
LANDSCAPE_LEFT     
FLAT


koennte man mal nehmen zur spielconfig oder so..
wird derzeit noch nicht verwendet und die werte sind relativ zum accelerometer.

vielleicht sollten wir es ueber MQTT TRIGGERN wenn wir diese events geschickt haben wollen.
beim start eines menuevorgangs oder so..

--

im config tree werden values vom server am client gesetzt.

/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/led
RAW:1023,1023,1023  
= R,G,B die einzenlnen felder muessen derzeit noch genau 4 zeichen lang sein.
zB 0023 statt ,23,  also RAW:0023,0512,1023

es wird noch einen vierten parameter geben fuer ein timeout nach dem diese farbe wieder verschwindet.

PRESET:<1-5> (noch nicht implementiert)


--

/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/vibro

PRESET:<1-4>
unterschiedliche vibromuster. TBD

RAW:<frequency>,<duration>


--


/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/buzzer


PRESET:<1-5>
unterschiedliche sounds.
diese events sind blocking und sollten derzeit nicht WAEHREND dem spiel aufgerufen werden.
(hoert ohnehin keiner.)

RAW:<frequency>,<duration>
setzt den buzzer fuer eine gewissen zeit auf eine gewisse frequenz.
(nonblocking)

--

/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/accel_warn
erwartet  eine float zahl..
derzeit default 10.0 

damit setzt man den THRESHOLD bevor ein warning getriggert wird.


/GHOUST/clients/GHOUST_<ID1>-<ID2>/config/accel_out
erwartet eine float zahl..
derzeit default 20.0 


damit setzt man den THRESHOLD bevor ein OUTSHOCK getriggert wird.
