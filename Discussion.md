under construction ...

# Comments

* Even languages with a large number of entries don't have 100% translation coverage for the vocabulary list.

# Limitations

* We skipped some of the more difficult languages when extracting translations. That is, we skipped languages like Serbian and Croatian where the line with the translation has the leading text ':* Cyrillic:' or ':* Latin'. These strings may not be sufficient to identify the language. We might have missed a few other important languages, as there are [over 8200 languages](https://en.wiktionary.org/wiki/Wiktionary:List_of_languages) that can be used for level-two headings in Wiktionary, and we only report on ~300.

* We provide programs that extract the translations themselves, but we don't transclude the wikitext. It seems likely that only a small number of templates are used for the majority of translation entries and so it may possible to write a simple parser by hand. There are also parsers written by others that state they can do this. See, for example, [Wiktextract](http://www.lrec-conf.org/proceedings/lrec2022/pdf/2022.lrec-1.140.pdf).

# Future work

* Can update the summary results table by language to provide overall number of translations for the language (and not just the number in the deck vocabulary list).

* Can update the first table on Results wiki page to split the 'sense found' row into full and partial match.

# Cautions

* If using the file in this repository to determine translations you want to add to Wiktionary, remember to add translations based on the definition given in the Wiktionary page and not based on, for example, the `en1` field in `dib_deck.txt`.