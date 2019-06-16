### Changelogs for versions since plg_system_hyphenateghsvs-2019.03.10:
See https://updates.ghsvs.de/changelog.php?file=hyphenateghsvs

## Changelogs of older versions:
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
