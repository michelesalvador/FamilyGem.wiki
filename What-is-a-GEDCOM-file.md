A GEDCOM file is a text file with the _.ged_ extension.<br>
Usually every genealogy desktop or web program can import/export genealogical data through a GEDCOM file.

You can open it with any text editor and you will see that it's more ore less human-readable.<br>
This is the content of a small GEDCOM file containing one person:
```
0 HEAD
1 FILE The Simpsons.ged
1 GEDC
2 VERS 5.5.1
2 FORM LINEAGE-LINKED
1 CHAR UTF-8
0 @I1@ INDI
1 NAME Homer /Simpson/
1 SEX M
1 OCCU Safety inspector
2 PLAC Springfield
2 ADDR Nuclear power plant
1 NOTE He loves donuts.
0 TRLR
```

Family Gem makes use of GEDCOM files to import and export family trees.