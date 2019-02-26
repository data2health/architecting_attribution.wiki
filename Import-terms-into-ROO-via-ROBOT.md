1. Download the source ontology that you want to import (OWL file). Most of the ontologies can be downloaded from BioPortal. _We intend to save all of these files in google drive - to do._
2. Create a text file with a list of the purls (use underscores, not colon), save file as ontology_terms.txt in the `research-outputs-ontology/src/ontology/imports folder`.
3. Navigate to imports file in the terminal:
`cd git/research-outputs-ontology/src/ontology/imports`
4. Robot commands (update for each respective file)

`robot extract --method STAR --term-file ero_terms.txt --input ero.owl --copy-ontology-annotations true --output ero_import.owl`
