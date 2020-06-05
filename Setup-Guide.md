## Setup guide for the SLR-Toolkit

1. Download [Eclipse Modeling Tools 2019-12 (4.14)](https://www.eclipse.org/downloads/packages/release/2019-12/r/eclipse-modeling-tools) for your platform

1. Clone the project: `git clone https://github.com/sebastiangoetz/slr-toolkit` 

1. Run Eclipse with the root of [2.] as workspace

1. Install [`Maven Tycho Utilities`](https://marketplace.eclipse.org/content/maven-tycho-utilities) via _Help→Eclipse Market Place_ 

1. Install `BIRT Framework`, `Xtext Complete SDK` and `m2e - Maven Integration` via _Help→Install New Software..._

> Some of these dependencies may not be available in the repositories anymore. The build should still finish without any errors.

6. Import (_File → Import → General → Existing Projects → Select cloned directory → Select all projects → Finish_) plugins from the project

1. Go into a _pom.xml_ with an error and checkout the error message. → _discover new m2e connectors_ → proceed to install `Tycho Project Configurators` 

1. Set target: In Model Explorer open file `de.tudresden.slr.target/de.tudresden.slr.target.target` in Eclipse → _Set as active target platform_ in the upper right

1. Execute Xtext Build: Right-Click `de.tudresden.slr.model.taxonomy/src/de/tudresden/slr/model/taxonomy/GenerateTaxonomy.mwe2` → _Run As..._ → MWE2 Workflow→Console will open up → Confirm with `y` 

1. Open `de.tudresden.slr.product/slr.product` → _Launch_ (Upper right) → **If it shows an error:** Cancel → Goto: _Run_ → _Run Configurations_ → Third Tab _Plug-ins_ → Click _Add Required Plug-ins_

1. Optional: In _Run Configurations_, tick the _Clear_ checkbox for workspace

1. Maven build: `Alt+F5` → Select all → _Ok_

1. Run Project

