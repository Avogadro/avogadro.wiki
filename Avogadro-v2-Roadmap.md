## General needs:
* Easy switch between view/edit modes - Marcus
   * This needs to be transparent to the user
* Hydrogen geometry - Geoff
   * ~~Formal charges, hybridization~~
   * Unit tests
* Force field implementation (Lennard-Jones, UFF) - Geoff
   * Adapt obmm Open Babel tool
   * Constraints
   * Updated geometries (i.e., drag an atom - force reoptimize w/ AutoOpt mode)
* Edit features
   * ~~Undo / redo~~
      * Need menu items
   * ~~Cut / copy / paste~~
* Residue / fragment support
* Settings dialog (Marcus for initial implementation at least)
   * Download input generators
   * Download python IO layer
   * Search paths for fragments, etc.
   * Translations
* Import / open files
   * Auto un-gzip (Marcus)
* Crash Reporter / Breakpad
   * App integration
   * Server integration

## Tool needs:
* Selection - Marcus
* Tool Priorities (i.e., tool order) - Marcus
* Draw tool enhancements - Geoff
   * Keyboard shortcuts
   * Formal charge, hybridization
   * Bond length change, too long => no bond
* Eye candy interaction rendering

##Extension needs:
* View along axes
   * Re-center view
* Improved force field
   * Auto-optimize
   * Freeze / constraints
* Selection (by element, residue, etc.)
* Properties Tables
   * Need bond, angle, torsion, non-bonded iterators (implemented with FF)
* Spectra
* Vibrations
* Orbital table
* Build features
   * Insert SMILES
   * Insert fragment
   * Insert peptide (via FASTA format)
   * Insert DNA/RNA
   * Invert chirality
* Open from MongoChem
   * Fragments
   * Crystal structures
* Crystallography (Albert)
   * spglib
   * Perceive / Set spacegroup
   * Fill unit cell

##Rendering needs:
* Labels
* Settings Dialogs - couple of examples already there
* Color plugins
   * Configure element colors
   * Valence check
   * Hybridization
   * Partial charge
* Merge VdW rendering (Auto, AO off, AO on) - Tim
* Volume density, contours (VTK integration) - Marcus
* Fast wireframe
* Dipole moment
   * Quadrupole?
* Cartoon
   * Needs residue support
* Hydrogen bonding
   * 0-order bond in avogadrolibs
   * Check that code (e.g., iterators) account for bond orders
* Forces

##Interface Polish
* Settings / Preferences
   * Custom atomic colors
   * Custom radii
* Menu reorganization 
   * Help menu
      * Links to website, manual, bug reporting, etc.
* **Bug:** Multiple selected tools (e.g., draw + navigate highlighted) - Marcus
* Mac polish - Geoff
   * Info.plist (and other icons)
   * Missing dialog icon (Mac) - Geoff
   * ~~Remove Mac menu icons - Geoff~~
   * ~~Mac laptop keys (no 3-button mouse) - Geoff~~
   * Fix high-resolution icons and rendering (Retina)