subgame
-------
    000170ff  00 00 00 00 00 00 01 00  01 00 00 00 00 00 00 00 
    0001710f  00 00 00 00 02 00 8e 05  9f 05 00 00 21 00 79 05 
                          aa aa bb bb  bb bb cc cc ee ee ff ff
    0001711f  7a 05 7b 05 7c 05 7d 05  83 05 84 05 85 05 86 05
              ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff
    0001712f  87 05 88 05 89 05 8a 05  8b 05 8c 05 8d 05 8e 05 
              ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff
    0001713f  8f 05 90 05 91 05 92 05  93 05 94 05 95 05 96 05 
              ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff
    0001714f  97 05 98 05 99 05 9a 05  9b 05 9c 05 9e 05 9f 05 
              ff ff ff ff ff ff ff ff  ff ff ff ff ff ff ff ff
    0001715f  f1 76 01 00 fd 76 01 00  07 77 01 00 09 77 01 00
              gg gg gg gg gg gg gg gg  gg gg gg gg gg gg gg gg
    0001716f  13 77 01 00 15 77 01 00  1f 77 01 00 29 77 01 00 
              gg gg gg gg gg gg gg gg  gg gg gg gg gg gg gg gg
    0001717f  33 77 01 00 
              gg gg gg gg

unknown = 20 byte  
a = 16bit count  
b = a * 16bit oids : OIDs that represent a correct answer   
c = 16bit count  
d = c * 16bit oid : unknown  
e = 16bit count  
f = e * 16bit oid : all OIDs of the page the game belongs to. Pointing at an OID that is not contained in this list results in "please flip back to page xx" being played (4th playlist in g)   
g = 9 (seems hardcoded) * 32bit pointer to playlistlist  