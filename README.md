# cheatsheet
My collection of helpful scripts and code snippets

## GitHub

### Processing SBOMs

The dependency graph of a project can be downloaded as SBOM in the "Insights" tab's "Dependency graph" section.

#### Show all distinct licenses

`cat SBOM.json | jq "[.packages[].licenseConcluded] | unique"`
