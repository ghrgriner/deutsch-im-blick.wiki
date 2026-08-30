### Availability of matching or partially-matching sense in English-language Wiktionary for Deutsch im Blick core vocabulary (n=2354)

Notes flagged as non-core vocabulary (n=15) are excluded from the table and the counts in the header above.
This table is essentially reporting the frequency of values in the ENWK_DEF field. See [that field's documentation](File-Structure#enwk_def-details) for further details.

<!--- From stdout of run_trans_stats_dib.py -->
<!--- Rows: _NOPAGESOP, _NOPAGE, _NOTRANS, _NOSENSESOP, _NOSENSE, [not programmed yet], LINK -->
| Reason | Frequency | Percent |  
| :---   | ---: | ---: |
| No Wiktionary page - phrase is sum-of-parts | 117   | 5.0    |
| No Wiktionary page - phrase is not sum-of-parts | 6   | 0.3   |
| Page exists but no translation table [a] |  10   |  0.4   |
| Translations available but no matching sense and sense is sum-of-parts [b] | 13   |  0.6   |
| Translations available but no matching sense and sense is not sum-of-parts [b] |  5  |  0.2   |
| Link to translation table broken [c]        |  0  |  -   |
| Matching or partially matching sense found  |  2203  |  93.6   |

[a] We check for translation tables on synonyms or other word variants as well.

[b] Here the sense may be missing in the definition list and translation table or
    only in the translation table.

[c] This can happen if we assign the links using one monthly dump and then
    check completion on a subsequent dump without fixing any broken links.

### Translation completion by language for core vocabulary with matching or partially-matching sense (n=2203)

<!--- From output/intermediate/tr_stats_dib_md.txt -->
| Code | Language | N Translations Completed [a] | Percent |
| :--- | :----- | ----: | ----: |
| de | German | 2142 | 97.2 |
| fi | Finnish | 2127 | 96.6 |
| fr | French | 2078 | 94.3 |
| ru | Russian | 2073 | 94.1 |
| es | Spanish | 2071 | 94.0 |
| pt | Portuguese | 2055 | 93.3 |
| pl | Polish | 1993 | 90.5 |
| sv | Swedish | 1957 | 88.8 |
| it | Italian | 1952 | 88.6 |
| nl | Dutch | 1944 | 88.2 |
| hu | Hungarian | 1938 | 88.0 |
| cmn | Mandarin | 1904 | 86.4 |
| bg | Bulgarian | 1862 | 84.5 |
| ja | Japanese | 1853 | 84.1 |
| cs | Czech | 1833 | 83.2 |
| ca | Catalan | 1781 | 80.8 |
| uk | Ukrainian | 1744 | 79.2 |
| eo | Esperanto | 1718 | 78.0 |
| el | Greek | 1713 | 77.8 |
| ro | Romanian | 1707 | 77.5 |
| ar | Arabic | 1706 | 77.4 |
| da | Danish | 1684 | 76.4 |
| tr | Turkish | 1674 | 76.0 |
| ko | Korean | 1666 | 75.6 |
| hy | Armenian | 1561 | 70.9 |
| he | Hebrew | 1517 | 68.9 |
| be | Belarusian | 1517 | 68.9 |
| la | Latin | 1515 | 68.8 |
| vi | Vietnamese | 1508 | 68.5 |
| mk | Macedonian | 1505 | 68.3 |
| ga | Irish | 1496 | 67.9 |
| sk | Slovak | 1492 | 67.7 |
| ka | Georgian | 1467 | 66.6 |
| hi | Hindi | 1457 | 66.1 |
| gl | Galician | 1436 | 65.2 |
| th | Thai | 1420 | 64.5 |
| is | Icelandic | 1406 | 63.8 |
| sl | Slovene | 1401 | 63.6 |
| az | Azerbaijani | 1345 | 61.1 |
| sh_Latn | Serbo-Croatian: Latin | 1342 | 60.9 |
| lv | Latvian | 1339 | 60.8 |
| nb | Norwegian: Bokmål | 1336 | 60.6 |
| et | Estonian | 1331 | 60.4 |
| sh_Cyrl | Serbo-Croatian: Cyrillic | 1304 | 59.2 |
| cy | Welsh | 1279 | 58.1 |
| id | Indonesian | 1260 | 57.2 |
| lt | Lithuanian | 1247 | 56.6 |
| mi | Māori | 1241 | 56.3 |
| km | Khmer | 1207 | 54.8 |
| gd | Scottish Gaelic | 1200 | 54.5 |
| sq | Albanian | 1196 | 54.3 |
| ms | Malay | 1187 | 53.9 |
| ur | Urdu | 1139 | 51.7 |
| yi | Yiddish | 1109 | 50.3 |
| tl | Tagalog | 1107 | 50.2 |
| kk | Kazakh | 1088 | 49.4 |
| lo | Lao | 1043 | 47.3 |
| grc | Ancient Greek | 1043 | 47.3 |
| my | Burmese | 1035 | 47.0 |
| uz | Uzbek | 1035 | 47.0 |
| tg | Tajik | 1018 | 46.2 |
| ky | Kyrgyz | 1002 | 45.5 |
| io | Ido | 999 | 45.3 |
| yue | Cantonese | 973 | 44.2 |
| af | Afrikaans | 962 | 43.7 |
| nn | Norwegian: Nynorsk | 960 | 43.6 |
| bn | Bengali | 954 | 43.3 |
| sw | Swahili | 940 | 42.7 |
| oc | Occitan | 939 | 42.6 |
| fo | Faroese | 881 | 40.0 |
| ast | Asturian | 869 | 39.4 |
| ta | Tamil | 865 | 39.3 |
| tk | Turkmen | 865 | 39.3 |
| eu | Basque | 851 | 38.6 |
| ang | Old English | 839 | 38.1 |
| te | Telugu | 836 | 37.9 |
| kmr | Northern Kurdish | 833 | 37.8 |
| mt | Maltese | 812 | 36.9 |
| ug | Uyghur | 793 | 36.0 |
| mn_Cyrl | Mongolian: Cyrillic | 757 | 34.4 |
| vo | Volapük | 754 | 34.2 |
| nrf | Norman | 752 | 34.1 |
| fa | Persian | 744 | 33.8 |
| arz | Egyptian Arabic | 741 | 33.6 |
| fa-ira | Persian: Iranian Persian | 729 | 33.1 |
| ba | Bashkir | 717 | 32.5 |
| ps | Pashto | 705 | 32.0 |
| ckb | Central Kurdish | 703 | 31.9 |
| ml | Malayalam | 700 | 31.8 |
| dsb | Lower Sorbian | 695 | 31.5 |
| lb | Luxembourgish | 659 | 29.9 |
| mr | Marathi | 659 | 29.9 |
| tt | Tatar | 652 | 29.6 |
| izh | Ingrian | 644 | 29.2 |
| ota | Ottoman Turkish | 644 | 29.2 |
| nv | Navajo | 634 | 28.8 |
| ia | Interlingua | 620 | 28.1 |
| fy | West Frisian | 611 | 27.7 |
| bo | Tibetan | 609 | 27.6 |
| sa | Sanskrit | 608 | 27.6 |
| nan-hbl | Hokkien | 607 | 27.6 |
| rm | Romansh | 602 | 27.3 |
| br | Breton | 598 | 27.1 |
| wa | Walloon | 575 | 26.1 |
| scn | Sicilian | 573 | 26.0 |
| fur | Friulian | 567 | 25.7 |
| as | Assamese | 554 | 25.1 |
| pdt | Plautdietsch | 550 | 25.0 |
| qu | Quechua | 540 | 24.5 |
| alt | Southern Altai | 537 | 24.4 |
| haw | Hawaiian | 531 | 24.1 |
| acw | Hijazi Arabic | 530 | 24.1 |
| am | Amharic | 526 | 23.9 |
| ht | Haitian Creole | 523 | 23.7 |
| gu | Gujarati | 516 | 23.4 |
| si | Sinhalese | 510 | 23.2 |
| chr | Cherokee | 497 | 22.6 |
| vec | Venetan | 486 | 22.1 |
| rup | Aromanian | 485 | 22.0 |
| kw | Cornish | 475 | 21.6 |
| zza | Zazaki | 472 | 21.4 |
| ce | Chechen | 472 | 21.4 |
| se | Northern Sami | 459 | 20.8 |
| ne | Nepali | 451 | 20.5 |
| got | Gothic | 451 | 20.5 |
| kn | Kannada | 445 | 20.2 |
| hsb | Upper Sorbian | 444 | 20.2 |
| rsk | Pannonian Rusyn | 438 | 19.9 |
| jv | Javanese | 436 | 19.8 |
| kl | Greenlandic | 432 | 19.6 |
| ceb | Cebuano | 426 | 19.3 |
| sah | Yakut | 410 | 18.6 |
| za | Zhuang | 409 | 18.6 |
| gv | Manx | 406 | 18.4 |
| sco | Scots | 404 | 18.3 |
| crh | Crimean Tatar | 399 | 18.1 |
| mnc | Manchu | 396 | 18.0 |
| sc | Sardinian | 396 | 18.0 |
| no | Norwegian | 394 | 17.9 |
| dng | Dungan | 384 | 17.4 |
| or | Odia | 380 | 17.2 |
| hak | Hakka | 369 | 16.7 |
| ary | Moroccan Arabic | 361 | 16.4 |
| ltg | Latgalian | 355 | 16.1 |
| wuu | Wu | 348 | 15.8 |
| prs | Persian: Dari | 343 | 15.6 |
| aii | Assyrian Neo-Aramaic | 343 | 15.6 |
| om | Oromo | 340 | 15.4 |
| os | Ossetian | 336 | 15.3 |
| enm | Middle English | 329 | 14.9 |
| yo | Yoruba | 327 | 14.8 |
| ti | Tigrinya | 325 | 14.8 |
| cu_Cyrs | Old Church Slavonic: Cyrillic | 323 | 14.7 |
| mn_Mong | Mongolian: Mongolian script | 322 | 14.6 |
| ab | Abkhaz | 322 | 14.6 |
| cv | Chuvash | 322 | 14.6 |
| bcl | Central Bikol | 320 | 14.5 |
| an | Aragonese | 319 | 14.5 |
| mn | Mongolian | 318 | 14.4 |
| rue | Carpathian Rusyn | 314 | 14.3 |
| zu | Zulu | 312 | 14.2 |
| gug | Paraguayan Guarani | 311 | 14.1 |
| txb | Tocharian B | 305 | 13.8 |
| oj | Ojibwe | 303 | 13.8 |
| pa | Punjabi | 299 | 13.6 |
| ln | Lingala | 298 | 13.5 |
| so | Somali | 297 | 13.5 |
| dlm | Dalmatian | 296 | 13.4 |
| cdo | Eastern Min | 296 | 13.4 |
| tpi | Tok Pisin | 292 | 13.3 |
| nap | Neapolitan | 286 | 13.0 |
| ny | Chichewa | 284 | 12.9 |
| xal | Kalmyk | 284 | 12.9 |
| tyv | Tuvan | 281 | 12.8 |
| lmo | Lombard | 281 | 12.8 |
| pam | Kapampangan | 278 | 12.6 |
| ajp | South Levantine Arabic | 278 | 12.6 |
| zdj | Ngazidja Comorian | 276 | 12.5 |
| srn | Sranan Tongo | 276 | 12.5 |
| lad | Ladino | 272 | 12.3 |
| ha | Hausa | 270 | 12.3 |
| csb | Kashubian | 269 | 12.2 |
| tet | Tetum | 259 | 11.8 |
| mg | Malagasy | 259 | 11.8 |
| udm | Udmurt | 254 | 11.5 |
| sm | Samoan | 254 | 11.5 |
| myv | Erzya | 249 | 11.3 |
| khb | Lü | 248 | 11.3 |
| gsw | Alemannic German | 244 | 11.1 |
| mww | White Hmong | 243 | 11.0 |
| rom | Romani | 242 | 11.0 |
| su | Sundanese | 241 | 10.9 |
| egy | Egyptian | 241 | 10.9 |
| to | Tongan | 234 | 10.6 |
| bua | Buryat | 234 | 10.6 |
| mfe | Mauritian Creole | 229 | 10.4 |
| av | Avar | 229 | 10.4 |
| pms | Piedmontese | 224 | 10.2 |
| bho | Bhojpuri | 224 | 10.2 |
| wo | Wolof | 224 | 10.2 |
| co | Corsican | 223 | 10.1 |
| st | Sotho | 219 | 9.9 |
| sga | Old Irish | 217 | 9.9 |
| inh | Ingush | 216 | 9.8 |
| pap | Papiamentu | 214 | 9.7 |
| ilo | Ilocano | 212 | 9.6 |
| orv | Old East Slavic | 210 | 9.5 |
| dv | Dhivehi | 210 | 9.5 |
| lij | Ligurian | 209 | 9.5 |
| lld | Ladin | 203 | 9.2 |
| liv | Livonian | 202 | 9.2 |
| kum | Kumyk | 201 | 9.1 |
| mwl | Mirandese | 200 | 9.1 |
| nah | Nahuatl | 198 | 9.0 |
| hrx | Hunsrik | 197 | 8.9 |
| ee | Ewe | 197 | 8.9 |
| evn | Evenki | 196 | 8.9 |
| shn | Shan | 195 | 8.9 |
| unm | Unami | 195 | 8.9 |
| ccc | Chamicuro | 194 | 8.8 |
| ady | West Circassian | 194 | 8.8 |
| nds-de | Low German: German Low German | 194 | 8.8 |
| kea | Kabuverdianu | 192 | 8.7 |
| hil | Hiligaynon | 192 | 8.7 |
| non | Old Norse | 190 | 8.6 |
| mrw | Maranao | 188 | 8.5 |
| ase | American Sign Language | 187 | 8.5 |
| esu | Yup'ik | 186 | 8.4 |
| sms | Skolt Sami | 185 | 8.4 |
| sd | Sindhi | 184 | 8.4 |
| mba | Higaonon | 183 | 8.3 |
| mhn | Mòcheno | 182 | 8.3 |
| afb | Gulf Arabic | 181 | 8.2 |
| gld | Nanai | 180 | 8.2 |
| rap | Rapa Nui | 179 | 8.1 |
| rgn | Romagnol | 177 | 8.0 |
| nds | Low German | 177 | 8.0 |
| frr | North Frisian | 177 | 8.0 |
| kix | Khiamniungan Naga | 176 | 8.0 |
| ovd | Elfdalian | 172 | 7.8 |
| pdc | Pennsylvania German | 170 | 7.7 |
| cic | Chickasaw | 170 | 7.7 |
| sh | Serbo-Croatian | 168 | 7.6 |
| syl | Sylheti | 168 | 7.6 |
| ain | Ainu | 167 | 7.6 |
| lez | Lezgi | 165 | 7.5 |
| ist | Istriot | 165 | 7.5 |
| war | Waray-Waray | 164 | 7.4 |
| jje | Jeju | 163 | 7.4 |
| ks | Kashmiri | 159 | 7.2 |
| uga | Ugaritic | 159 | 7.2 |
| fj | Fijian | 158 | 7.2 |
| li | Limburgish | 157 | 7.1 |
| xh | Xhosa | 156 | 7.1 |
| mdf | Moksha | 155 | 7.0 |
| mhr | Eastern Mari | 154 | 7.0 |
| cop | Coptic | 154 | 7.0 |
| tsg | Tausug | 152 | 6.9 |
| ty | Tahitian | 152 | 6.9 |
| fro | Old French | 151 | 6.9 |
| zea | Zealandic | 151 | 6.9 |
| yua | Yucatec Maya | 150 | 6.8 |
| lou | Louisiana Creole | 148 | 6.7 |
| kjh | Khakas | 147 | 6.7 |
| szl | Silesian | 146 | 6.6 |
| ig | Igbo | 145 | 6.6 |
| twf | Taos | 145 | 6.6 |
| pa_Guru | Punjabi: Gurmukhi | 145 | 6.6 |
| dz | Dzongkha | 145 | 6.6 |
| kxd | Brunei Malay | 144 | 6.5 |
| krc | Karachay-Balkar | 144 | 6.5 |
| krl | Karelian | 141 | 6.4 |
| ckt | Chukchi | 140 | 6.4 |
| wym | Vilamovian | 139 | 6.3 |
| rif | Tarifit | 139 | 6.3 |
| xdq | Kaitag | 136 | 6.2 |
| stq | Saterland Frisian | 135 | 6.1 |
| yai | Yaghnobi | 135 | 6.1 |
| xmf | Mingrelian | 134 | 6.1 |
| eve | Even | 134 | 6.1 |
| syc | Classical Syriac | 134 | 6.1 |
| apw | Western Apache | 131 | 5.9 |
| kaw | Old Javanese | 131 | 5.9 |
| ext | Extremaduran | 130 | 5.9 |
| ay | Aymara | 130 | 5.9 |
| vro | Võro | 129 | 5.9 |
| bni | Bangi | 128 | 5.8 |
| nci | Classical Nahuatl | 128 | 5.8 |
| cjs | Shor | 128 | 5.8 |
| gag | Gagauz | 124 | 5.6 |
| lkt | Lakota | 124 | 5.6 |
| ak | Akan | 124 | 5.6 |
| smn | Inari Sami | 123 | 5.6 |
| mns-nor | Northern Mansi | 122 | 5.5 |
| ki | Kikuyu | 121 | 5.5 |
| kg | Kongo | 121 | 5.5 |
| koi | Komi-Permyak | 120 | 5.4 |
| sat | Santali | 120 | 5.4 |
| clt | Lutuv | 120 | 5.4 |
| tly | Talysh | 118 | 5.4 |
| wyi | Woiwurrung | 117 | 5.3 |
| iu | Inuktitut | 116 | 5.3 |
| mdh | Maguindanao | 115 | 5.2 |
| gan | Gan | 115 | 5.2 |
| pox | Polabian | 114 | 5.2 |
| akl | Aklanon | 113 | 5.1 |
| cjy | Jin | 113 | 5.1 |
| hsn | Xiang | 113 | 5.1 |
| win | Winnebago | 111 | 5.0 |
| bal | Baluchi | 110 | 5.0 |
| apc | North Levantine Arabic | 110 | 5.0 |
| mnp | Northern Min | 107 | 4.9 |
| tab | Tabasaran | 106 | 4.8 |
| bar | Bavarian | 106 | 4.8 |
| gur | Farefare | 106 | 4.8 |
| rcf | Réunion Creole French | 105 | 4.8 |
| lg | Luganda | 105 | 4.8 |
| kbd | East Circassian | 103 | 4.7 |
| vep | Veps | 103 | 4.7 |
| aa | Afar | 102 | 4.6 |
| gun | Mbya Guarani | 102 | 4.6 |
| dtp | Central Dusun | 102 | 4.6 |
| tzm | Central Atlas Tamazight | 101 | 4.6 |
| lzz | Laz | 101 | 4.6 |
| tpw | Old Tupi | 100 | 4.5 |
| msk | Mansaka | 100 | 4.5 |
| roa-tar | Tarantino | 100 | 4.5 |
| sma | Southern Sami | 100 | 4.5 |
| tum | Tumbuka | 99 | 4.5 |
| xcl | Old Armenian | 99 | 4.5 |
| dlg | Dolgan | 99 | 4.5 |
| lus | Mizo | 98 | 4.4 |
| ryu | Okinawan | 98 | 4.4 |
| ttj | Tooro | 98 | 4.4 |
| rhg | Rohingya | 97 | 4.4 |
| kab | Kabyle | 97 | 4.4 |
| pi | Pali | 97 | 4.4 |
| egl | Emilian | 96 | 4.4 |
| sva | Svan | 95 | 4.3 |
| akk | Akkadian | 95 | 4.3 |
| wal | Wolaytta | 95 | 4.3 |
| kpv | Komi-Zyrian | 93 | 4.2 |
| cu_Glag | Old Church Slavonic: Glagolitic | 92 | 4.2 |
| mh | Marshallese | 91 | 4.1 |
| wmw | Mwani | 91 | 4.1 |
| sjd | Kildin Sami | 90 | 4.1 |
| ace | Acehnese | 90 | 4.1 |
| yag | Yámana | 89 | 4.0 |
| mzn | Mazanderani | 89 | 4.0 |
| vot | Votic | 88 | 4.0 |
| tyz | Tày | 87 | 3.9 |
| swb | Maore Comorian | 87 | 3.9 |
| osx | Old Saxon | 87 | 3.9 |
| bi | Bislama | 86 | 3.9 |
| luy | Luhya | 86 | 3.9 |
| nmn | ǃXóõ | 85 | 3.9 |
| ttt | Tat | 85 | 3.9 |
| udi | Udi | 84 | 3.8 |
| cho | Choctaw | 83 | 3.8 |
| rw | Rwanda-Rundi | 82 | 3.7 |
| sid | Sidamo | 82 | 3.7 |
| ban | Balinese | 81 | 3.7 |
| mnw | Mon | 80 | 3.6 |
| njo-jgl | Chungli Ao | 80 | 3.6 |
| min | Minangkabau | 80 | 3.6 |
| sn | Shona | 79 | 3.6 |
| arc_Syrc | Aramaic: Syriac | 77 | 3.5 |
| gez | Ge'ez | 77 | 3.5 |
| nod | Northern Thai | 77 | 3.5 |
| sc-sro | Sardinian: Campidanese | 75 | 3.4 |
| mel | Central Melanau | 75 | 3.4 |
| csm | Central Sierra Miwok | 75 | 3.4 |
| ruq | Megleno-Romanian | 74 | 3.4 |
| frp | Franco-Provençal | 74 | 3.4 |
| niv | Nivkh | 73 | 3.3 |
| ik | Inupiaq | 73 | 3.3 |
| sgs | Samogitian | 73 | 3.3 |
| prg | Old Prussian | 73 | 3.3 |
| otk | Old Turkic | 72 | 3.3 |
| nds-nl | Low German: Dutch Low Saxon | 72 | 3.3 |
| pa_Aran | Punjabi: Shahmukhi | 72 | 3.3 |
| pag | Pangasinan | 72 | 3.3 |
| sc-src | Sardinian: Logudorese | 71 | 3.2 |
| arc_Hebr | Aramaic: Hebrew script | 70 | 3.2 |
| ill | Iranun | 70 | 3.2 |
| shi | Tashelhit | 70 | 3.2 |
| cu | Old Church Slavonic | 69 | 3.1 |
| nog | Nogai | 68 | 3.1 |
| lut | Lushootseed | 68 | 3.1 |
| ms_Arab | Malay: Jawi | 68 | 3.1 |
| xag | Aghwan | 66 | 3.0 |
| chy | Cheyenne | 66 | 3.0 |
| kaa | Karakalpak | 65 | 3.0 |
| pjt | Pitjantjatjara | 64 | 2.9 |
| ale | Aleut | 64 | 2.9 |
| sip | Sikkimese | 64 | 2.9 |
| ngh | Nǀuu | 64 | 2.9 |
| akz | Alabama | 63 | 2.9 |
| mrj | Western Mari | 62 | 2.8 |
| sux | Sumerian | 60 | 2.7 |
| kok | Konkani | 59 | 2.7 |
| arn | Mapudungun | 59 | 2.7 |
| tft | Ternate | 58 | 2.6 |
| atv | Northern Altai | 56 | 2.5 |
| frm | Middle French | 56 | 2.5 |
| fa-cls | Persian: Classical Persian | 55 | 2.5 |
| lbe | Lak | 55 | 2.5 |
| goh | Old High German | 55 | 2.5 |
| cr | Cree | 54 | 2.5 |
| jam | Jamaican Creole | 52 | 2.4 |
| ms_Latn | Malay: Rumi | 50 | 2.3 |
| tn | Tswana | 50 | 2.3 |
| iba | Iban | 50 | 2.3 |
| bdr | West Coast Bajau | 50 | 2.3 |
| gcf | Antillean Creole | 49 | 2.2 |
| bbl | Bats | 48 | 2.2 |
| roa-opt | Old Galician-Portuguese | 48 | 2.2 |
| pro | Old Occitan | 48 | 2.2 |
| luo | Luo | 47 | 2.1 |
| mos | Moore | 46 | 2.1 |
| sne | Bau Bidayuh | 45 | 2.0 |
| rar | Rarotongan | 44 | 2.0 |
| pcd | Picard | 44 | 2.0 |
| sdc | Sassarese | 43 | 2.0 |
| arc | Aramaic | 42 | 1.9 |
| sdn | Gallurese | 41 | 1.9 |
| pnb | Punjabi: Western Punjabi | 39 | 1.8 |
| smj | Lule Sami | 39 | 1.8 |
| pal | Middle Persian | 38 | 1.7 |
| pon | Pohnpeian | 36 | 1.6 |
| vls | West Flemish | 36 | 1.6 |
| sdh | Southern Kurdish | 34 | 1.5 |
| new | Newar | 32 | 1.5 |
| zlw-ocs | Old Czech | 32 | 1.5 |
| aht | Ahtna | 29 | 1.3 |
| mer | Meru | 29 | 1.3 |
| kam | Kamba | 28 | 1.3 |
| mic | Mi'kmaq | 24 | 1.1 |
| taa | Lower Tanana | 18 | 0.8 |
| uz_Cyrl | Uzbek: Cyrillic | 10 | 0.5 |
| pt-PT | Portuguese: European Portuguese | 3 | 0.1 |
| pt-BR | Portuguese: Brazilian Portuguese | 3 | 0.1 |
| zh | Chinese | 2 | 0.1 |

[a] We count as a completed translation an entry that is not blank and does not contain `t-needed`, as the latter is the name of a [Wiktionary template that requests a translation entry](https://en.wiktionary.org/wiki/Template:t-needed#top).