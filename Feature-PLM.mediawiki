Product Lifecycle Management (PLM) is concerned with the parts and assemblies that make up a product, their manufacturing process, and changes made to this information over time.

SCC PLM data follows the development of the ''Aircraft Wireless Receiver''. The wireless receives amplitude modulated (AM) signals in the commercial broadcast medium-wave spectrum of 530 kHz – 1710 kHz, and requires no external power.

== Project Timeline ==

{|
|-
| '''Iteration''' || '''Name''' || '''Date''' || '''Description'''
|-
| 1 || Prototype || 2013-01-01 || PCA-level for prototyping (no enclosure)
|-
| 2 || PCB Revision || 2013-01-02 || Revised PCB layout
|-
| 3 || Product Release || 2013-01-03 || Top-level marketing assembly
|-
| 4 || Manufacturing Improvements || 2013-01-04 || Cost and quality improvements
|-
| 5 || Field Service Kit || 2013-01-05 || Field service parts kit
|}

'''Iteration 1 - Prototype Printed-Circuit-Assembly'''

The 20000004 Rev 00 Parts List was released with child parts and assemblies for building a small number of prototype units. The assembly included an earphone, wire for a stubby antenna and preliminary user manual, but no enclosure. Manufacturing process documentation included a product part breakdown structure diagram, a work instruction for packing beta test units and a work instruction for fabricating PN 20000001, a custom inductor.

'''Iteration 2 - Revised PCB'''

The electrical schematic was revised to correct connectivity of the PCB-type inductor, the PCB design was revised to correct the inductor layout, and new PCB CAM files were generated. The mechanical dimensions of the PCB were also corrected, a Master Drawing for the PCB was created, and an assembly drawing and work instruction were created for assembly of the circuit board. In addition, the work instruction for the custom inductor PN 20000001 was updated with format changes. The rev level of the PN 20000001 was not changed, as no changes were made to the part (i.e. fit, form and function of the inductor were not affected by the work instruction change).

'''Iteration 3 - Top-level Marketing Assembly (product release)'''

The product Parts List was restructured for release of the product, and a new top-level marketing assembly part number was created. An enclosure with hardware was added, the manual and earphone were moved to the marketing assembly, and the stubby antenna was removed and the user manual was updated, 

'''Iteration 4 - Cost and Quality Improvements'''

To aid assembly and test, the circuit board orientation in the enclosure was inverted (mounting copper-side up now instead of component-side up), allowing direct access to circuit board components and off-board wiring while mounted in the enclosure. The location of the holes in the enclosure base and lid were adjusted for the new circuit board orientation, and the enclosure artwork modified accordingly. To document the changes, the PCA assembly diagram and work instruction were updated for the tuning capacitor being mounted on the opposite side of the PCB, and the enclosure-level assembly diagram and work instruction were updated for PCA mounting change (orientation and new shorter standoffs).

'''Iteration 5 - Field Service Kit'''

A kit of parts useful for field service was released. The service kit and contents was created in response to requests from field service technicians to provide more effective and efficient field service.

== Part Revision by Iteration ==

