# Translations

Translations are contained in `ordotools/tools/translations.py`.

To add a translation:

1. Look at the list of the ISO 639 language codes chart, **Set 1**, on
   [Wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
2. The translations in `translations.py` are contained in a python dictionary.
   Each feast has a unique id (an integer with a minimum value of 100) and each
id in the dictionary has key-value pairs: `"iso code": "tranlsation"`.
3. If the code of the language you are working with does not appear, simply add
   it with its translation, or request a programmer in the Telegram group to
add the it for each feast id.

### Adding a language to the translation dictionary

```python
100: {
    "la": "S Hilarii Episcopi ECD",
    "en": "St. Hilary, BpCD",
    "fr": "",
},
```
> [!IMPORTANT]
> Remember to add a `,` to the end of the previous and your own key-value pairs!