# LocatorsFragilityExperimentation
Experimental Material of a set of experiments aiming at assessing the fragility of test cases based on different types of locators with respect to different types of layout changes

# Overview
This repository contains the following folders and subfolders:
- **[BreakageExamples]**:
  - [A1-Contact List]
  - [A2-Spotify]
- **[LocatorsImplementation]**:
  - [Absolute]
  - [Hook-based]
  - [Katalon]
  - [Relative]
  - [Robula]
- **[TestCases]**:
  - [Test_Case_A1]
  - [Test_Case_A2]
- **[YamlWorkflowSourceCode]**

# Breakage Examples

The BreakageExample folder contains two subdirectories representing the two tested applications, namely "Contact List" and "Spotify." The structure of the two subdirectories is similar and each folder contains a directory for each documented test case. The documentation of each test case consists of: 1) the HTML file subject to modification, 2) the HTML file after modification, 3) an image showing the differences between the HTML files before and after modification, and 4) an XLS file showing the error report for each test case.

# Locators Implementation

The directory named "Locators Implementation" contains a subdirectory for each type of tested locator, namely Robula, Katalon, Hook, Absolute and Relative. Inside each subdirectory, there is a JavaScript file that contains the source code of the locator. Additional explanations of the contents of this folder can be found in the related readme file.

# TestCases

The BreakageExample folder contains two subdirectories representing the two tested applications, namely "Contact List" and "Spotify." Within each subfolder there are the Java files containing the test cases divided by locator type.


# YamlWorkflow Source Code

The Yaml Work flow Source Code folder contains two YAML files that represent the two workflows used in our experimentation through GitHub Actions. In particular, the "main.yml" file indicates the workflow that handles the execution of test cases on each new release. On the other hand, the "mainOnPush.yml" file represents the workflow responsible for the injection of the hook locators inside our application under test (AUT).

# Test Result A1

The Test Result A1 is a file that contains the test case report of the Contact List application (A1). The results are presented in a tabular format, where the columns denote the locator, and the rows indicate the type of change. Additionally, a "Legend" is included within the file that provides further details on the notation used for the test report.

# Test Result A2

Some of Test Result A1

# Test Result Summary

Some of Test Result A1, but it's a summary containg all the test case for both application

# Steps for the execution of the experiment.
The following guide shows the process carried out for the experimentation of our "Hook-based locators."

## A - Initial Configuration phase

### I - Fork the repository
1. Fork the repository -> https://github.com/reverse-unina/A1-ContactList or https://github.com/reverse-unina/A2-Spotify
2. Do a local clone of the repository

### II - GitHub Action Configuration:
1. Go to the settings of the forked repository and select "Environments," then click on "New Environment."
2. Insert the following 6 environment variables, customizing the example values shown here based on your use case:
    - EMAIL_ACCOUNT_GITHUB: t*********@gmail.com
    - NOME_ACCOUNT_GITHUB: g*********
    - PASSWORD_ACCOUNT_GITHUB: *********
    - FE_EXTENSION_TYPE: .html
    - GRAMMAR_TYPE: angularjs
    - DIR_FILE_FE: /home/runner/work/your-repo-name/insert-here-your-web-app/root-frontend-web-app
      
     Note: The allowed GRAMMAR_TYPE values are: ['angularjs', 'html', 'php', 'smarty', 'twig', 'freemarker']. For both application A1-ContactList and A2-Spotify FE_EXTENSION_TYPE and GRAMMAR_TYPE were respectively _.html_ and _angualrjs_. The vriables _DIR_FILE_FE_ referes to the directory of Front-End folder of the web application under test.
      
 3. Go to the "Actions" tab and activate the "Workflows" by clicking the "I understand my workflows, go ahead and enable them" button.

### III - Hook Injection:
1. Go to the GitHub Action tab
2. Select the GitHub Action _mainOnPush_ tab and click on the button "Run Workflow".
3. This action will trigger the execution of the GitHub Action _mainOnPush_.
4. Wait for the GitHub Action _mainOnPush_  to finish executing, which is responsible for hook injection within the FE files.
5. Checkout the repo to have the FE files with injected locators on your own machine.

At the end of this configuration phase, we will have the web application with the "Hook-based Locators" injected in both the GitHub repository and local one.

## B - Registration&Exectuion of the Test Case phase:

### I - Registration of Test Cases:

1. Checkout the repo to have the FE files with injected locators on your own machine.
2. Run the web application locally.
3. Open _Katalon Recorder_ and add the _attributeHooksLocators.js_ file, which can be found in the current repository, to the "Extension script" section. (This operation should only be done the first time Katalon is started.)
4. Record test cases with _Katalon Recorder_ and export them in _JUnit + WebDriver mode_. 
5. Obtain a zip file, extract its contents, and push only the extracted test files (with .java extension) into the ./project-test-headless/src/test/java/com/example/TesiIntegrazioneProgettoEsterno/ directory.
6. The push will trigger the execution of the GitHub Action _mainOnPush_ file, which will correct the format of the pushed test files (to make them executable within a container). Wait for its execution to finish.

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