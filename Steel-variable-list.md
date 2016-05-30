List of variables used in steel calculation nodes:

| Variable name        | Description           | Data type  |
| ------------- |:-------------| :-----|
BeamCopeCase|Identifies beam cope condition for stability calculations: single cope vs double cope|string
BasePlateShapeId|Distinguishes between steel member shapes for base plate (I-shape, rectangular, circular etc)|string
BendingAxis|Distinguishes between bending with respect to section x-axis vs x-axis|string
BoltFayingSurfaceClass|Identifies the type of faying surface for a slip critical bolt|string
BoltFillerCase|Distinguishes between filler cases for slip-critical bolt capacity calculations|string
BoltHoleDeformationType|Identifies of bolt deformation is a design consideration|string
BoltHoleType|Type of bolt hole|string
BoltMaterialId|Bolt material specification|string
BoltThreadCase|Identifies whether threads are included or excluded from shear planes|string
BoltType|Distinguishes between bearing and slip-critical bolts|string
CombinationCaseId|Defines a type of interaction equation to be used|string
ConnectionElementFlexureGroup|Defines the type of element for flexural checks of connected element|string
FlexuralBracingCase|Identifies the type of lateral bracing for a flexural member|string
FlexuralCompressionLocation|Identifies whether top or bottom fiber of the section are subject to flexural compression (depending on the sign of moment)|string
GussetPlateConfigurationCompactness|Distinguishes between compact and noncompact configuration for gusset effective length factor|string
GussetPlateConfigurationId|Type of gusset plate configuration for calculation of effective length|string
HeadedAnchorDeckCondition|Identifies whether deck runs parallel or perpendicular to beam or there is no deck|string
HeadedAnchorWeldCase|Identifies the type of welding between the anchor and shape (through deck or not)|string
LocalBucklingCaseID|Defines element case for local buckling checks|string
LocalBucklingClassification|Defines shapes compactness for local buckling|string
LocalBucklingClassificationFlexure|Defines shapes compactness for local buckling, for flexure|string
LocalBucklingClassificationCompression|Defines shapes compactness for local buckling, for axial compression|string
ShearAreaCaseId|Case selection for shear area calculations in affected elements in connections (block shear, shear yielding, shear rupture).Values are: StraightLine,TBlock,UBlock,Lblock|string
NonCircularShearCase|Shape type for shear|string
ShearLagCaseId|Defines the type of tension element for shear lag calculation|string
SteelMaterialId|Steel material|string
SteelSection|Steel section group|string
SteelShapeGroupFlexure|Type of steel shape for flexural calculations|string
SteelShapeId|Section name from steel shape database|string
StressDistibutionType|Type of stress distribution in connected element|string
WeldGroupPattern|Weld group pattern type|string
WeldLoadTypeId|Type of load on weld  under consideration|string
WeldType|Weld type|string
Shape|Shape object |CustomProfile
BasePlateShape|Base plate shape object , created from inut parameters|string
CompressionFlangeRestrained|Identifies whether comression flange is restrained|bool
IgnoreBaseMetalChecks|Indicates whether weld strength calculation should include base metal checks|bool
IsCompactDoublySymmetricForFlexure|Indicates whether shape is compact for flexure and doubly symmetric|bool
IsBoltedSplice|Identifies whether member is spliced using bolted plates|bool
IsEndLoadedConnectionWithLengthEfect|Indicates if connection is end loaded  with a fastener pattern length greater than 38 in|bool
IsGussetCompactConfiguration|Indicates whether gusset plate configuration is compact (per Design Guide 29 Appendix C)|bool
IsLoadOutOfPlane|Indicates whether the load on bolt group is not in the plane of welds. In such case eccentricity is measured normal to the plane of welds.|bool
Is_SAW_member|Indicates whether HSS is a ERW or SAW|bool
IsTensionOrShear|Identifies whether limit state involves tension or shear (for bolt dimension calculations)|bool
IsUnstiffenedHollowSection|Distinguishes between connections made using bolts that pass completely through an unstiffened box member or HSS and all other cases|bool
HasHolesInTensionFlange|Identifies if member has holes in tension flange, for checking tension rupture of flange per F13|bool
PanelDeformationConsideredInAnalysis|Identifies whether the effect of panel-zone deformation on frame stability is  considered in the analysis|bool
IsRolledMember|Identifies if member is rolled or built up from individual plates or shapes|bool
IsApplicable|Identifies whether the selected limit state is applicable|bool
IsApplicableLimitState|Identifies whether the selected limit state is applicable|bool
IncludeDistortionalMomentForces|Identifies whether distortional moment is accounted for in calculation of braced connection forces|bool
IsPartiallyWeldedWithTransverseWelds|PartiallyWeldedWithTransverseWelds">Identifies whether this is a tension members where the tension load is transmitted only by transverse welds to some but not all of the cross-sectional elements|bool
IsOpenOpenTensionSection|Distinguishes an open cross section (such as W, M, S, C or HP shapes, WTs, STs, and single and double angles) from closed sections (such as HSS sections, plates).|bool
IsBoltedSplice|Identifies whether member is spliced using bolted plates|bool
A|Cross-sectional area|double
A_1|Loaded area of concrete|double
A_1|Area of steel concentrically bearing on a concrete support |double
A_2|Maximum area of the portion of the supporting surface that is geometrically similar to and concentric with the loaded area |double
A_b|Nominal unthreaded body area of bolt or threaded part |double
A_base|Area of base metal in a welded connection|double
A_bi|Cross-sectional area of the overlapping branch |double
A_bj|Cross-sectional area of the overlapped branch|double
A_BM|Cross-sectional area of the base metal |double
A_c|Area of concrete|double
A_connected|Area of directly connected elements (to be used for Case 3 from AISC Table D3.1)|double
A_e|Effective net area|double
A_fc|Area of compression flange |double
A_fg|Gross area of tension flange |double
A_fn|Net area of tension flange |double
A_ft|Area of tension flange |double
A_g|Gross cross-sectional area of member|double
A_gv|Gross area subject to shear|double
A_n|Net area of member  |double
A_nBase|Area of base metal in a welded connection|double
A_nt|Net area subject to tension|double
A_nTransverse|Area of elements  connected only by transverse welds (applicable only if no longitudinal welds are used)|double
A_nv|Net area subject to shear|double
A_pb|Projected area in bearing|double
A_s|Cross-sectional area of steel section |double
A_sa|Cross-sectional area of steel headed stud anchor |double
A_sf|Area on the shear failure path |double
A_sr|Area of continuous reinforcing bars|double
A_t|Net area in tension|double
A_ub|External force at braced connection|double
A_w|Area of web the overall depth times the web thickness dtw |double
A_wei|Effective area of weld throat of any i-th weld element|double
A_weld|Effective area of the weld|double
B|Overall width of rectangular steel section along face transferring load or overall width of rectangular HSS member |double
B_1|Multiplier to account for P-delta effects|double
B_2|Multiplier to account for P-Delta effects|double
B_b|Overall width of rectangular HSS branch member measured 90degrees to the plane of the connection |double
B_bi|Overall width of the overlapping branch  |double
B_bj|Overall width of the overlapped branch |double
B_bolt|Design bolt tension using nominal tensile strength of bolt or modified to include effects of shear stress|double
B_bp|Base plate width (for I-shaped column measured parallel to the weak-axis of the shape)|double
B_c|Bolt tensile strength for prying action|double
B_p|Width of plate measured 90degrees to the plane of the connection |double
Bolts|Collection of bolt objects |double
C|HSS torsional constant|double
C_2|Edge distance increment |double
C_b|Lateral-torsional buckling modification factor for nonuniform moment diagrams |double
C_BoltGroup|Coefficient for eccentrically loaded bolt group|double
C_d|Coefficient accounting for increased required bracing stiffness at inflection point  |double
C_f|Constant for the fatigue category|double
C_m|Coefficient accounting for nonuniform moment  |double
C_p|Ponding flexibility coefficient for primary member in a flat roof  |double
C_prime|Coefficient for bolt group subjected to pure moment|double
C_r|Coefficient for web sidesway buckling |double
C_s|Ponding flexibility coefficient for secondary member in a flat roof  |double
C_v|Web shear coefficient |double
C_w|Warping constant|double
C_WeldGroup|Coefficient for eccentrically loaded weld group|double
D|Outside diameter of round HSS |double
D_b|Outside diameter of round HSS branch member  |double
D_u|In slip-critical connections a multiplier that reflects the ratio of the mean installed bolt pretension to the specified minimum bolt pretension  |double
DeltaV_b|Reduction in beam shear force component of brace force (per Uniform Force Method special case 2)|double
E|Modulus of elasticity of steel|double
E_c|Modulus of elasticity of concrete|double
E_c_T|Modulus of elasticity of concrete at elevated temperature |double
E_s|Modulus of elasticity of steel|double
E_T|Elastic modulus of elasticity of steel at elevated temperature|double
EI_eff|Effective stiffness of composite section|double
F_c|Available stress|double
F_ca|Available axial stress at the point of consideration |double
F_cbw|Available flexural stress at the point of consideration|double
F_cbz|Available flexural stress at the point of consideration|double
F_cr|Critical stress|double
F_cry|Critical stress about the y-axis of symmetry |double
F_crz|Critical torsional buckling stress |double
F_e|Elastic buckling stress|double
F_e_T|Critical elastic buckling stress with the elastic modulus E_T at elevated temperature|double
F_ex|Flexural elastic buckling stress about the major principal axis |double
F_EXX|Filler metal classification strength|double
F_ey|Flexural elastic buckling stress about the major principal axis |double
F_ez|Torsional elastic buckling stress|double
F_in|Nominal bond stress|double
F_L|Magnitude of flexural stress in compression flange at which flange local buckling or lateral-torsional buckling is influenced by yielding|double
F_n|Nominal stress|double
F_n|Nominal tensile stress Fnt or shear stress Fnv|double
F_nBM|Nominal stress of the base metal|double
F_nt|Nominal tensile stress|double
F_nt_prime|Nominal tensile stress modified to include the effects of shear stress |double
F_nv|Nominal shear stress|double
F_nw|Nominal stress of the weld metal |double
F_nw|Nominal stress of the weld metalwith no increase in strength due to directionality of load |double
F_nwi|Nominal stress in ith weld element  |double
F_nwix|x component of nominal stress Fnwi  |double
F_nwiy|y component of nominal stress Fnwi  |double
F_p_T|Proportional limit at elevated temperatures  |double
F_SR|Allowable stress range |double
F_TH|Threshold allowable stress range maximum stress range for indefinite design life |double
F_u|Specified minimum tensile strength  |double
F_u_T|Minimum tensile strength at elevated temperature |double
F_y|Specified minimum yield stress|double
F_y_T|Yield stress at elevated temperature  |double
F_yb|Specified minimum yield stress of HSS branch member material |double
F_ybi|Specified minimum yield stress of the overlapping branch material |double
F_ybj|Specified minimum yield stress of the overlapped branch material |double
F_ybm|Specified minimum yield stress of beam   |double
F_yf|Specified minimum yield stress of flange  |double
F_yp|Specified minimum yield stress of plate   |double
F_ysr|Specified minimum yield stress of reinforcing bars   |double
F_yst|Specified minimum yield stress of the stiffener material |double
F_yw|Specified minimum yield stress of the web material |double
G|Shear modulus of elasticity of steel|double
G_T|Shear modulus of elasticity of steel at elevated temperature |double
H|Overall height of rectangular HSS member (for HSS connections H is measured in the plane of the connection)|double
H_b|Overall height of rectangular HSS branch member measured in the plane of the connection |double
H_bi|Overall depth of the overlapping branch  |double
H_t|Overall depth of square or rectangular HSS|double
H_ub|Required shear force on the gusset-to-beam connection|double
H_ubc|Required axia force on the beam-column connection|double
H_uc|Required axial force on the gusset-to-column connection|double
I|Moment of inertia in the plane of bending|double
I_c|Moment of inertia of the concrete section about the elastic neutral axis of the composite section |double
I_d|Moment of inertia of the steel deck supported on secondary members|double
I_LB|Lower-bound moment of inertia for composite beam|double
I_p|Moment of inertia of primary members  |double
I_s|Moment of inertia of steel shape about the elastic neutral axis of the composite section |double
I_sec|Moment of inertia of secondary members  |double
I_sr|Moment of inertia of reinforcing bars about the elastic neutral axis of the composite section |double
I_st|Moment of inertia of transverse stiffeners about an axis in the web center for stiffener pairs or about the face in contact with the web plate for single stiffeners |double
I_st1|Minimum moment of inertia of transverse stiffeners required for development of the web shear buckling resistance in Section G2.2 |double
I_st2|Minimum moment of inertia of transverse stiffeners required for development of the full web shear buckling plus the web tension field resistance  |double
I_x|Moment of inertia about the principal x-axis|double
I_y|Moment of inertia about the principal y-axis |double
I_yc|Moment of inertia of the compression flange about the y-axis |double
I_yo|Out-of-plane moment of inertia |double
I_z|Minor principal axis moment of inertia |double
InteractionRatio|Interaction ratio|double
J|Torsional constant  (Torsional moment of inertia)|double
K|Effective length factor|double
K_1|Effective length factor in the plane of bending calculated based on the assumption of no lateral translation at the member ends set equal to 1.0 unless analysis justifies a smaller value |double
K_x|Effective length factor for flexural buckling about x-axis|double
K_y|Effective length factor for flexural buckling about y-axis|double
K_z|Effective length factor for torsional buckling|double
KL|Effective length of element in compression|double
KL_gusset|Effective length of gusset plate|double
KL_r_max|Maximum slenderness ratio|double
L|Length of member length of span or unbraced length of member   |double
L_angle|Length of clip angle|double
L_b|Length between points that are either braced against lateral displacement of compression flange or braced against twist of the cross section  |double
L_b_flange|Largest laterally unbraced lengthalong either flange at the point of load|double
L_bm|Span length of beam|double
L_center|Beam spacing  measured normal to beam span|double
L_centerLeft|Beam spacing  measured normal to beam span (left side of beam)|double
L_centerRight|Beam spacing  measured normal to beam span (right side of beam)|double
L_edge|Distance between slab edges measured normal to beam span|double
L_edgeLeft|Distance between slab edges measured normal to beam span (left side of beam)|double
L_edgeRight|Distance between slab edges measured normal to beam span (right side of beam)|double
L_eh|Horizontal edge distance for bolts|double
L_ehBm|Horizontal edge distance for bolts in connected beam|double
L_ehPl|Horizontal edge distance for bolts in connected plate|double
L_ex|Effective unbraced length (KL) for major-axis compression buckling|double
L_ey|Effective unbraced length (KL) for minor-axis compression buckling|double
L_ez|Effective unbraced length (KL) for torsional compression buckling|double
L_m|Limiting laterally unbraced length for eligibility for moment redistribution in beams |double
L_p|Limiting laterally unbraced length for the limit state of yielding |double
L_p|Length of primary members |double
L_pd|Limiting laterally unbraced length for plastic analysis|double
L_r|Limiting laterally unbraced length for the limit state of inelastic lateral-torsional buckling  |double
L_s|Length of secondary members |double
L_v|Distance from maximum to zero shear force  |double
M_1|Effective moment at the end of the unbraced length opposite from M2|double
M_1unbr|Smaller moment at end of unbraced length|double
M_2unbr|Larger moment at end of unbraced length|double
M_A|Absolute value of moment at quarter point of the unbraced segment|double
M_B|Absolute value of moment at centerline of the unbraced segment |double
M_b|required moment on the gusset-to-beam connection|double
M_C|Absolute value of moment at three-quarter point of the unbraced segment|double
M_c|required moment on the gusset-to-column connection|double
M_cx|Available flexural strength with respect to axis x|double
M_cx|Available lateral-torsional strength for strong axis flexure|double
M_cxf|Available flexural strength about the x-axis for the limit state of tensile rupture of the flange|double
M_cy|Available flexural strength with respect to axis y|double
M_d|Distortional moment at gusset connection|double
M_e|Elastic lateral-torsional buckling moment |double
M_lt|First-order moment due to lateral translation of the structure only |double
M_max|Absolute value of maximum moment in the unbraced segment |double
M_mid|Moment at the middle of the unbraced length |double
M_n|Nominal flexural strength |double
M_nt|First-order moment with the structure restrained against lateral translation |double
M_p|Plastic bending moment|double
M_p|Moment corresponding to plastic stress distribution over the composite cross section|double
M_r|Required second-order flexural strength|double
M_r|Required flexural strength|double
M_rb|Required bracing moment|double
M_rx|Required flexural strength |double
M_rx|Required flexural strength at the location of the bolt holes; positive for tension in the flange under consideration negative for compression|double
M_ry|Required flexural strength |double
M_tu|Stabilized extended shear tab design moment|double
M_u|Required flexural strength|double
M_ub|Moment at gusset-to-beam interface|double
M_uc|Moment at gusset-to-column interface|double
M_ux|Required flexural strength with respect to x-axis|double
M_uy|Required flexural strength with respect to x-axis|double
M_y|Moment at yielding of the extreme fiber |double
M_y|Yield moment about the axis of bending|double
M_yc|Moment at yielding of the extreme fiber in the compression flange |double
M_yt|Moment at yielding of the extreme fiber in the tension flange |double
Mr_ip|Required in-plane flexural strength in branch |double
Mr_op|Required out-of-plane flexural strength in branch|double
N_anchors|Number of shear anchors along full length of element|double
N_BoltRowParallel|Number of bolt rows parallel  to direction of load|double
N_BoltRowPerpendicular|Number of bolt columns perpendicular to direction of load|double
N_bp|Base plate width (for I-shaped column measured parallel to the strong-axis of the shape)|double
N_cols|Number of bolt columns in bolt groups|double
N_i|Notional load applied at level i |double
N_rows|Number of bolt rows in bolt groups|double
N_saRib|Number of steel headed stud anchors occupying the same decking rib|double
NumberShearPlanes|Number of shear planes|double
O_v|Overlap connection coefficient|double
OD|Outside diameter of round HSS or pipe|double
P_c|Available axial strength |double
P_cy|Available compressive strength out of the plane of bending|double
P_e|Elastic critical buckling load |double
P_e1|Elastic critical buckling strength of the member in the plane of bending  |double
P_ey|Elastic critical buckling load for buckling about the weak axis |double
P_lt|First-order axial force due to lateral translation of the structure only |double
P_mf|Total vertical load in columns in the story that are part of moment frames if any in the direction of translation being considered |double
P_n|Nominal axial strength  |double
P_no|Nominal compressive strength of zero length doubly symmetric axially loaded composite member  |double
P_nt|First-order axial force using  load combinations with the structure restrained against lateral translation  |double
P_p|Nominal bearing strength  |double
P_r|Required axial strength|double
P_r|Required axial strength of the member at the location of the bolt holes; positive in tension negative in compression  |double
P_r|Required external force applied to the composite member |double
P_rb|Required brace strength using load combinations |double
P_ro|Required axial strength in chord at a joint on the side of joint with lower compression stress  |double
P_story|Total vertical load supported by the story using  load combinations as applicable including loads in columns that are not part of the lateral force resisting system  |double
P_u|Required axial strength|double
P_uBrace|Required axial strength of brace. Note: brace force sign is significant for certain brace configurations. Positive sign indicates tension in the brace.|
P_uSeat|Ultimate force on seated connection|double
P_y|Axial yield strength  |double
Pe_story|Elastic critical buckling strength for the story in the direction of translation being considered  |double
phiP_p|Bearing strength  |double
Q|Net reduction factor accounting for all slender compression elements|double
Q_a|Reduction factor for slender stiffened elements|double
Q_ct|Available tensile strength |double
Q_cv|Available shear strength |double
Q_f|Chord-stress interaction parameter |double
Q_fl|Statical moment for a point in the flange directly above the vertical edge of the web|double
Q_n|Nominal strength of one steel headed stud or steel channel anchor |double
Q_nt|Nominal tensile strength of steel headed stud anchor |double
Q_nv|Nominal shear strength of steel headed stud anchor |double
Q_rt|Required tensile strength  |double
Q_rv|Required shear strength  |double
Q_s|Reduction factor for slender unstiffened elements|double
Q_w|Statical moment for a point at mid-depth of the cross section|double
R|Radius of joint surface  |double
R_beam|Beam reaction (from gravity and other loads on beam outside of bracing connection). Positive down.|double
R_FIL|Reduction factor for joints using a pair of transverse fillet welds only|double
R_g|Coefficient to account for group effect  |double
R_M|Coefficient to account for influence of P-delta on P-Delta |double
R_n|Nominal strength |double
R_n_slip|Nominal slip resistance |double
R_nt|Bolt tensile resistance|double
R_nv|Bolt shear resistance|double
R_nwl|Total nominal strength of longitudinally loaded fillet welds|double
R_nwt|Total nominal strength of transversely loaded fillet welds|double
R_nx|Horizontal component of the nominal strength of a weld group |double
R_ny|Vertical component of the nominal strength of a weld group |double
R_p|Position effect factor for shear anchors  |double
R_pc|Web plastification factor|double
R_pg|Bending strength reduction factor|double
R_PJP|Reduction factor for reinforced or nonreinforced transverse partial-joint-penetration (PJP) groove welds |double
R_pt|Web plastification factor corresponding to the tension flange yielding limit state |double
R_u|Required strength|double
S|Elastic section modulus |double
S_c|Elastic section modulus to the toe in compression relative to the axis of bending . |double
S_e|Effective section modulus about major axis |double
S_g|Elastic section modulus of gross section |double
S_ip|Effective elastic section modulus of welds for in-plane bending |double
S_min|Lowest elastic section modulus relative to the axis of bending |double
S_net|Net-section elastic section modulus|double
S_op|Effective elastic section modulus of welds for out-of-plane bending |double
S_w1|Warping statical moment at point 1 on cross section|double
S_w2|Warping statical moment at point 2 on cross section|double
S_w3|Warping statical moment at point 3 on cross section|double
S_x|Elastic section modulus taken about the x-axis |double
S_xc|Elastic section modulus referred to compression flange|double
S_xt|Elastic section modulus referred to tension flange|double
S_y|Elastic section modulus taken about the y-axis. For a channel the minimum section modulus |double
SumQ_n|Sum of the nominal strengths of steel anchors between the point of maximum positive moment and the point of zero moment to either side|double
T_b|Minimum fastener tension|double
T_bolt|Bolt tension|double
T_c|Available torsional strength|double
T_n|Nominal torsional strength|double
T_r|Required torsional strength|double
T_u|Required tension strength|double
T_uAnchor|Required tension strength in single anchor|double
T_uTorsion|Required torsional strength|double
U|Shear lag factor |double
U_bs|Reduction coefficient used in calculating block shear rupture strength |double
U_Hss|Utilization ratio|double
U_p|Stress index for primary members|double
U_s|Stress index for secondary members|double
V_c|Available shear strength |double
V_c1|Smaller of the available shear strengths in the adjacent web panels with Vn as defined in Section G2.1 |double
V_c2|Smaller of the available shear strengths in the adjacent web panels with Vn as defined in Section G3.2  |double
V_n|Nominal shear strength |double
V_prime|Nominal shear force between the steel beam and the concrete slab transferred by steel anchors |double
V_r_prime|Required longitudinal shear force to be transferred to the steel or concrete |double
V_u|Required shear strength|double
V_ub|Required axial force on the gusset-to-beam connection|double
V_ubc|Required shear force on the beam-column connection|double
V_uc|Required shear force on the gusset-to-column connection|double
V_ur|Required shear strength (vectorial addition of weak and strong axis shear)|double
V_ux|Required shear strength with respect to x-axis|double
V_uy|Required shear strength with respect to x-axis|double
W_no|Normalized warping function|double
Welds|Group of welds|double
Y_i|Factored gravity load applied at level i|double
Z|Plastic section modulus about the axis of bending |double
Z_b|Plastic section modulus of branch about the axis of bending |double
Z_beam|Plastic section modulus of beam|double
Z_column|Plastic section modulus of column|double
Z_net|Plastic section modulus for net section|double
Z_x|Plastic section modulus about the x-axis |double
Z_y|Plastic section modulus about the y-axis |double
a|Shortest distance from edge of pin hole to edge of member measured parallel to the direction of force |double
a|Half the length of the nonwelded root face in the direction of the thickness of the tension-loaded plate  |double
a_bolts|Distance from support to first line of bolts|double
a_c|Distance between connectors |double
a_edge|Distance from edge of flange or leg of tensile element to bolt centerline, for prying action calculation|double
a_prime|Weld length along both edges of the cover plate termination to the beam or girder |double
a_s|Clear distance between transverse stiffeners  |double
a_seat|Vertical dimension (height) of stiffened seat|double
a_w|Ratio of two times the web area in compression due to application of major axis bending moment alone to the area of the compression flange components |double
b|Width of stiffened or unstiffened compression element|double
b_cf|Width of column flange |double
b_con|Connection width|double
b_e|Reduced effective width |double
b_e|Effective edge distance for calculation of tensile rupture strength of pin-connected member  |double
b_eff|Effective width of concrete slab in composite beam design|double
b_effPlate|Effective width of base plate (per anchor) resiting flexure from anchor tension.|double
b_eoi|Effective width of the branch face welded to the chord  |double
b_eov|Effective width of the branch face welded to the overlapped brace|double
b_f|Width of flange |double
b_fc|Width of compression flange  |double
b_ft|Width of tension flange  |double
b_hole|Bolt hole width (long dimension)|double
b_l|Length of longer leg of angle |double
b_plate|Plate width|double
b_s|Length of shorter leg of angle  |double
b_s|Stiffener width for one-sided stiffeners  |double
b_seat|Horizontal dimension of stiffened seat|double
b_stem|Distance from tensile element to bolt centerline, for prying action calculation taken as distance to face of stem for tee and to centerline of leg for angle|double
b_Whitmore|Whitmore section width|double
c|Beam cope length|double
c_Gusset|Shortest distance between closest bolt and beam flange|double
d|Full nominal depth of the section   |double
d_b|Nominal fastener diameter|double
d_beam|Depth of the beam|
d_c|Depth of column |double
d_cope|Depth of coping|double
d_hole|Bolt hole diameter|double
d_pl|Depth of plate|double
d_sa|Headed anchor diameter|double
e|Eccentricity in a truss connection positive being away from the branches |double
e_1|Eccentricity of seated connection, defined as distance from load to face of support|double
e_angle|Weld eccentricity defined as width of leg, welded to support|double
e_conn|Eccentricity from support to bolt group centroid|double
e_group|Connection bolt or weld group eccentricity|double
e_mid_ht|Distance from the edge of steel headed stud anchor shank to the steel deck web |double
e_o|Horizontal distance from designated member edge to member shear center|double
f|Design axial stress|double
f_anchor|Distance from column centerline to the plane of tension anchors|double
f_o|Stress due to dead  and rainwater load|double
f_ra|Required axial stress at the point of consideration using  load combinations  |double
f_rbx|Required flexural stress at the point of consideration using  load combinations x-axis |double
f_rby|Required flexural stress at the point of consideration using  load combinations y-axis |double
f_rbz|Required flexural stress at the point of consideration using  load combinations |double
f_rv|Required shear stress using  load combinations |double
fc_prime|Specified compressive strength of concrete  |double
fc_prime_T|Compressive strength of concrete at elevated temperature|double
g|Transverse center-to-center spacing (gage) between fastener gage lines  |double
h|Width of stiffened  element |double
h_c|Twice the distance from the center of gravity to the following: the inside face of the compression flange less the fillet or corner radius (for rolled shapes); the nearest line of fasteners at the compression flange or the inside faces of the compression flange when welds are used (for built-up sections) |double
h_o|Distance between the flange centroids |double
h_p|Twice the distance from the plastic neutral axis to the nearest line of fasteners at the compression flange or the inside face of the compression flange when welds are used  |double
h_r|Nominal height of rib  |double
h_rib|Depth of ribs for corrugated metal deck|double
h_solid|Depth of solid portion of concrete slab on metal deck (fill above deck)|double
h_web|Clear distance between flanges less the fillet or corner radius for rolled shapes|double
k|Distance from outer face of flange to the web toe of fillet |double
k_c|Coefficient for slender unstiffened elements|double
k_sc|Slip-critical combined tension and shear coefficient |double
k_v|Web plate shear buckling coefficient  |double
l|Length of connection or weld  |double
l_1|Gusset plate distance from beam to nearest row of bolts|double
l_2|Gusset plate distance from column to nearest row of bolts|double
l_b|Length of bearing  |double
l_BoltCenter|Bolt centerline spacing|double
l_BoltEdge|Distance from bolt centerline to connected material edge|double
l_c|Clear distance in the direction of the force between the edge of the hole and the edge of the adjacent hole or edge of the material |double
l_ca|Length of channel anchor  |double
l_cCenter|Bolt clear centerline spacing|double
l_cEdge|Clear distance from bolt centerline to connected material edge|double
l_e|Total effective weld length of groove and fillet welds to rectangular HSS for weld strength calculations  |double
l_edge|Edge distance|double
l_edgeBottom|Edge distance from bolt centerline to plate bottom|double
l_edgeParallel|Edge distance measured parallel to direction of load|double
l_edgePerpendicular|Edge distance measured perpendicular to direction of load|double
l_edgeTop|Edge distance from bolt centerline to plate top|double
l_eff|Effective weld length|double
l_longit|Length of longitudinally loaded welds|double
l_ov|Overlap length measured along the connecting face of the chord beneath the two branches  |double
l_p|Projected length of the overlapping branch on the chord  |double
l_transv|Length of transversely loaded welds|double
l_weld|Weld length|double
l_Weld_horizontal|Weld group horizontal dimension |double
l_Weld_vertical|Weld group vertical dimension |double
n_|Number of nodal braced points within the span|double
n_b|Number of bolts carrying the applied tension|double
n_s|Number of slip planes required to permit the connection to slip |double
n_SR|Number of stress range fluctuations in design life |double
p|Pitch|double
p_h|Horizontal bolt spacing|double
p_i|Ratio of element i deformation to its deformation at maximum stress |double
p_parallel|Bolt spacing in the direction of load|double
p_perpendicular|Bolt spacing perpendicular to the direction of load|double
p_v|Vertical bolt spacing|double
phiM_n|Moment strength|double
phiM_nx|Moment strength with respect to section x-axis|double
phiM_ny|Moment strength with respect to section y-axis|double
phiN_n|Element axial strength|double
phiP_n|Compressive strength|double
phiP_p|Design bearing strength|double
phiR_n|Strength of member or connection|double
phiR_nFirstRow|Bolt bearing strength for first row of bolts|double
phiR_nInnerRow|Bolt bearing strength for inner row of bolts|double
phiR_nModified|Modified shear strength of bolt subjected to tension|double
phiR_nt|Connection tensile strength|double
phiR_nt_modified|Nominal tensile stress modified to include the effects of shear stress |double
phiR_nv|Connection shear strength|double
phiR_nWeld|Fill weld strength for one leg of weld|double
phiT_n|Tensile strength|double
phiT_nTorsion|Torsional strength|double
phiV_n|Shear strength|
phiV_nx|Shear strength with respect to section y-axis|double
phiV_ny|Shear strength with respect to section x-axis|double
phiV_rn|Shear strength resultant|double
r|Radius of gyration  |double
r_cr|Distance from instantaneous center of rotation to weld element with minimum Delta u/ri ratio |double
r_i|Minimum radius of gyration of individual component  |double
r_i|Distance from instantaneous center of rotation to ith weld element|double
r_o|Polar radius of gyration about the shear center  |double
r_t|Radius of gyration of the flange components in flexural compression plus one-third of the web area in compression due to application of major axis bending moment alone |double
r_ts|Effective radius of gyration |double
r_x|Radius of gyration about the x-axis |double
r_x|Radius of gyration about the geometric axis parallel to the connected leg  |double
r_y|Radius of gyration about y-axis |double
r_z|Radius of gyration about the minor principal axis |double
s|Longitudinal center-to-center spacing (pitch) of any two consecutive holes |double
t|Thickness of element plate or element wall |double
t_b|Design wall thickness of HSS branch member |double
t_bi|Thickness of overlapping branch |double
t_bj|Thickness of overlapped branch  |double
t_cf|Thickness of column flange  |double
t_des|HSS and pipe design wall thickness|double
t_f|Thickness of flange  |double
t_fc|Thickness of compression flange |double
t_g|Gusset plate thickness|double
t_max|Maximum plate thickness|double
t_min|Minimum thickness of connection material|double
t_nom|HSS and pipe nominal wall thickness|double
t_p|Thickness of plate  |double
t_st|Thickness of web stiffener  |double
t_w|Thickness of web |double
t_weld|Weld throat thickness|double
theta|Angle of loading for eccentric bolt or weld group|double
w|Width of plate|double
w_c|Weight of concrete per unit volume (pcf)|double
w_r|Average width of concrete rib or haunch |double
w_weld|Size of weld leg|double
x|Eccentricity of connection  |double
x_anchor|Distance from anchor centerline to plate face, flange face or web face|double
x_bar|Element eccentricity|
x_brace|Eccentricity along x-axis for specified work point, measured from column flange-to-gusset interface (positive for offset towards column centerline)|double
x_e|Horizontal distance from designated member edge to member elastic centroidal axis|double
x_i|x component of ri|double
x_o|Coordinate of the shear center with respect to the centroid |double
x_p|Horizontal distance from designated member edge  to member plastic neutral axis|double
y_brace|Eccentricity along y-axis for specified work point, measured from top of beam flange (positive for vertical offset down)|double
y_e|Vertical distance from designated member edge to member elastic centroidal axis|double
y_o|Coordinate of the shear center with respect to the centroid |double
y_p|Vertical distance from designated member edge to member plastic neutral axis|double
yi|y component of ri|double
alpha|Distance from the face of the column flange or web to the ideal centroid of the gusset-to-beam connection|double
beta|Distance from the face of the beam flange to the ideal centroid of the gusset-to-column connection|double
alpha_bar|Distance from the face of the column flange or web to the actual centroid of the gusset-to-beam connection|double
beta_bar|Distance from the face of the beam flange to the actual centroid of the gusset-to-column connection|double
beta_br|Required brace stiffness|double
beta_eff|Effective width ratio; the sum of the perimeters of the two branch members in a K-connection divided by eight times the chord width |double
beta_eop|Effective outside punching parameter |double
beta_Hss|Width ratio; the ratio of branch diameter to chord diameter for round HSS; the ratio of overall branch width to chord width for rectangular HSS |double
beta_sec|Web distortional stiffness including the effect of web transverse stiffeners if any|double
beta_T|Overall brace system stiffness |double
beta_Tb|Required torsional stiffness for nodal bracing  |double
beta_w|Section property for unequal leg angles positive for short legs in compression and negative for long legs in compression |double
Delta|First-order interstory drift due to  load combinations  |double
Delta_H|First-order interstory drift due to lateral forces |double
Delta_i|Deformation of weld elements at intermediate stress levels linearly proportioned to the critical deformation based on distance from the instantaneous center of rotation ri  |double
Delta_mi|Deformation of weld element at maximum stress |double
Delta_ui|Deformation of weld element at ultimate stress (rupture) usually in element furthest from instantaneous center of rotation  |double
epsilon_cu_T|Maximum concrete strain at elevated temperature|double
eta|Load length parameter applicable only to rectangular HSS; the ratio of the length of contact of the branch with the chord in the plane of the connection to the chord width  |double
gamma|Chord slenderness ratio; the ratio of one-half the diameter to the wall thickness for round HSS; the ratio of one-half the width to wall thickness for rectangular HSS  |double
lambda|Slenderness parameter|double
lambda_p|Limiting slenderness parameter for compact element|double
lambda_pd|Limiting slenderness parameter for plastic design|double
lambda_pf|Limiting slenderness parameter for compact flange|double
lambda_pw|Limiting slenderness parameter for compact web |double
lambda_r|Limiting slenderness parameter for noncompact element |double
lambda_rf|Limiting slenderness parameter for noncompact flange |double
lambda_rw|Limiting slenderness parameter for noncompact web|double
mu|Mean slip coefficient for Class A or B surfaces as applicable or as established by tests |double
phi|Resistance factor|double
phi_B|Resistance factor for bearing on concrete |double
phi_b|Resistance factor for flexure |double
phi_c|Resistance factor for compression |double
phi_c|Resistance factor for axially loaded composite columns|double
phi_sf|Resistance factor for shear on the failure path  |double
phi_T|Resistance factor for torsion |double
phi_t|Resistance factor for tension |double
phi_t|Resistance factor for steel headed stud anchor in tension |double
phi_v|Resistance factor for shear |double
phi_v|Resistance factor for steel headed stud anchor in shear |double
phiQ_n|Strength of one steel headed stud or steel channel anchor |double
rho_sr|Minimum reinforcement ratio for longitudinal reinforcing |double
rho_st|The larger of Fyw/Fyst and 1.0 |double
tau_b|Stiffness reduction parameter |double
theta|Angle of loading measured from the weld longitudinal axis or acute angle between the branch and chord|double
theta_i|Αngle of loading measured from the longitudinal axis of ith weld element |double
theta_brace|Angle between the brace axis and vertical|double
zeta|Gap ratio; the ratio of the gap between the branches of a gapped K-connection to the width of the chord for rectangular HSS|double
