## multiple tooling systems
### Aim
Support multiple tooling systems (Lmod, Conda, Singularity containers).
The tooling system will take care of adding the tool to the PATH.

### Files affected:
* **NGSpipe2go/config/tools.groovy (new) -->** contains 1) the definition of all run strings to add the tool to the path, 2) a list with the default running environments and versions for each tool, and 3) a function to retrieve the run string to add the tool to the path.
* **NGSpipe2go/pipelines/\<pipeline\>/tools.groovy -->** contains the custom run environments and versions for tools, which overwrite the defaults defined in the file above.
* **NGSpipe2go/modules/\<group\>/\<module\>.groovy -->** calls the function to get the run string to add the tool to the path.

### How do they look like:
**NGSpipe2go/config/tools.groovy (new)**
```R
// locations
def conda_tools       = "/fsimb/common/conda_tools"
def singularity_tools = "/fsimb/common/singularity_tools"

// defaults
tools_defaults = [
    picard: [ runenv: "lmod", version: "2.7" ],
<...>
]

// prepare environment
tools_prepare_env = [
<...>
    picard: [
        "2.7": [
            lmod: "module load picard/2.7.0"
        ],
        "2.18": [
            conda: "source activate ${conda_tools}/picard/2.18.26",
            singularity: "alias picard=\"singularity run --app picard ${singularity_tools}/picard/2.18.17r0/picard.simg\""
        ]
    ]
<...>
```

**NGSpipe2go/pipelines/\<pipeline\>/tools.groovy**
```R
load PIPELINE_ROOT + "/config/tools.groovy" // load defaults
tools_custom = [ 
    picard: [ runenv: "conda", version: "2.18" ]
]

tools = new LinkedHashMap(tools_defaults)   // create new tools map
tools.putAll(tools_custom)                  // merge user and defaults
```

**NGSpipe2go/modules/\<group\>/\<module\>.groovy**
```R
bowtie_se = {
<...>
    def TOOL_ENV = prepare_tool_env("bowtie",
                                    tools["bowtie"]["version"],
                                    tools["bowtie"]["runenv"])

    transform(".fastq.gz") to (".bam") {
        exec """
            ${TOOL_ENV} &&
<...>
        ""","bowtie_se"
    }
}
```

## no hardcoded tool locations
### Aim
Remove any trace of tools being called with absolute paths. Also, tools included in NGSpipe2go will now be called relative to the pipeline root folder (see example).

### Files affected:
* **NGSpipe2go/modules/\<group\>/\<module\>.groovy**

### How do they look like
**NGSpipe2go/modules/\<group\>/\<module\>.groovy**
```R
dupradar = {
<...>
  transform(".bam") to("_dupRadar.png") {
    exec """
<...>
      Rscript ${PIPELINE_ROOT}/tools/dupRadar/dupRadar.R bam=$input $DUPRADAR_FLAGS
<...>
        ""","dupradar"
    }
}
```

## new module to collect tool versions
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## conditional stages
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## module preambles
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## module parms in a Map
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## module parms don’t include program option
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## modules load their own .vars files (and others)
### Aim

### Files affected:
* ** -->**

### How do they look like
** **

## pipeline-specific essential vars
### Aim

### Files affected:
* ** -->**

### How do they look like
** **
