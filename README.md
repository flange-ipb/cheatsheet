# cheatsheet
My collection of helpful scripts and code snippets

## Command line

### Clipboard interaction

#### Get clipboard content and pipe it somewhere

`xclip -o -selection c | jq`

#### Paste something into the clipboard

`cat foo.txt | xclip -selection c`

## GitHub

### Processing SBOMs

The dependency graph of a project can be downloaded as SBOM in the "Insights" tab's "Dependency graph" section.

#### Show all distinct licenses

`cat SBOM.json | jq "[.packages[].licenseConcluded] | unique"`
