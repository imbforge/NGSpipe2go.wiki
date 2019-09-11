## multiple tooling systems
### Aim
Support multiple tooling systems (Lmod, Conda, Singularity containers).
The tooling system will take care of adding the tool to the PATH.

### Files affected:
* **NGSpipe2go/config/tools.groovy (new) -->** contains 1) the definition of all run strings to add the tool to the path, 2) a list with the default running environments and versions for each tool, and 3) a function to retrieve the run string to add the tool to the path.
* **NGSpipe2go/pipelines/<pipeline>/tools.groovy -->** contains the custom run environments and versions for tools, which overwrite the defaults defined in the file above.
* **NGSpipe2go/modules/<group>/<module>.groovy -->** calls the function to get the run string to add the tool to the path.

### How do they look like:

## no hardcoded tool locations

## new module to collect tool versions

## conditional stages

## module preambles

## module parms in a Map

## module parms don’t include program option

## modules load their own .vars files (and others)

## pipeline-specific essential vars
