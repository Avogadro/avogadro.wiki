# Top Needs for Avogadro 2.0 Beta Release (Prioritized)

## General needs:
* Easy switch between modes - Marcus
* Hydrogen geometry - Geoff
   * ~~Formal charges, hybridization~~
   * Unit tests
* Force field implementation (Lennard-Jones, UFF) - Geoff
   * Adapted obmm Open Babel tool
   * Constraints
   * Updated geometries (i.e., drag an atom - force reoptimize w/ AutoOpt tool)
* Edit features
   * ~~Undo / redo~~
   * Cut / copy / paste
* Residue / fragment support
* Auto un-gzip (Marcus)
* Settings dialog (Marcus for initial implementation at least)
   * Download input generators
   * Download python IO layer
   * Search paths for fragments, etc.
   * Translations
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
* Improved force field
   * Auto-optimize
   * Freeze / constraints
* Selection
* Properties Tables
   * Need bond, angle, torsion, non-bonded iterators (implemented with FF)
* Spectra
* Vibrations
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
* Merge VdW rendering (Auto, AO off, AO on)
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
   * Help menu - has one on other platforms - guess you want more items than About?
      * Links to website, etc.
* **Bug:** Multiple selected tools (e.g., draw + navigate highlighted) - Marcus
* Mac polish - Geoff
   * Missing dialog icon (Mac) - Geoff
   * ~~Remove Mac menu icons - Geoff~~
   * ~~Mac laptop keys (no 3-button mouse) - Geoff~~
