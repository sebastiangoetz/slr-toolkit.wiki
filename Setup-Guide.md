## Setup guide for the SLR-Toolkit

1. Download [Eclipse Modeling Tools 2019-12 (4.14)](https://www.eclipse.org/downloads/packages/release/2019-12/r/eclipse-modeling-tools) for your platform

1. Clone the project: `git clone https://github.com/sebastiangoetz/slr-toolkit` 

1. Run Eclipse with the root of [2.] as workspace

1. Install [`Maven Tycho Utilities`](https://marketplace.eclipse.org/content/maven-tycho-utilities) via _Help→Eclipse Market Place_ 

1. Install `BIRT Framework`, `Xtext Complete SDK` and `m2e - Maven Integration` via _Help→Install New Software..._

> Some of these dependencies may not be available in the repositories anymore. The build should still finish without any errors.

6. Import (_File→Import→General→Existing Projects→Select cloned directory→Select all projects→Finish_) plugins from the project

1. Go into a POM with an error and checkout the error message.→ "discover new m2e connectors" → proceed to install `Tycho Project Configurators` 

1. Set target: In Model Explorer open file `de.tudresden.slr.target/de.tudresden.slr.target.target` in Eclipse → _Set as active target platform_ in the upper right

1. Execute Xtext Build: Right-Click `(Project) de.tudresden.slr.model.taxonomy/src/de/tudresden/slr/model/taxonomy/GenerateTaxonomy.mwe2` → Run As... -> MWE2 Workflow→Console will open up→Confirm with `y` 

1. Open `(Project) de.tudresden.slr.product/slr.product` → _Launch_ (Upper right) → **If it shows an error:** Cancel → Goto: Run → Run Configurations → Third Tab ''Plug-ins'' → Search for `utils` and tick it

1. Optional: In Run Configurations, tick the "Clear" checkbox for workspace

1. Maven build: `Alt+F5` → Select all → 'Ok'

1. Run Project

