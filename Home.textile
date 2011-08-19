h2. Logic Circuit Simulator for Sauerbraten

You have to know how to compile Sauerbraten and how to use editmode in Sauerbraten.<br>For logic circuit examples look into the provided map /map logicsim.

h2. Installation

All you need to do is copy the files into your sauerbraten src folder.<br>Merge them if u have modded files allready!

h2. Commands

|_.command|_.values|_.usage|
|/lscan||with that command you set up the circuit which you like to get simmulated
select the circuit and do /lscan for scanning it<br>if you allready have a circuit scanned than it will be cleared first|
|/lset||toggles an element
select the element which u want to toggle and do /lset to set it on or off
u can also shoot on the element to toggle it|
|/lpause|0 or 1|could be 0 or 1<br>with /lpause 1 you pause physical upadates
usefull if you do lsettimes to have them startet simultaneously|
|/lsettimes|_int_ hightime <nowiki>[<nowiki>_int_ lowtime<nowiki>]<nowiki>|for bottons it takes one int time value as input
which declares how long the button will stay high (ms)
for rectangle signal generator it needs two int time values
the first describes how long the signal stays high <nowiki>*<nowiki>|
|/lgettimes||outs the times from the selected element|
|/lbuildtimer|_int_ hightime <nowiki>[<nowiki>_int_ lowtime<nowiki>]<nowiki>|create a binary timer input for buttons or rectangle signals
for bottons it takes one int time value as input
which declares how long the button will stay high (ms)
for rectangle signal generator it needs two int time values
the first describes how long the signal stays high <nowiki>*<nowiki>|
|/lreset||resets the circuit elements to its default state<br>(the state from scan)|
|/lclear||frees all circuit data and set renderable elements back to normal sauer render|
<nowiki>*<nowiki> minmal time step is round 20ms

h2. Advice

Before loading a new map or save the current map you should clear the circuit manualy with lclear. (this will be fixed in future)