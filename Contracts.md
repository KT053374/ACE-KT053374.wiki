### Contracts - Easier than you think.

First off, clone an existing contract. (For instance this one - [First Contact](https://github.com/ACEmulator/ACE-World-16PY-Patches/blob/master/Database/Patches/2011-05-LostCityOfNeftet/9%20WeenieDefaults/Gem/Gem/44175%20Contract%20for%20First%20Contact.sql)

Next change the String Fields (name, description).  Now go to Integer32 fields and adjust Unique (if needed).
For the last bit, you will need to change the Integer 32 field #349.  To find that value, search for the weenie on http://ac.yotesfan.com/, using the Contract WCID (if you don't know it, search the pcap'd weenies repo here to find it [PCAP'd Weenies Dynamic Repo Find File](https://github.com/ACEmulator/ACE-PCAP-Dynamics-Exports/find/master) link).  

Once you get to the contract weenie page, scroll to you get the IntVals section, and its labeled `USE_CREATES_CONTRACT_ID_INT (349)`.  That number to the right of the field is what you need.  Now just input that value, save the file.  Your Done!