{|
|-
| '''Part Number''' || '''Title''' || '''Iteration 1''' || '''Iteration 2''' || '''Iteration 3''' || '''Iteration 4''' || '''Iteration 5'''
|-
| 10000001 || ASSY,AIRCRAFT WIRELESS || 0 || 1 || 2 || 3 || 3
|-
| 10000002 || ENCL,AIRCRAFT WIRELESS || - || - || 0 || 1 || 1
|-
| 10000003 || ASSY,MKTG,AIRCRAFT WIRELESS || - || - || 0 || 1 || 1
|-
| 20000001 || IND,830UH,AIRCRAFT WIRELESS || 0 || 0 || 0 || 0 || 0
|-
| 20000002 || PCB,AIRCRAFT WIRELESS || 0 || 1 || 1 || 1 || 1
|-
| 20000003 || PCA,AIRCRAFT WIRELESS || 0 || 1 || 1 || 2 || 2
|-
| 50000001 || DOC,USER,AIRCRAFT WIRELESS || 0 || 0 || 1 || 1 || 1
|-
| 80000001 || BOX,IP54,4.74X3.13X2.17IN,ALUM,BLK,SCREWS || - || - || 0 || 0 || 0
|-
| 80000002 || STANDOFF,HEX,4-40,0.75IN,NYLON || - || - || 0 || 0 || 0
|-
| 80000003 || SCREW,MACHINE,PHIL,4-40X1/4,SS || - || - || 0 || 0 || 0
|-
| 80000004 || WASHER,FLAT,4-40 || - || - || 0 || 0 || 0
|-
| 80000005 || BOX,SHIPPING,5X4X2,CARDBOARD,WHITE || - || - || 0 || 0 || 0
|-
| 80000006 || STANDOFF,HEX,4-40,0.5IN,ALUM || - || - || - || 0 || 0
|-
| 80000007 || WASHER,LOCK,#4,INTERNAL TOOTH || - || - || 0 || 0 || 0
|-
| 90000001 || WIRE,MAGNET,38AWG,POLY || 0 || 0 || 0 || 0 || 0
|-
| 90000002 || MAG,FERRITE ROD,1/4IN X 4IN,MATL=61 || 0 || 0 || 0 || 0 || 0
|-
| 90000003 || TAPE,ELECTRICAL,3/4IN,BLUE,VINYL || 0 || 0 || 0 || 0 || 0
|-
| 90000004 || CONN,PHONE,F,MONO,PCB,3.5MM || 0 || 0 || 0 || 0 || 0
|-
| 90000005 || CAPV,150-230PF,TOP ADJUST,PCB || 0 || 0 || 0 || 0 || 0
|-
| 90000006 || DIO,SIG,GERM,0A95,AXIAL,D0-7,GLASS || 0 || 0 || 0 || 0 || 0
|-
| 90000007 || CAP,ELEC,10UF,16V,20%,RADIAL,ROHS || 0 || 0 || 0 || 0 || 0
|-
| 90000008 || CAP,CER,33PF,100V,10%,RADIAL,ROHS || 0 || 0 || 0 || 0 || 0
|-
| 90000009 || CAP,CER,3300PF,100V,10%,RADIAL,ROHS || 0 || 0 || 0 || 0 || 0
|-
| 90000010 || RES,AXIAL,2.0M,0.4W,1%,MF,ROHS || 0 || 0 || 0 || 0 || 0
|-
| 90000011 || RES,AXIAL,5.6M,0.4W,1%,MF,ROHS || 0 || 0 || 0 || 0 || 0
|-
| 90000012 || EARPH,MONO,HI-Z,3.5MM || 0 || 0 || 0 || 0 || 0
|-
| 90000013 || WIRE,SOLID,18AWG,WHITE,POLY || 0 || 0 || 0 || 0 || 0
|-
| 90000014 || CONN,BINDING POST BANANA,INSUL,GRN || - || - || 0 || 0 || 0
|-
| 90000015 || CONN,BINDING POST BANANA,INSUL,YEL || - || - || 0 || 0 || 0
|-
| 90000016 || CONN,RING,16-22AWG,#4,RED || - || - || 0 || 0 || 0
|-
| 90000017 || WIRE,STRANDED,16AWG,GREEN,POLY || - || - || 0 || 0 || 0
|-
| 90000018 || WIRE,STRANDED,16AWG,YELLOW,POLY || - || - || 0 || 0 || 0
|}

== Documents by Iteration ==
Document additions and changes are identified by iteration.

* Document Action (by Iteration)
** A - Added to File List (remains until deleted)
** S - Superseded (deleted, overwritten or intentional reference in Part data)

