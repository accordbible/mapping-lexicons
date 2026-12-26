# Documented Valid Multi-ID Mappings

Following the audit, **0** multi-ID rows remain in NT Greek (`morphology.tsv`, `Book >= 40`) and **0** multi-ID rows remain in LXX Greek (`morphologyLXX.tsv`).

The only remaining comma-separated multi-ID entries are in OT Hebrew/Aramaic (`morphology.tsv`, `Book <= 39`), falling into two valid categories:
1. **Multi-word Hebrew compound names** (e.g., `בֵּית לֶחֶם`, `עֵין גֶּדִי`, `קִרְיַת יְעָרִים`) where the lexicon has no single combined headword and instead requires one entry per component word.
2. **Ambiguous TBESH `a`/`b` homonym subdivisions** where `MorphologyCode`, language, verse citations, and English gloss/translation cannot uniquely distinguish the two senses without manual exegesis.

## `BDBEContextSpecific` (120 rows, 39 unique)

| Lexeme | Mapping | Rows |
| --- | --- | ---: |
| `בֵּית לֶחֶם` | `BDBE1076, BDBE4250` | 41 |
| `תַּהְפֻּכֹות` | `BDBE3023, BDBE3026, BDBE3025, BDBE3024, BDBE3028, BDBE3022, BDBE3027, BDBE3038, BDBE3037` | 8 |
| `עֵין גֶּדִי` | `BDBE6417, BDBE1514` | 6 |
| `בֵּית אָוֶן` | `BDBE1076, BDBE216` | 4 |
| `עֵין רֹגֵל` | `BDBE6417, BDBE7961` | 4 |
| `בֵּית צוּר` | `BDBE1076, BDBE7312` | 4 |
| `לַחַי רֹאִי` | `BDBE4247, BDBE7898` | 3 |
| `חֲצַר עֵינָן` | `BDBE2913, BDBE6432` | 3 |
| `בֵּית פְּעֹור` | `BDBE1076, BDBE7049` | 3 |
| `בֵּית חָגְלָה` | `BDBE1076, BDBE2499` | 3 |
| `עֵין דֹּור` | `BDBE6417, BDBE1877` | 3 |
| `בֵּית עֲנָת` | `BDBE1076, BDBE6619` | 3 |
| `בֵּית נִמְרָה` | `BDBE1076, BDBE5760` | 2 |
| `רִמֹּון פֶּרֶץ` | `BDBE8123, BDBE7146` | 2 |
| `בֵּית פֶּלֶט` | `BDBE1076, BDBE6981` | 2 |
| `עַטְרֹות אַדָּר` | `BDBE6399, BDBE156` | 2 |
| `בֵּית בָּרָה` | `BDBE1076, BDBE1331` | 2 |
| `בֵּית רְחֹוב` | `BDBE1076, BDBE8040` | 2 |
| `שׁוּלַמִּי` | `BDBE8719, BDBE8720, BDBE8721, BDBE8750, BDBE8751, BDBE8752, BDBE8753, BDBE8762` | 2 |
| `זִיקָה` | `BDBE2313, BDBE2386, BDBE5911` | 2 |
| `בֵּית הָרָן` | `BDBE1076, BDBE2209` | 1 |
| `בֵּית הָרָם` | `BDBE1076, BDBE1085, BDBE1098` | 1 |
| `בֵּית תַּפּוּחַ` | `BDBE1076, BDBE9427` | 1 |
| `בֵּית עֲנֹות` | `BDBE1076, BDBE6588` | 1 |
| `עֵין תַּפּוּחַ` | `BDBE6417, BDBE9427` | 1 |
| `חֲצַר סוּסָה` | `BDBE2913, BDBE6017` | 1 |
| `עֵין חַדָּה` | `BDBE6417, BDBE2505` | 1 |
| `בֵּית פַּצֵּץ` | `BDBE1076, BDBE7070` | 1 |
| `מִגְדַּל אֵל` | `BDBE4411, BDBE4414` | 1 |
| `חַמֹּת דֹּאר` | `BDBE2795, BDBE1792` | 1 |
| `עֶצְנִי` | `BDBE6605, BDBE6631, BDBE6756, BDBE6837` | 1 |
| `אֱלִי` | `BDBE29, BDBE321, BDBE429, BDBE436, BDBE434, BDBE435, BDBE432, BDBE431, BDBE437, BDBE449, BDBE450` | 1 |
| `סְפַרְוִי` | `BDBE6140, BDBE6150, BDBE6147, BDBE6148` | 1 |
| `בֵּית גָּדֵר` | `BDBE1076, BDBE1535` | 1 |
| `עַטְרֹות בֵּית יֹואָב` | `BDBE6399, BDBE1072, BDBE3340` | 1 |
| `כְּלֻהוּ` | `BDBE3914, BDBE3915, BDBE3916, BDBE3925` | 1 |
| `בֵּית עַזְמָוֶת` | `BDBE1076, BDBE6368` | 1 |
| `עֵין רִמֹּון` | `BDBE6417, BDBE8123` | 1 |
| `בֵּית עֶדֶן` | `BDBE1076, BDBE6274` | 1 |

