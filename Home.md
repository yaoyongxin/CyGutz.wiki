# Introduction
Here we list the important input parameters for the package. You might also check the SampleInput.
VASP new parameters

    WBMODE: Flag for the band wavefunction basis.
        1: Generate the wave basis in file "WAVECAR".
        2: Use band wavefunction basis for the calculations (LDA, HF or CMR). 

    LCMR: Flag to perform CMR calculations.
        -1: Replace the top Norb bands by the local orbitals.
        0: Normal VASP calculation.
        1: CMR calculation.
        2: CMR-LDA calculation (One must set HF calc in INCAR).
        11: One-step CMR to generate input data for CyGutz.
        12: One-step CMR-LDA to generate input data for CyGutz. 

CyGutz Parameters
Calculation setup

    LSCF: Flag for controlling the setup and running of the solver.
        1: Always regenerate variational setup files (GLXXX.VSP) and run self-consistently.
        2: Band structure calculation.
        4: Generate variational setup files (GLXXX.VSP) and stop.
        6: (DEFAULT) Generate variational setup files (GLXXX.VSP) if not existing and run self-consistently.
        -11: Check R values with input \phi.
        105: (DEBUG) Calculations with fixed \phi.
        106: Output files for Principle of Maximal Entanglement Entropy fitting.
        107: Generate reduced variational setup files. 

    LDC: Flag for handling the double counting (DC) term.
        -1: CMR DC term. The DC potential (VDC) keeps updated during the Slater-Phi cycle of the Gutzwiller solver.
        1: Standard "atomic limit" DC (LDA+U). VDC keeps updated during the Slater-Phi cycle of the Gutzwiller solver.
        2: Standard "atomic limit" DC (LDA+U). The VDC is fixed by the preset number of local correlated electrons Nf-fix. VDC will NOT be updated during the electron density cycle. Nf-fix should be provided with the Valence range of the local Hilbert space in GL.INP; in addition, file GL_NELF1.INP will be read if available and the previous value read in GL.INP will be overwritten. Check SampleInput.
        12: (DEFAULT) Standard "atomic limit" double counting (LDA+U). The VDC is fixed by the preset number of local correlated electrons Nf-fix. VDC will be updated according to the calculated Nf during the electron density cycle. Nf-fix should be provided with the Valence range of the local Hilbert space in GL.INP; in addition, file GL_NELF1.INP will be read if available and the previous value read in GL.INP will be overwritten. Check SampleInput. 

    LHUB: Flag for obtaining the local onsite electron-electron interaction Ua,b;c,d.
        0: Read in from the file "V2AO.INP".
        1: (DEFAULT) Slater-Condo type with parameter U and J.
        2: Kanamori type with parameters U and J (U'=U-2J).
        3: Slater-Condo type with parameter F0, F1, F2. 

    LGPRJ: Flag for setting up the Phi.
        1: (DEFAULT) Using N and J2. Valid for systems considering only spin-orbit coupling (SOC) (No crystal field (CF), no spin-symmetry breaking).
        3: Using N and S2. Valid for systems without considering SOC or CF or spin-symmetry breaking.
        4: Using N and Sz. Valid for systems without considering SOC. It allows to study CF and magnetic solutions.
        11: Using only N. It allows to study SOC, CF and magnetic solutions.
        12: (DEBUG) Same as 11, but the variational setup generation follow exactly as the case with continuous symmetry.
        14: Simpler version of LGPRJ=4. Implemented following LGPRJ=11. 

    LDIAPJ: Flag for choosing diagonal Phi, used in combination with LGPRJ.
        0: (DEFAULT) General Phi.
        1: Diagonal Phi. 

    LMODEL: Flag for choosing different models
        0: Impurity model
        1: (DEFAULT) Lattice model 

    LSOLVER: Flag for choosing the method of the Slater-Phi cycle.
        1: (DEFAULT) Newton solver (hybrd1) with {R} and {Lambda} as the variables.
        2: Two-stage Newton solver (hybrd1) with {R} solved after {Lambda} (EXPERIMENTAL).
        3: Simple mixing with {R} and {n} as variables (EXPERIMENTAL).
        30: Newton solver (hybrd1) with {R} and {n} as the variables (EXPERIMENTAL).
        101: Simple mix with {R} and {Lambda} as the variables (EXPERIMENTAL).
        102: Newton solver (hybrd1) with {R} and {Lambda} as the variables (using nc_var to evaluate R) (EXPERIMENTAL).
        103: Newton solver (hybrd1) with {R} and {Lambda} as the variables (error vector from {R} and {Lambda}) (EXPERIMENTAL). 

    ISPIN: Flag for spin-polarization calculations.
        1: Spin-restricted (paramagnetic) calculations.
        2: Spin-unrestricted calculations. 

    LA1SHIFT: Uniform shift of the initial guess of \Lambda. Default=0. 

    NMAX_MIX: Maximal mixing steps of the simple mixing method (LSOLVER=3). 

    RMIX_A: Mixing ratio of the simple mixing method (LSOLVER=3). 

    SYM_MODE: Flag for controlling the symmetrization of the local quantities.
        1: (DEFAULT) No local symmetrization (except by k-points).
        10: Local symmetrization according to VASP convention. The file PAWSYM.INP should be provided by "cp PAWSYM.OUT PAYSYM.INP". 

    LGREEN: Flag for choosing Green function method.
        0: Use direct diagonalization instead of Green function.
        1: Use quasi-particle Green function.
        2: Use Coherent part of the Green function. 

    GFWTYP: Flag for choosing the type of frequency mesh.
        0: (DEFAULT) Complex frequency mesh.
        1: REAL frequency mesh. 

    GFNW, GFWMIN, GFWMAX: Number (min. and max. values) of real frequency mesh points. 

    LMODEL: Flag for lattice model or impurity model.
        0: (DEFAULT) Lattice model
        100: 1-d single band impurity model. 

    LEL0: Flag for handling the one-body part of the local many-body Hamiltonian.
        0: (DEFAULT) Calculate from the input bands.
        1: READ FROM file "WHEL0.INP". 

    LENSEMBLE: Type of ensemble for the calculation.
        0: (DEFAULT) Canonical ensemble.
        1: Grand canonical ensemble. 

    VBIAS: Applied bias voltage. (DEFAULT=0.) 

    LBNDU: Flag of the interface with the DFT/HF Hamiltonian/bands.
        0: (DEFAULT) Pass DFT/HF bands.
        1: Pass DFT/HF Hamiltonian (HK0) and bare Fock term (HK1). 

    BNDISO: Flag of spin-orbit coupling calculation.
        1: No spin-orbit coupling (Sz is a good quantum number).
        2: With spin-orbit coupling. 

Analysis setup

    LPSICOMP: Flag to generate local orbital character of the quasi-particle wave functions in file "GLBANDS.OUT".
        0: (DEFAULT) No such analysis.
        1: Perform this analysis. 

    LEBANDCOMP: Flag for band energy component analysis.
        0: (DEFAULT) No such analysis.
        1: Perform this analysis. 

    LIADBOCC: Flag to calculate the impurity site double occupancy weight.
        0: (DEFAULT) No calculation.
        I (<= Ntot,orbital): Calculate the impurity site double occupancy weight of the Ith orbital.
        I (> Ntot,orbital): Calculate the impurity site double occupancy weight for all the local orbitals. 

    LCURRENT: Flag to evaluate the expectation value of the current operator.
        0: (DEFAULT) No such analysis.
        I (1<I<= Ntot,orbital): Perform this analysis at the Ith site. 

Output control

    LPJC: Flag to output the solution Phi, in terms of {c}.
        0: Only unformatted GLPJC_X.OUT will be written.
        1: Formatted GLPJC01_X.OUT will also be written. 

Lower level

    LMCFLY: (Logical) Flag to trigger the calculation of the local embedded Hamiltonian on-fly or not. DEFAULT=.FALSE. 

    LEIGV: Flag for the diagonalization method of the local embedded Hamiltonian.
        1: Exact diagonalization in LAPACK.
        2: Lanczos (zhdrv1) in ARPACK.
        3: Lanczos (zhdrv2) in ARPACK.
        0: (DEFAULT) Automatic selection of 1 or 2 according to the Hamiltonian matrix size. 

    LRROT: Flag to rotate the final solution to local natural basis representation.
        0: No rotation applied to the final solution.
        1: Rotate the final solution to local natural basis representation. 

    LV2AO: Flag for the type of local orbitals (before rotations).
        0: Real spherical Harmonics (for instance, Kanamori parametrization assumes real Harmonics).
        1: Complex spherical Harmonics. 

    NEV_F: Number of eigen-vectors to be calculated by Lanczos.
    NCV_F: Number of Lanczos basis vectors. 

    LBSCODE: Flag of the Band Structure code to work with.
        0: VASP
        1: Wien2K 

    LUNIT: Flag of unit convention.
        0: eV (VASP convention)
        1: Ryd (WIEN2k convention) 