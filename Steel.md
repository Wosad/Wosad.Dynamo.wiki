Structural steel nodes allow you to perform calculations in accordance with **AISC 360-10** standard.
The following rules general rules apply to all steel nodes:
* All calculations use **LRFD** format
* All calculations are performed in **kip, in, ksi units**. Please pay attention to consistency of units, especially when specifying lengths of members (they need to be converted to inches).

Below is the list of available nodes:

#General

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Recommended material selection </sub>|<sub>Selection of material and grade for structural steel</sub>|
<sub>Material mechanical properties</sub>|<sub>Yield and ultimate stress for slected steel material as well as modulus of elasticity and shear modulus</sub>|

#Tension

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Tensile strength </sub>|<sub>Member tensile strength </sub>|
<sub>Shear lag case selection</sub>|<sub>Selection of case for calculation of shear lag factor</sub>|
<sub>Shear lag factor</sub>|<sub>Shear lag factor</sub>|
<sub>Effective net area </sub>|<sub>Effective area for tensile strength</sub>|

#Compression

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>FlexuralBucklingStrength</sub>|<sub>Flexural buckling strength</sub>|
<sub>TorsionalAndFlexuralTorsionalBucklingStrength</sub>|<sub>Torsional and flexural torsional buckling strength</sub>|


#Flexure

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Buckling modification factor</sub>|<sub>Buckling modification factor</sub>|
<sub>Buckling modification factor by Beam Case Id</sub>|<sub>Buckling modification factor</sub>|
<sub>Flexural yielding</sub>|<sub>Flexural yielding</sub>|
<sub>Limiting length for flexural yielding</sub>|<sub>Limiting length for flexural yielding</sub>|
<sub>Limiting length for flexural inelastic buckling</sub>|<sub>Limiting length for flexural inelastic buckling</sub>|
<sub>Flexural lateral-torsional buckling</sub>|<sub>Flexural lateral-torsional buckling</sub>|
<sub>Flexural  flange local buckling </sub>|<sub>Flexural  flange local buckling </sub>|
<sub>Flexural compression flange yielding </sub>|<sub>Flexural compression flange yielding </sub>|
<sub>Flexural tension flange yielding </sub>|<sub>Flexural tension flange yielding </sub>|
<sub>Flexural web or wall local buckling</sub>|<sub>Flexural web or wall local buckling</sub>|
<sub>Flexural leg or stem local buckling</sub>|<sub>Flexural leg or stem local buckling</sub>|


#Shear

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Shear case selection for noncircular member</sub>|<sub>Shear case noncircular</sub>|
<sub>Shear strength noncircular member</sub>|<sub>Shear strength noncircular member</sub>|
<sub>Shear strength circular member</sub>|<sub>Shear strength circular member</sub>|


#Combination

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>[[Combined forces member type selection|NodeSteelInteractionRatio]]</sub>|<sub>Combined forces member type selection</sub>|
<sub>Interaction ratio</sub>|<sub>Interaction ratio for the combination of forces</sub>|


#Composite

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Beam effective slab width</sub>|<sub>Beam effective slab width</sub>|
<sub>Deck condition selection</sub>|<sub>Strength of headed  anchor</sub>|
<sub>Headed anchor position and group factors</sub>|<sub>Strength of headed stud anchor</sub>|
<sub>Headed anchor weld case selection</sub>|<sub>Strength of headed stud anchor</sub>|
<sub>Shear strength of headed anchor</sub>|<sub>Shear strength of headed  anchor</sub>|
<sub>Tensile strength of headed anchor</sub>|<sub>Tensile strength of headed  anchor</sub>|
<sub>Sum of anchor strength for beam design</sub>|<sub>Strength of headed stud anchor</sub>|
<sub>Lower-bound moment of inertia</sub>|<sub>Lower-bound moment of inertia</sub>|
<sub>Positive moment flexural strength </sub>|<sub>Positive moment flexural strength </sub>|
<sub>Composite steel I shape from shape Id</sub>|<sub>Composite steel I shape from shape Id</sub>|
<sub>Composite steel I shape from shape from geometry</sub>|<sub>Composite steel I shape from shape from geometry</sub>|
<sub>Composite steel general shape</sub>|<sub>Composite steel general shape</sub>|


#Connection

