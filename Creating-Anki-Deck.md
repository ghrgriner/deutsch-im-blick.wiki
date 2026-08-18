An Anki flashcard deck can be created as follows:

* Create a new note type with the fields in `deck/dib_deck_fields.txt`

* Create a new card type. The front side can be `en1` followed by ': ' and then by `n_de1`. The back side can be the front and then `de1` and `de3`. In between `de1` and `de3`, the fields `noun_pl`, `verb_3pres`, `verb_pret`, `verb_perf`, and `adj_compsup` can be added if non-empty. If `verb_pret` or `verb_perf` is non-empty, put ' / ' before the respective field. Do not add a newline between these fields so they are all on a single line.

* Copy the audio files to the appropriate Anki folder. Note that about 5-10 of the uploaded audio files are not used.