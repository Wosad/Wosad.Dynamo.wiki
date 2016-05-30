The following variables are used in analysis calculations:


| <sub>Variable </sub>       | <sub>Description</sub>           | <sub>Data type</sub>  |
| ------------- |:-------------| :-----|
<sub>TorsionalFunctionCaseId</sub>|<sub>Case ID used in calculation of the values of torsional functions (per AISC design guide 9)</sub>|<sub>string</sub>
<sub>BeamForcesCaseId</sub>|<sub>Case ID used in calculation of the beam forces</sub>|<sub>string</sub>
<sub>BeamDeflectionCaseId</sub>|<sub>Case ID used in calculation of the beam deflection</sub>|<sub>string</sub>
<sub>AngleRotation</sub>|<sub>Indicates whether the horizontal leg of angle is at top or bottom of section</sub>|<sub>string</sub>
<sub>AngleOrientation</sub>|<sub>Indicates whether the long leg of unequal leg angle is vertical or horizontal</sub>|<sub>string</sub>
<sub>A</sub>|<sub>Area of cross section</sub>|<sub>double</sub>
<sub>a</sub>|<sub>Torsional property of  cross-section</sub>|<sub>double</sub>
<sub>a_load</sub>|<sub>Load offset dimension</sub>|<sub>double</sub>
<sub>alpha</sub>|<sub>Fraction of total span at the point of concentrated torque</sub>|<sub>double</sub>
<sub>b_load</sub>|<sub>Load offset dimension</sub>|<sub>double</sub>
<sub>c_load</sub>|<sub>Load offset dimension</sub>|<sub>double</sub>
<sub>C_w</sub>|<sub>Warping constant for the cross-section</sub>|<sub>double</sub>
<sub>C_w</sub>|<sub>Warping constant</sub>|<sub>double</sub>
<sub>Delta_Max</sub>|<sub>Maximum deflection</sub>|<sub>double</sub>
<sub>Delta_x</sub>|<sub>Deflection at point X</sub>|<sub>double</sub>
<sub>E</sub>|<sub>Modulus of elasticity</sub>|<sub>double</sub>
<sub>E_o</sub>|<sub>Torsional cross-section parameter for calculation of warping constant in channels</sub>|<sub>double</sub>
<sub>G</sub>|<sub>Shear modulus of elasticity</sub>|<sub>double</sub>
<sub>Gap</sub>|<sub>Gap between shapes</sub>|<sub>double</sub>
<sub>I</sub>|<sub>Moment of inertia (I_x or I_y where applicable)</sub>|<sub>double</sub>
<sub>I_x</sub>|<sub>Moment of inertia about the principal x-axis</sub>|<sub>double</sub>
<sub>I_y</sub>|<sub>Moment of inertia about the principal y-axis </sub>|<sub>double</sub>
<sub>I_yc</sub>|<sub>Moment of inertia of the compression flange about the y-axis </sub>|<sub>double</sub>
<sub>I_yo</sub>|<sub>Out-of-plane moment of inertia </sub>|<sub>double</sub>
<sub>I_z</sub>|<sub>Minor principal axis moment of inertia </sub>|<sub>double</sub>
<sub>J</sub>|<sub>Torsional constant  (Torsional moment of inertia)</sub>|<sub>double</sub>
<sub>L</sub>|<sub>member span length</sub>|<sub>double</sub>
<sub>L_1</sub>|<sub>Tributary length measured in direction of span 1</sub>|<sub>double</sub>
<sub>L_2</sub>|<sub>Tributary length measured in direction of span 2</sub>|<sub>double</sub>
<sub>l_edgeBottom</sub>|<sub>Plate edge distance from last line of bolts to bottom</sub>|<sub>double</sub>
<sub>l_edgeTop</sub>|<sub>Plate edge distance from last line of bolts to top </sub>|<sub>double</sub>
<sub>L_trib</sub>|<sub>Tributary width measured perpendicular to beam span</sub>|<sub>double</sub>
<sub>M</sub>|<sub>Concentrated moment</sub>|<sub>double</sub>
<sub>M_max</sub>|<sub>Maximum positive moment</sub>|<sub>double</sub>
<sub>M_min</sub>|<sub>Maximum negative moment</sub>|<sub>double</sub>
<sub>M_x</sub>|<sub>Moment at location X</sub>|<sub>double</sub>
<sub>M1</sub>|<sub>Concentrated moment 1, when multiple point moments are applied</sub>|<sub>double</sub>
<sub>M2</sub>|<sub>Concentrated moment 2, when multiple point moments are applied</sub>|<sub>double</sub>
<sub>N_rows</sub>|<sub>Number of rows of holes</sub>|<sub>double</sub>
<sub>P</sub>|<sub>Concentrated load in beam, or axial load in compression member</sub>|<sub>double</sub>
<sub>P1</sub>|<sub>Concentrated load 1, when multiple point loads are present</sub>|<sub>double</sub>
<sub>P2</sub>|<sub>Concentrated load 2, when multiple point loads are present</sub>|<sub>double</sub>
<sub>q</sub>|<sub>Uniformly distributed pressure (surface load)</sub>|<sub>double</sub>
<sub>Q</sub>|<sub>Statical moment for the point in question</sub>|<sub>double</sub>
<sub>Q_f</sub>|<sub>Statical moment for maximum shear stress in flange</sub>|<sub>double</sub>
<sub>Q_w</sub>|<sub>Statical moment for maximum shear stress in web</sub>|<sub>double</sub>
<sub>r_o</sub>|<sub>Polar radius of gyration about the shear center  </sub>|<sub>double</sub>
<sub>r_t</sub>|<sub>Radius of gyration of the flange components in flexural compression plus one-third of the web area in compression due to application of major axis bending moment alone </sub>|<sub>double</sub>
<sub>r_ts</sub>|<sub>Effective radius of gyration </sub>|<sub>double</sub>
<sub>r_x</sub>|<sub>Radius of gyration about the x-axis </sub>|<sub>double</sub>
<sub>r_x</sub>|<sub>Radius of gyration about the geometric axis parallel to the connected leg  </sub>|<sub>double</sub>
<sub>r_y</sub>|<sub>Radius of gyration about y-axis </sub>|<sub>double</sub>
<sub>r_z</sub>|<sub>Radius of gyration about the minor principal axis </sub>|<sub>double</sub>
<sub>S_net</sub>|<sub>Net-section elastic section modulus</sub>|<sub>double</sub>
<sub>S_op</sub>|<sub>Effective elastic section modulus of welds for out-of-plane bending </sub>|<sub>double</sub>
<sub>S_w1</sub>|<sub>Warping statical moment at flange-web joint for I-shapes and in flange at distance V for channels</sub>|<sub>double</sub>
<sub>S_w1</sub>|<sub>Warping statical moment at point 1 on cross section</sub>|<sub>double</sub>
<sub>S_w2</sub>|<sub>Warping statical moment at flange-web joint for channels</sub>|<sub>double</sub>
<sub>S_w2</sub>|<sub>Warping statical moment at point 2 on cross section</sub>|<sub>double</sub>
<sub>S_w3</sub>|<sub>Warping statical moment at channel web mid-height</sub>|<sub>double</sub>
<sub>S_w3</sub>|<sub>Warping statical moment at point 3 on cross section</sub>|<sub>double</sub>
<sub>S_wo</sub>|<sub>Warping statical moment at flange tip (for I beams and channels)</sub>|<sub>double</sub>
<sub>S_ws</sub>|<sub>Warping statical moment at point s</sub>|<sub>double</sub>
<sub>S_x</sub>|<sub>Elastic section modulus taken about the x-axis </sub>|<sub>double</sub>
<sub>S_xc</sub>|<sub>Elastic section modulus referred to compression flange</sub>|<sub>double</sub>
<sub>S_xt</sub>|<sub>Elastic section modulus referred to tension flange</sub>|<sub>double</sub>
<sub>S_y</sub>|<sub>Elastic section modulus taken about the y-axis. For a channel the minimum section modulus </sub>|<sub>double</sub>
<sub>Shape</sub>|<sub>Custom profile object</sub>|<sub>CustomProfile</sub>
<sub>sigma_a</sub>|<sub>Normal stress due to axial load</sub>|<sub>double</sub>
<sub>sigma_b</sub>|<sub>Normal stress due to bending about either the x or y</sub>|<sub>double</sub>
<sub>sigma_bx</sub>|<sub>Normal stress due to bending about the x axis</sub>|<sub>double</sub>
<sub>sigma_by</sub>|<sub>Normal stress due to bending about the y axis</sub>|<sub>double</sub>
<sub>sigma_w</sub>|<sub>Normal stress due to warping</sub>|<sub>double</sub>
<sub>sigma_ws</sub>|<sub>Normal stress at point s due to warping</sub>|<sub>double</sub>
<sub>T</sub>|<sub>Concentrated torque</sub>|<sub>double</sub>
<sub>t_el</sub>|<sub>Thickness of element</sub>|<sub>double</sub>
<sub>t_torque</sub>|<sub>Uniformly distributed torque</sub>|<sub>double</sub>
<sub>tau_b</sub>|<sub>Shear stress due to applied shear</sub>|<sub>double</sub>
<sub>tau_t</sub>|<sub>Pure torsional shear stress</sub>|<sub>double</sub>
<sub>tau_w</sub>|<sub>Shear stress due to warping</sub>|<sub>double</sub>
<sub>theta</sub>|<sub>Angle of rotation</sub>|<sub>double</sub>
<sub>theta_1der</sub>|<sub>First derivative of angle of rotation with respect to z</sub>|<sub>double</sub>
<sub>theta_2der</sub>|<sub>Second derivative of angle of rotation with respect to z</sub>|<sub>double</sub>
<sub>theta_3der</sub>|<sub>Third derivative of angle of rotation with respect to z</sub>|<sub>double</sub>
<sub>V</sub>|<sub>Internal shear force</sub>|<sub>double</sub>
<sub>V_max</sub>|<sub>Maximum shear (absolute value)</sub>|<sub>double</sub>
<sub>V_x</sub>|<sub>Shear at loaction X</sub>|<sub>double</sub>
<sub>w</sub>|<sub>Uniformly distributed load</sub>|<sub>double</sub>
<sub>W_n2</sub>|<sub>Normalized warping function at flange-web joint for channels and z-shapes</sub>|<sub>double</sub>
<sub>W_no</sub>|<sub>Normalized warping function at flange tip (for I-shape,  channels and z-shapes)</sub>|<sub>double</sub>
<sub>W_ns</sub>|<sub>Normalized warping function at point s</sub>|<sub>double</sub>
<sub>X</sub>|<sub>Distance from left support</sub>|<sub>double</sub>
<sub>x_o</sub>|<sub>Coordinate of the shear center with respect to the centroid </sub>|<sub>double</sub>
<sub>x_p</sub>|<sub>Horizontal distance from designated member edge  to member plastic neutral axis</sub>|<sub>double</sub>
<sub>y</sub>|<sub>Vertical distance from horizontal neutral axis to section point under consideration</sub>|<sub>double</sub>
<sub>y_e</sub>|<sub>Vertical distance from designated member edge to member elastic centroidal axis</sub>|<sub>double</sub>
<sub>y_o</sub>|<sub>Coordinate of the shear center with respect to the centroid </sub>|<sub>double</sub>
<sub>y_p</sub>|<sub>Vertical distance from designated member edge to member plastic neutral axis</sub>|<sub>double</sub>
<sub>z</sub>|<sub>Distance from left support</sub>|<sub>double</sub>
<sub>Z</sub>|<sub>Plastic section modulus about the axis of bending </sub>|<sub>double</sub>
<sub>Z_b</sub>|<sub>Plastic section modulus of branch about the axis of bending </sub>|<sub>double</sub>
<sub>Z_net</sub>|<sub>Plastic section modulus for net section</sub>|<sub>double</sub>
<sub>Z_x</sub>|<sub>Plastic section modulus about the x-axis </sub>|<sub>double</sub>
<sub>Z_y</sub>|<sub>Plastic section modulus about the y-axis </sub>|<sub>double</sub>
