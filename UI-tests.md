## UI-Tests in this projects
- The UI is tested with RCP Testing Tools (RCPTT)
	- RCPTT is a tool for creating and running UI test cases for an Eclipse RCP application
	- The application under test (AUT) is started by RCPTT, then a given test is executed and the results are displayed
	- Tests are written in Eclipse Command Language (ECL) a domain specific language for user interactions and assertions in certain contexts with Eclipse applications
	- You can either write a test in ECL directly or use the recording mode, which records user interactions and assertions and then translates these into ECL

## Setting up RCPTT
- Download RCPTT (https://www.eclipse.org/rcptt/download/)
- Import `de.tudresden.slr.uitests`
- Specify the AUT
	- Either build your product via maven or use a release of the SLR Toolkit
	- In tab *Applications*, right click -> *New*, navigate to the folder where the executable is located -> *Finish
- Tests can now be run via right click on the project or a test case -> *Run as* -> *Test Cases*
	- This starts the AUT and runs the tests. Results are displayed like JUnit test results
	- All files ending with `.test` will be executed when the whole project is run as test cases
	
## Contexts
- Usually, the AUT keeps running after a test and the next test uses this state for its execution
- This can trigger certain problems, e.g. when views are not where they are supposed to be or different states concerning the BibTex explorer or Taxonomy
- A *Context* is a specification of a certain state of the AUT before executing a test
	- Most importantly, a **specified state of the workspace** can be set and **temporary files** or **folders** relative to the AUT's workspace can be specified
	- there are a few contexts in the *Context*-Folder of the uitests poroject
- for more information, see [https://www.eclipse.org/rcptt/documentation/userguide/contexts/default/](https://www.eclipse.org/rcptt/documentation/userguide/contexts/default/)

## Creating and editing tests
- For creating a new UI Test, select a fitting folder in the uitests project or create a new one
- Right click on it -> *New* -> *Test Case*, specify a name and click *Finish*
- Set the needed contexts and click *Record*
- Select the correct AUT and click *OK*, the AUT will start and the specified context will be set
- A *Control Panel* popup opens, the provided controls help to switch between *recording* and *assertion mode*
- Your actions will be recorded and translated into ECL
- Click your way through the application to reach a state you want to make assertions on
- To make assertions, switch into the *asseriton mode* either by clicking the symbol next to the cursor symbol or by keyboard shortcut  (Alt + Shift + 7)
- Make assertions about SWT widgets by hovering over them, selecting these widgets and selecting the assertions in the *Assertion and Verification* window
	- Children of SWT components can be traversed to in this assertion window
	- most of the SWT API for a component can be used in the assertions
- Close the *Control Panel* and save the unsaved test case
- The new test can now be executed

## Maven Integration
- To integrate the tests in the maven build, RCPTT Maven plugin is used
- This plugin automatically downloads a runner for the tests and launches it in the build
- The tests cannot be run without a display server, therefore one has to be simulated in headless environments
- In the Jenkins pipeline, xvfb is used

## Helpful resources
- [https://eclipsesource.com/blogs/tutorials/rcp-testing-tool-rcptt-basic-tutorial/](https://eclipsesource.com/blogs/tutorials/rcp-testing-tool-rcptt-basic-tutorial/)
- [https://www.eclipse.org/rcptt/documentation/userguide/getstarted/](https://www.eclipse.org/rcptt/documentation/userguide/getstarted/)

## Possible Problems
- Easy rename fixes in e.g. wizards can break tests which made assertions about certain text components
	- when possible, try to work around these type of assertion, but they cannot be avoided, e.g. when comparing states of editors or files
- **Duplicate IDs** in the uitests project
	- This error occurs after building the project with maven. The tests are copied into the target folder to be able to be executed by the RCPTT runner, therefore duplicate IDs for the same tests exists. The target folder can not be changed without breaking the runner. Just delete the target-Folder in the UI tests project to get rid of this error
	- but when asked,** DON'T DELETE REFERENCES**! If done, you have to replace the contents of the ui tests plugin with these of the last commit and restart RCPTT.
	- Hit F5 to refresh the project
- Bugs in the toolkit make it hard to test
	- e.g. (re)loading of BibTex entries makes problems sometimes, use workaround in BibTexTests (refresh a number of times, select projects,...)