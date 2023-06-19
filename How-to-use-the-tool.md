# Steps for the execution of the experiment.
The following guide shows the process carried out for the experimentation of our "Hook-based locators."

## A - Initial Configuration phase

### I - Fork the repository
1. Fork the repository -> https://github.com/gianlucat97/Tesi-StrumentoGenerale
2. Perform a local clone of the repository
3. Copy the folder containing the web application to be tested into the path "$repo_forked_local$/insert-here-your-web-app."
3. To make the GitHub Action executable, modify the path as follows:
    - In the file "$repo_forked_local$/Tesi-injector/plugin/src/main/java/com/mypackage/Application.java", change each path that refers to "Tesi-StrumentoGenerale" with the name of the new repository.
    - For example, if the folder containing the web application to be tested is named "A1-ContactList," then the path "/home/runner/work/Tesi-StrumentoGenerale/Tesi-StrumentoGenerale/test-hooks/test-guard" becomes "/home/runner/work/A1-ContactList/test-hooks/test-guard."
 4. The same modifications must be made in the "main.yml" workflow, where every reference to "Tesi-StrumentoGenerale" must be changed to the new name of the repository:
    - For example, "cd /home/runner/work/Tesi-StrumentoGenerale/Tesi-StrumentoGenerale" becomes "cd /home/runner/work/A1-ContactList."

### II - GitHub Action Configuration:
1. Go to the settings of the forked repository and select "Environments," then click on "New Environment."
2. Insert the following 6 environment variables, customizing the example values shown here based on your use case:
    - EMAIL_ACCOUNT_GITHUB: t*********@gmail.com
    - NOME_ACCOUNT_GITHUB: g*********
    - PASSWORD_ACCOUNT_GITHUB: *********
    - FE_EXTENSION_TYPE: .html
    - GRAMMAR_TYPE: angularjs
    - DIR_FILE_FE: /home/runner/work/your-repo-name/insert-here-your-web-app/root-frontend-web-app
      Note: The allowed GRAMMAR_TYPE values are: ['angularjs', 'html', 'php', 'smarty', 'twig', 'freemarker'].  The vriables _DIR_FILE_FE_ referes to the directory of Front-End folder of the web application under test.
 3. Go to the "Actions" tab and activate the "Workflows" by clicking the "I understand my workflows, go ahead and enable them" button.

### III - Customization of the startBackEnd.sh and startFrontEnd.sh files
1. These two files are called by the GitHub Action to start the application to be tested. Their configuration depends on the specific web application you want to test.

### IV - Hook Injection:
1. Go to the GitHub Action tab
2. Select the GitHub Action _mainOnPush_ tab and click on the button "Run Workflow".
3. This action will trigger the execution of the GitHub Action _mainOnPush_.2. Wait for the GitHub Action _mainOnPush_  to finish executing, which is responsible for hook injection within the FE files.
4. Checkout the repo to have the FE files with injected locators on your own machine.

At the end of this configuration phase, we will have the web application with the "Hook-based Locators" injected in both the GitHub repository and local one.

## B - Registration&Exectuion of the Test Case phase:

### I - Registration of Test Cases:

1. Run the web application locally.
2. Open _Katalon Recorder_ and add the _attributeHooksLocators.js_ file, which can be found in the current repository, to the "Extension script" section. (This operation should only be done the first time Katalon is started.)
3. Record test cases with _Katalon Recorder_ and export them in _JUnit + WebDriver mode_. 
4. Obtain a zip file, extract its contents, and push only the extracted test files (with .java extension) into the ./project-test-headless/src/test/java/com/example/TesiIntegrazioneProgettoEsterno/ directory.
5. The push will trigger the execution of the GitHub Action _mainOnPush_ file, which will correct the format of the pushed test files (to make them executable within a container). Wait for its execution to finish.

### II - Execution of Test Cases:

Create a new release, triggering the execution of the GitHub Action _main_

1. Click on the GitHub tags tab and then click on the "Releases" tab
2. Click on the "Draft a new release" button, a new page will open
3. Click on "Choose a tag" and write the new tag name and click on "Create new tag" button
4. Click on the "Publis release" button, this will trigger the exection of the GitHub Action _main_, which is responsible for the exection of the test cases.
    -  All test cases present in the "/project-test-headless/src/test/java/com/example/TesiIntegrazioneProgettoEsterno/" folder, which correspond to the test cases registered in the "Registration of Test Cases" section of this guide, will be executed.
5. At the end of the execution of the GitHub Action _main_," all auto-generated reports related to the executed regression tests will be found within the ./TestSuite/nomeTagCreato directory of the created tag.
    _Note: Do not insert special characters in the tag name, such as the period ".". Use tags like "v1_0-Hooks" instead of tags like "v1.0-Hooks."_

## C - Steps to perform for the experimentation cycle:

### I - Injection of new modifications/defects in the web application to be tested:
1. Checkout the repository locally to always be in sync with the remote repository.
2. Modify the application by making changes to the front-end.
3. Commit and push the changes.
4. The push will trigger the execution of the GitHub Action _mainOnPush_  which will re-inject hooks if necessary (this only occurs if the modifications include adding new elements to the front-end) and modify any new test files to make them compatible with the headless execution mode.
5. After the execution of the GitHub Action finishes, pull the repository locally.

### II - Execution of test cases and evaluation of results:
1. Release a new version of the application as shown in Section _II - Execution of Test Cases_ steps 1-4.
2. Wait for the execution of GitHub Action _main_ file (which executes and auto-generates the regression test reports):
  - All test cases present in the "/project-test-headless/src/test/java/com/example/TesiIntegrazioneProgettoEsterno/" folder, which correspond to the test cases registered in the "Registration of Test Cases" section of this guide, will be executed.
3. All auto-generated reports related to the executed regression tests will be found in the ./TestSuite/nomeTagCreato directory. Analyze the report in ".xls" format and proceed to fix and/or delete any broken tests.

To repeat a new cycle of experimentation repeat the steps I and II includend in the section "C - Steps to perform for the experimentation cycle".
