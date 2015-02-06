# Test mode
Hold the volume-down button while pressing the power-on button to enter this mode.  
In this mode, pressing volume-up and volume-down switch between different testing modes:
* Reading the recognized OID in Chinese
* Test of the OID circuitry


# Audio formats
Supported:  
OGG, MP3  (with a stereo sound quality at the headphone jack comparable to an MP3 player!)  

Not supported:  
AAC/MP4

# Firmware updates
Firmware updates are done by placing .upd files on the pen. There's a file called `LanguageInfo.txt` on the pen which is supposed to define the names of the update files that the pen is looking for. The file contains a list like this:

    3
    999 GERMAN Update3202.upd
    998 FRENCH Update3202_fr.upd
    997 DUTCH Update3202_nl.upd

The first column indicates the language OID code (it is the OID that is used to initialize a new pen to use a specific language. Every new pen is delivered with an activation sheet with a printed field that contains that OID to be read (once) by the pen), the second column is the word the pen i slooking for in GME files to match the language of the pen. And the third column is - obviously - the name of the corresponding update file for that language. 

It is currently untested how strict this is and what happens when you feed an update file of a different language to your pen. 

For some languages there are (additional) update files that are named differently. Upto now these have been identified/found on the Ravensburger site:
* for Germany
    * Update3202.upd
    * 2013 update.upd
* for France
    * Update3202_fr.upd
    * Update3202MT_fr.upd
* for Italy
    * Update3202_it.upd
    * Update3202MT_it.upd
* for the Netherlands
    * Update3202_nl.upd
    * Update3202MT_nl.upd
* for Belgium (dutch language)
    * Update3202_nl.upd
    * update encrypt normal freq.upd (which is the same as the german update.upd)
* for Russia
    * Update3202MT_ru.upd

It is currently unknown what `MT` in some of the file names stands for. The `3202` is the short name of the main processor Chomptech ZC3202.

