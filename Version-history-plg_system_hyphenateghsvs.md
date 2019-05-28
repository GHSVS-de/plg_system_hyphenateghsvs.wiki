### Version 2019.05.29:
#### Required Joomla version: 3.9.x
#### Required PHP version: 7.x
- Update to _Hyphenopoly 3.1.0_ library (https://github.com/mnater/Hyphenopoly/releases/tag/v3.1.0).
- No changes of Joomla plugin logic since last version.
- Hyphenopoly-Changelog: https://github.com/GHSVS-de/plg_system_hyphenateghsvs/blob/2019.05.29/media/js/hyphenopoly/CHANGELOG.md

### Version 2019.04.29:
#### Required Joomla version: 3.9.x
#### Required PHP version: 7.x
- Update to _Hyphenopoly 3.0.2_ library (https://github.com/mnater/Hyphenopoly/releases/tag/v3.0.2).
- No further changes of Joomla plugin logic.
- Hyphenopoly-Changelog: https://github.com/GHSVS-de/plg_system_hyphenateghsvs/blob/2019.04.29/media/js/hyphenopoly/CHANGELOG.md

### Version 2019.04.18:
#### Required Joomla version: 3.9.x
#### Required PHP version: 7.x
- Integration of _Hyphenopoly 3.0.1_ (https://github.com/mnater/Hyphenopoly/releases/tag/v3.0.1).
Hyphenopoly-Changelog: https://github.com/GHSVS-de/plg_system_hyphenateghsvs/blob/2019.04.18/media/js/hyphenopoly/CHANGELOG.md

### Version 2019.03.30:
#### Required Joomla version: 3.9.x
#### Required PHP version: 7.x
- Integration of _Hyphenopoly 3.0.0_ with several fixes and improvements (https://github.com/mnater/Hyphenopoly/releases/tag/v3.0.0).
- New language pattern Pali pi.hpb

### Version 2019.03.10:
#### Required Joomla version: 3.9.x
#### Required PHP version: 7.x
- Experts: Change tags `<minimumPhp>7.0.0</minimumPhp>`, `<minimumJoomla>3.9.0</minimumJoomla>`, `<maximumJoomla>3.9.99999</maximumJoomla>` in hyphenateghsvs.xml if you want to try other Joomla and PHP versions. I'm too lazy to test outdated stuff.
- Integration of _Hyphenopoly 2.8.0_ (https://github.com/mnater/Hyphenopoly/). From now on the recommended plugin mode.
- Detailled option descriptions inside plugin (en and de)
- Rework of whole code. But still backwards-compatible for updating users that use old "Hyphenator" and don't want to change the mode to "Hyphenopoly". Be aware that old "Hyphenator" is no longer maintained by the author Mathias Nater.
- New features in mode "Hyphenopoly" that can help to configure and debug.

### Version 2017.11.29:
#### Required Joomla version: 3.7.0 or higher !!
- Script inclusion J!3.7+ ready (JHtml methods).
- Update to Hyphenator v5.3.0 (https://github.com/mnater/Hyphenator/releases/tag/5.3.0)
- New language patterns: Georgian, Irish, Church Slavonic.
- Fixed/updated Patterns: French, German.

### Version 2017.01.25:
- Important update!
- Fixed issue: JoomGallery sometimes didn't show detail images in Joomla 3.6.5. 
- - Reason: Stupid use of JFactory-methods in plugin constructor.
- - Thx to Dietmar Feuerer for reporting the issue and testing the bug fix..

### Version 2016.09.26:
- Shorten plugin name in language files for JED
- Remove addfieldpath in manifest file

### Version 2016.08.20:
- Add correct doc comments @license for JED in php files

### Version 2016.08.16:
- Add vanilla JS option and small addClass script.
- Add all languages as Hyphenator_Loader configuration options based upon /patterns/ for CSS-hyphen detection.
- Remove defaultLanguage.

### Version 2016.08.08:
- Update Hyphenator Library: Hyphenator 5.2.0 (devel).

### Version 2016.08.05:
- Option Activate for robots.
- Load Hyphenator_Loader.js via JHtml script (Template overrides possible).
- Option Load Uncompressed.
- Only EN and DE are prepared in hyphenateghsvs.php for CSS-hyphen detection!
