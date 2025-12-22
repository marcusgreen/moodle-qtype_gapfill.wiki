The Gapfill question type supports feedback for Correct and Incorrect responses on a per gap basis. This is added via the Gap settings button under the Question text field. When clicked the question text editor is overlaid with a "select area" with the gaps highlighted. 

Clicking on a gap brings up a modal dialog with two Editor fields to enter feedback for correct and incorrect responses. This feature was introduced in the October 2917 release of Gapfill with support for the default Atto editor.

The release of Moodle 5 in April 2025 removed Atto from core Moodle meaning this functionality would no longer work.
In December 2027 a branch has been created to add support for the now default tinyMCE editor.

https://github.com/marcusgreen/moodle-qtype_gapfill/tree/tiny_gapfeedback

This code retains backward compatibility with the Atto code and determines on the server side which editor is being used. The code for tinyMCE is designed to appear as similar as possible to the Atto code. Support for Atto will be removed in a future version of Gapfill along with legacy JQuery code.

The following screenshots are from the tinyMCE branch

<img width="944" height="464" alt="image" src="https://github.com/user-attachments/assets/c5546977-1922-49d5-8f49-35a7530c9143" />


<img width="840" height="486" alt="image" src="https://github.com/user-attachments/assets/e7942b71-f94e-4889-9c5c-04e9d7aec42a" />


<img width="1001" height="803" alt="image" src="https://github.com/user-attachments/assets/5319362f-f731-4c46-8103-3dc7329a762e" />


