
**Project Programs**


Prog. 1: Check Blocks:
Check for enough sand (), water (), rocks (), door (1), windows (6), oak wood planks (), oak wood (), and leafs (). 

Prog. 2: Scan:
Scan for empty space at least 62x50.
If true clear trees/other objects

Prog. 3: Mountain:
Place rocks to build a mountain.

Prog. 4: Dig Stage 1:
Digs dirt in preparation for sand.

Prog. 5: Beach:
Places sand.

Prog. 6: Dig stage 2:
Digs dirt in preparation for water.

Prog. 7: Water:
Places Water

Prog. 8: Dig stage 3:
Digs dirt on mountain in preparation for river water

Prog. 9: River Water:
Places River Water.

Prog. 10 : Hotel Prep:
Prepares area for Hotel.

Prog 11: Hotel build:
Builds hotel structure.

END
'
*Resort Programs

Hotel Room password:
print("Enter Password to gain access to Room: 1")
password = read("*")
if password == "RM. 1100110" then
print("Password Accepted")
redstone.setOutput("back",true)
sleep(12)
redstone.setOutput("back",false)
os.shutdown()
else
print("ACCESS DENIED, Wrong Password")
sleep(2)
os.shutdown()
end