Next Saving:

## Saving Parts
- go into your OnSave() Method

add this line
`
ScrewablePart.SaveScrews(this, new ScrewablePart[]{ exhaust_header_screwable }, "test.txt");
`
- first parameter is your mod (usually this
- second is an array of ScrewablePart, this should be filled with all your screwable objects that belong to your mod.
so only call this ONCE with an array of all ScrewablePart
- the last parameter is the name of your saveFile (only add the NAME you want, not the complete path this is done automatically

