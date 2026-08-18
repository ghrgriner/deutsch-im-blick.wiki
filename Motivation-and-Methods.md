We had two motivations for creating the list of high-frequency vocabulary words and linking the list entries to the appropriate Wiktionary page and translation table, when possible:

1. To enable Wiktionary authors who want to add translations from English to another language to see what high-frequency words and senses have translations missing

2. To enable Wiktionary users to (somewhat) easily extract the translations from English to an arbitrary language for a list of high-frequency words

Consider the following:

* Bilingual dictionaries are most useful when they provide translations in both directions.

* Wiktionary has readily available statistics for non-English languages (L2) -> English direction at [Wiktionary:Statistics](https://en.wiktionary.org/wiki/Wiktionary:Statistics). However, there appears to be no such statistics reported regularly for English -> L2.

* Total counts of 'English -> L2' are moderately useful, but what may be more useful is assessing translation completeness for high-frequency English lemmas (limited to their high-frequency senses).

* Frequency word lists are (obviously) sources of high frequency words. However, these lists include inflections. Inflections aren't hard to exclude, at least for words whose only form is an inflection, but one or more senses will still have to be selected for words with many senses, and some high-frequency words have many senses. 

* There are a large number of [frequency word lists](https://en.wiktionary.org/wiki/Wiktionary:Frequency_lists) on Wiktionary. Users can click on the list and the color of the link for each word indicates whether a page for the word exists. However, this link color visualization cannot be used to indicate whether foreign language translations FROM the word exist, and we are not aware of frequency lists on Wiktionary that have been used in that manner.

* Textbooks for beginners will contain vocabulary lists that contain a large number of high-frequency words in lemma form. The part of speech and sense are often included in these lists and if not are usually clear from context.

Therefore, we took an open-source first-year German textbook and created a file with the vocabulary in the chapter vocabulary lists or presented on the companion grammar website. We mapped each record in this file to a Wiktionary page where possible and selected a sense from the list of Wiktionary translation table sections that matched or partially matched. We used this file to assess translation completeness for a large number of languages. We provide the results both in summary form and detailed form (vocabulary list entry x language). We provide also programs that extract the translations themselves, although we do not upload these latter results to the repository and we do not attempt to convert the returned translations to plain text from wikitext.