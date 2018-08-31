If there are any features that would be valuable to you consider approaching me about funding the work. If you don't have any funding ask me anyway.

##  Use once draggables
It would be nice if when a draggable was dropped it was removed from the candidates. I did consider this early in the development but decided to prioritise other features. I have had at least two requests for this but I am unlikely to be able to work on it until around mid 2019 at the earliest unless I get funding to work on it as part of my day job for Titus Learning (http://www.tituslearning.com). I estimate the total time to complete at around 3 days. To quote from one person requesting this "and only allowing an answer to be used once would help students make sure they have placed all the items."

My approach would be to add a new checkbox in the more options section of the question editing form edit_gapfill_form.php called something like 'Single use draggables". This would require modification of the backup code to ensure that this setting was stored and restored in backups.

Then modify the file dragdrop.js. When an option is clicked and dragged into a gap, the code would check if the gap contained the text of any existing draggables and if it did that draggable would be re-instated/made visible. Then the newly dropped draggable would be made invisible. This process would have to be implemented for the mobile app code as well. It would require at least one new behat test, but not necessarily require a phpunit test. The behat test would check that options disappear when dragged into a gap, that any existing fillings are re-instated as draggables if a new item is dropped and that the draggables are populated correctly if the users scrolls forward and backwards between questions in a quiz.
 
##  regex warning
Most users will not use regular expressions. It might be a good idea to show a warning when saving with regular expressions to prevent accidental use.

##  disregard spaces/whitespace
It might be good to have an option to disregard spaces so that with multi word answers accidentally adding spaces would not matter.

##  better quickimport

This Gapfill import plugin which uses a GIFT like syntax could be improved
https://github.com/marcusgreen/moodle-qformat_gapfill_quick
