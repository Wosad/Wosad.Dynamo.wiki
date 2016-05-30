List of variables used in load calculation nodes:

| <sub>Variable </sub>       | <sub>Description</sub>           | <sub>Data type</sub>  |
| ------------- |:-------------| :-----|
<sub>ComponentValue</sub>|<sub>Building component numerical value</sub>|<sub>double</sub>
<sub>ComponentOption1</sub>|<sub>Building component subtype (option1)</sub>|<sub>double</sub>
<sub>ComponentOption2</sub>|<sub>Building component subtype (option2)</sub>|<sub>double</sub>
<sub>BuildingOccupancyId</sub>|<sub>Occupancy description</sub>|<sub>string</sub>
<sub>BuildingRiskCategory</sub>|<sub>Building risk category</sub>|<sub>string</sub>
<sub>ComponentDescription</sub>|<sub>Component description</sub>|<sub>string</sub>
<sub>IceTypeOfElement</sub>|<sub>Ice element type</sub>|<sub>string</sub>
<sub>SeismicLateralSystemId</sub>|<sub>Id of the lateral system from ASCE7-10 table 12.2-1</sub>|<sub>string</sub>
<sub>SeismicDesignCategory</sub>|<sub>Seismic design category (SDC)</sub>|<sub>string</sub>
<sub>SiteClass</sub>|<sub>Seismic site class (as a function of soil type)</sub>|<sub>string</sub>
<sub>SnowRoofExposure</sub>|<sub>Snow roof exposure</sub>|<sub>string</sub>
<sub>SnowRoofSurfaceType</sub>|<sub>Roof surface type for snow load</sub>|<sub>string</sub>
<sub>SnowThermalCaseDescription</sub>|<sub>Snow thermal case description</sub>|<sub>string</sub>
<sub>SnowThermalCaseDescription</sub>|<sub>Thermal condition</sub>|<sub>string</sub>
<sub>TopographicLocation</sub>|<sub>Location on the topographic feature (upwind of crest, downwind of crest)</sub>|<sub>string</sub>
<sub>TopographyType</sub>|<sub>Type of topographic feature (two-dimensional ridge,two-dimensional ecarpment or 3-dimensional axisymmetric hill)</sub>|<sub>string</sub>
<sub>WindEnclosureType</sub>|<sub>Type of enclosure (open, partially-enclosed or enclosed) </sub>|<sub>string</sub>
<sub>WindFaceType</sub>|<sub>Type of face relative to wind direction (windward, leeward or side) </sub>|<sub>string</sub>
<sub>WindMaterialDampingType</sub>|<sub>Type of material for determining inherent structural damping</sub>|<sub>string</sub>
<sub>WindStructureDescriptionForExposure</sub>|<sub>Description of the structure for exposure category determination</sub>|<sub>string</sub>
<sub>WindStructureDynamicResponseType</sub>|<sub>Type of wind dynamic response (flexible or rigid)</sub>|<sub>string</sub>
<sub>WindVelocityLocation</sub>|<sub>Location type for wind velocity used in pressure calculations</sub>|<sub>string</sub>
<sub>WindWallCladdingZone</sub>|<sub>Zone of the façade for wind pressure calculation</sub>|<sub>string</sub>
<sub>LiveLoadOccupancyId</sub>|<sub>Description of space for calculation of live loads</sub>|<sub>string</sub>
<sub>ComponentId</sub>|<sub>Building component id (name)</sub>|<sub>string</sub>
<sub>WindExposureCategory</sub>|<sub>Exposure category for wind calculation</sub>|<sub>string</sub>
<sub>SeismicSystemTypeGeneralProcedure</sub>|<sub>Seismic lateral system type (used in approximate procedure for fundamental period determination)</sub>|<sub>string</sub>
<sub>StoryElevationsFromBase</sub>|<sub>List of elevations (ft) fom building base of individual stories or lumped masses</sub>|<sub>List<double></sub>
<sub>StoryWeights</sub>|<sub>List of story weights  (lumped masses) corresponding to the list of story elevations</sub>|<sub>List<double></sub>
<sub>StoryForces</sub>|<sub>List of individual story forces</sub>|<sub>List<double></sub>
<sub>A</sub>|<sub>Effective wind area</sub>|<sub>double</sub>
<sub>A_f</sub>|<sub>Area of open buildings and other structures either normal to the wind direction or projected on a plane normal to the wind direction</sub>|<sub>double</sub>
<sub>A_g</sub>|<sub>Gross area of that wall in which a_o is identified</sub>|<sub>double</sub>
<sub>A_gi</sub>|<sub>Sum of the gross surface areas of the building envelope (walls and roof) not including ag</sub>|<sub>double</sub>
<sub>A_i</sub>|<sub>Cross-sectional area of ice</sub>|<sub>double</sub>
<sub>A_o</sub>|<sub>Total area of openings in a wall that receives positive external pressure</sub>|<sub>double</sub>
<sub>A_og</sub>|<sub>Total area of openings in the building envelope</sub>|<sub>double</sub>
<sub>A_oi</sub>|<sub>Sum of the areas of openings in the building envelope (walls and roof) not including</sub>|<sub>double</sub>
<sub>A_s</sub>|<sub>Gross area of the solid freestanding wall or solid sign</sub>|<sub>double</sub>
<sub>alpha</sub>|<sub>3-sec gust-speed power law exponent</sub>|<sub>double</sub>
<sub>alpha_</sub>|<sub>Mean hourly wind-speed power law exponent</sub>|<sub>double</sub>
<sub>B</sub>|<sub>Horizontal dimension of building measured normal to wind direction</sub>|<sub>double</sub>
<sub>b_</sub>|<sub>Mean hourly wind speed factor </sub>|<sub>double</sub>
<sub>beta</sub>|<sub>Damping ratio, percent critical for buildings or other structures</sub>|<sub>double</sub>
<sub>c</sub>|<sub>Turbulence intensity factor</sub>|<sub>double</sub>
<sub>C_d</sub>|<sub>Deflection amplification factor</sub>|<sub>double</sub>
<sub>C_e</sub>|<sub>Exposure factor as determined</sub>|<sub>double</sub>
<sub>C_N</sub>|<sub>Net pressure coefficient to be used in determination of wind loads for open buildings</sub>|<sub>double</sub>
<sub>C_p</sub>|<sub>External pressure coefficient to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>C_p_l</sub>|<sub>Leeward external pressure coefficient to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>C_p_w</sub>|<sub>Windward external pressure coefficient to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>C_s</sub>|<sub>Seismic response coefficient which multiplied by the building seismic weight, gives the building seismic base shear (lateral pseudo-acceleration, expressed in units of gravity)</sub>|<sub>double</sub>
<sub>C_S</sub>|<sub>Slope factor as determined</sub>|<sub>double</sub>
<sub>C_t</sub>|<sub>Thermal factor as determined</sub>|<sub>double</sub>
<sub>C_u</sub>|<sub>Coefficient for upper limit on  calculated period</sub>|<sub>double</sub>
<sub>C_vx</sub>|<sub>Vertical distribution factor</sub>|<sub>double</sub>
<sub>D</sub>|<sub>Diameter of a circular structure or member</sub>|<sub>double</sub>
<sub>D_c</sub>|<sub>Diameter of the cylinder circumscribing an object</sub>|<sub>double</sub>
<sub>epsilon</sub>|<sub>Ratio of solid area to gross area for solid freestanding wall, solid sign, open sign, face of a trussed tower, or lattice structure</sub>|<sub>double</sub>
<sub>epsilon_</sub>|<sub>Integral length scale power law exponent</sub>|<sub>double</sub>
<sub>eta</sub>|<sub>Value used in gust-factor calculation</sub>|<sub>double</sub>
<sub>F</sub>|<sub>Design wind force for other structures</sub>|<sub>double</sub>
<sub>F_a</sub>|<sub>Short-period site coefficient (at 0.2 s-period)</sub>|<sub>double</sub>
<sub>F_p</sub>|<sub>The seismic force acting on a component of a structure</sub>|<sub>double</sub>
<sub>F_v</sub>|<sub>Long-period site coefficient (at 1.0 s-period)</sub>|<sub>double</sub>
<sub>F_x</sub>|<sub>Portion of the seismic base shear, v, induced at level i, n, or x, respectively</sub>|<sub>double</sub>
<sub>f_z</sub>|<sub>Factor to account for the increase in ice thickness with height</sub>|<sub>double</sub>
<sub>G</sub>|<sub>Gust-effect factor</sub>|<sub>double</sub>
<sub>G_f</sub>|<sub>Gust-effect factor for mwfrs of flexible buildings and other structures</sub>|<sub>double</sub>
<sub>g_Q</sub>|<sub>Peak factor for background response</sub>|<sub>double</sub>
<sub>g_R</sub>|<sub>Peak factor for resonant response</sub>|<sub>double</sub>
<sub>g_v</sub>|<sub>Peak factor for wind response</sub>|<sub>double</sub>
<sub>gamma_i</sub>|<sub>Ice density</sub>|<sub>double</sub>
<sub>GC_p</sub>|<sub>Product of external pressure coefficient and gust-effect factor to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>GC_p_Neg</sub>|<sub>Product of negative external pressure coefficient and gust-effect factor to be used in determination of wind loads</sub>|<sub>double</sub>
<sub>GC_p_Pos</sub>|<sub>Product of positive external pressure coefficient and gust-effect factor to be used in determination of wind loads</sub>|<sub>double</sub>
<sub>GC_pf</sub>|<sub>Product of the equivalent external pressure coefficient and gust-effect factor to be used in determination of wind loads for mwfrs of low-rise buildings</sub>|<sub>double</sub>
<sub>GC_pi</sub>|<sub>Product of internal pressure coefficient and gust-effect factor to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>GC_pn</sub>|<sub>Combined net pressure coefficient for a parapet</sub>|<sub>double</sub>
<sub>GC_r</sub>|<sub>Product of external pressure coefficient and gust-effect factor to be used in determination of wind loads for rooftop structures</sub>|<sub>double</sub>
<sub>H</sub>|<sub>Height of hill or escarpment</sub>|<sub>double</sub>
<sub>h</sub>|<sub>Mean roof height of a building or height of other structure</sub>|<sub>double</sub>
<sub>h_b</sub>|<sub>Height of balanced snow load</sub>|<sub>double</sub>
<sub>h_d</sub>|<sub>Height of snow drift</sub>|<sub>double</sub>
<sub>h_e</sub>|<sub>Roof eave height at a particular wall, or the average height if the eave varies along the wall</sub>|<sub>double</sub>
<sub>h_n</sub>|<sub>Structural height defined as  the vertical distance  from the base to the highest level of the seismic force-resisting system of the structure.  </sub>|<sub>double</sub>
<sub>h_o</sub>|<sub>Height of obstruction above the surface of the roof</sub>|<sub>double</sub>
<sub>h_p</sub>|<sub>Height to top of parapet</sub>|<sub>double</sub>
<sub>I_e</sub>|<sub>Seismic importance factor </sub>|<sub>double</sub>
<sub>I_i</sub>|<sub>Importance factor for ice thickness</sub>|<sub>double</sub>
<sub>I_p</sub>|<sub>Component importance factor as prescribed</sub>|<sub>double</sub>
<sub>I_s</sub>|<sub>Snow importance factor</sub>|<sub>double</sub>
<sub>I_z</sub>|<sub>Intensity of turbulence</sub>|<sub>double</sub>
<sub>K_1</sub>|<sub>Multiplier to obtain K_zt</sub>|<sub>double</sub>
<sub>K_2</sub>|<sub>Multiplier to obtain K_zt</sub>|<sub>double</sub>
<sub>K_3</sub>|<sub>Multiplier to obtain K_zt</sub>|<sub>double</sub>
<sub>K_d</sub>|<sub>Wind directionality factor</sub>|<sub>double</sub>
<sub>K_h</sub>|<sub>Velocity pressure exposure coefficient evaluated at height z=h</sub>|<sub>double</sub>
<sub>K_p</sub>|<sub>The stiffness of the component or attachment</sub>|<sub>double</sub>
<sub>K_z</sub>|<sub>Velocity pressure exposure coefficient evaluated at height z=h</sub>|<sub>double</sub>
<sub>K_zt</sub>|<sub>Topographic factor</sub>|<sub>double</sub>
<sub>L</sub>|<sub>Horizontal dimension of a building measured parallel to the wind direction</sub>|<sub>double</sub>
<sub>l</sub>|<sub>Integral length scale factor</sub>|<sub>double</sub>
<sub>L_h</sub>|<sub>Distance upwind of crest of hill or escarpment to where the difference in ground elevation is half the height of the hill or escarpment</sub>|<sub>double</sub>
<sub>L_r</sub>|<sub>Horizontal dimension of return corner for a solid freestanding wall or solid sign</sub>|<sub>double</sub>
<sub>l_u</sub>|<sub>Length of the roof upwind of the drift</sub>|<sub>double</sub>
<sub>L_z</sub>|<sub>Integral length scale of turbulence</sub>|<sub>double</sub>
<sub>Latitude</sub>|<sub>Location latitude</sub>|<sub>double</sub>
<sub>Longitude</sub>|<sub>Location longitude</sub>|<sub>double</sub>
<sub>N</sub>|<sub>Number of stories above the base </sub>|<sub>double</sub>
<sub>n_1</sub>|<sub>Fundamental natural frequency</sub>|<sub>double</sub>
<sub>N_1</sub>|<sub>Reduced frequency</sub>|<sub>double</sub>
<sub>N_a</sub>|<sub>Approximate lower bound natural frequency</sub>|<sub>double</sub>
<sub>Omega_0</sub>|<sub>Overstrength factor</sub>|<sub>double</sub>
<sub>p</sub>|<sub>Design pressure to be used in determination of wind loads for buildings</sub>|<sub>double</sub>
<sub>p_d</sub>|<sub>Maximum intensity of drift surcharge load</sub>|<sub>double</sub>
<sub>p_f</sub>|<sub>Snow load on flat roofs</sub>|<sub>double</sub>
<sub>p_g</sub>|<sub>Ground snow load</sub>|<sub>double</sub>
<sub>P_L</sub>|<sub>Wind pressure acting on leeward face</sub>|<sub>double</sub>
<sub>p_m</sub>|<sub>Minimum snow load for low-slope roofs</sub>|<sub>double</sub>
<sub>P_net</sub>|<sub>Net design wind pressure</sub>|<sub>double</sub>
<sub>P_p</sub>|<sub>Combined net pressure on a parapet</sub>|<sub>double</sub>
<sub>p_s</sub>|<sub>Sloped roof (balanced) snow load</sub>|<sub>double</sub>
<sub>P_W</sub>|<sub>Wind pressure acting on windward face</sub>|<sub>double</sub>
<sub>p_wind</sub>|<sub>Net design wind pressure</sub>|<sub>double</sub>
<sub>Q</sub>|<sub>Background response factor</sub>|<sub>double</sub>
<sub>q</sub>|<sub>Velocity pressure</sub>|<sub>double</sub>
<sub>q_D</sub>|<sub>Uniformly distributed component dead load</sub>|<sub>double</sub>
<sub>q_h</sub>|<sub>Velocity pressure evaluated at height z=h</sub>|<sub>double</sub>
<sub>q_i</sub>|<sub>Velocity pressure for internal pressure determination</sub>|<sub>double</sub>
<sub>q_L</sub>|<sub>Uniformly distributed live load</sub>|<sub>double</sub>
<sub>q_p</sub>|<sub>Velocity pressure at top of parapet</sub>|<sub>double</sub>
<sub>q_z</sub>|<sub>Velocity pressure evaluated at height z above ground</sub>|<sub>double</sub>
<sub>r</sub>|<sub>Radius of the maximum cross-section</sub>|<sub>double</sub>
<sub>R</sub>|<sub>Resonant response factor</sub>|<sub>double</sub>
<sub>R</sub>|<sub>Response modification coefficient</sub>|<sub>double</sub>
<sub>r</sub>|<sub>Rise-to-span ratio for arched roofs</sub>|<sub>double</sub>
<sub>R_i</sub>|<sub>Reduction factor</sub>|<sub>double</sub>
<sub>R_p</sub>|<sub>Component response modification factor</sub>|<sub>double</sub>
<sub>s</sub>|<sub>Horizontal separation distance between the edges of two adjacent buildings</sub>|<sub>double</sub>
<sub>S</sub>|<sub>Roof slope run for a rise of one</sub>|<sub>double</sub>
<sub>S_1</sub>|<sub>Mapped mcer, 5 percent damped, spectral response acceleration parameter at a period of 1 s</sub>|<sub>double</sub>
<sub>S_D1</sub>|<sub>Design, 5 percent damped, spectral response acceleration parameter at a period of 1 s</sub>|<sub>double</sub>
<sub>S_DS</sub>|<sub>Design, 5 percent damped, spectral response acceleration parameter at short periods</sub>|<sub>double</sub>
<sub>S_M1</sub>|<sub>Mcer, 5 percent damped, spectral response acceleration parameter at a period of 1 s adjusted for site class effects</sub>|<sub>double</sub>
<sub>S_MS</sub>|<sub>Mcer, 5 percent damped, spectral response acceleration parameter at short periods adjusted for site class effects</sub>|<sub>double</sub>
<sub>S_S</sub>|<sub>Mapped mcer, 5 percent damped, spectral response acceleration parameter at short periods</sub>|<sub>double</sub>
<sub>s_wind</sub>|<sub>Vertical dimension of the solid freestanding wall or solid sign</sub>|<sub>double</sub>
<sub>T</sub>|<sub>Fundamental period of the building</sub>|<sub>double</sub>
<sub>t</sub>|<sub>Nominal ice thickness due to freezing rain at a height of 33 ft</sub>|<sub>double</sub>
<sub>T_a</sub>|<sub>Approximate fundamental period of the building</sub>|<sub>double</sub>
<sub>T_calc</sub>|<sub>Calculated fundamental period of the building</sub>|<sub>double</sub>
<sub>t_d</sub>|<sub>Design ice thickness</sub>|<sub>double</sub>
<sub>T_L</sub>|<sub>Long-period transition period</sub>|<sub>double</sub>
<sub>T_p</sub>|<sub>Fundamental period of the component and its attachment</sub>|<sub>double</sub>
<sub>theta</sub>|<sub>Angle of plane of roof from horizontal</sub>|<sub>double</sub>
<sub>V</sub>|<sub>Basic wind speed</sub>|<sub>double</sub>
<sub>v</sub>|<sub>Height-to-width ratio for solid sign</sub>|<sub>double</sub>
<sub>V_b</sub>|<sub>Seismic base shear</sub>|<sub>double</sub>
<sub>V_i</sub>|<sub>Unpartitioned internal volume</sub>|<sub>double</sub>
<sub>V_x</sub>|<sub>Seismic design shear in story x</sub>|<sub>double</sub>
<sub>V_z_</sub>|<sub>Mean hourly wind speed at height z</sub>|<sub>double</sub>
<sub>W</sub>|<sub>Width of building</sub>|<sub>double</sub>
<sub>W_e</sub>|<sub>Effective seismic weight of the building</sub>|<sub>double</sub>
<sub>w_i</sub>|<sub>Ice weight (linear load for line element and uniformly distributed load for plate element)</sub>|<sub>double</sub>
<sub>x</sub>|<sub>Distance upwind or downwind of crest</sub>|<sub>double</sub>
<sub>z</sub>|<sub>Height above ground level</sub>|<sub>double</sub>
<sub>z_</sub>|<sub>Equivalent height of structure</sub>|<sub>double</sub>
<sub>z_g</sub>|<sub>Nominal height of the atmospheric boundary layer used in this standard</sub>|<sub>double</sub>
<sub>z_min</sub>|<sub>Exposure constant</sub>|<sub>double</sub>
<sub>z_s</sub>|<sub>Site elevation (for ground snow calculation)</sub>|<sub>double</sub>
