### header
-----------
    00017071  01 00 0b 00 05 00 00 00  04 00 81 05 00 00 6f 00
              aa aa bb bb rr rr cc cc  zz zz yy yy xx xx ww ww   
    00017081  de 00 97 76 01 00 a9 76  01 00 ab 76 01 00 ad 76 
              vv vv dd dd dd dd dd dd  dd dd dd dd dd dd dd dd
    00017091  01 00 b9 76 01 00 ff 70  01 00 83 71 01 00 05 72
              dd dd dd dd dd dd ee ee  ee ee ee ee ee ee ee ee
    000170a1  01 00 87 72 01 00 09 73  01 00 8b 73 01 00 0d 74
              ee ee ee ee ee ee ee ee  ee ee ee ee ee ee ee ee
    000170b1  01 00 8f 74 01 00 11 75  01 00 93 75 01 00 15 76 
              ee ee ee ee ee ee ee ee  ee ee ee ee ee ee ee ee
    000170c1  01 00 03 00 00 00 00 00  00 00 00 00 00 00 00 00
              ee ee uu uu uu uu uu uu  uu uu uu uu uu uu uu uu
    000170d1  00 00 00 00 00 00 c5 76  01 00 d3 76 01 00 e1 76
              uu uu uu uu uu uu gg gg  gg gg gg gg gg gg gg gg
    000170e1  01 00 e3 76 01 00 e5 76  01 00 e7 76 01 00 e9 76 
              gg gg gg gg gg gg gg gg  gg gg gg gg gg gg gg gg
    000170f1  01 00 eb 76 01 00 ed 76  01 00 ef 76 01 00 
              gg gg gg gg gg gg gg gg  gg gg gg gg gg gg

    0x00018EE0:                      06 00 05 00 05 00 04 00 03
                                     aa aa bb bb rr rr cc cc ii
    0x00018EF0: 00 05 00 00 00 04 00 03 00 49 06 00 00 6F 00 DE
                ii ii ii ii ii ii ii zz zz yy yy xx xx ww ww vv
    0x00018F00: 00 F7 93 01 00 03 94 01 00 05 94 01 00 07 94 01
                vv dd dd dd dd dd dd dd dd dd dd dd dd dd dd dd
    0x00018F10: 00 13 94 01 00 1F 94 01 00 2B 94 01 00 7B 91 01
                dd dd dd dd dd hh hh hh hh hh hh hh hh ee ee ee
    0x00018F20: 00 81 8F 01 00 FF 8F 01 00 7D 90 01 00 FB 90 01
                ee ee ee ee ee ee ee ee ee ee ee ee ee ee ee ee
    0x00018F30: 00 FD 91 01 00 7D 92 01 00 FB 92 01 00 79 93 01
                ee ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff
    0x00018F40: 00 03 00 00 00 03 00 00 00 00 00 00 00 00 00 00
                ff uu uu uu uu uu uu uu uu uu uu uu uu uu uu uu
    0x00018F50: 00 00 00 00 00 37 94 01 00 49 94 01 00 57 94 01
                uu uu uu uu uu gg gg gg gg gg gg gg gg gg gg gg
    0x00018F60: 00 65 94 01 00 73 94 01 00 75 94 01 00 77 94 01
                gg gg gg gg gg gg gg gg gg gg gg gg gg gg gg gg
    0x00018F70: 00 79 94 01 00 7B 94 01 00 7D 94 01 00 7F 94 01
                gg gg gg gg gg gg gg gg gg gg gg gg gg jj jj jj
    0x00018F80: 00
                jj