{|
|-
| '''Part Number''' || '''Title''' || '''Iteration 1''' || '''Iteration 2''' || '''Iteration 3''' || '''Iteration 4''' || '''Iteration 5'''
|-
| 10000001 || ASSY,AIRCRAFT WIRELESS || 0 || 1 || 2 || 3 || -
|-
| ^^^^^^^^ || 10000001_ASSY-00.odg || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_ASSY-00.pdf || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_ASSY-01.odg || - || - || - || A || -
|-
| ^^^^^^^^ || 10000001_ASSY-01.pdf || - || - || - || A || -
|-
| ^^^^^^^^ || 10000001_PBS-00.odg || A || - || S || - || -
|-
| ^^^^^^^^ || 10000001_PBS-00.pdf || A || -  || S || - || -
|-
| ^^^^^^^^ || 10000001_PBS-01.odg || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_PBS-01.pdf || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_PBS-02.odg || - || - || - || A || -
|-
| ^^^^^^^^ || 10000001_PBS-02.pdf || - || - || - || A || -
|-
| ^^^^^^^^ || 10000001_WI-00.odt || A || - || S || - || -
|-
| ^^^^^^^^ || 10000001_WI-00.pdf || A || - || S || - || -
|-
| ^^^^^^^^ || 10000001_WI-01.odt || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_WI-01.pdf || - || - || A || S || -
|-
| ^^^^^^^^ || 10000001_WI-02.odt || - || - || - || A || -
|-
| ^^^^^^^^ || 10000001_WI-02.pdf || - || - || - || A || -
|-
| 10000002 || ENCL,AIRCRAFT WIRELESS || - || - || 0 || 1 || 1
|-
| ^^^^^^^^ || 10000002_ART-00.odg || -  || - || A || S || -
|-
| ^^^^^^^^ || 10000002_ART-00.pdf || - || - || A || S || -
|-
| ^^^^^^^^ || 10000002_ART-01.odg || - || - || - || A || -
|-
| ^^^^^^^^ || 10000002_ART-01.pdf || - || - || -  || A || -
|-
| ^^^^^^^^ || 10000002_FAB-00.odg || - || - || A || S || -
|-
| ^^^^^^^^ || 10000002_FAB-00.pdf || - || - || A || S || -
|-
| ^^^^^^^^ || 10000002_FAB-01.odg || - || -  || - || A || -
|-
| ^^^^^^^^ || 10000002_FAB-01.pdf || - || - || - || A || -
|-
| 10000003 || ASSY,MKTG,AIRCRAFT WIRELESS || - || - || 0 || 1 || -
|-
| ^^^^^^^^ || 10000003_PBS-00.odg || - || - || A || - || -
|-
| ^^^^^^^^ || 10000003_PBS-00.pdf || - || - || A || - || -
|-
| ^^^^^^^^ || 10000003_WI-00.odt || - || - || A || - || -
|-
| ^^^^^^^^ || 10000003_WI-00.pdf || - || - || A || - || -
|-
| 20000001 || IND,830UH,AIRCRAFT WIRELESS || 0 || 0 || 0 || 0 || - 
|-
| ^^^^^^^^ || 20000001_WI-00.odt || A || S || - || - || -
|-
| ^^^^^^^^ || 20000001_WI-00.pdf || A || S || - || - || -
|-
| ^^^^^^^^ || 20000001_WI-00_graphics.odg || A || - || - || - || -
|-
| ^^^^^^^^ || 20000001_WI-01.odt || - || A || - || - || -
|-
| ^^^^^^^^ || 20000001_WI-01.pdf || - || A || - || - || -
|-
| 20000002 || PCB,AIRCRAFT WIRELESS || 0 || 1 || 1 || 1 || -
|-
| ^^^^^^^^ || 20000002_CAM-00.pdf || A || S || - || - || -
|-
| ^^^^^^^^ || 20000002_CAM-00.zip || A || S || - || - || -
|-
| ^^^^^^^^ || 20000002_CAM-01.pdf || - || A || - || - || -
|-
| ^^^^^^^^ || 20000002_CAM-01.zip || - || A || - || - || -
|-
| ^^^^^^^^ || 20000002_MA-00.odg || - || A || - || - || -
|-
| ^^^^^^^^ || 20000002_MA-00.pdf || - || A || - || - || -
|-
| ^^^^^^^^ || 20000002_QUO-00-APC-2004-12-23.pdf || A || - || - || - || -
|-
| 20000003 || PCA,AIRCRAFT WIRELESS || 0 || 1 || 1 || 2 || -
|-
| ^^^^^^^^ || 20000003_ASSY-00.odg || - || A || - || S || -
|-
| ^^^^^^^^ || 20000003_ASSY-00.pdf || - || A || - || S || -
|-
| ^^^^^^^^ || 20000003_ASSY-01.odg || - || - || - || A || -
|-
| ^^^^^^^^ || 20000003_ASSY-01.pdf || - || - || - || A || -
|-
| ^^^^^^^^ || 20000003_DSN-00.zip || A || S || - || - || -
|-
| ^^^^^^^^ || 20000003_DSN-01.zip || - || A || - || - || -
|-
| ^^^^^^^^ || 20000003_SCH-00.pdf || A || S || - || - || -
|-
| ^^^^^^^^ || 20000003_SCH-01.pdf || - || A || - || - || -
|-
| ^^^^^^^^ || 20000003_WI-00.odt || - || A || - || S || -
|-
| ^^^^^^^^ || 20000003_WI-00.pdf || - || A || - || S || -
|-
| ^^^^^^^^ || 20000003_WI-01.odt || - || - || - || A || -
|-
| ^^^^^^^^ || 20000003_WI-01.pdf || - || - || - || A || -
|-
| 50000001 || DOC,USER,AIRCRAFT WIRELESS || 0 || 0 || 1 || 1 || -
|-
| ^^^^^^^^ || 50000001_DSN-00.odt || A || - || S || - || -
|-
| ^^^^^^^^ || 50000001_DSN-00.pdf || A || - || S || - || -
|-
| ^^^^^^^^ || 50000001_DSN-01.odt || - || - || A || - || -
|-
| ^^^^^^^^ || 50000001_DSN-01.pdf || - || - || A || - || -
|-
| ^^^^^^^^ || 50000001_DSN-01-graphics.zip || - || - || A || - || -
|-
| 80000001 || BOX,IP54,4.74X3.13X2.17IN,ALUM,BLK,SCREWS || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || Hammond-1590T.dwg || - || - || A || - || -
|-
| ^^^^^^^^ || Hammond-1590T.pdf || - || - || A || - || -
|-
| ^^^^^^^^ || Hammond-9c2pg42-43.pdf || - || - || A || - || -
|-
| 80000002 || STANDOFF,HEX,4-40,0.75IN,NYLON || - || - || 0 || - || -
|-
| ^^^^^^^^ || Keystone-M55-prod31.pdf || - || - || A || - || -
|-
| 80000003 || SCREW,MACHINE,PHIL,4-40X1/4,SS || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || Machinepancombo.pdf || - || - || A || - || -
|-
| 80000004 || WASHER,FLAT,4-40 || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || TYCO-ENG_CD_5205820_O.pdf || - || - || A || - || -
|-
| 80000005 || BOX,SHIPPING,5X4X2,CARDBOARD,WHITE || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || IS-435.PDF || - || - || A || - || -
|-
| ^^^^^^^^ || MSDS-MS-4040.pdf || - || - || A || - || -
|-
| ^^^^^^^^ || Quote-ULINE-S-463.pdf || - || - || A || - || -
|-
| ^^^^^^^^ || ULINE-S463.pdf || - || - || A || - || -
|-
| 80000006 || STANDOFF,HEX,4-40,0.5IN,ALUM || - || - || - || 0 || -
|-
| ^^^^^^^^ || Keystone-M55-prod31.pdf || - || - || - || A || -
|-
| 80000007 || WASHER,LOCK,#4,INTERNAL TOOTH || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || INT LWZ 004.jpg || - || - || A || - || -
|-
| 90000001 || WIRE,MAGNET,38AWG,POLY || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Belden-8085.pdf || A || - || - || - || -
|-
| 90000002 || MAG,FERRITE ROD,1/4IN X 4IN,MATL=61 || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || CWS-ByteMark-2009-12-04.pdf || A || - || - || - || -
|-
| ^^^^^^^^ || CWS-ByteMark-ferrite-appnote.pdf || A || - || - || - || -
|-
| ^^^^^^^^ || CWS-ByteMark-ferrite-datasheet.pdf || A || - || - || - || -
|-
| 90000003 || TAPE,ELECTRICAL,3/4IN,BLUE,VINYL || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || MSDS-Scotch-Vinyl-Electrical-Tape-2007-01-05.pdf || A || - || - || - || -
|-
| ^^^^^^^^ || Scotch-Vinyl-Electrical-Tape.pdf || A || - || - || - || -
|-
| 90000004 || CONN,PHONE,F,MONO,PCB,3.5MM || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || DS-CUI-MJ-3536NG.pdf || A || - || - || - || -
|-
| 90000005 || CAPV,150-230PF,TOP ADJUST,PCB || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Sprague-Goodman-GM-Series.pdf || A || - || - || - || -
|-
| 90000006 || DIO,SIG,GERM,0A95,AXIAL,D0-7,GLASS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Magnatec-OA95.pdf || A || - || - || - || -
|-
| 90000007 || CAP,ELEC,10UF,16V,20%,RADIAL,ROHS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Panasonic-RadLead-KS.pdf || A || - || - || - || -
|-
| 90000008 || CAP,CER,33PF,100V,10%,RADIAL,ROHS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || AVX-Radial-SkyCap.pdf || A || - || - || - || -
|-
| 90000009 || CAP,CER,3300PF,100V,10%,RADIAL,ROHS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Kemet-Ceramic.pdf || A || - || - || - || -
|-
| 90000010 || RES,AXIAL,2.0M,0.4W,1%,MF,ROHS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Vishay-5063JD-Spacemiser.pdf || A || - || - || - || -
|-
| 90000011 || RES,AXIAL,5.6M,0.4W,1%,MF,ROHS || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Vishay-5063JD-Spacemiser.pdf || A || - || - || - || -
|-
| 90000012 || EARPH,MONO,HI-Z,3.5MM || 0 || 0 || 0 || 0 || -
|-
| ^^^^^^^^ || Maplin-crystal-earph-LB25C.pdf || A || - || - || - || -
|-
| 90000013 || WIRE,SOLID,18AWG,WHITE,POLY || 0 || 0 || - || - || -
|-
| ^^^^^^^^ || BICC-General-Carol-Hookup-Wire.pdf || A || - || - || - || -
|-
| 90000014 || CONN,BINDING POST BANANA,INSUL,GRN || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || 1110104001.pdf || - || - || A || - || -
|-
| 90000015 || CONN,BINDING POST BANANA,INSUL,YEL || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || 1110107001.pdf || - || - || A || - || -
|-
| 90000016 || CONN,RING,16-22AWG,#4,RED || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || ENG_CD_330648_F1.pdf || - || - || A || - || -
|-
| 90000017 || WIRE,STRANDED,16AWG,GREEN,POLY || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || Hookup.pdf || - || - || A || - || -
|-
| 90000018 || WIRE,STRANDED,16AWG,YELLOW,POLY || - || - || 0 || 0 || -
|-
| ^^^^^^^^ || Hookup.pdf || - || - || A || - || -
|}

