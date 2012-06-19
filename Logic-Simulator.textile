h2. Logic Circuit Simulator for Sauerbraten

You have to know how to compile Sauerbraten and how to use editmode in Sauerbraten.<br>For logic circuit examples look into the provided map /map logicsim or visit the <a href="http://wrack.github.com/sauerbraten-logic-simulator" target="_blank">project webpage</a>.

h2. Installation

All you need to do is copy your package folder from sauerbraten to the downloaded sauerbraten-logic-simulator project and compile it.
Merge them if u have modded files allready! (<a href="https://github.com/wrack/sauerbraten-logic-simulator/compare/logic-simulator" target="_blank">compare with sauerbraten justice</a>)
If you are on windows, you can run the lsim_sauerbraten.bat without compiling.
You also need to copy the .dll files from your sauerbraten/bin/ directory to your downloaded bin/ folder to run the lsim_sauerbraten.bat file.

h2. Circuit Elements

|_.type|_.element|
|I|led
speaker|
|IO|torch (NOR)
radio button
buffer
punchcard
in-out bit|
|O|switch
button
collidable button
rectangle signal generator
switchable rectangle signal generator
out bit|

h2. Build Circuits

First see the provided map (/map logicsim).
As you see, a circuit should be build with one gridpower.
If u lscan (see commands) a circuit, you have to use the gridpower it is build with.
Input elements(I) can get input from all faces and output elements(O) do outpu on all faces.
Only input and output elements(IO) do output on top and get input on all other faces.
In the provided map you will also find some examples how to build logic gates and hook them together to logic circuits.

h2. Commands

|_.command|_.values|_.usage|
|/lscan||with that command you set up the circuit which you like to get simmulated
select the circuit and do /lscan for scanning it<br>if you allready have a circuit scanned than it will be cleared automaticly|
|/lrescan||rescan the last scanned circuit|
|/mplscan||multiplay lscan (other players need this mod too)|
|/lset||toggles an element
select the element which u want to toggle and do /lset to set it on or off
u can also shoot on the element to toggle it|
|/lpause|0 or 1|could be 0 or 1<br>with /lpause 1 you pause physical upadates
usefull if you do lsettimes to have them startet simultaneously|
|/lsettimes|_int_ hightime <nowiki>[<nowiki>_int_ lowtime<nowiki>]<nowiki> (ms)|for bottons it takes one int time value as input
which declares how long the button will stay high (ms)
for rectangle signal generator it needs two int time values
the first describes how long the signal stays high <nowiki>*<nowiki>|
|/lgettimes||outs the times from the selected element|
|/lbuildtimer|_int_ hightime <nowiki>[<nowiki>_int_ lowtime<nowiki>]<nowiki> (ms)|create a binary timer input for buttons or rectangle signals
for bottons it takes one int time value as input
which declares how long the button will stay high (ms)
for rectangle signal generator it needs two int time values
the first describes how long the signal stays high <nowiki>*<nowiki>|
|/ltimestep|_int_ time (ms)|simulation timestep time in ms|
|/lreset||resets the circuit elements to its default state<br>(the state from scan)|
|/lclear||frees all circuit data, sets renderable elements back to normal sauer render and stops all speaker sounds|
<nowiki>*<nowiki> minmal time step is 1ms

h2. Advice

Have fun!