**a:** 16bit type (type 253 is special see below)  
**b:** 16bit count: number of subgames  
**r:** 16bit number of rounds to play in this game  
**c:** 16bit count, for gametype 6 followed by c*16bit; seen values for other gametyptes are 0 and 1  
**i:** c*16bit
**z:** 16bit: number of rounds to start with the "pre next round" sound, after that play the "pre last round" sound  
**y:** 16bit: this defines the OID that triggers the "repeat last media" action  
**x:** 16bit unknown (3151 in "Englisch Detektive")  
3151 is an empty script in "Englisch Detektive"  
**w:** 16bit unknown (111 in all "Bauernhof" games, 3152 in "Englisch Detektive")  
111 is not a valid OID for "Bauernhof", 3152 is an empty script in "Englisch Detektive"  
**v:** 16bit unknown, sometimes v=2*w (222 in all Bauernhof games, 3150 in "Englisch Detektive")  
222 is not a valid OID for "Bauernhof", 3150 is an empty script in "Englisch Detektive"  
**d:** 5 (seems hardcoded) * 32bit pointers to playlistlist
playlistslist 1: played when the game starts  
playlistslist 2: played when the next level has been reached (game types 1, 4 and 40)  
playlistslist 3: played after the game is finished (one playlist is selected randomly)  
playlistslist 4: played at the beginning of a round  
playlistslist 5: played at beginning to the last round  
**h:** 2 * 32bit pointers to playlistlist (only for game type 6, not in this example). Judging from the referenced media found here in some products these playlists seem to be ignored. Sometimes the playlists are identical to the last two of the d.  
    - playlists at the beginning of a round  
    - playlists played at beginning to the last round   
**e:** b * 32bit pointers to [[subgames]]
**f:** c * 32bit pointers to second set of subgames
**u:** 10 (this seems hardcoded) * 16bit. For each playlist in the playlistlist g u contains a 16bit value. At the end of the game u is checked from left to right. Each number in u is compared against the number of correct answers that the player has achieved throughout the game. The first number in u that is <= the number of correct answers defines the playlist to be played. u must be ordered in descending order. Example: u contains [5,3,1,0,0,0,0,0,0,0]. This means: if the player has 5 or more correct answers, the first playlist of g is played, when the player has 3 or 4 correct answers, the second playlist is played, if he has at least one correct answer, playlist 3 is played else playlist 4.  
**g:** 10 (seems hardcoded) * 32bit pointer to playlistlist  


now it differs on gametype  
**gametype 6**  
**j:** 1 * 32bit pointer to playlist  

**gametype 7**  
**j:** 1 * 32bit pointer to playlistlist  

**gametype 8**  
**j:** 1 * 32bit pointer to oidlist  
**k:** 1 * 32bit pointer to gameidlist  
**l:** 2 * 32bit pointer to playlistlist  

**gametype 9**  
**j:** 75 * 32bit pointer to playlistlist  

**gametype 10**  
**j:** 1 * 32bit pointer to playlistlist  

**gametype 16**  
**j:** 1 * 32bit pointer to oidlist  
**k:** 3 * 32bit pointer to playlistlist  

**other gametypes**  
nothing

### gametype 253

Type 253 is special and only consists of the value 0x00fd. It is supposed that this is some kind of (additional) "end of games" marker although this is redundant because the number of games can be found in the game table, too.

[In an earlier version of this document it was noted that the playlistlist for the power on sound that directly follows the 0x00fd belongs to this game. But as this playlistlist is referenced in the header (0x0071) this seems wrong now.]



playlistlist
------------
000176f1 01 00 f7 76 01 00 
         aa aa bb bb bb bb
         
a = 16bit count (can be zero than no b is present)
b = a * 32bit pointer to playlist


playlist
--------
000176f7 02 00 b3 01 ba 01
         aa aa bb bb bb bb

a = 16bit count
b = a * 16bit id of media to be played


oidlist
--------
Example:
          03 00 b2 06 b3 06 b4 06
          aa aa bb bb bb bb bb bb
a = 16bit count
b = a * 16bit oids

TODO: add live example


gameidlist
----------

Example:
          03 00 0a 00 0b 00 0c 00
          aa aa bb bb bb bb bb bb
a = 16bit count
b = a * 16bit game ids

TODO: add live example