== Part Identification (Part Number and Title) ==
Each part is assigned a unique number and descriptive title for references. A part can be revised to correct defects or enhance functionality, but a revised part must remain backwards compatible - otherwise a new part (i.e. a new part number) should be created. A part also has a revision level (sometimes called the ''version''), which identifies a specific stable design state of the part. 

'''Part Number'''

An SCC part number is an 8-digit numeric value, the first digit signifies a category, called the ''Part Class'', and is assigned according to the following table. The following 7 digits are sequentially assigned for each class as parts are defined, starting with 1 (e.g. 10000001, 20000001, etc.).

{| border=1
|- bgcolor=grey
!  1st Digit !! Class !! Description
|-
| 0 || - || Not defined.
|-
| 1 || Mechanical Custom || Custom mechanical part.
|-
| 2 || Electronic Custom || Custom electronic or electrical part.
|-
| 3 || Software || Software files managed as a part, e.g. a desktop application. Software files that support a physical part, such as a hex file loaded onto a PCA during manufacturing, are identified with the part number of the supported part.
|-
| 4 || Chemical || Chemical products, typically used in the manufacturing process.
|-
| 5 || Document || Documents that are managed as a part, e.g. a user's manual. Documents that support a physical part, such as a work instruction, are identified with the part number of the supported part. 
|-
| 6 || Field Repair Kit || Collection of typical parts required for field maintenance.
|-
| 7 || - || Not defined.
|-
| 8 || Mechanical COTS || COTS mechanical part.
|-
| 9 || Electronic COTS || Electronic or electrical COTS part.
|}

