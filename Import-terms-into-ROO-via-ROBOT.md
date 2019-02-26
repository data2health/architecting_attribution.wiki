1. Download the source ontology that you want to import (OWL file). Most of the ontologies can be downloaded from BioPortal. All of the extraction source ontologies have been saved to our [google drive](https://drive.google.com/drive/folders/1VBu4d60NcD1QvhPcbVHnj0I8N--9pDmI) folder.
2. Create a text file with a list of the purls (use underscores, not colon), save file as ontology_terms.txt in the `research-outputs-ontology/src/ontology/imports folder`.
3. Navigate to imports file in the terminal:
`cd git/research-outputs-ontology/src/ontology/imports`
4. Robot commands (update for each respective file)

`robot extract --method STAR --term-file ero_terms.txt --input ero.owl --copy-ontology-annotations true --output ero_import.owl`
