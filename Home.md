### Changes to PreCapture Application

Some changes have been made to produce a custom ETH version of the PreCapture Application to suit the needs of the ETH Entomological Collection. These changes have been tested and approved, and are used in production by the ETH Entomological Collection for label printing. 

The original version was developed at Harvard University and can be found here:
https://github.com/MCZbase/PreCapture

1. Taxon Barcode Label Fields
The following fields are “Darwin Core” fields that are be displayed in this order on the “Fields” screen of the ETH PreCaptureApp. The Harvard PreCaptureApp had different fields. This required changing an XML file that is inside the jar, and also changing the Java code where necessary.
Taxon (when authority file is loaded then we see something in this select box) Family
Subfamily
Tribe
Genus
SpecificEpithet (species name)
SubspecificEpithet (subspecies name)
InfraSpecificEpithet (if there is an aberration, this is the name given to the form/aberration/variety)
InfraSpecificRank (epithet type. Is it a form, aberration, variety, season. VAR/AB etc.) Authorship (person who named the object at the lowest taxonomic rank) Occasionally this field will be blank.
Collection (donor - record who gave the collection)
Drawer number
Number To Print (how many labels. Ex. 2 or 1 or 3 and it all gets put together in one big sheet). Default is always 1
Note: remove the numbers from the screen
Note: can change the XML file to modify the fields without changing java code. resources/... Note: Whatever fields we use, these should also be consistent with the DataShot program that reads the Taxon barcode label and parses the information into the appropriate fields in the database
Note: remove Identification Qualifier
Note: There may be more than one subspecies with the same species name. Ensure the correct name is inserted into the Authorship field.

2. Bugfix: Taxonomy field select box
The taxonomy field should also work - when you select a taxon field, the other fields are auto-filled.

3. Bugfix: No values carried over
The values should not stay there all the time when you leave the screen. This seems to be a bug where sometimes fields are carried over to the next screen from the previous screen. Probably done on purpose for herbarium sheets because the taxon label is attached to each sheet and could be repeated many times with only a minor change. In the insect collection one taxon label is used for each unit tray which may contain up to 60 individuals with the same information.

4. Change: Collection field
Collection – This field should appear on every single label until it changes. It should remember the value that was last entered, including a blank field if no value entered. If the field is not present to show (i.e. removed from the XML configuration file) then it will not appear anywhere.

5. Label Layout
The layout of the ETH PreCaptureApp has changed from the original Harvard version.
Family: Subfamily: Tribe [ Barcode here ]
Genus species subspecies InfraSpecificRank InfraSpecificEpithet [SubSpecificEpithet may or may not be included when InfraSpecificRank and InfraspecificEpithet are used, and InfraSpecificRank should not be italicized
Author, Date
Collection
Drawer number
Note: colon only appears if there is something after it
Note: if first line is too long then it wraps to the next line and everything gets wrapped around)
Note: After tribe, there is a hard return. The first two lines all on their separate line, unless they wrap around
Note: only genus name is capitalized and all are separated by a space.
Author and/or date may or may not have square and/or round parentheses. The whole 3rd line comes from authority file in one string all together - all comes from the authority file.

6. Change: Label and Font Format
The font size and font type were changed, and the size of bar codes, size of labels so that they are more readable. The original labels were Times, we changed it to Sans Serif.

7. Authority File
This functionality has not changed, and here are some notes on how it works and how it is used at ETH:
When loading the app, there is no authority file loaded. User loads it manually once. Go to File - Configuration - Data Sources
Then Load Taxon Authority File
The Authority File is for the selectable values on this screen
Sometimes there are new species that are not in the authority file. We need to be able to manually add a species that is not in the file by:
a) Editing the file itself
b) Or having an additional screen that allows to add values to this authority file and
save the file – this feature was discussed but not implemented.