| <sub>Node name </sub>       | <sub>Description</sub>
| ------------- |:-------------|
<sub>Beam cope case selection</sub>|<sub>Beam cope case selection</sub>|
<sub>Bearing bolt combined tension and shear</sub>|<sub>Bearing bolt combined tension and shear</sub>|
<sub>Bearing bolt shear strength</sub>|<sub>Bearing bolt shear strength</sub>|
<sub>Bearing strength at bolt hole</sub>|<sub>Bearing strength at bolt hole</sub>|
<sub>Block shear strength</sub>|<sub>Block shear strength</sub>|
<sub>Bolt diameter selection</sub>|<sub>Selection of bolt diameter</sub>|
<sub>Bolt faying surface selection</sub>|<sub>Bolt faying surface selection</sub>|
<sub>Bolt filler case selection</sub>|<sub>Bolt filler case selection</sub>|
<sub>Bolt hole deformation selection</sub>|<sub>Bolt hole deformation</sub>|
<sub>Bolt hole type selection</sub>|<sub>Bolt hole type</sub>|
<sub>Bolt minimum edge distance</sub>|<sub>Bolt minimum edge distance</sub>|
<sub>Bolt clear distance</sub>|<sub>Bolt minimum edge distance</sub>|
<sub>Bolt nominal hole dimension</sub>|<sub>Bolt nominal hole dimension</sub>|
<sub>Bolt nominal shear stress</sub>|<sub>Bolt nominal shear stress from AISC Table J3.2</sub>|
<sub>Bolt nominal tensile stress</sub>|<sub>Bolt nominal tensile stress from AISC Table J3.2</sub>|
<sub>Bolt tensile strength</sub>|<sub>Bolt tensile strength</sub>|
<sub>Bolt thread inclusion selection</sub>|<sub>Bolt thread inclusion selection</sub>|
<sub>Concentrated force flange local bending</sub>|<sub>Concentrated force flange local bending</sub>|
<sub>Concentrated force web compression buckling</sub>|<sub>Concentrated force web compression buckling</sub>|
<sub>Concentrated force web local crippling </sub>|<sub>Concentrated force web local crippling </sub>|
<sub>Concentrated force web local yielding</sub>|<sub>Concentrated force web local yielding</sub>|
<sub>Concentrated force web panel zone shear</sub>|<sub>Concentrated force web panel zone shear</sub>|
<sub>Concentrated force web sidesway buckling </sub>|<sub>Concentrated force web sidesway buckling </sub>|
<sub>Plate strength in compression </sub>|<sub>Connected element strength in compression </sub>|
<sub>Connected element strength in flexure </sub>|<sub>Connected element strength in flexure </sub>|
<sub>Connected element strength in shear </sub>|<sub>Connected element strength in shear </sub>|
<sub>Connected element strength in tension </sub>|<sub>Connected element strength in tension </sub>|
<sub>Coped section strength in flexure</sub>|<sub>Coped section strength in flexure</sub>|
<sub>Eccentrically loaded bolt group coefficient</sub>|<sub>Eccentrically loaded bolt group coefficient</sub>|
<sub>Eccentrically loaded bolt group strength</sub>|<sub>Eccentrically loaded bolt group strength</sub>|
<sub>Eccentrically loaded weld group coefficient</sub>|<sub>Eccentrically loaded weld group coefficient</sub>|
<sub>Eccentrically loaded fillet weld group strength</sub>|<sub>Eccentrically loaded fillet weld group strength</sub>|
<sub>Concentrically loaded fillet weld group strength</sub>|<sub>Concentrically loaded fillet weld group strength</sub>|
<sub>Weld load type and direction</sub>|<sub>Load type and direction for weld</sub>|
<sub>Prying action maximum tension force</sub>|<sub>Prying action maximum tension force</sub>|
<sub>Prying action minimum plate thickness</sub>|<sub>Prying action minimum plate thickness</sub>|
<sub>Slip-critical bolt combined tension and shear</sub>|<sub>Modified shear strength slip-critical bolt combined tension and shear </sub>|
<sub>Slip-critical bolt shear strength</sub>|<sub>Slip-critical bolt shear strength</sub>|
<sub>Stress distribution selection</sub>|<sub>Stress distribution selection</sub>|
<sub>Weld group pattern selection</sub>|<sub>Weld group pattern selection</sub>|
<sub>Weld minimum size</sub>|<sub>Weld minimum size</sub>|
<sub>Weld strength</sub>|<sub>Weld strength</sub>|
<sub>Weld type selection</sub>|<sub>Weld type selection</sub>|
<sub>Shear area case selection</sub>|<sub>Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).</sub>|
<sub>Bolt group shear and tension areas</sub>|<sub>Net and gross shear and tension areas for block shear, shear yielding and shear rupture calculations</sub>|
<sub>Bolt group bearing strength</sub>|<sub>Strength of bolt group for the bearing on base material limit state</sub>|
<sub>Whitmore section width</sub>|<sub>Width of Whitmore section</sub>|
<sub>Extended single plate maximum plate thickness</sub>|<sub>Extended single plate maximum plate thickness</sub>|
<sub>Extended single plate shear strength without stabilizer</sub>|<sub>Extended single plate shear strength if no stabilizer plates are added</sub>|
<sub>Stabilized extended single plate torsional moment</sub>|<sub>Extended single plate design moment, to be compared with flexural strength of stabilized single plate</sub>|
<sub>Stabilized extended single plate torsional strength</sub>|<sub>Torsional strength of extended single plate per AISC SCM Chapter 10</sub>|
<sub>Extended single plate flexural buckling strength</sub>|<sub>Flexural strength of extended single plate</sub>|
<sub>Weld strength for outstanding legs of back to back angles</sub>|<sub>Weld strength for outstanding legs of back to back angles</sub>|
<sub>Weld strength for vertical legs of seat</sub>|<sub>Weld strength for vertical legs of seat</sub>|
<sub>Triangular seat stiffener plate thickness to preclude buckling</sub>|<sub>Triangular seat stiffener plate thickness to preclude buckling</sub>|
<sub>Triangular seat stiffener forces</sub>|<sub>Triangular seat stiffener forces</sub>|
<sub>Triangular seat stiffener strength</sub>|<sub>Triangular seat stiffener strength</sub>|
<sub>Gusset plate configuration selection</sub>|<sub>Gusset plate configuration selection</sub>|
<sub>Gusset plate configuration compactness</sub>|<sub>Gusset plate configuration compactness</sub>|
<sub>GussetPlateEffectiveCompressionLength</sub>|<sub>Gusset plate effective compression length</sub>|
<sub>Minimum thickness of material supporting fillet weld</sub>|<sub>Gusset plate effective compression length</sub>|
<sub>GussetToColumnConnectionAlphaIdeal</sub>|<sub>Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection for brace connection.</sub>|
<sub>GussetToBeamConnectionBetaIdeal</sub>|<sub>Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection for brace connection.</sub>|
<sub>UFMForcesNoMomentsAtInterfaces</sub>|<sub></sub>|
<sub>UFMForcesMomentAtBeamGussetInterface</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at BEAM-to-gusset interface. </sub>|
<sub>UFMForcesMomentAtColumnGussetInterface</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when moment is present at COLUMN-to-gusset interface. </sub>|
<sub>UFMForcesSpecialCase1</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Non concentric connection case, when when the line of brace force goes through point with coordinate offsets x_brace, y_brace.</sub>|
<sub>UFMForcesSpecialCase2</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when beam shear reaction contribution is reduced by a force  DeltaV_b.</sub>|
<sub>UFMForcesSpecialCase3</sub>|<sub>Connection interface forces per Uniform Force Method for brace connection.  Case when gusset is connected to beam only.</sub>|
<sub>Base plate</sub>|<sub>Base plate object required for calculations of minimum thickness etc.</sub>|
<sub>Base plate shape selection</sub>|<sub>Base plate configuration selection</sub>|
<sub>Base plate bearing strength</sub>|<sub>Base plate bearing strength</sub>|
<sub>Concentrically loaded  base plate minimum thickness</sub>|<sub>Concentrically loaded  base plate minimum thickness</sub>|
<sub>Eccentically  loaded  base plate minimum thickness</sub>|<sub>Eccentically  loaded  base plate minimum thickness</sub>|
<sub>Tension loaded base plate minimum thickness</sub>|<sub>Tension loaded base plate minimum thickness</sub>|