## `CHALOTContextSpecific` (166 rows, 40 unique)

| Lexeme | Mapping | Rows |
| --- | --- | ---: |
| `יְרִיחֹוֿ יְרִחֹו` | `CHALOT3462, CHALOT3450` | 57 |
| `זְבוּלֻן` | `CHALOT2123, CHALOT2132` | 45 |
| `תַּהְפֻּכֹות` | `CHALOT2830, CHALOT2832, CHALOT2833, CHALOT2835, CHALOT2837, CHALOT2831, CHALOT2834, CHALOT2844, CHALOT2845, CHALOT2843` | 10 |
| `יְכָנְיָה` | `CHALOT3254, CHALOT3262` | 5 |
| `חֲצַר עֵינָן` | `CHALOT2736, CHALOT6106` | 3 |
| `גַּת רִמֹּון` | `CHALOT1661, CHALOT7721` | 3 |
| `רִמֹּון פֶּרֶץ` | `CHALOT1928, CHALOT7722, CHALOT6796` | 2 |
| `עֵין רִמֹּון` | `CHALOT6102, CHALOT7722` | 2 |
| `עַטְרֹות אַדָּר` | `CHALOT6086, CHALOT156` | 2 |
| `בַּעַל חֶרְמֹון` | `CHALOT1170, CHALOT2808` | 2 |
| `אָבֵל בֵּית מַעֲכָה` | `CHALOT65, CHALOT1057, CHALOT4738` | 2 |
| `בָּרוּר` | `CHALOT6742, CHALOT6756` | 2 |
| `שׁוּלַמִּי` | `CHALOT8299, CHALOT8300, CHALOT8301, CHALOT8335, CHALOT8336, CHALOT8337, CHALOT8338, CHALOT8339, CHALOT8340, CHALOT8348, CHALOT8349, CHALOT8350, CHALOT8351, CHALOT8352` | 2 |
| `זִיקָה` | `CHALOT2170, CHALOT2174, CHALOT2243, CHALOT5582` | 2 |
| `מִגְדֹּל סְוֵנֵה` | `CHALOT4153, CHALOT5684` | 2 |
| `אָבֵל מִצְרַיִם` | `CHALOT65, CHALOT4859` | 1 |
| `חֲצַר אַדָּר` | `CHALOT2736, CHALOT156` | 1 |
| `חֲצַר גַּדָּה` | `CHALOT2736, CHALOT1410` | 1 |
| `חַמֹּת דֹּאר` | `CHALOT2627, CHALOT1678` | 1 |
| `בַּעַל חָצֹור` | `CHALOT1170, CHALOT2724` | 1 |
| `אֱלִי` | `CHALOT429, CHALOT448, CHALOT449, CHALOT450, CHALOT451` | 1 |
| `בֵּית עֵקֶד הָרֹעִים` | `CHALOT1057, CHALOT6349` | 1 |
| `בֵּית עֵקֶד` | `CHALOT1057, CHALOT6349` | 1 |
| `סְפַרְוִי` | `CHALOT5816, CHALOT5826, CHALOT5827, CHALOT5829` | 1 |
| `עַטְרֹות בֵּית יֹואָב` | `CHALOT6086, CHALOT1057, CHALOT3146` | 1 |
| `בֵּית בִּרְאִי` | `CHALOT1057, CHALOT1240` | 1 |
| `גַּת רִמֹּון` | `CHALOT1928, CHALOT7721, CHALOT7722` | 1 |
| `כְּלֻהוּ` | `CHALOT3687, CHALOT3688, CHALOT3689, CHALOT3690, CHALOT3700` | 1 |
| `עֵין רִמֹּון` | `CHALOT6104, CHALOT1928, CHALOT7722` | 1 |
| `בֵּית הַגִּלְגָּל` | `CHALOT1057, CHALOT1922` | 1 |
| `מַשּׁוּאֹות` | `CHALOT5030, CHALOT5031` | 1 |
| `קֵד` | `CHALOT7203, CHALOT7204, CHALOT7206, CHALOT7207, CHALOT7216` | 1 |
| `צַוְּרֹנִים` | `CHALOT2408, CHALOT2782, CHALOT2812` | 1 |
| `בַּת רַבִּים` | `CHALOT7673, CHALOT7523` | 1 |
| `קִיר מֹואָב` | `CHALOT7306, CHALOT4238` | 1 |
| `תִּפְאָרָה` | `CHALOT6514, CHALOT8978` | 1 |
| `בֵּית דִּבְלָתָיִם` | `CHALOT1057, CHALOT1692` | 1 |
| `בֵּית אַרְבֵאל` | `CHALOT1057, CHALOT733` | 1 |
| `בֵּית עֶדֶן` | `CHALOT1057, CHALOT5957` | 1 |
| `מִגְדַּל עֵדֶר` | `CHALOT4152, CHALOT5967` | 1 |

## `HALOTContextSpecific` (23 rows, 18 unique)

