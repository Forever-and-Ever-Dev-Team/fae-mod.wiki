These guidelines are supposed for people who want to translate F&E into their own language or claim their ready translation as official.

There are few **basic requirements** for F&E translations:

1. First, you should read this article. ( https://www.renpy.org/doc/html/translation.html) Here you can acquire the basic knowledge about work with translation scripts and the specifications related certainly to F&E. The translation must be made with the translating feature of Ren'Py. Translations made with unnecessary changes in the game or mod files will be declined and asked to have these changes removed so they can be added easily.

3. The translation should be made by those who really know the language, without over relying on machine translators or dictionaries. The language should look natural like if Sayori were a real person.

4. The language main code should be taken from ISO 639-3 and the Unix code should be taken from the IETF specifications.

5. **TABS ARE FORBIDDEN**!! The translation scripts can not to contain the Tab character else Ren'Py will reject the script and the game will crash if a tab is anywhere in there. Set your text editor to **use 4 spaces instead of Tab** or enter them manually whenever you need to make an indent.!!

6. Translating should be done on a separate branch of the mod repository to be merged later as the master branch contains the latest English unreleased changes not ready for translation.

7. If the current game/mod fonts can't represent your language's writing, you can suggest your own fonts, but only if the font license allows free use for commercial projects, for example look for fonts that are listed as royalty free. commercial usage allowance is needed as we accept donations and pay people which is interpreted as a commerce. If discovered that your suggested font has the wrong licensing, you must be ready to replace all the pirated fonts ASAP.

8. Be ready to maintain your translations in the future, as every new version brings a bundle of new lines or line amends.

9. All the translation assets (new fonts, translated sprites and sounds, etc.) should be placed inside `game/mod_assets` and `game/tl/<main_code>/mod_assets` directories or their sub-directories and can't directly replace any of the existing game or mod files.

10. Give credit where credit is due! Mention **all the people** who worked on your translation. Their & your names will be added to the credits right after your translation is approved. If your team has a name, be proud to mention it as well. We don't accept help from leaders who don't respect their team's job.

## How to create a new translation
1. Go to "Generate Translations" in the Ren'Py Launcher
2. Enter your language's main code (see requirement #3). We recommend also to remove the flag "Generate empty strings for translations", as it will cause less problems for incomplete translations.
3. Go to `/game/tl/<your_lang_code>`. Here will be translation files to edit.
4. Open `game/greetings.rpy` and make a copy of the topic `s_greeting_3_eng` for your language and name it `s_gretting_3_<main code>`
5. Open `game/poems.rpy` and add values `title['<main code>']` and `test['<main code>']` with translations for each poem to their objects.
7. Get the attention of the F&E leads to submit your translated files & fonts, you can get their attention on our discord here https://discord.gg/ZqfEddFKux they will assist with the merge if dialog is approved  

## How can I test out my translation
This section requires the _basic knowledge of Python coding_. If you doesn't have it, be sure to ask a project coder for some help

1. First you need to create a `GameLang` class implementation in the `lang_dict` global object. It represents your translation for some mod mechanics. Open `game/langs.rpy` and before the `cur_lang` definition add this line:
`lang_dict[<main code>] = GameLang(<main code>, _(<language name in English>), <unicode mode>, (<tuple of possible Sayori name's writing in your language>), <Unix code>, True)`
2. Include the needed fonts in `translate <main code> python` and `translate <main code> style <edited style name>` blocks in `game/tl/<main code>/common.rpy`.

## Special variables for translations
`gender` - player's gender. Possible values: `None` - not stated, `True` - female, `False` - male

`s_name` - Sayori's name. Use it instead of direct mentions of her name if may have few variants (see below).
You can also define your oven variables or override the existing ones inside `translate `blocks. Be sure you have placed `$` characters before lines with Python commands and your definitions don't conflict with any of non-translation mechanics.

## What if Sayori's name is controversial in my language?
You should notice the coders if your language has any controversies in spelling Sayori's name, since the mod supports changing the spelling as an option, and suggest all the possible variants of the spelling.
This feature comes from the first versions of F&E that had Russian, a language with such controversies. You can use its definition string in `langs.rpy` as an example of a language using this 'multi-naming' system. Pay your attention also on `s_name_list`. It is the list of **all the possible variants** of Sayori's name in all the languages, including the **variants that are possible due to technical limitations or allowed replacements** (_e.g. `Саёри` in Russian my be represented as `Саери`, because it's allowed by the spelling rules, though the latter variant isn't mentioned in the name alternatives)._ All the variants in this list should be in the **lowercase**.

## Joining the F&E team to work on your translation along site the team! (Optional)  
All Translation teams/workers are invited to apply to be apart of the main dev team so we can more closely work together say for clarification on dialog or English phrases. However you will be mostly "on your own" working on your receptive translation project.  
You can apply though our app here: https://forms.gle/mNeWmi67k4HdrhyS7