I have no current plans to develop a version of this plugin for the Moodle mobile application. I investigated what is required to develop for the mobile app and you can see the discussion here.
https://moodle.org/mod/forum/discuss.php?d=334322
The two main barriers to me are learning the new technologies and the fact that it effectively means maintaining two code bases (or perhaps 1 and a half as I assume the mobile version does not include question creation/editing code). If anyone would like to fund the development of an app version I would consider offers.

I test every new version with mobile browsers as extensively as I can, concentrating on mainstream iOS and Android. The following posting shows some extensive testing performed during 2014. The reported absence of the down arrow with dropdowns has been fixed since then. 

Copied from https://moodle.org/mod/forum/discuss.php?d=251406#p1092014
<p style="margin-bottom:0in;">Gap Fill question v1.4 (2006082512) testing on Moodle 2.6+ (Build 20140110).</p>
<table style="width:100%;" cellspacing="0" cellpadding="4"><colgroup><col width="64*"><col width="64*"><col width="64*"><col width="64*"></colgroup><tbody><tr valign="top"><td style="border-top:1px solid #000000;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:.04in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p>Device</p>
</td>
<td style="border-top:1px solid #000000;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:.04in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p>Drag and Drop</p>
</td>
<td style="border-top:1px solid #000000;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:.04in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p>Drop Down</p>
</td>
<td style="border:1px solid #000000;padding:.04in;" width="25%">
<p>Gap Fill</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>Samsung Galaxy S4 smart phone using <a href="https://moodle.org/mod/glossary/showentry.php?eid=183&displayformat=dictionary" title="Glossary of common terms: Firefox" class="glossary autolink concept glossaryid5">Firefox</a>.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ffff00;">Works but no down arrow indicator.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>Samsung Galaxy S4 smart phone using built in browser.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>Samsung Galaxy S4 smart phone using Chrome</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#cfe7f5" width="25%">
<p>Samsung Galaxy Tab 2 7 Inch tablet using Firefox.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ffff00;">Works but no down arrow indicator.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#cfe7f5" width="25%">
<p>Samsung Galaxy Tab 2 7 Inch tablet using built in browser.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ffff00;">Works but no down arrow indicator.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#cfe7f5" width="25%">
<p>Samsung Galaxy Tab 2 7 Inch tablet using Chrome.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#cfe7f5" width="25%">
<p>Samsung Galaxy Tab 2 7 Inch tablet using Opera.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ff3366;">Works like gap fill. Will not work as drag and drop.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%" height="30">
<p>Samsung Galaxy Note 10.1 Inch tablet using Firefox.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ffff00;">Works but no down arrow indicator for both finger and pen</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up for finger.</p>
<p style="background:#00ff00;">Automatically opens handwriting area for pen.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>Samsung Galaxy Note 10.1 Inch tablet using Chrome.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow indicator for both finger and pen</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up for finger.</p>
<p style="background:#00ff00;">Automatically opens handwriting area for pen.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>Samsung Galaxy Note 10.1 Inch tablet using built in browser.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ffff00;">Works but no down arrow indicator for both finger and pen</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#00ff00;">Automatically opens keyboard pop up for finger.</p>
<p style="background:#00ff00;">Automatically opens handwriting area for pen.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#cfe7f5" width="25%">
<p>MS Surface RT using <a href="https://moodle.org/mod/glossary/showentry.php?eid=4603&displayformat=dictionary" title="Glossary of common terms: IE" class="glossary autolink concept glossaryid5">IE</a></p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ff3366;">Works like gap fill. Will not work as drag and drop. Finger only.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow. Finger only.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#ffff00;">Manually have to open keyboard pop up. Finger only.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" rowspan="2" bgcolor="#e6e6e6" width="25%">
<p>MS Surface Pro 2 using IE</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#ff3366;">Works like gap fill. Will not work as drag and drop with finger</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" rowspan="2" width="25%">
<p style="background:#00ff00;">Works and has drop down arrow for both finger and pen.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" rowspan="2" width="25%">
<p style="background:#ffff00;">For both pen and finger, have to manually open keyboard/handwriting area.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with pen.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>MS Surface Pro 2 using Firefox</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#ffff00;">For both pen and finger, have to manually open keyboard/handwriting area.</p>
</td>
</tr><tr valign="top"><td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" bgcolor="#e6e6e6" width="25%">
<p>MS Surface Pro 2 using Chrome</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:none;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:0in;" width="25%">
<p style="background:#00ff00;">Works with both pen and finger and has drop down arrow.</p>
</td>
<td style="border-top:none;border-bottom:1px solid #000000;border-left:1px solid #000000;border-right:1px solid #000000;padding-top:0in;padding-bottom:.04in;padding-left:.04in;padding-right:.04in;" width="25%">
<p style="background:#ffff00;">For both pen and finger, have to manually open keyboard/handwriting area.</p>
</td>
</tr></tbody></table>