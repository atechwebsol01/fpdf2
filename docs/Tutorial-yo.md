# Ìdánilẹ́kọ̀ọ́ #

Àkọsílẹ̀ kíkún nípa gbogbo ìlànà (methods): [ìwé API `fpdf.FPDF`](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF)

## Ẹ̀kọ́ 1 - Àpẹẹrẹ tó rọrùn jùlọ ##

Ẹ jẹ́ ká bẹ̀rẹ̀ pẹ̀lú àpẹẹrẹ tí gbogbo ènìyàn mọ̀:

```python
{% include "../tutorial/tuto1.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto1.pdf)

Lẹ́yìn tí a ti fi ilé-ìkàwé (library) náà kún un, a ṣẹ̀dá ohun `FPDF` kan. A lo
[FPDF](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF) constructor níbí pẹ̀lú àwọn ìṣètò àìyípadà rẹ̀ (default values):
àwọn ojú-ìwé wà ní ìwọ̀n A4 ní ìdúró (portrait), ẹ̀yà ìwọ̀n (unit) sì jẹ́ mílímítà.
A lè ti sọ ọ́ ní kedere báyìí:

```python
pdf = FPDF(orientation="P", unit="mm", format="A4")
```

Ó ṣeé ṣe láti gbé PDF náà sí ìdùbúlẹ̀ (landscape, `L`) tàbí láti lo àwọn ìwọ̀n ojú-ìwé mìíràn
(bí `Letter` àti `Legal`) àti àwọn ẹ̀yà ìwọ̀n mìíràn (`pt`, `cm`, `in`).

Kò sí ojú-ìwé kankan báyìí, nítorí náà a gbọ́dọ̀ fi ọ̀kan kún un pẹ̀lú
[add_page](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.add_page). Ibi ìbẹ̀rẹ̀ (origin) wà ní igun òkè apá òsì, ipò
lọ́wọ́lọ́wọ́ (current position) sì wà ní sẹ̀ntímítà kan sí àwọn ẹ̀gbẹ́ ojú-ìwé gẹ́gẹ́ bí ìṣètò àìyípadà; a lè yí àwọn ààlà (margins)
padà pẹ̀lú [set_margins](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_margins).

Kí a tó lè tẹ ọ̀rọ̀ jáde, ó di dandan láti yan fọ́ǹtì (font) pẹ̀lú
[set_font](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_font), bí bẹ́ẹ̀ kọ́ ìwé náà kò ní bófin mu.
A yan Helvetica tó nípọn (bold) ní ìwọ̀n 16:

```python
pdf.set_font('Helvetica', style='B', size=16)
```

A lè ti yan ìkọ̀wé dídagun (italics) pẹ̀lú `I`, ìlà nísàlẹ̀ (underline) pẹ̀lú `U`, tàbí fọ́ǹtì lásán
pẹ̀lú ọ̀rọ̀ òfìfo (empty string) (tàbí àpapọ̀ èyíkéyìí nínú wọn). Ṣàkíyèsí pé ìwọ̀n fọ́ǹtì wà ní
pọ́ìǹtì (points), kì í ṣe mílímítà (tàbí ẹ̀yà ìwọ̀n mìíràn tí olùlò yàn); òun nìkan ni kò tẹ̀lé òfin yìí.
Àwọn fọ́ǹtì mìíràn tí ó wà nínú rẹ̀ ni `Times`, `Courier`, `Symbol` àti `ZapfDingbats`.

Báyìí a lè tẹ sẹ́ẹ̀lì (cell) kan jáde pẹ̀lú [cell](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.cell). Sẹ́ẹ̀lì jẹ́ agbègbè
onígun mẹ́rin, tí ó lè ní férémù, tí ó ní ọ̀rọ̀ díẹ̀ nínú. A máa ń fi í sí ipò lọ́wọ́lọ́wọ́.
A sọ ìwọ̀n rẹ̀, ọ̀rọ̀ inú rẹ̀ (ní àárín tàbí tí a tò sí ẹ̀gbẹ́ kan), bóyá kí a ya àwọn ààlà rẹ̀,
àti ibi tí ipò lọ́wọ́lọ́wọ́ yóò lọ lẹ́yìn rẹ̀ (sí ọ̀tún, sí ìsàlẹ̀, tàbí sí ìbẹ̀rẹ̀ ìlà tó kàn).
Láti fi férémù kún un, a ó ṣe báyìí:

```python
pdf.cell(40, 10, 'Hello World!', 1)
```

Láti fi sẹ́ẹ̀lì tuntun kún un lẹ́gbẹ̀ẹ́ rẹ̀ pẹ̀lú ọ̀rọ̀ ní àárín, kí a sì lọ sí ìlà tó kàn, a ó ṣe:

```python
pdf.cell(60, 10, 'Powered by FPDF.', new_x="LMARGIN", new_y="NEXT", align='C')
```

**Àkíyèsí**: a tún lè lọ sí ìlà tuntun pẹ̀lú [ln](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.ln). Ìlànà yìí
tún jẹ́ ká sọ gíga àlàfo náà.

Níkẹyìn, a ti ìwé náà pa, a sì fi pamọ́ sí ipa-ọ̀nà fáìlì (file path) tí a fún un nípasẹ̀
[output](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.output). Bí a kò bá fún un ní àlàyé (parameter) kankan, `output()`
yóò dá `bytearray` PDF náà padà.

## Ẹ̀kọ́ 2 - Àkọlé òkè, àkọlé ìsàlẹ̀, ìpínyà ojú-ìwé àti àwòrán ##

Èyí ni àpẹẹrẹ ojú-ìwé méjì pẹ̀lú àkọlé òkè (header), àkọlé ìsàlẹ̀ (footer) àti àmì-ìdámọ̀ (logo):

```python
{% include "../tutorial/tuto2.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto2.pdf)

Àpẹẹrẹ yìí lo àwọn ìlànà [header](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.header) àti
[footer](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.footer) láti ṣe àkọlé òkè àti ìsàlẹ̀ ojú-ìwé.
A máa ń pè wọ́n láìfọwọ́kàn. Wọ́n ti wà nínú kílásì FPDF ṣùgbọ́n wọn kò ṣe nǹkan kan,
nítorí náà a gbọ́dọ̀ fa kílásì náà gùn (extend), kí a sì kọ wọ́n ní tuntun (override).

A tẹ àmì-ìdámọ̀ náà jáde pẹ̀lú ìlànà [image](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.image) nípa sísọ
igun òkè apá òsì rẹ̀ àti fífẹ̀ rẹ̀. A máa ń ṣírò gíga rẹ̀ láìfọwọ́kàn kí ìwọ̀n àwòrán náà má bàa yí padà.

Láti tẹ nọ́ńbà ojú-ìwé jáde, a fi iye òfìfo (null) ṣe fífẹ̀ sẹ́ẹ̀lì náà. Ìtumọ̀ rẹ̀ ni pé
sẹ́ẹ̀lì náà yóò nà dé ààlà ọ̀tún ojú-ìwé; èyí wúlò fún fífi ọ̀rọ̀ sí àárín. Ìlànà
[page_no](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.page_no) ni ó ń dá nọ́ńbà ojú-ìwé lọ́wọ́lọ́wọ́ padà; ní ti
àpapọ̀ iye ojú-ìwé, a máa ń rí i nípasẹ̀ iye pàtàkì `{nb}`
tí a ó fi iye gidi rọ́pò nígbà tí a bá ti ìwé náà pa (a lè yí iye pàtàkì yìí padà pẹ̀lú
[alias_nb_pages()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.alias_nb_pages)).
Ṣàkíyèsí lílo ìlànà [set_y](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_y) tí ó jẹ́ ká gbé
ipò sí ibi pàtó kan lójú-ìwé, láti òkè tàbí láti ìsàlẹ̀.

Ẹ̀yà mìíràn tó dùn mọ́ni tí a lò níbí ni ìpínyà ojú-ìwé aládàáṣe (automatic page breaking). Ní kété
tí sẹ́ẹ̀lì kan bá fẹ́ kọjá ààlà kan lójú-ìwé (sẹ̀ntímítà méjì sí ìsàlẹ̀ gẹ́gẹ́ bí ìṣètò àìyípadà),
a ó pín ojú-ìwé, a ó sì dá fọ́ǹtì náà padà sí bí ó ti wà. Bí àkọlé òkè àti ìsàlẹ̀ tilẹ̀ ń yan
fọ́ǹtì tiwọn (`helvetica`), ara ìwé náà ń bá a lọ pẹ̀lú `Times`.
Ọ̀nà ìdápadà aládàáṣe yìí tún kan àwọn àwọ̀ àti nínípọn ìlà.
A lè ṣètò ààlà tí ó ń fa ìpínyà ojú-ìwé pẹ̀lú
[set_auto_page_break](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_auto_page_break).


## Ẹ̀kọ́ 3 - Ìlà tuntun àti àwọn àwọ̀ ##

Ẹ jẹ́ ká tẹ̀síwájú pẹ̀lú àpẹẹrẹ kan tí ó ń tẹ àwọn ìpínrọ̀ tí a tò déédéé (justified) jáde.
Ó tún fi bí a ṣe ń lo àwọn àwọ̀ hàn.

```python
{% include "../tutorial/tuto3.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto3.pdf)

[Ọ̀rọ̀ Jules Verne](https://github.com/py-pdf/fpdf2/raw/master/tutorial/20k_c1.txt)

Ìlànà [get_string_width](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.get_string_width) jẹ́ ká mọ
gígùn ọ̀rọ̀ kan nínú fọ́ǹtì lọ́wọ́lọ́wọ́, èyí tí a lò níbí láti ṣírò ipò àti fífẹ̀ férémù tí ó yí
àkọlé ká. Lẹ́yìn náà a ṣètò àwọn àwọ̀
(nípasẹ̀ [set_draw_color](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_draw_color),
[set_fill_color](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_fill_color) àti
[set_text_color](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_text_color)), a sì ṣètò nínípọn ìlà
sí mílímítà kan (dípò 0.2 tí ó jẹ́ ìṣètò àìyípadà) pẹ̀lú
[set_line_width](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_line_width). Níkẹyìn, a tẹ sẹ́ẹ̀lì náà jáde
(àlàyé tó kẹ́yìn tí a fi sí true fi hàn pé a gbọ́dọ̀ kun ẹ̀yìn rẹ̀).

Ìlànà tí a lò láti tẹ àwọn ìpínrọ̀ jáde ni [multi_cell](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.multi_cell).
A máa ń tò ọ̀rọ̀ déédéé (justify) gẹ́gẹ́ bí ìṣètò àìyípadà.
Nígbàkúgbà tí ìlà kan bá dé òpin ọ̀tún sẹ́ẹ̀lì náà tàbí tí a bá pàdé àmì carriage return (`\n`),
a ó bẹ̀rẹ̀ ìlà tuntun, a ó sì ṣẹ̀dá sẹ́ẹ̀lì tuntun láìfọwọ́kàn nísàlẹ̀ èyí tó wà lọ́wọ́lọ́wọ́.
Ìpínyà aládàáṣe máa ń wáyé níbi àlàfo (space) tàbí àmì soft-hyphen (`\u00ad`) tó súnmọ́ ààlà ọ̀tún jùlọ.
A ó fi hyphen lásán rọ́pò soft-hyphen nígbà tí ó bá fa ìlà tuntun; bí bẹ́ẹ̀ kọ́, a kò ní kà á sí.

A ṣètò ohun-ìní ìwé (document properties) méjì: àkọlé
([set_title](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_title)) àti òǹkọ̀wé
([set_author](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_author)). Ọ̀nà méjì ni a lè gbà wo àwọn ohun-ìní náà.
Èkínní ni láti ṣí ìwé náà tààrà pẹ̀lú Acrobat Reader, lọ sí àkójọ (menu) File,
kí o sì yan Document Properties. Èkejì, tí ó tún wà nínú plug-in náà,
ni láti tẹ bọ́tìnì ọ̀tún (right-click) kí o sì yan Document Properties.

## Ẹ̀kọ́ 4 - Òpó púpọ̀ ##

Àpẹẹrẹ yìí jẹ́ ẹ̀yà mìíràn ti èyí tó ṣáájú, tí ó ń fi bí a ṣe ń pín ọ̀rọ̀ sí òpó (columns) púpọ̀ hàn.

```python
{% include "../tutorial/tuto4.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto4.pdf)

[Ọ̀rọ̀ Jules Verne](https://github.com/py-pdf/fpdf2/raw/master/tutorial/20k_c1.txt)

Ìyàtọ̀ pàtàkì sí ìdánilẹ́kọ̀ọ́ tó ṣáájú ni lílo ìlànà
[`text_columns`](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.text_columns).
Ó ń kó gbogbo ọ̀rọ̀ jọ, bóyá díẹ̀díẹ̀, ó sì ń pín in sí iye òpó tí a béèrè, ó sì ń pín ojú-ìwé láìfọwọ́kàn bí ó bá ti yẹ. Ṣàkíyèsí pé nígbà tí `TextColumns` bá ń ṣiṣẹ́ gẹ́gẹ́ bí context manager, a lè yí ìrísí ọ̀rọ̀ àti àwọn ohun-ìní fọ́ǹtì mìíràn padà. Àwọn àyípadà wọ̀nyẹn yóò wà nínú àyíká (context) náà nìkan. Ní kété tí a bá tì í pa, àwọn ìṣètò tó wà tẹ́lẹ̀ yóò padà.


## Ẹ̀kọ́ 5 - Ṣíṣe àwọn tábìlì ##

Ìdánilẹ́kọ̀ọ́ yìí yóò ṣàlàyé bí a ṣe ń ṣe tábìlì méjì tó yàtọ̀ síra,
láti fi ohun tí a lè ṣe pẹ̀lú àwọn àtúnṣe kéékèèké hàn.

```python
{% include "../tutorial/tuto5.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto5.pdf) -
[Dátà CSV àwọn orílẹ̀-èdè](https://github.com/py-pdf/fpdf2/raw/master/tutorial/countries.txt)

Àpẹẹrẹ àkọ́kọ́ ni a ṣe ní ọ̀nà tó rọrùn jùlọ, nípa fífún [`FPDF.table()`](https://py-pdf.github.io/fpdf2/Tables.html) ní dátà. Àbájáde rẹ̀ kò lárinrin, ṣùgbọ́n ó yára gan-an láti rí.

Tábìlì kejì mú àwọn ìlọsíwájú díẹ̀ wá: àwọn àwọ̀, fífẹ̀ tábìlì tí a dín kù, gíga ìlà tí a dín kù,
àwọn àkọlé ní àárín, àwọn òpó pẹ̀lú fífẹ̀ tí a yàn, àwọn nọ́ńbà tí a tò sí ọ̀tún...
Ní àfikún, a ti yọ àwọn ìlà ìbú (horizontal lines) kúrò.
A ṣe èyí nípa yíyan `borders_layout` kan lára àwọn iye tó wà:
[`TableBordersLayout`](https://py-pdf.github.io/fpdf2/fpdf/enums.html#fpdf.enums.TableBordersLayout).

## Ẹ̀kọ́ 6 - Ṣíṣe àwọn ìjápọ̀ àti dídàpọ̀ ìrísí ọ̀rọ̀ ##

Ìdánilẹ́kọ̀ọ́ yìí yóò ṣàlàyé onírúurú ọ̀nà láti fi ìjápọ̀ (links) sínú ìwé PDF,
àti láti fi ìjápọ̀ sí àwọn orísun ìta kún un.

Yóò tún fi onírúurú ọ̀nà tí a lè gbà lo ìrísí ọ̀rọ̀ tó yàtọ̀ síra
(tó nípọn, tó dagun, tí a fà ìlà sí nísàlẹ̀) nínú ọ̀rọ̀ kan náà hàn.

```python
{% include "../tutorial/tuto6.py" %}
```

[PDF tí ó jáde](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto6.pdf) -
[àmì-ìdámọ̀ fpdf2](https://py-pdf.github.io/fpdf2/fpdf2-logo.png)

Ìlànà tuntun tí a fi hàn níbí fún títẹ ọ̀rọ̀ jáde ni
[write()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.write).
Ó jọ [multi_cell()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.multi_cell) gan-an;
àwọn ìyàtọ̀ pàtàkì ni:

- Òpin ìlà wà ní ààlà ọ̀tún, ìlà tó kàn sì ń bẹ̀rẹ̀ ní ààlà òsì.
- Ipò lọ́wọ́lọ́wọ́ máa ń lọ sí òpin ọ̀rọ̀ náà.

Nítorí náà, ìlànà yìí jẹ́ ká kọ apá kan ọ̀rọ̀, yí ìrísí fọ́ǹtì padà,
kí a sì tẹ̀síwájú láti ibi gan-an tí a dúró sí.
Ní ọ̀nà kejì, àléébù rẹ̀ tó tóbi jùlọ ni pé a kò lè tò ọ̀rọ̀ déédéé (justify) bí a ti ń ṣe pẹ̀lú ìlànà
[multi_cell()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.multi_cell).

Ní ojú-ìwé àkọ́kọ́ àpẹẹrẹ náà, a lo
[write()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.write)
fún ète yìí. A kọ ìbẹ̀rẹ̀ gbólóhùn náà ní ìrísí lásán, lẹ́yìn náà, pẹ̀lú ìlànà
[set_font()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.set_font),
a yí padà sí ìlà nísàlẹ̀ (underline), a sì parí gbólóhùn náà.

Láti fi ìjápọ̀ inú (internal link) tí ó tọ́ka sí ojú-ìwé kejì kún un, a lo ìlànà
[add_link()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.add_link),
èyí tí ó ń ṣẹ̀dá agbègbè tí a lè tẹ̀ (clickable area) tí a pè ní "link", tí ó ń darí
sí ojú-ìwé mìíràn nínú ìwé náà.

Láti ṣẹ̀dá ìjápọ̀ ìta (external link) pẹ̀lú àwòrán, a lo
[image()](https://py-pdf.github.io/fpdf2/fpdf/fpdf.html#fpdf.fpdf.FPDF.image).
Ìlànà yìí ní àṣàyàn láti fi ìjápọ̀ ránṣẹ́ gẹ́gẹ́ bí ọ̀kan lára àwọn àlàyé (arguments) rẹ̀.
Ìjápọ̀ náà lè jẹ́ ti inú tàbí ti ìta.

Gẹ́gẹ́ bí ọ̀nà mìíràn, a lè yí ìrísí fọ́ǹtì padà kí a sì fi ìjápọ̀ kún un nípa lílo
ìlànà `write_html()`. Ó jẹ́ olùtúpalẹ̀ html (html parser), tí ó jẹ́ ká fi ọ̀rọ̀ kún un,
yí ìrísí fọ́ǹtì padà, kí a sì fi ìjápọ̀ kún un nípa lílo html.

## Ẹ̀kọ́ 7 - Ṣíṣe àwọn ìwé PDF/A ##

_Tuntun nínú [:octicons-tag-24: 2.8.3](https://github.com/py-pdf/fpdf2/blob/master/CHANGELOG.md)_

### Àwọn ìlànà-ìdíwọ̀n PDF/A ###

<b>PDF/A-1</b> ń lo PDF-Version 1.4. Gbogbo ohun-èlò (àwòrán, àwọn àwòyà, fọ́ǹtì) gbọ́dọ̀ wà nínú ìwé náà. Ìṣàkóso àwọ̀ gbọ́dọ̀ péye, kí a sì sọ ọ́ ní ọ̀nà tí kò sinmi lé ẹ̀rọ kankan pẹ̀lú ICC-Profiles, a sì gbọ́dọ̀ fi àpèjúwe ìwé náà (metadata) sílẹ̀ pẹ̀lú XMP-Metadata.

<b>PDF/A-2</b> ń lo PDF-Version 1.7. Ó fàyè gba ìfúnpọ̀ (compression) pẹ̀lú JPEG2000, àwọn ohun tí a lè rí kọjá (transparent elements), àwọn fọ́ǹtì open type àti ìbuwọ́lù oní-nọ́ńbà (digital signatures).

Àfikún kan ṣoṣo fún <b>PDF/A-3</b> ni pé a lè fi fáìlì èyíkéyìí sínú rẹ̀.

### Àwọn ìpele ìbámu (Conformance Classes) ###

Ìpele A (accessible) ní gbogbo ohun tí ìlànà-ìdíwọ̀n náà béèrè, títí kan ìtòlẹ́sẹẹsẹ ìgbékalẹ̀ àkóónú àti bí a ṣe gbọ́dọ̀ ka àkóónú ìwé náà lọ́nà tó tọ́. Ó gbọ́dọ̀ ṣeé ṣe láti yọ ọ̀rọ̀ jáde, ìgbékalẹ̀ náà sì gbọ́dọ̀ bá bí a ṣe ń kà á lọ́nà àdánidá mu.

Ìpele B (Basic) ń rí i dájú pé àkóónú náà yóò máa rí bákan náà ní ojú. Ìpele B sábà máa ń rọrùn láti ṣe ju Ìpele A lọ, ṣùgbọ́n kò dájú pé a lè yọ ọgọ́rùn-ún nínú ọgọ́rùn-ún ọ̀rọ̀ jáde tàbí wá a kiri. Kò sì dájú pé a lè tún àkóónú náà lò láìsí wàhálà.

Láti ṣe èyí, àpẹẹrẹ kékeré kan rèé:

```python
{% include "../tutorial/tuto7.py" %}
```

[PDF tí ó jáde: tuto7.pdf](https://github.com/py-pdf/fpdf2/raw/master/tutorial/tuto7.pdf)

Àwọn irinṣẹ́ bí [VeraPDF](https://verapdf.org/) lè ṣàyẹ̀wò ìbámu àwọn ìwé PDF tí a ṣe:

    verapdf --format text -v tutorial/tuto7.pdf

Ó máa ń ṣe àbájáde yìí:

    PASS fpdf2/tutorial/tuto7.pdf 3b
