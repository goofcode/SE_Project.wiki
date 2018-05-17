## **1. Introduction to the system**

 The goal of this project is to create SimpleMerge of which main functionality is to compare and merge the files. This program compares two files based on the LCS algorithm. This document describes the requirements of this program.

## **2. Use case diagrams**
![alt text](https://github.com/goofcode/SE_Project/blob/doc/doc/img/usecase_diagram.jpg)
## **3. Use case descriptions**
### UC1 Load text file
1.1 Precondition
* User pushed <Load> button

1.2 Main Flow
* When the <Load> button pressed, a file dialog that can select text file is opened. User can choose file what he or she wants to load. The content of selected file is displayed in edit panel. [S1] [S2]

1.3 Subflows
* [S1] If two files are opened from the file dialog at the same time, they are opened in the order in which they are selected. And two files are automatically compared [UC4].
* [S2] If files are loaded on both sides by loading current file, two files are automatically compared [UC4].

1.4 Alternative Flows
* [E1] When there already exists a loaded file on the side that user press <Load> button and the loaded file has been edited, ask user to save existing file [UC3] before loading new file. 


### UC2 Edit
2.1 Preconditions:
* At least one file is loaded on one of two edit panels
User pressed <Edit> button

2.2 Main Flow
* User can move focus to one of the two edit panels by clicking the panel. After that, user can edit, copy, paste, cut, find and select text. 

2.3 Subflows
None

2.4 Alternative flows
None


### UC3	Save 
3.1 Precondition
* User pushed <Save> button

3.2 Main Flow
* If the user presses the <Save> button, save the modified part of the loaded file. 

3.3 Subflows
None.

3.4 Alternative Flow
* [E1] If user tries to close the window without saving, ask user to save the opened file before finish this program.


### UC4 Compare
4.1 Precondition: 
* Two files are loaded on both sides.
* User pushed <Compare> button.
  
4.2 Main Flow:
* Using “Longest Common Subsequence” algorithm, compares two loaded files on both sides line by line. [E1] Different lines are displayed with background color so that the differences between two files are easily recognizable. 

4.3 Subflows:
* None

4.4 Alternative Flow: 
* [E1] If two files are exactly the same, show a message box that says “No different line found”


### UC5	Merge
5.1 Precondition:
* Two files are already compared by <Compare> button.

5.2 Main Flow : 
* If user select colored section, it changes its background color showing that it has been selected. And either <Copy to right> button or <Copy to left> button clicked, merge selected section into designated side. Then, eliminate background color of merged section on both sides.

5.3 Subflows:
None.

5.4 Alternative Flow
None.

## **4. System Sequence Diagram**
![alt text](https://github.com/goofcode/SE_Project/blob/doc/doc/img/sequence_diagram.png)

## **5. Non-functional requirements**
 constra

## **6. Requirement Dependency Traceability**
## **7. Development and Target Platforms**
## **8. Project Glossary**
## **9. Document Revision History**