Examples:

{| border=1
|- bgcolor=grey
! Part Number !! Class
|-
| 10245632 || Mechanical Custom 
|-
| 21234567 || Electronic Custom
|-
| 81234567 || Mechanical COTS
|}

'''Revision Level'''

When a part is first ''released'' (generally meaning made available for others to review, procure, manufacture, etc.), it is assigned revision level "0" (zero). Should it be desired to modify the part (e.g. to correct a unforeseen design defect, improve quality or reduce cost), the modification should be done in a way that the part remains backwards compatible (meaning the revised part can replace the un-revised part in any parent assembly) and the revision level of the part is incremented (i.e., if before the part was modified it had revision level "3", the part after modification will be revision level "4"). If the revised part would not be backwards compatible, it should be assigned a new part number.

'''Part Title'''

An SCC part name is determined by referring to the SCC Part Naming Standard.

== Stock Class ==

Parts are members of a stock class, which is used for managing and reporting on stock on hand. Although not directly related to product data, the stock class helps to understand the impact of making a change to product data.

{| border=1
|- bgcolor=grey
!  Code !! Stock Class !! Definition
|-
| FIN   || Final Assembly || aka Catalog
|-
| SUB   || Sub-Assembly || aka Assembly
|-
| DET   || Detail || aka Made-From
|-
| BOF   || Bought-Out-Finished || aka COTS
|-
| HDWR  || Hardware || aka Shop Supplies
|-
| RAW   || RAW || in same condition as received
|}

== Supporting Documents ==
It is not often not enough to know a part number to understand the part. Often there are supporting documents, such as fabrication and assembly drawings, test procedures, and CAD/CAM files to name a few.

=== Document Type ===
Documents are categorized by type to simplify management. When submitting a document to Maestro, the type will be selected from the following table:

