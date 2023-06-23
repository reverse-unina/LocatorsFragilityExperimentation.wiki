# Steps for the execution of the experiment.
The following guide shows the process carried out for the experimentation of our "Hook-based locators."

## A - Initial Configuration phase

### I - Fork the repository
Fork the repository -> https://github.com/reverse-unina/A1-ContactList or https://github.com/reverse-unina/A2-Spotify

### II - GitHub Action Configuration:
1. Go to the settings of the forked repository and select "Environments," then click on "New Environment."
2. Insert the following 6 environment variables, customizing the example values shown here based on your use case:
    - EMAIL_ACCOUNT_GITHUB: t*********@gmail.com
    - NOME_ACCOUNT_GITHUB: g*********
    - PASSWORD_ACCOUNT_GITHUB: *********
    - FE_EXTENSION_TYPE: .html
    - GRAMMAR_TYPE: angularjs
    - DIR_FILE_FE: /home/runner/work/your-repo-name/insert-here-your-web-app/root-frontend-web-app
      
     Note: The Github email, account name and password are needed to give Github Actions the right to save test results into the forked repository. 
The Front End Extension type refers to the extension of the front end files in which the hooks will be injected.
Grammar Type refers to the front end framework used to implement the Web application under test. The allowed GRAMMAR_TYPE values are: ['angularjs', 'html', 'php', 'smarty', 'twig', 'freemarker']. 
DIR_FILE_FE_ refers to the directory of Front-End folder of the web application under test: hooks will be injected only on files in this folder..

For both application A1-ContactList and A2-Spotify the values of FE_EXTENSION_TYPE and GRAMMAR_TYPE were respectively _.html_ and _angularjs_. 
      
 3. Go to the "Actions" tab and activate the "Workflows" by accepting the "I understand my workflows, go ahead and enable them" warning.

### III - Hook Injection:
1. Go to the GitHub Action tab
2. Select the GitHub Action _mainOnPush_ tab and click on the button "Run Workflow".
3. This action will trigger the execution of the GitHub Action _mainOnPush_.
4. Wait for the GitHub Action _mainOnPush_  to finish executing, which is responsible for hook injection within the FE files.
5. Checkout the repo to have the FE files with injected locators on your own machine.

At the end of this configuration phase, we will have the web application with the "Hook-based Locators" injected in both the GitHub repository and local one.

Note: the hook injection process is idempotent and it can be also triggered by the generation of a new release of the application.


## B - Registration&Execution of the Test Case phase:

### I - Registration of Test Cases:

Test cases must be registered locally on your own machine. To this aim, you can execute the following steps:

1. Checkout the repo locally to have the FE files with injected locators on your own machine.
2. Run the web application locally.
3. Open _Katalon Recorder_ and add the _attributeHooksLocators.js_ file, which can be found in this repository, to the "Extension script" section. (This operation should only be done the first time Katalon is started.)
4. Record test cases with _Katalon Recorder_ and export them in _JUnit + WebDriver mode_. 
5. Obtain a zip file, extract its contents, and push only the extracted test files (with .java extension) into the ./project-test-headless/src/test/java/com/example/TesiIntegrazioneProgettoEsterno/ folder on this repository.
6. The push action will trigger the execution of the GitHub Action _mainOnPush_ file, which will correct the format of the pushed test files (to make them executable within a container). Wait for its execution to finish.

### II - Execution of Test Cases:
The pushed test cases may be executed in the context of cloud-available resources of Github by the GitHub Action called _main_
This action can be manually triggered on the Github Actions tab or automatically triggered by the creation of a new release.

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


### III - "Rollback" of the application:

Since it was not possible to test our tool during the actual development cycle of an application, we adopted an approach to restore the application to its initial state after injecting a modification or defect into its source code, as well as after evaluating the results of the test cases.
To restore the application after each modification, we followed the following steps:
1. We created a copy of the application after the "III - Hook Injection Phase". 
2. This way, we obtained a version of the original application that differed only in having the injected hooks in the Front-End files.
3. After injecting a modification into the web application's source code and evaluating the test case results, we restored the modified files by retrieving the original files from the copy made in step 1.
After this "Rollback" we have to:
1. Commit and push the changes.
2. Wait for the completion of the GitHub Action "mainOnPush."
3. After the execution of the GitHub Action finishes, pull the repository locally.

To repeat a new cycle of experimentation that in brief involves:
1. Injecting defects into the source code
2. Release of the new version of the application with the defects injected
3. Execution of the GitHub Action _main_ related to the execution of test cases.
4. Evaluation of the results of the tes cases
5. Restoring the application to its initial state via the Rollback procedure mentioned above

you need to repeat the steps includend in the section "C - Steps to perform for the experimentation cycle"