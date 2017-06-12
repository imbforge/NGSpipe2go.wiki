# Summary: NGSpipe2go Style Rules
* **General comments:** the platform should follow the [UNIX philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) and the [KISS principle](https://en.wikipedia.org/wiki/KISS_principle), thus try to keep modules and pipelines as simple and atomic as possible. Do one thing and do it well.
* **Modules:**
  * Filenames: all lowercase, ending with `.groovy`
  * Always 2 files: module logic ending with `.module.groovy`, module config ending with `.vars.groovy`
  * The module logic should be made out of 4 parts:
    1. metadata: description, author, constraints
    2. groovy code to pick config variables
    3. bpipe specific promises and expectations (input-->output)
    4. bash script doing the actual tool call
  * General coding style:
    * Line Length: maximum 80 characters
    * Indentation: two spaces, no tabs
    * Curly Braces: first on same line, last on own line
    * else: Surround else with braces
    * Semicolons: don't use them
    * Stages start with capital letters (e.g. `Bowtie_se = {` vs. `bowtie_se = {`).
* **Module config**:
  * variables must start with the module prefix (e.g, for MACS2 --> `MACS2_TARGETS="targets.txt"`). This is to avoid collisions (no warning or error issued, it gets simply overwritten (only the last inclusion persists))
  * Do not reuse tool parametres between modules (e.g., if MACS2 calls samtools --> `MACS2_SAMTOOLS_THREADS=4`)
  * Always add a description of what the parameter is supposed to do and, if possible, add a default (e.g. `MACS2_TARGETS="targets.txt" // targets file describing the samples`)
  * Always include the tool parameter together with the value in the varaible (e.g. `MACS2_BWIDTH="--bw " + Integer.toString(ESSENTIAL_FRAGLEN)`)
  * When possible include a variable with free arguments to sent to the tool (e.g. `MACS2_EXTRA="" // other parms sent to macs2`)
* **Pipeline** definition files:
  * name pipeline definition files as `some_pipe.pipeline.groovy`. This makes it clear that it is a pipeline file, and the extension groovy tells the code editor how to highlight the code.
  * a `bpipe.config` file, specific for SLURM.
  * start with the definition of where the modules are located (e.g. `MODULE_FOLDER="/project/NGSpipe2go/modules/"`)
  * load the essential variable for the pipeline, tool versions and tool locations:
  <pre>
  load MODULE_FOLDER + "RNAseq/essential.vars.groovy"
  load MODULE_FOLDER + "RNAseq/tool.locations.groovy"
  load MODULE_FOLDER + "RNAseq/tool.versions.groovy"
  </pre>
  * load the modules using the bpipe `load` command. Avoid including any `bpipe` or `groovy` code in the pipeline definition (e.g. `load MODULE_FOLDER + "NGS/fastqc.vars.groovy"`)
* **Tools**: should be **only** simple wrappers. Complex tools are outside the scope of the pipeline manager, perhaps in [imbforge](https://github.com/imbforge/toolshed)