{| border=1
|- bgcolor=grey
! Code !! Type !! Description
|-
| APP || Application Note || Document describing application, use, and/or operation of an item.
|-
| ART || Artwork || Artwork file used in the fabrication of an item (E.g. chassis silkscreen artwork, display bezel artwork, etc.).
|-
| ASSY || Assembly Drawing || Mechanical assembly drawing used for reference in manufacturing or assembly process.
|-
| CAM || CAM Files || Data file or files for the Computer Aided Manufacturing (CAM) of a part. For PCB manufacturing, typically a ZIP-format archive containing Gerber-format files, a photo-aperture specification file, a drill specification file, and a text readme file, and sometimes also accompanied by a PCB master drawing and SMT manufacturing files.
|-
| DOC || Ad Hoc Document || Document not having an applicable specific category.
|-
| DS || Data Sheet || Vendor or manufacturer data sheet for a bought-out-finished item.
|-
| DSN || Design Archive || Native-format application design file (e.g. *.DWG, *.SCH, *.PCB) or ZIP-format archive containing multiple related design files.
|-
| ECO || Engineering Change Order || Description and approval document for a product data change.
|-
| FAB || Fabrication Drawing || Reference drawing for mechanical fabrication of a custom item.
|-
| MA || Master Drawing || Typically in reference to printed circuit board fabrication and specifies mechanical features of the board, including layer stackup, and also includes specifications for the manufacturing process and acceptance criteria for the finished product.
|-
| MSDS || Material Safety Data Sheet || Material Safety Data Sheet (or equivalent) for a  a bought-out-finished item.
|-
| PBS || Product Breakdown Structure || Diagram illustrating how a product is constructed using a hierarchical tree structure.
|-
| PRJP || Project Plan || Guiding document for the execution and management of a product development project, including product requirements, schedule, business case analysis, etc. (optionally multiple documents in a ZIP-format archive file)
|-
| QSF || Quality System Form || A template document which when completed or annotated becomes a QSR (quality system record).
|-
| QSP || Quality System Procedure || A procedure referenced in the SCC QSM, but of sufficient complexity to warrant management in the DMS instead of the Knowledge Base.
|-
| QSR || Quality System Record || A document or data '''demonstrating''' compliance with a QSP (quality system procedure) or WI (work instruction). A QSR may be a completed QSF (quality system form), but can also be an ad hoc record as directed by the QSP or WI, or even a copy of a log book entry.
|-
| QUO || Quotation || Estimated price for item or process. Provides an example at the time the item was released in anticipation of possible future reference. No attempt is made to keep the quote current.
|-
| SCH || Schematic Drawing || Symbolic electrical connectivity drawing. Note that a schematic is associated with the PCA (assembly level), as the schematic shows the connectivity of the components in the assembly.
|-
| SW || Software File || Source code or binary software application program file or hardware description file.
|-
| TDN || Temporary Deviation Notice || Description and approval for a informal change to product document set, similar in function to an ECO but temporarily in effect and without any changes to product documentation. Most often used to accommodate temporary minor issues affecting a manufacturing process currently underway. If the change described by the TDN has significant risk, an ECO should be used instead and the change fully documented.
|-
| TST || Test Procedure || A manufacturing test procedure including pass/fail criteria. In very simple cases, the manufacturing test procedure may be incorporated into a Work Instruction. In complex cases, there may be multiple test procedures, and may include design verification test procedures, and automated test program files.
|-
| WI || Work Instruction || A process description, most often for manufacturing, assembly, test or inspection of a item. May include a simple Test Procedure and pass/fail criteria.
|}

=== Document Filename ===
The filename for a document submitted to Maestro is arbitrary, but the following conventions are recommended for clarity.

'''General Rules'''

* If the associated part number is used as a prefix in the filename, separate the part number from the remainder of the filename using an underscore ("_"). When a part number prefix is present, the part number can be easily parsed.
* Limit filenames to no more than 64 characters. This allows the files to be written to a data-format CD without the filename being truncated.
* Filenames are preferred to not contain space characters. Files may be managed using different applications and operating systems which may treat spaces within filenames differently, which is simplified if spaces are not used.

'''Custom Parts'''

The filename for a document supporting a custom part is based on:
* the part number the document is associated with
* the document category
* numeric revision level (min 2 digits, e.g. "03")
* short descriptive text

Syntax:

 [PartNumber]_[PartFileCategory]-[RevisionLevel]-[DescriptiveText].[ext]

Examples:

