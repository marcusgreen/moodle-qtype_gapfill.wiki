The Gapfill question type supports feedback for Correct and Incorrect responses on a per gap basis. This is added via the Gap settings button under the Question text field. When clicked the question text editor is overlaid with a "select area" with the gaps highlighted. 

<img width="1133" height="508" alt="image" src="https://github.com/user-attachments/assets/bd554558-a542-4352-91c4-c1f8392c0c2a" />

Clicking on a gap brings up a modal dialog with two Editor fields to enter feedback for correct and incorrect responses. This feature was introduced in the October 2917 release of Gapfill with support for the default Atto editor.

The release of Moodle 5 in April 2025 removed Atto from core Moodle meaning this functionality would no longer work.
In December 2027 a branch has been created to add support for the now default tinyMCE editor.

https://github.com/marcusgreen/moodle-qtype_gapfill/tree/tiny_gapfeedback

This code retains backward compatibility with the Atto code and determines on the server side which editor is being used. The code for tinyMCE is designed to appear as similar as possible to the Atto code. Support for Atto will be removed in a future version of Gapfill along with legacy JQuery code.
