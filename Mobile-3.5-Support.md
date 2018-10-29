The branch of the gapfill question type where I developed the mdl35 mobile code for the app
(with huge amounts of help from Dani Palou from Moodle HQ).

Create a new file db/mobile.php
````defined('MOODLE_INTERNAL') || die();
global $CFG;
$addons = array(
    "qtype_gapfill" => array(
        "handlers" => array( // Different places where the add-on will display content.
            'gapfill' => array( // Handler unique name (can be anything).
                'displaydata' => array(
                    'title' => 'Gapfill Question',
                    'icon' => '/question/type/gapfill/pix/icon.gif',
                    'class' => '',
                ),
                'delegate' => 'CoreQuestionDelegate', // Delegate (where to display the link to the add-on).
                'method' => 'mobile_get_gapfill',
                'offlinefunctions' => array(
                    'mobile_get_gapfill' => array(),
                    'mobile_get_gapfill' => array(),
                ), // Function needs caching for offline.
               'styles' => array(
                    'url' => '/question/type/gapfill/styles_app.css',
                    'version' => '1.00'
                ),
                'lang' => array(
                    array('Gapfill question', 'pluginname')
                )
            )
        ),
    )
);
````

Announcement of the new way of doing things.
https://docs.moodle.org/dev/Mobile_support_for_plugins

https://github.com/marcusgreen/moodle-qtype_gapfill/tree/gapfill_35_mobile
This code is being merged with the master branch prior to the next release to the moodle.org plugins database. The release version will probably be 1.973.

Testing link
https://mobileapp.moodledemo.net/

## Plugins that currently work with mdl35 mobile app

* https://moodle.org/plugins/mod_choicegroup
* https://github.com/danmarsden/moodle-mod_attendance/tree/master
* https://github.com/jleyva/moodle-mod_certificate/tree/MOBILE-2363
* https://github.com/markn86/moodle-mod_customcert



### Some other links for mobile dev

https://github.com/moodlehq/moodlemobile2/tree/v3.5.0

https://docs.moodle.org/dev/Mobile_support_for_plugins

Two plugins that have been modified to support the 3.5 mobile app are

https://docs.moodle.org/dev/Setting_up_your_development_environment_for_Moodle_Mobile_2



https://docs.moodle.org/dev/index.php?title=Mobile_support_for_plugins&oldid=54590

Another plugin with mobile support being developed.
https://github.com/tigusigalpa/moodle-mod_questionnaire/tree/moodlemobile35