{| border=1
|- bgcolor=grey
! Filename !! Interpretation
|-
| 20000001_WI-01.odt || Work instruction revision 01 for part 20000001
|-
| 20000002_QUO-00-APC-2010-02-02.pdf || Quote from vendor APC for part 20000002, provided 2010-02-02
|-
| 90000001_DSN-00.odt || Design file version 00 for part 90000001 in ODT format 
|-
| 90000001_DSN-00.pdf || Design file version 00 for part 90000001 in PDF format
|}

'''COTS Parts'''

The filename for a document supporting a COTS (commercial-off-the-shelf) part is based on:
* the manufacturer of the part
* the manufacturer's part number
* short descriptive text

Syntax:

 [Manufacturer]-[MfgPartNumber]-[DescriptiveText].[ext]

Examples:

{| border=1
|- bgcolor=grey
! Filename !! Interpretation
|-
| Hammond-9c2pg42-43.pdf || Hammond datasheet for model 9c2, page 43-43 in catalogue
|-
| Keystone-M55-prod31.pdf || Keystone datasheet for product M55
|-
| Belden-8085.pdf || Belden datasheet for product 8085
|-
| Scotch-Vinyl-Electrical-Tape.pdf || Scotch-brand datasheet for vinyl electrical tape
|}

== Part Sources ==
Information on the source of a part can be a critical component of product data. In the case of a COTS part, similar parts may be available from more than one manufacturer, and in the case of a custom part, there may be many fabricators capable of producing the desired custom part. However, similar COTS part may not work interchangeably, and only certain fabricators may be capable of producing a custom part of sufficient quality. Even when the source of the part doesn't affect its suitability, recording potential sources at the time of design can dramatically reduce the effort needed later for procurement. 

When the source for a part is considered critical, the designer will include recommended or alternative suppliers in product data (vendor and vendor part number, and/or OEM and OEM part number).

== Iterations and Current Data ==
Part data in Maestro (part documents, parts lists, etc.) is "controlled", meaning that changes to part data are identified, and if warranted a new baseline is created (called an ''Iteration''). Previous iterations can be reviewed, and even reverted to should it be necessary (e.g. should a change be found to be premature or unwarranted).

"Current" data can be brought into Maestro from external systems for control. Current data can be considered "new" (parts not yet in Maestro), "modified" (modifications to a part already in Maestro), or "old" (a part already in Maestro and unchanged in the current data).

The "Revision Level" of a part is an arbitrary identifier assigned by its originator or author (e.g. version 1, 1A, 1B, 2... in the title block of a mechanical drawing).

A part is "Iterated" when some critical information about the part is modified (such as a mechanical fabrication drawing or the electronics schematic for an assembly). Maestro can automatically detect when the current data has changed, and if the changes involve critical information Maestro will create a new iteration of the part for the changed information. The sequence of iterations for a part can be reviewed, including accessing the information or files associated with each iteration. 

'''Procedure'''

When loading current data from an external system:
* Old data is ignored.
* New data is added.
* Modified data causes the part to iterate when one of the following occurs, otherwise modified data overwrites controlled date (the last_updated_date and last_updated_by are still updated to reflect that a change has occurred):
** the parts list for the part has changed,
** the file list for the part has changed (i.e. a document has been added or removed)
** the revision assigned by the author has changed (i.e. the pv_pn revision field)

Previous iterations are accessible, including previous Parts Lists and File Lists.

'''Design notes'''

I haven't thought through all the details, but think it will involve something like:
* each "iteration" of a part will need to be a unique entry in the pv_pn table (i.e. new iteration field needed in pv_pn)
* entries in the pv_pl table will need to reference a specific iteration of a part in the pv_pn (i.e. new iteration fk needed in pv_pl)

When a document is modified in a Windows share without changing its filename, the document already in maestro will have its filename modified to include a timestamp suffix (this will be done by rsync) and the newest version will keep its filename. If a document has been associated with a part (pv_fil table), the association will continue so long as the file name is not changed. Maestro will provide a document history view which shows the previous (time-stamped) versions of a file associated with a part.

== Detailed Requirements ==
=== Item Master ===
* Part number. Any combination of letters, numbers and special characters (e.g. "-", ":"). An appropriate part number can be suggested based on user criteria.
* Descriptive text fields (2): Title, Detail
* Part Type, Status, Revision, Date, Unit of Measure (Use-As), By
* Notes.
* User-defined fields (10).
* Reference to associated files or web address (unlimited).
* Where Used parent listing.

