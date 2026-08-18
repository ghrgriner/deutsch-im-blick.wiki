
- We include in the deck plural forms of nouns and 3 forms of verbs
  (third person singular, third person simple past, present perfect).
  However, we only include these forms when present in the text.
  Plural forms are mostly complete but verb forms are not.

- Identical (or near identical) audio files may play for words that are
  listed in the vocabulary for multiple chapters or multiple times in the
  same chapter. There are only few such words.

- We initially made an effort to include audio files for sentences
  included in the `de3` field where available. However, for a small number
  of later additions, we didn't bother.

- Example sentences are not included here for all Grimm Grammar sections,
  even when available. Translations of sentences are also generally not
  present.

- A few notes have a large number of tokens to produce in the `de1` field. Learners
  may want to rework these cards to make memorizing easier. I've found
  that anything more than 2 tokens can be problematic. However, a decent
  number of those with `n_de1 == 3` are just masculine, feminine, and
  neuter forms of the same base, which shouldn't be a problem. However,
  a hint field might be helpful. The worst card in this respect is that
  for 'therefore, so that' which has `n_de1 == 6`. Usually I study synonyms
  by picking the most common one as the 'primary answer' to produce and
  and making other cards where the front is the synonym and the back is the
  'primary answer'.

- Not all _Grimm Grammar_ sections are included.  However, most relevant
  grammar pages with audio are included.

- The automatic inclusion of vocabulary from _Grimm Grammar_ rarely leads to
  relatively advanced vocabulary words being included in early chapters,
  for example ‘die Verachtung = disdain’ and ‘der Zwerg = dwarf’ are
  both included in Chapter 1 because they are found on grammar pages
  the user is referred to in Chapter 1. Users who find this annoying can
  use the `chapter_list` variable to check whether the word is only presented
  in the grammar rather than the textbook vocabulary lists and add their
  own custom tag to handle these words separately.

- For the word pairs 'Pate'/'Patin' and 'Geschäftsmann'/'Geschäftsfrau', we
  put the audio for the two words in a pair in a single file (with masculine
  first). We always put the other word in the pair
  in the `de3` field so the audio plays for the note.

- There might be some inconsistent capitalization of sentences in `de3`,
  but most start in lower-case.

- The phrases in `de3` match how they are presented in the vocabulary lists
  for the grammar, but this isn't really how I would study or present such
  phrases. For example, for the note for the verb 'sich entschuldigen', `de3`
  contains the phrase `ich entschuldige mich für`, but I don't really like
  ending on a preposition without an object, so I would either make a sentence
  with a common object 'ich entschuldige mich für meine Wortwahl!' or at least
  end on a placeholder (like X or Y): 'ich entschuldige mich für X'.  I also
  typically have a field with a prompt for the phrases I want to make myself
  produce in `de3`. So in the given example `de3_prompt` might be 
  'I apologize for my choice of words!' or 'I apologize for X'. Note that I
  would not recommend making prompts to translate the longer example sentences
  in `de3`. For example, the note for 'immer wenn' has the example sentence:
  'immer wenn die Hexe wissen wollte, ob Hänsel genug zugenommen hat, hat Hänsel ihr statt seines Fingers immer nur ein Knöchlein gereicht'.
  For these long sentences, there is too much to learn or memorize in one sitting.
   
- Similarly, for such phrasal verbs I would not typically present the
  infinitive form in `de1` as 'sich entschuldigen für'. If the verb isn't
  reflexive, I typically put verbal complements after the infinitive in
  parentheses. So for the verb 'believe in', I will have `en1` = 'believe (in sth)'
  and `de1` = 'glauben (an etw A)'. Here, I use the abbreviations etw/jdn/jdm
  and where necessary A or D to indicate whether the object is accusative or
  dative. But really, it's better to practice the accusative or dative with
  an example sentence, which might have `de3_prompt` = 'do you believe in the future
  (of sth)' and `de3` = 'glaubst du an die Zukunft (einer S.)?'. Accusative and
  dative objects of the verb are indicated in the same way. For example,
  I might have a note `en1` = 'believe (sth)', `de1` = 'glauben (etw)' and
  also a note `en1` = 'believe (sb)', `de1` = 'glauben (jdm)'.