| Lexeme | Mapping | Rows |
| --- | --- | ---: |
| `פֶּרֶץ עֻזָּה` | `HALOT6992, HALOT6224` | 2 |
| `שׁוּלַמִּי` | `HALOT8559, HALOT8553, HALOT8560, HALOT8561, HALOT8554, HALOT8556, HALOT8558, HALOT8568, HALOT8570, HALOT8569` | 2 |
| `מַהֵר שָׁלָל חָשׁ בַּז` | `HALOT4406, HALOT1045` | 2 |
| `עֶגְלַת שְׁלִשִׁיָּה` | `HALOT8546, HALOT8590` | 2 |
| `זִיקָה` | `HALOT2265, HALOT2337, HALOT5763` | 2 |
| `חֲצַר אַדָּר` | `HALOT2852, HALOT156` | 1 |
| `חֲצַר עֵינָן` | `HALOT2852, HALOT6299` | 1 |
| `צֶרֶת הַשַּׁחַר` | `HALOT7378, HALOT2169` | 1 |
| `חֲצַר סוּסָה` | `HALOT2852, HALOT5871` | 1 |
| `אֱלִי` | `HALOT26, HALOT212` | 1 |
| `סְפַרְוִי` | `HALOT6006, HALOT6016, HALOT6017, HALOT6019` | 1 |
| `יְכָנְיָה` | `HALOT3387, HALOT3394` | 1 |
| `אֲרַם מַעֲכָה` | `HALOT814, HALOT4918` | 1 |
| `כְּלֻהוּ` | `HALOT3844, HALOT3845, HALOT3846, HALOT3847, HALOT3858` | 1 |
| `מַשּׁוּאֹות` | `HALOT5210, HALOT5211` | 1 |
| `קֵד` | `HALOT2835, HALOT2852, HALOT4037, HALOT5399` | 1 |
| `קִיר מֹואָב` | `HALOT7509, HALOT4411` | 1 |
| `מִגְדַּל עֵדֶר` | `HALOT4329, HALOT6159` | 1 |

## `eStrongContextSpecific` (2694 rows, 226 unique)

| Lexeme | Mapping | Rows |
| --- | --- | ---: |
| `עבר` | `H5674a, H5674b` | 555 |
| `רַב` | `H7227a, H7227b` | 357 |
| `חֶסֶד` | `H2617a, H2617b` | 214 |
| `עִיר` | `H5892a, H5892b` | 97 |
| `קָרְבָּן` | `H7133a, H7133b` | 80 |
| `בַּעַל` | `H1168a, H1168b` | 79 |
| `חֶבְרֹון` | `H2275a, H2275b` | 71 |
| `מִדְבָּר` | `H4057a, H4057b` | 69 |
| `שֵׁשׁ` | `H8336a, H8336b` | 59 |
| `לָבָן` | `H3837a, H3837b` | 55 |
| `ענה` | `H6031a, H6031b` | 42 |
| `עִמָּד` | `H5975, H5976, H5977` | 41 |
| `שֵׂעִיר` | `H8165a, H8165b` | 39 |
| `צלח` | `H6743a, H6743b` | 35 |
| `צרר` | `H6887a, H6887b, H6887c, H6887d, H6887e` | 27 |
| `עֵילָם` | `H5867a, H5867b, H5867c` | 26 |
| `חַיִל` | `H2428a, H2428` | 21 |
| `מאס` | `H3988a, H3988b` | 21 |
| `סְרָנִים` | `H5633a, H5633b` | 21 |
| `חֶלְקָה` | `H2513a, H2513b` | 20 |
| `שׁנה` | `H8139, H8140` | 20 |
| `חלץ` | `H2502a, H2502b` | 19 |
| `קִרְיַת יְעָרִים` | `H7151, H3293a, H3293b` | 19 |
| `עֵדֶן` | `H5731a, H5731b` | 16 |
| `בֶּלַע` | `H1106a, H1106b` | 16 |
| `זְכַרְיָהוּ` | `H2148a, H2148b` | 16 |
| `שִׁבֹּלֶת` | `H7641a, H7641b` | 15 |
| `זִמְרִי` | `H2174a, H2174b` | 15 |
| `פוץ` | `H6327a, H6327c` | 15 |
| `יַעַר` | `H3293a, H3293b` | 14 |
| `רִמֹּון` | `H7417a, H7417b, H7417c` | 13 |
| `חָרָן` | `H2771a, H2771b` | 12 |
| `נצה` | `H5327a, H5327b` | 12 |
| `דמם` | `H1826a, H1826b` | 12 |
| `הלל` | `H1984a, H1984b, H1984c` | 12 |
| `עַיִן` | `H5869a, H5869b` | 11 |
| `חַגַּי` | `H2292a, H2292b` | 11 |
| `חָרוּץ` | `H2742b, H2742c, H2742d` | 10 |
| `חֵפֶר` | `H2660a, H2660b` | 10 |
| `תַּהְפֻּכֹות` | `H2789, H2791b, H2793, H2794, H2796, H2805` | 10 |

*(Showing top 40 of 226 unique patterns.)*