=== Assemblies ===
* A single-level parts list of an assembly can be viewed in a configurable grid, that can be searched, filtered and exported to a CSV file.
* A complete multi-level parts list of an assembly can be viewed in an assembly tree, individual levels of hierarchy can be expanded or hidden as desired.

=== Vintages ===
* A vintage is a virtual parent for a group of compatible assemblies. 

=== Sources (Vendors and Manufacturers) ===
* Items are related to a Vendor to control the source for purchasing.
* Items can also be optionally related to a Manufacturer to prevent substitution when a vendor provides similar product from more than one manufacturer, or when a manufacturer's product is available from more than one vendor.
* Vendor Master data includes contact information, notes, account and terms, web address...
* Manufacturer Master data includes contact information, notes, web address...
* Vendor Unit of Measure (Buy-As units).

=== Kit List ===
* Lists child items required to build an assembly, child items can themselves be assemblies (i.e. kitting for multi-level assembly).

=== Document Control ===
* Categorization. Documents can be associated with one or more part numbers, and categorized according to a customizable list of categories.
* Centralized Storage Concept. Documents are conceptually stored in a centralized location, simplifying finding and controlling documents.
* Controlled Access. New documents are visible by default to all users unless access is specifically restricted for reasons of confidentiality. Access may be based on the user's department or level of authority.
* Change Control. Document changes are captured in an audit trail, changes can be verified and reversed.
* Document Category. Documents can be assigned a category from a predefined list.
* Change Notification. Users are notified by e-mail when a document requires their attention (e.g., review, approval, training certification, etc.). Users can also chose to monitor a document and be notified of any activity.

=== Searching ===
* Item, Assembly, Vendor and Manufacturer master data can be searched using a variety of criteria.
* Searches can optionally be saved for personal or global use.

=== Reports ===
* PDF-type reports can be viewed and/or saved.

=== Notifications ===
* Notifications (e.g. email) of product data changes (e.g. new part number, modified work instruction, etc.).

=== Importing and Exporting ===
* Export any view to a CSV delimited ASCII text file.

== Reports ==
Reports are any regular information being reported on, and may be a live dashboard type of report or a one-off or scheduled email report in PDF format (e.g. every day, first Monday of every month...).

* Number of new part numbers created by month for current/previous year (e.g. bar graph).

== Glossary of Related Terminology ==

{| border=1
|+ Definitions
|- bgcolor=grey
! Common !! Long Term !! Description
|-
| Controlled Data || - || Data in Maestro is controlled, meaning any changes are made following a formal process with logging and auditing capability.
|-
| COTS || Commercial-off-the-shelf ||  Means the item is generally available in the market as a standard product, and can be readily purchased from a reseller or direct from its manufacturer.
|-
| Current Data || - || Current data is uncontrolled data with no history being brought into Maestro for control. Compared to controlled data, current data is "new" (not yet in Maestro), "modified" (changes to data already controlled), or "old" (already controlled and unchanged).
|-
| Iteration || - || A stable product data state or baseline. A part iterates when critical product data has changed, such as when the parts on a parent part's Parts List are changed.
|-
| OEM || Original Equipment Manufacturer || The original manufacturer of an item. Distinguishes a vendor or value-added reseller from the manufacturer of an item
|-
| Part || - || An design element in the hierarchical product structure. A part may be composed of one or more child parts, or may itself be a child of a parent part. 
|-
| PBS || Product Breakdown Structure || A diagram which provides a clear and unambiguous statement of how the product is constructed in an exhaustive, hierarchical tree structure arranged in whole-part relationship. A PBS is similar to a work breakdown structure (WBS) diagram, but includes only the physical architecture of a product.
|-
| PCA || Printed Circuit Assembly || An assembly consisting of a printed circuit board (aka printed wiring board) with mounted or soldered components.
|-
| PCB || Printed Circuit Board || A bare printed circuit board (aka printed wiring board), with no mounted or attached components.
|-
| PN || Part Number || A unique identifier for a part. SCC part numbers are entirely numeric, but some companies may use alpha-numeric part numbers, or even fully alphabetic part numbers
|-
| Rev || Revision Level || An arbitrary identifier assigned by the originator or author to a stable part or document state (e.g. Revision 0, 1, 1A, 1B, 2).
|-
| Release || - || A release is the act of publishing product data at an arbitrary stable point, tagged for common reference using a unique "Rev" identifier. A release can be for a single part, or a complete complete hierarchical assembly can be released, including any child parts not already released. A part should be ''Released'' when information about the part must be formally shared with others (e.g. for purchasing or manufacturing). Releasing a part may include a formal review and approval process. 
|}
