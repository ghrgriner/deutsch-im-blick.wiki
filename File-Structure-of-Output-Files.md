# Summary

This documents files in the `output` directory. Note that the files in the `intermediate` subdirectory are not uploaded to the 
repository, but they will be generated if users run `run_extract_all.py` and/or `run_trans_stats_dib.py` and therefore
we provide documentation here.

| Subdirectory of output/ | File name | Description |
| :----------             | :------   | :--------   |
| deck | [dib_deck.txt, dib_deck_fields.txt](#deckdib_decktxt-and-deckdib_deck_fieldstxt) | Vocabulary presented in _Deutsch im Blick_ textbooks and _Grimm Grammar_ grammar. Variable names are not in the first row of `dib_deck.txt` but are given as the only row of `dib_deck_fields.txt` |
| deck | [dib_enwk_xref.txt](#deckdib_enwk_xreftxt) | Information linking records in `dib_deck.txt` to the relevant sections of the translation table in the English-language Wiktionary. | 
| deck | [enwk_pages.txt](#deckenwk_pagestxt) | Page name, revision, and timestamp for pages in `dib_enwk_xref.txt` | 
| intermediate | [en_long_trans.txt](#intermediateen_long_transtxt) | Translation table entries for all Wiktionary pages with English-language entries for all languages. The translations are in 'long' format. |
| intermediate | [en_long_pages.txt](#intermediateen_long_pagestxt) | This is the page, revision, and timestamp for all Wiktionary pages with English-language entries. |
| intermediate | [en_sel_wide_trans.txt](#intermediateen_sel_wide_transtxt) | Translation table entries for all Wiktionary pages with English-language entries for selected languages. The translations are in 'wide' format. |
| translations | [tr_avail_by_note_dib.txt](#translationstr_avail_by_note_dibtxt) | One record per note with Y/N indicator for each language whether a translation is available | 
| intermediate | [tr_lang_sense_dib.txt](#intermediatetr_lang_sense_dibtxt) | The same records and fields as `tr_avail_by_note_dib.txt` but also with translation, the line containing the `transtop` template, and a count of the number of languages with a translation. | 
| translations | [tr_stats_dib.txt](#translationstr_stats_dibtxt) | One record per language with percentage of translations completed (limited to core vocabulary) |
| translations | [tr_revisions.txt](#translationstr_revisionstxt) | Revision ids of pages with translation records where `has_trans == 'Y'` |

# deck/dib_deck.txt and deck/dib_deck_fields.txt

The `dib_deck.txt` file contains the vocabulary presented in the _Deutsch im Blick_ textbook and _Grimm Grammar_ grammar. This file can be uploaded to the Anki flashcard program for study. For this reason, the first row of the file does not have the column names. These are given in the `output/deck/dib_deck_fields.txt` file. We often refer to records in the `dib_deck.txt` file as 'notes' as that is the terminology used in the Anki flashcard software.

* **word_id**:  A unique character ID for each note

* **en1**:  English prompt. Generally this matches the word or phrase given in the text, although ‘the’ is usually omitted for nouns and ‘to’ for verbs. In some cases, additional information has been added to provide clarity, e.g. to distinguish between ‘that’ (the demonstrative pronoun) and ‘that’ (the conjunction), which is clear from context in the grammar. Synonyms or near synonyms are sometimes combined on a single line, in which case the textbook definitions may be collapsed for simplicity.

* **en1_xsense**: Extra sense information for EN1. This is rarely populated. Note that this is also included in the `en1` field in parentheses, so there's no need to add it separately on the card front.

* **de1**:  German answer 1. This is the primary form of the word(s), e.g., the singular form for nouns and infinitive for verbs.  Rarely, this is a plural form, in which case it is marked with ‘(pl)’. This is a comma-delimited list.

* **de3**:  German answer 3. Any other related German word, e.g. phrases, compound word, usage notes (may be in English), etc….  Sometimes a word that seems redundant is listed with `'(xref)'`. These words exist to provide a cross-reference to audio files with the same name. `de3` is a semicolon-delimited list. The name here is a bit of a misnomer, as there is no `de2` field.

* **de_audio**: Links to audio files. Note that generally only elements of `de1` and `de3` have audio files. However, the plural forms for nouns (if given on the textbook website) were also extracted in the audio files linked to the `de1` field. (TBD: previously was getting adjective comparative/superlative out of now-defunct `de2` field?)

* **de_audio_info**: Contains the text `'no audio'` if `de_audio` is empty. There is no message if audio files are missing for only some elements of `de1` and `de3`.

* **part_of_speech**:  simple one character code indicating if a word is a N(oun), A(djective), V(erb), P(reposition), or O(ther). This might be a bit out of date, and if this conflicts with `en1_xsense`, the latter is more likely to be correct. The `enwk_part_of_speech` described below on other files is likely more accurate.

* **noun_pl**: Plural form of noun, when available. This might also be a text string like 'no plural' when relevant.

* **noun_pl_info**: This is either empty or it contains the string 'not available' or 'source blank'. If the source explicitly states that no plural is available, that information is put into `noun_pl` and not here. This field handles the two other situations where no plural form is available. (1) 'source blank' indicates the noun was in a vocabulary checklist as its own entry (so not, for example, in a section header or part of a larger phrase) but no information about the plural was provided. Sometimes, this is because no plural exists (e.g., for geographic place names like 'der Pazifische Ozean'). (2) 'not available' is used for other situations where no plural is available (e.g., the word was extracted from a larger phrase). The purpose of this field is simply to make `noun_pl` more readable by moving details about the type of missingness to this field.

* **verb_3pres**: Third person singular present form of verb(s), if available. These are the least-frequently captured of the 3 verb forms. They might be available if: (1) the verb has its own page (common irregular verbs do), or (2) an example sentence in the chapter vocabulary list used the third person singular.

* **verb_pret**: Third person singular simple past form of verb(s), if available. There are several grammar pages that present these forms for a large number of verbs, but not all verbs have forms recorded. The vocabulary list for Chapter 10 has simple past and present perfect forms available for all its verbs listed, either explicitly for irregular verbs or implicitly. (The implicit forms refer to the fact that regular verbs will not have forms listed.)

* **verb_perf**: Third person singular present perfect form of verb(s), if available. To be specific, this is the past participle and the helper verb as 'ist' or 'hat' when specified in the source. There are several grammar pages that present these forms for a large number of verbs, but not all verbs have forms recorded. The vocabulary list for Chapter 10 has simple past and present perfect forms available for all its verbs listed, either explicitly for irregular verbs or implicitly. (The implicit forms refer to the fact that regular verbs will not have forms listed.)

* **adj_compsup**: Comparative / superlative forms for adjectives. This has the comparative and superlative forms for the adjectives that have such forms listed on [the grammar page](https://coerll.utexas.edu/gg/gr/adj_05.html). Most adjectives do not have this field populated. 

* **chapter_list**:  A ','-delimited list of tokens of the form chapter[.section]. The chapter and section refers to either the section of the vocabulary list at the end of each chapter or to a specific grammar webpage. Included grammar pages are given a chapter number matching the chapter they are first referred to in the text as well as a sequential section number starting at 51. This list of tokens can be long for verbs as often the verb appears in a chapter vocabulary list as well as pages that give the simple past and present perfect forms. Sections are more likely to be incomplete or incorrect for chapters greater than the minumum.

* **chapter**:  The minimum chapter in `chapter_list`. The deck is sorted by `chapter` and `section` and `de1` (excluding articles and ‘sich’) and `EN1`. Note that a word may be associated with a `chapter` earlier than its (first) textbook chapter if it was introduced earlier in Grimm Grammar.

* **section**:  The section associated with the `chapter`. Generally, the section from the textbook is a sequential number starting at 1 but skipping multiples of 10 to avoid problems when reading text files into spreadsheets. That is, that is, the tenth section in the textbook (when present) is SECTION=11, etc.

* **enwk_def**: Provides a link or link(s) to the relevant translation table(s) in English Wiktionary. See details in the next subsection.

* **n_de1**: Count the number of comma-delimited tokens in `de1`. The purpose is to have a field on the front side that says how many answers the learner needs to produce in `de1`.

* **note_class**: 'C' or 'G'. 'G' indicates (too) German-specific vocabulary, i.e., these are words and phrases that are primarily in the vocabulary list because they are important for studying German but would probably not be in a first-year course for another language. Note that we haven't marked country names, nationalities, geographical features, or holidays as 'G'. Other words we mark with 'C' and refer to as 'core vocabulary'.

* **Tags**: A single tag of the form `FCN` (which stands for ‘first chapter = N’), where N is the `chapter` and tags of the form `ChN` for all unique chapters in `chapter_list`. In other words, to search in Anki software for cards where `chapter` is 2, use `tag=FC2`. (TBD: you might also be able to search using the syntax `chapter:2`.)

## `enwk_def` Details ##
This basically is selected information from the `enwk_def.txt` file for the note formatted as a string.

A '|'-delimited list of tokens, where each token is ':'-delimited in 3 sub-tokens. Most of the time, there is only one token at the '|'-level so in the remainder of this bullet we describe tokens at the ':'-level. At a high level, the three tokens are the Wiktionary page, a qualifier, and a translation table identifier. If no relevant Wiktionary page or entry exists, then a string starting with '_' is used. The valid values of this string are described below.

* The first token is the page in Wiktionary. This might be the name of the word, but for pages with a large number of translations, a translations subpage exists. For example, for `EN1 == 'bed'`, we have `ENWK_DEF == 'bed/translations::piece of furniture'`. This is because on Wiktionary, the translations are located at the page [https://en.wiktionary.org/wiki/bed/translations](https://en.wiktionary.org/wiki/bed/translations) and not at [https://en.wiktionary.org/wiki/bed](https://en.wiktionary.org/wiki/bed).

* The second token is either empty, PART, or PL. This qualifies the translation. The PL qualifier is used when the English Wiktionary page is in the singular and EN1 is the plural form.  For example, for `EN1 == 'beans'`, we have `ENWK_DEF == 'bean:PL:seed'`. The PART qualifier indicates that the linked page may be partially useful, but may not give a complete translation. For example, for `EN1 == 'university library'`, we have `ENWK_DEF == 'library:PART:institution which holds books, etc.'`. However, sometimes the qualifier is empty when it should really have a PART qualifier. This is because we do the assignment in two stages, we link the note to a master list of lemmas we have (not shared here) and than assign notes in the master list to Wiktionary translations, and it's only at the second stage that we assign the PART qualifier. Users concerned about this will have to compare the EN1 field to the first token and decide for themselves if the match is good
or only partial.

* The third token is the second parameter of the translation table template. This is almost always unique among the translation tables. This is the second token in a line starting with '{{trans-top', where '|' or '}' is the delimiter. So for the line in the page for 'nonsense' that equals `{{trans-top-see|something foolish|stupidity|idiocy}}`, the extracted token is `something foolish`. Note that the second parameter may contain a colon. (That is, when splitting the ':'-delimited tokens, one must split to a maximum of three tokens, to ensure the third token is correctly captured.)

The following strings are used if no relevant page / entry is found:

* **_NOPAGESOP**: No page exists and EN1 is a combination of words whose definition is the sum of its parts. This means it's more likely that the page won't be added to Wiktionary in the future, because such 'sum of parts' phrases typically don't meet Wiktionary inclusion criteria. However, if EN1 is a phrase, it maybe useful to pick one word in the phrase and use the PART qualifier above. Example: `Chinese restaurant`. Note that two exceptions to the 'sum of parts' exclusion rule are phrases in the [Wiktionary phrasebook](https://en.wiktionary.org/wiki/Category:English_phrasebook) or phrases serving as [translation hubs](https://en.wiktionary.org/wiki/Category:English_translation_hubs), and it's possible some of these pages marked with `_NOPAGESOP` could be added to Wiktionary in the future under one of these exceptions.
* **_NOPAGE**: No page exists, but it seems to me more possible it will in the future. Example: `career counselor`.
* **_NOTRANS**: The page exists, but there is no translation table. Example: `ink cartridge`.
* **_NOSENSESOP**: This is similar to `_NOPAGESOP` above. I believe the rule for senses with a sum-of-parts meaning is that translations are not provided in a translation table and often no sense is mentioned in the definitions.
* **_NOSENSE**: There is no sense in the translation table, but criteria for `_NOSENSESOP` are not met. That is, we think these senses can be added to translations tables in the future.

# deck/dib_enwk_xref.txt

This provides a link to the relevant translation table(s) in the English-language Wiktionary. The current source (as of July 2026) for this data is the July 2026 Mediawiki dump file (of 'current' contents). The LICENSE.txt file will have current information if this changes. Note that here we use the term 'dump file' but Mediawiki file exports can also be used. In fact, the dump files are deprecated, but there is an open bug with the new files.

This is a cross-reference table between `dib_deck.txt` and an identifier for a matching or partially matching translation in Wiktionary. In that sense, it's similar to the ENWK_DEF field on `DiB.txt` and in fact this file is simply the same information in a more user-friendly format with a few additional fields provided for traceability.  DiB/GG notes for which no such (partial) match exists do not have a record in this table. (These notes without a match are the notes where `dib_deck.enwk_def` starts with an underscore.) The fields are:

* **word_id**: `dib_deck.word_id`

* **en_hw**: the English headword in Wiktionary for the page. This is either the `page` variable, or the `page` variable with the string '/translations' removed.

* **seq_on_page**: the sequence number of the translation table on the page, starting with 1. This number is used to order the translation tables as they are presented on the page, but it isn't used to identify the translation tables we want to select, because an editor might insert other translation tables at arbitrary positions on the page.

* **enwk_part_of_speech**: the part of speech from Wiktionary that the translation table is categorized under. Wiktionary pages have hierarchical headings. The section header for the English-language entry is a level-two header. The part of speech may be a level-three header (with the translations in the level-four section). However, it's also possible the part of speech is a level-four header (with level-three headers indicating different etymologies). Rarely, neither level-three nor level-four is the part of speech (e.g., etymology might be level-three and pronunciation is level-four). In any case, this is the part of speech information when captured from the level-three or level-four header. The following parts of speeches labels were eligible for use: 'Adjective', 'Adverb', 'Noun', 'Verb', 'Conjunction', 'Contraction' 'Derived Terms', 'Determiner', 'Interjection', 'Article', 'Number', 'Numeral', 'Phrase', 'Preposition', 'Prepositional phrase', 'Pronoun', 'Proper noun', 'Suffix'. Other parts of speech labels were mapped to ''.

* **tt_param1**: The first parameter from the line indicating a new division in the translation table. Note that this is obtained simply by tokenizing the line on '|' and '}' and taking the second parameter, so sometimes this is a named parameter of the template rather than the first positional parameter. We use this (with `seq_in_param1` in the rare cases it is not unique within a page) to identify the sense.

* **seq_in_param1**: A sequence number re-starting at 1 for each value of `tt_param1` within a page. Most of the time `tt_param1` values are unique and therefore most of the time this value is 1.

* **keep**: This has the same purpose as the second token in `dib_deck.enwk_def` values. In fact, there is a 1:1 mapping.  'y' here is for a full match ('' in token 2 of `enwk_def`), 'yp' is a partial match ('PART' in token 2 of `enwk_def`), 'plural' means the headword is singular but the vocbaulary in `dib_deck.en1` is a plural form (same meaning as 'PL' in token 2 of `enwk_def`). Note that we only keep translation table entries for full and partial matches.

# deck/enwk_pages.txt

This contains the revision and timestamp for the pages used in `dib_enwk_xref.txt`. The fields are:

* **page**: page name (`dib_enwk_xref.page`)

* **revision**: Page revision. This is an id provided by English-language Wiktionary. It is extracted from the dump file with the pages.

* **timestamp**: This timestamp is also given by Wiktionary and is also extracted from the dump file with the pages.

# intermediate/en_long_pages.txt

This is the same file structure as `deck/enwk_pages.txt`. It has records for all pages in the dump file with English-language entries.

# intermediate/en_long_trans.txt

See documentation in the [repository that performs a similar analysis on the new-GSL](https://github.com/ghrgriner/newgsl-to-enwk/wiki/File-Structure-of-Output-Files#intermediateen_long_transtxt).

# intermediate/en_long_pages.txt
See documentation in the [repository that performs a similar analysis on the new-GSL](https://github.com/ghrgriner/newgsl-to-enwk/wiki/File-Structure-of-Output-Files#intermediateen_long_pagestxt).

# intermediate/en_sel_wide_trans.txt

See documentation in the [repository that performs a similar analysis on the new-GSL](https://github.com/ghrgriner/newgsl-to-enwk/wiki/File-Structure-of-Output-Files#intermediateen_sel_wide_transtxt).

# translations/tr_avail_by_note_dib.txt

This uses `enwk_def` in `dib_deck` to select matching records from `intermediate/en_sel_wide_trans.txt`. Then, 
for every language (in `intermediate/en_sel_wide_trans.txt`) a Y/N indicator is created to indicate
whether the translation exists. Note that generally translation information is taken from
`intermediate/en_sel_wide_trans.txt` which might be more recent than values with the same name in
`deck/dib_enwk_xref.txt`.

Note that we could also have selected senses by using records with `dib_enwk_xref.keep` in
('y','yp','plural'). In that table there might be different `keep` values of different values
of `seq_in_param1` and so we would obtain a slightly different answer because we could now
merge to the translation table using `seq_in_param1` (in addition to `page` and `tt_param1`). However,
note that the vast majority of records have `seq_in_param1 == 1`.

* **word_id** - `dib_deck.word_id` 

* **note_class** - `dib_deck.note_class`

* **page** -  page (first token) extracted from token(s) of `dib_deck.enwk_def`

* **enwk_part_of_speech** - `en_sel_wide_trans.enwk_part_of_speech`

* **tt_param1** - the first parameter of the `transtop` template (i.e., gloss for a sense) extracted
                  from the token(s) of `dib_deck.enwk_def`

* **seq_in_param1** - `en_sel_wide_trans.seq_in_param1`

* **seq_of_ref** - 1 if first '|'-delimited token in `dib_deck.enwk_def`, 2 if second

* **t_[lang]** - This bullet represents about ~300 fields, one for each language. Each field is Y/N,
                 with 'N' indicating the field in `en_sel_wide_trans.txt` is blank or contains `t-needed`
                 for at least one sense in `dib_deck.enwk_def`. 'Y' otherwise.

# intermediate/tr_lang_sense_dib.txt

This has similar information as `tr_avail_by_note_dib.txt`, but the file structure differs and 
more variables are present. The first seven variables are the same as `trans_avail_per_note.txt`.
The remaining variables are changed as follows:

* **lang** - The `t_[lang]` variables are not present and are replaced with `lang`, `lang_desc`, and `has_trans`.
             This file is one record per `note_id` per `lang`, rather than one record per `note_id`.
             `lang` is the language code, the same short string used in the `t_[lang]` variable names.

* **lang_desc** - Language description

* **has_trans** - A True/False indicator whether the translation is available. That is, it is the Y/N
                  values from the `t_[lang]` variables, but stored as True/False instead of Y/N.

* **trans_count** - counts the number of languages with a translation for the sense. That is, within the sense (`page` and `tteseq` combination) we count the records with `has_trans == 'Y'`.

* **trans_header**: from `en_sel_wide_trans.txt`

* **translation**: the translation field for the language from `en_sel_wide_trans.txt`

# translations/tr_stats_dib.txt

This has one row per language. It summarizes `has_trans` for records in `intermediate/dib_trans_lang_sense.txt`
where `NOTE_CLASS == 'C'`. This means the percentage denominator is the number of notes in `deck/dib_deck.txt` 
records where `NOTE_CLASS = 'C'`.

* **lang**: language code

* **lang_desc**: language description

* **denom**: denominator for percentage, i.e., DiB.txt notes with NOTE_CLASS == 'C'. By definition,
  this is the same for all languages.

* **num**: number of records with `has_trans == True` for all records for the WORD_ID (i.e., True if a translation found for all senses linked as a full or partial match, but most words have only one full/partial matching sense).

* **pct100str**:  num * 100 / denom, rounded to one decimal place

* **pct100**: num * 100 / denom, with no rounding

# translations/tr_revisions.txt
See documentation in the [repository that performs a similar analysis on the new-GSL](https://github.com/ghrgriner/newgsl-to-enwk/wiki/File-Structure-of-Output-Files#intermediateen_long_pagestxt).
