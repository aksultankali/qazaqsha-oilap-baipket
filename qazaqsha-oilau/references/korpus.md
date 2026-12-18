# Корпус: не оқылды, қалай саналды, қалай толықтыру керек

## Мақсат пен нәтиже

Мақсат: **30 кітап × 300 бет = 9 000 бет ≈ 2,25 млн сөз** (1 бет = 250 сөз).

| Көрсеткіш | Мән |
|---|---|
| Барлығы өңделді | **3 024 158 сөз ≈ 12 097 бет ≈ 40 «300 беттік кітап»** (мақсаттың 134%) |
| Төл қазақ мәтіндері | 2 433 147 сөз ≈ 9 733 бет |
| Аударма (кальканың бақылау тобы) | 464 090 сөз ≈ 1 856 бет |
| Тегі белгісіз | 126 921 сөз ≈ 508 бет |
| Балалар әдебиеті мен фольклор | ≈ 1,4 млн сөз |
| Тізімде | 89 кітап, том, жинақ |

**Екінші толқын (2026 ж. желтоқсан).** Заңдылықтарды жаңа мәтінмен тексеру үшін тағы **155 кітап, 13 813 436 сөз** оқылды (төл проза 88, эссе мен естелік 36, фольклор 13, аударма проза 18). Екі толқын бірге — **244 кітап пен жинақ, ≈ 16,8 млн сөз**. Жоғарыдағы кесте — бірінші толқын; заңдылықтардағы негізгі сандар да содан алынған. Екінші толқынның тізімі осы файлдың соңында, тексеру нәтижесі — `zandylyqtar.md` соңында.

**«Оқылды» деген сөз туралы адал айтайық.** Мәтіндер машинамен оқылды: әрқайсысы тазартылып, ≈ 90 белгі бойынша (әңгіме шағы, сөйлеу етістіктері, жалғаулықтар, шылаулар, атаулар, байламдар, сөйлем ұзындығы) толық саналды, «төл мен аударманың» сөздігі салыстырылды. Жүздеген сөйлем мен реплика көзбен оқылып, мысалдар солардан алынды.

**Кітаптардың мәтіні бұл репозиторийде жоқ** (авторлық құқық). Мұнда тек тізім, сандар және дереккөзі көрсетілген қысқа мысалдар бар.

## Қалай саналды

1. Мәтін жүктеліп, тазартылды (PDF → мәтін; ескі кодтаудағы әріптер түзетілді).
2. Сөз `\w+` өрнегімен саналды, бәрі 1000 сөзге шағылды.
3. Мәтіндер топқа бөлінді: фольклор, балалар әдебиеті, проза, эссе (бәрі төл) және ертегі мен проза (аударма).
4. Аудармада төл мәтіннен бірнеше есе жиі кездесетін сөз бен құрылым — кальканың үміткері. Тек ≥ 8 төл және ≥ 4 аударма кітапта кездесетін сөздер салыстырылды, жалқы есімдер алынып тасталды.
5. Тегі белгісіз мәтіндер (кейбір сайттардың редакциялық ертегілері) жеке топ болды: олар ең «калькалы» болып шықты.

**Шектеулер:** «-ды / -ді» сияқты жалғаулар шамамен ізделеді, сондықтан абсолют санды емес, топтарды салыстырамыз. Кейбір сайттардан жүктегенде қысқа жолдар түсіп қалған, сол себепті ондағы диалог саны төмендеу. Корпуста сирек сөз — қате деген сөз емес.

## Корпусты қалай толықтыру

Ең құнды материал — **тірі сөз**: ауыл әжелері мен балаларының дауыс жазбасы (әр өңір әр түрлі сөйлейді). Кітап норманы көрсетеді, әже — тірі ойды.

Қосуға тұрарлық дереккөздер:
- журналдар мен газеттер: «Балдырған», «Балбөбек», «Ақ желкен», «Ұлан» — әр онжылдықтан (1960–80 жылдардағы классиктер тілі және бүгінгі нөмірлер, кальканың қай кезде пайда болғанын көру үшін);
- классиктер: Ыбырай Алтынсарин, Ахмет Байтұрсынұлы «Қырық мысал» (Крылов мысалдары аударылмай, қазақша қайта айтылған — «сөзді емес, ойды көшірудің» ең жақсы оқулығы), Абайдың мысал аудармалары, Бердібек Соқпақбаев;
- «Қазақ ертегілері», «Бабалар сөзі» жинақтары.

Әр дереккөзден не жазып алу керек:
1. бастамалар мен соңғы сөздер, тұрақты тіркестер — сөзбе-сөз;
2. сөздің қалай берілгені («деді» қайда, өтініш қалай жұмсарады);
3. сезімнің қалай көрсетілгені — сөзбен бе, іспен бе;
4. өлшемдер, атаулар, қос сөз, еліктеуіш;
5. қазіргі нөмірлердегі калькалар: «бұрын → кейін» және күні;
6. ырғақ: сөйлем ұзындығы, қайталау, аллитерация.

Жазба үлгісі:
```
## <дереккөз, жылы, нөмірі / беті>
- Байқағаным: …
- Мысал: «…»
- Мәтінге қорытынды: …
```

## Оқылған кітаптар мен жинақтар

Түрі: **төл** — қазақ тілінде жазылған; **аударма** — бақылау тобы; **белгісіз** — тегі анық емес. Ашық дереккөзі бар кітаптарға сілтеме берілді; қалғаны — автордың жеке кітапханасы.

| № | Атауы | Авторы | Түрі | Жанры | Сөз саны | Ашық дереккөз |
|---|---|---|---|---|---|---|
| 1 | Ботагөз | Сәбит Мұқанов | төл | классикалық проза | 127 726 | — |
| 2 | Балақан | Мұхтар Мағауин | төл | қазіргі проза | 83 248 | — |
| 3 | Ауғандық құстар | Тынымбай Нұрмағанбетов | төл | классикалық проза | 81 574 | — |
| 4 | Сұлутөр | Сансызбай Сарғасқаев | төл | классикалық проза | 78 066 | — |
| 5 | Қазақ қалай орыстандырылды? | Мекемтас Мырзахметұлы | төл | эссе, зерттеу | 72 715 | — |
| 6 | Ядролық зұлмат | Еркін Байғабылұлы | төл | эссе, зерттеу | 70 371 | — |
| 7 | Ата заман сөйлейді | Мағаз Разданұлы | төл | классикалық проза | 60 900 | — |
| 8 | Үйірі жоқ көкжал | Ғабиден Құлахмет | төл | классикалық проза | 51 833 | — |
| 9 | Аждаһа | Нұртөре Жүсіп | төл | классикалық проза | 39 477 | — |
| 10 | «Алтын сақа» жинағы (2022): қазіргі авторлық ертегілер мен әңгімелер | Ж. Жылқыбай, А. Әбілқайыр, Н. Нұржан т.б. | төл | қазіргі авторлық ертегі | 24 380 | — |
| 11 | Оңашадағы онлайн ойлар | Шархан Қазығұл | төл | эссе, зерттеу | 23 739 | — |
| 12 | Арқаға саяхат | Сәбит Мұқанов | төл | жол очеркі | 22 338 | — |
| 13 | Сусыма | Уразбай Мусаев | төл | қазіргі проза | 21 537 | — |
| 14 | Қанжығалы Бөгенбай | Шәкен Күмісбайұлы | төл | классикалық проза | 13 667 | — |
| 15 | Жинақ: Ылди, Аққасқа, Жаныма сая және т.б. | Тимур Мустафаев | төл | қазіргі проза | 5 390 | — |
| 16 | Кәріптас | Мұхамедәли Абдуллаев | төл | қазіргі проза | 3 488 | — |
| 17 | Екі таңдау | Тимур Мустафаев | төл | қазіргі проза | 3 333 | — |
| 18 | Жауын астында жазылған кітап | Тимур Мустафаев | төл | қазіргі проза | 2 829 | — |
| 19 | Саяхат хикаясы (атауы файлда көрсетілмеген) | Тимур Мустафаев | төл | қазіргі проза | 2 266 | — |
| 20 | Қарашық | Тимур Мустафаев | төл | қазіргі проза | 1 983 | — |
| 21 | Бабалар сөзі, 88 том: тарихи аңыздар (XIX ғ.) | Халық ауыз әдебиеті | төл | фольклор | 110 239 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-88-tom__526) |
| 22 | Бабалар сөзі, 87 том: тарихи аңыздар | Халық ауыз әдебиеті | төл | фольклор | 105 635 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-87-tom__525) |
| 23 | Сағыныш екен, бала кез | Қази Данабаев | төл | қазіргі проза | 104 421 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/cagynys-eken-bala-kez__975) |
| 24 | Бабалар сөзі, 86 том: тарихи аңыздар (XVII–XVIII ғғ.) | Халық ауыз әдебиеті | төл | фольклор | 90 989 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-86-tom__524) |
| 25 | Б. Майлин туралы, 12 том (зерттеу, естеліктер) | құраст. Т. Бейісқұлов | төл | эссе, зерттеу | 90 400 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/koptomdyq-sygarmalar-zinagy-12-tom__649) |
| 26 | Б. Майлин туралы, 13 том (зерттеу) | құраст. Т. Бейісқұлов | төл | эссе, зерттеу | 89 344 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/kop-tomdyq-sygarmalar-zinagy-13-tom__3971) |
| 27 | Бабалар сөзі, 98 том: Қожанасыр мен Жұқа, халық әңгімелері | Халық ауыз әдебиеті | төл | фольклор | 84 502 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-98-tom__949) |
| 28 | Бабалар сөзі, 85 том: тарихи аңыздар (VI–XVI ғғ.) | Халық ауыз әдебиеті | төл | фольклор | 84 202 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-85-tom__523) |
| 29 | Бабалар сөзі, 97 том: қулардың, аңшылардың әңгімелері | Халық ауыз әдебиеті | төл | фольклор | 83 023 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-97-tom__947) |
| 30 | ertegiler.kz: Қазақ халық ертегілері (82 ертегі) | Қазақ халқының ұлттық ертегілері | төл | фольклор | 70 788 | [ertegiler.kz](https://ertegiler.kz/authors) |
| 31 | Бабалар сөзі, 92 том: өтірік өлеңдер, мысалдар, айтыстар, әңгімелер | Халық ауыз әдебиеті | төл | фольклор | 70 656 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-92-tom__941) |
| 32 | Бабалар сөзі, 89 том: Алдар көсе, Қорқыт, Асанқайғы және т.б. аңыздар | Халық ауыз әдебиеті | төл | фольклор | 66 868 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-89-tom__527) |
| 33 | Бабалар сөзі, 65 том: мақал-мәтелдер | Халық ауыз әдебиеті | төл | мақал-мәтел | 59 888 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-65-tom__735) |
| 34 | Бабалар сөзі, 64 том: жұмбақтар | Халық ауыз әдебиеті | төл | жұмбақ | 59 781 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babalar-sozi-64-tom__734) |
| 35 | Wikisource: Kazakh (104 мәтін) | Kazakh | төл | аралас | 51 262 | [wikisource.org](https://wikisource.org/wiki/Category:Kazakh) |
| 36 | Ең әдемі ертегі (эсселер) | Бауыржан Омарұлы | төл | эссе, зерттеу | 46 394 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/en-edemi-ertegi__3435) |
| 37 | Шығармалары, I том | Мағжан Жұмабаев | төл | поэзия | 43 273 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/magzan-zumabaevtyn-sygarmalary-i-tom__640) |
| 38 | Жәнібек батыр (деректі зерттеу) | Жәди Шәкенұлы | төл | эссе, зерттеу | 40 121 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/zanibek-batyr__3767) |
| 39 | Біз шадыман баламыз | Сұлтан Қалиұлы | төл | балалар өлеңі, мысал | 35 617 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/biz-sadyman-balamyz__1277) |
| 40 | Балалар әлемі: ертегілер | balalaralemi.kz авторлары | төл | фольклор | 26 389 | [balalaralemi.kz](https://balalaralemi.kz) |
| 41 | Алпамыс батыр | Халық ауыз әдебиеті | төл | эпос | 20 242 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/alpamys-batyr__3652) |
| 42 | Жаңа заман ертегілері | құраст. Зәуреш Башбаева | төл | қазіргі авторлық ертегі | 17 886 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/zana-zaman-ertegileri__1129) |
| 43 | Wikisource: Абай Құнанбайұлының өлеңдері (141 мәтін) | Абай Құнанбайұлының өлеңдері | төл | аралас | 17 235 | [wikisource.org](https://wikisource.org/wiki/Category:Абай_Құнанбайұлының_өлеңдері) |
| 44 | Ақ балапан (өлеңдер, мысал әңгімелер) | Жәди Шәкенұлы | төл | балалар әңгімесі | 17 191 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/aq-balapan__1275) |
| 45 | Бабадан қалған асыл сөз | Халық ауыз әдебиеті | төл | фольклор, өлең | 16 360 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/babadan-qalgan-asyl-soz__1199) |
| 46 | Әкелеріміз айтатын әңгіме | Ырысбек Дәбей | төл | эссе, зерттеу | 13 934 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/akelerimiz-aitatyn-angime__3304) |
| 47 | Балалар әлемі: оқиғалар (әңгімелер) | balalaralemi.kz авторлары | төл | балалар әңгімесі | 13 029 | [balalaralemi.kz](https://balalaralemi.kz) |
| 48 | Алдар көсе хикаялары | Мұзафар Әлімбаев | төл | фольклор | 11 818 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/aldar-kose-xikaialary__3664) |
| 49 | Қазақ ертегілері | құраст. Айткүл Сәулебаева | төл | фольклор | 11 380 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/qazaq-ertegileri__1130) |
| 50 | Қазақ жұмбақтары | құраст. Әлібек Файзуллаұлы | төл | жұмбақ | 10 416 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/qazaq-zumbaqtary__3666) |
| 51 | Балалар әлемі: өлеңдер | balalaralemi.kz авторлары | төл | балалар өлеңі, мысал | 10 009 | [balalaralemi.kz](https://balalaralemi.kz) |
| 52 | Wikisource: Ахмет Байтұрсынұлының мысалдары (40 мәтін) | Ахмет Байтұрсынұлының мысалдары | төл | аралас | 9 824 | [wikisource.org](https://wikisource.org/wiki/Category:Ахмет_Байтұрсынұлының_мысалдары) |
| 53 | Мысалдар («Қырық мысал») | Ахмет Байтұрсынұлы | төл | балалар өлеңі, мысал | 9 790 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/mysaldar__875) |
| 54 | Жатқа туылған бала | Сәуле Досжан | төл | қазіргі проза | 9 643 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/zatqa-tuylgan-bala__3308) |
| 55 | Қожанасыр хикаялары | Халық ауыз әдебиеті | төл | фольклор | 6 836 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/qozanasyr-xikaialary__1284) |
| 56 | Wikisource: Ахмет Байтұрсынұлының өлеңдері (28 мәтін) | Ахмет Байтұрсынұлының өлеңдері | төл | аралас | 6 197 | [wikisource.org](https://wikisource.org/wiki/Category:Ахмет_Байтұрсынұлының_өлеңдері) |
| 57 | Өлеңдер | Ахмет Байтұрсынұлы | төл | поэзия | 6 140 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/olender__874) |
| 58 | ertegiler.kz: қазақ авторлары (Әуезов, Есенберлин, Ә. Жүсіп) (7 ертегі) | Ілияс Есенберлин; Мұхтар Әуезов; Әдина Жүсіп | төл | қазіргі авторлық ертегі | 5 125 | [ertegiler.kz](https://ertegiler.kz/authors) |
| 59 | Балалар әлемі: мультфильмдер, жұмбақ, жаңылтпаш, мақал т.б. | balalaralemi.kz | төл | аралас | 3 170 | [balalaralemi.kz](https://balalaralemi.kz) |
| 60 | Апасының баласы | Камал Әлпейісова | төл | балалар әңгімесі | 2 780 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/apasynyn-balasy__2906) |
| 61 | Имандылық әңгімелері | Алма Қыраубаева | төл | балалар әңгімесі | 1 644 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/imandylyq-angimeleri__1273) |
| 62 | Мен – қазақтың баласы! | Алмат Исәділ | төл | балалар өлеңі, мысал | 1 461 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/men-qazaqtyn-balasy__1272) |
| 63 | Wikisource: Мағжан Жұмабаевтың өлеңдері (6 мәтін) | Мағжан Жұмабаевтың өлеңдері | төл | аралас | 694 | [wikisource.org](https://wikisource.org/wiki/Category:Мағжан_Жұмабаевтың_өлеңдері) |
| 64 | Аш бала еді көшелер | Сәкен Иманасов | төл | поэзия | 235 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/as-bala-edi-koseler__638) |
| 65 | Арғымақ күйші бала | Сәкен Иманасов | төл | поэзия | 198 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/argymaq-kuisi-bala__636) |
| 66 | Шөл, су ертегілері | — | төл (?) | қазіргі авторлық ертегі | 2 741 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/sol-su-ertegileri__1401) |
| 67 | Жәндіктер туралы ертегілер | — | төл (?) | қазіргі авторлық ертегі | 2 517 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/zandikter-turaly-ertegiler__1385) |
| 68 | Франкенштейн немесе заманауи Прометей | Мэри Шелли (аударма) | аударма | проза | 55 321 | — |
| 69 | Кішкентай ханзада | Антуан де Сент-Экзюпери (аударма) | аударма | ертегі | 11 965 | — |
| 70 | Ертегілер жинағы, 1-бөлім: орыс т.б. халық ертегілерінің аудармасы (Бауырсақ, Маша мен маймақ аю, Жеті лақ, Қызыл телпек…) | аударма | аударма | ертегі | 5 428 | — |
| 71 | Бейбіт өмірдің мәні | Пауло Коэльо (ағылшыншадан аударма, Д. Мәзен) | аударма | суретті кітап | 464 | — |
| 72 | ertegiler.kz: аударма ертегілер (орыс, Андерсен, Гримм, Перро, әлем халықтары) (126 ертегі) | Александр Сергеевич Пушкин; Антуан де Сент-Экзюпери; Антун Юсуф Ханна Дияб; Араб халық ертегілері; Ағайынды Гриммдер; Ағ | аударма | ертегі | 98 352 | [ertegiler.kz](https://ertegiler.kz/authors) |
| 73 | Вьетнам жазушыларының балаларға арналған шығармалары | аударма | аударма | проза | 81 940 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/vetnam-zazusylarynyn-balalarga-arnalgan-sygarmalary__1258) |
| 74 | Жұмбақ жер | Владимир Обручев (орысшадан аударма) | аударма | проза | 79 728 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/zumbaq-zer__1256) |
| 75 | Ертегілер (Ш. Перро) | Шарль Перро (аударма) | аударма | ертегі | 50 023 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/ertegiler__1267) |
| 76 | Өгей бала | Джеймс Гринвуд (аударма) | аударма | проза | 44 031 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/ogei-bala__1246) |
| 77 | Wikisource: аудармалар (О. Генри, Хемингуэй т.б.) (9 мәтін) | аударма | аударма | проза | 21 171 | [wikisource.org](https://wikisource.org/wiki/Category:аударма) |
| 78 | Шалқан (Маша мен аю, Бауырсақ т.б.) | орыс ертегілері, аударма | аударма | ертегі | 2 736 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/salqan__1398) |
| 79 | Робин Гудтың басынан кешкен қызықты оқиғалары | аударма | аударма | ертегі | 2 008 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/robin-gudtyn-basynan-kesken-qyzyqty-oqigalary__1394) |
| 80 | Мейірімді Кейт | ағылшын ертегісі, аударма | аударма | ертегі | 1 772 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/meiirimdi-keit__1386) |
| 81 | Мидас патша мен алтын жанасу | аударма | аударма | ертегі | 1 700 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/midas-patsa-men-altyn-zanasu__1387) |
| 82 | Теңізші Синдбад | араб ертегісі, аударма | аударма | ертегі | 1 688 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/tenizsi-sindbad__1406) |
| 83 | Шыны таудағы ханша | норвег ертегісі, аударма | аударма | ертегі | 1 512 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/syny-taudagy-xansa__1400) |
| 84 | Ұсқынсыз үйрек балапаны | Г.Х. Андерсен (аударма) | аударма | ертегі | 1 408 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/usqynsyz-uirek-balapany__1241) |
| 85 | Шошақай шелпек | америка ертегісі, аударма | аударма | ертегі | 1 196 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/sosaqai-selpek__1402) |
| 86 | Алтын шашты қыз бен үш аю | аударма | аударма | ертегі | 1 057 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/altyn-sasty-qyz-ben-us-aiu__1410) |
| 87 | Корей елінің халық ертегілері (кіріспе) | аударма | аударма | ертегі | 590 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/korei-elinin-xalyq-ertegileri__1108) |
| 88 | ertegiler.kz: сайт редакциясының ертегілері (авторы/шығу тегі белгісіз) (130 ертегі) | Ertegiler.kz | белгісіз | қазіргі авторлық ертегі | 74 449 | [ertegiler.kz](https://ertegiler.kz/authors) |
| 89 | ertegiler.kz: «Белгісіз» автор (аралас: аударма + жаңа мәтіндер) (1386 ертегі) | Белгісіз | белгісіз | қазіргі авторлық ертегі | 52 472 | [ertegiler.kz](https://ertegiler.kz/authors) |

## Екінші толқын: 155 кітап (тексеру тобы)

Бәрі adebiportal.kz ашық кітапханасынан, PDF-тен мәтінге айналдырылды. Сөз саны — файлдағы барлық сөз (алғы сөз, мазмұнымен қоса). Кейбір PDF-те кирилл әріптерінің орнында сырт пішіні бірдей латын әріптері тұрған (е, о, а, р, с) — санау алдында түзетілді. Фольклор тобының көбі — өлеңмен жазылған жыр томдары, сондықтан оны бірінші толқындағы қара сөзді фольклормен тікелей салыстыруға болмайды.

| № | Атауы | Авторы / құрастырушы | Түрі | Жанры | Сөз саны | Ашық дереккөз |
|---|---|---|---|---|---|---|
| 90 | Бақ пен сор | Ұзақбай Доспанбетов | төл | проза | 203 407 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4125) |
| 91 | Әди Шәріпов 1 том | Әди Шәріпов | төл | проза | 203 112 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2783) |
| 92 | Жәлменде би | Ұзақбай Доспанбетов | төл | проза | 196 739 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4063) |
| 93 | Жапандағы жалғыз үй | Сәкен Жүнісов | төл | проза | 181 684 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4111) |
| 94 | Мәңгітас | Тұрсынхан Зәкенұлы | төл | проза | 167 894 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3004) |
| 95 | Өмір белестері | Бақтығұл Ойшыбаев | төл | проза | 162 919 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4218) |
| 96 | Құныскерей | Марат Мәжитов | төл | проза | 156 586 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3007) |
| 97 | Абылайдың ақ туы. 1-том | Ұзақбай Доспанбетов | төл | проза | 154 689 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4054) |
| 98 | Төрт амал тіршілік | Қуандық Түменбай | төл | проза | 143 785 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3008) |
| 99 | Шуақты белес | Пернебай Дүйсенбин | төл | проза | 140 176 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2836) |
| 100 | Алдан Смайыл І том | Алдан Смайыл | төл | проза | 137 924 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3579) |
| 101 | Маңғыстау ақын-жазушыларының кітапханасы 21 том | Төлеуғалиев Бектұр | төл | проза | 137 570 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3019) |
| 102 | Көптомдық шығармалар жинағы 1-том | Ұзақбай Доспанбетов | төл | проза | 137 541 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4058) |
| 103 | Қызыл жолбарыс. 1-том | Ұзақбай Доспанбетов | төл | проза | 136 291 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4056) |
| 104 | Қанды жол | Ұзақбай Доспанбетов | төл | проза | 135 295 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4124) |
| 105 | Сәкен Жүнісов. 3-том | Сәкен Жүнісов | төл | проза | 122 884 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3087) |
| 106 | Қызыл жолбарыс. 2-том | Ұзақбай Доспанбетов | төл | проза | 115 998 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4057) |
| 107 | Нұрдәулет Ақыш. Таңдамалы шығармалары | Нұрдәулет Ақыш | төл | проза | 115 601 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3076) |
| 108 | «Жас тұлпар» дүбірі. Азаттық аңсаған Сарыарқа. Қашқын суыр | Әміржан Әлпейісов | төл | проза | 114 871 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4046) |
| 109 | Таудан мен жаратылғам | Мәмесейіт Тұрлыбек | төл | проза | 114 653 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__597) |
| 110 | Сәкен Жүнісов. 2-том | Сәкен Жүнісов | төл | проза | 113 150 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3085) |
| 111 | Ақан сері | Сәкен Жүнісов | төл | проза | 113 028 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4110) |
| 112 | Қажығали Мұханбетқалиұлы шығармалары 1 том | Қажығали Мұханбетқалиұлы | төл | проза | 109 570 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3595) |
| 113 | Құлыяс Табыл І том | Табыл Құлыяс | төл | проза | 105 515 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3591) |
| 114 | Оралхан Бөкей Шығармалары 5 том | Оралхан Бөкей | төл | проза | 103 358 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2848) |
| 115 | Медеу Сәрсекенің шығармалары IІІ том | Медеу Сәрсеке | төл | проза | 99 099 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1002) |
| 116 | Маңғыстау ақын-жазушыларының кітапханасы 6 том | Әбіш Кекілбайұлы | төл | проза | 98 707 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3040) |
| 117 | Көркем телесериал хикаялары | Баянғали Әлімжанов | төл | проза | 98 574 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4213) |
| 118 | Адамшылық жолы | Баянғали Әлімжанов | төл | проза | 97 778 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4205) |
| 119 | Баянғали Әлімжанов 16-том | Баянғали Әлімжанов | төл | проза | 96 175 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4098) |
| 120 | Жоқ іздеуші жан | Серік Нұғыман | төл | проза | 96 019 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2742) |
| 121 | Рух жанартауы | Ғалым Әріп | төл | проза | 92 605 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4018) |
| 122 | Баянғали Әлімжановтың шығармалары 3-том | Баянғали Әлімжанов | төл | проза | 90 993 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3588) |
| 123 | Аран | Көсемәлі Сәттібайұлы | төл | проза | 89 600 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2724) |
| 124 | Арқаның Бетбақ деген даласы бар | — | төл | проза | 88 362 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4099) |
| 125 | Кемел Тоқаев шығармалары 2 том | Кемел Тоқаев | төл | проза | 88 268 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4146) |
| 126 | Сәкен Жүнісов. 1-том | Сәкен Жүнісов | төл | проза | 87 704 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3084) |
| 127 | Қара тұйғын | Жұмәділ Маман | төл | проза | 84 492 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3761) |
| 128 | Құлпытастың көз жасы | Жабал Ерғалиев | төл | проза | 83 914 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3050) |
| 129 | Көгалдайдың көкшақпағы | Естай Мырзахметов | төл | проза | 83 706 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4116) |
| 130 | Аңыздың ақыры | Әбіш Кекілбайұлы | төл | проза | 79 819 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__825) |
| 131 | Ілияс Омаров | Сарбас Ақтаев | төл | проза | 77 165 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2786) |
| 132 | Қанкешу | Төлеген Қажыбай | төл | проза | 74 311 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4112) |
| 133 | Жолда қалған таяқ | Естай Мырзахметов | төл | проза | 73 855 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4117) |
| 134 | Шығармалары 5 том | Тәкен Әлімқұлов | төл | проза | 73 658 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__967) |
| 135 | Ағаш ат | Сейітқұл Оспанов | төл | проза | 73 403 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4012) |
| 136 | Тілеп алған қасірет | Батыр Дәлелбек | төл | проза | 73 336 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3772) |
| 137 | Бір махаббат баяны | Шәрбану Бейсенова | төл | проза | 72 871 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2963) |
| 138 | Алғашқы сапар | Нығмет Ғабдуллин | төл | проза | 72 869 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4107) |
| 139 | Қызыл жебе | Шерхан Мұртаза | төл | проза | 72 433 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4187) |
| 140 | Тайталас | Мәди Хасенов | төл | проза | 71 933 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4108) |
| 141 | Шығармалары 4 том | Тәкен Әлімқұлов | төл | проза | 70 856 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__966) |
| 142 | Үлкен үйдегі үрей | Сәуле Досжан | төл | проза | 70 634 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2811) |
| 143 | Ескі арба | Жабал Ерғалиев | төл | проза | 69 846 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3049) |
| 144 | Тағылым | Икрам Адырбеков | төл | проза | 69 745 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4150) |
| 145 | Тәкен Әлімқұлов 1-том | Тәкен Әлімқұлов | төл | проза | 69 149 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__963) |
| 146 | Өмірдің сегіз сәті | Доқтырхан Тұрлыбек | төл | проза | 67 771 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3482) |
| 147 | Сейіт-Қасым Байбеков. Гүн ата | — | төл | проза | 67 578 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4194) |
| 148 | Жападан-жалғыз | Мағира Қожахметова | төл | проза | 67 526 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4115) |
| 149 | Боғда | Ахмет Жүнісов | төл | проза | 67 379 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4153) |
| 150 | Ажалын жоғалтқан адам | Сайлау Байбосын | төл | проза | 66 662 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4226) |
| 151 | Маңғыстау ақын-жазушыларының кітапханасы 8 том | Айтуар Өтегенов | төл | проза | 66 415 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3042) |
| 152 | Қызыл жебе | Шерхан Мұртаза | төл | проза | 65 876 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4186) |
| 153 | Ескі қоныстағы ел | Өріс Яшүкірқызы | төл | проза | 64 353 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3484) |
| 154 | Қуандық Түменбай. 5-том | Қуандық Түменбаев | төл | проза | 64 330 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3416) |
| 155 | Қуандық Түменбай. 3-том | Қуандық Түменбаев | төл | проза | 63 453 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3419) |
| 156 | Қуандық Түменбаев. 4-том | Қуандық Түменбаев | төл | проза | 63 402 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3418) |
| 157 | Туған үйдің түтіні | Жанайдар Мусин | төл | проза | 60 953 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4100) |
| 158 | Дала қоңырауы | Елжас Бекенов | төл | проза | 60 034 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4113) |
| 159 | Ақшаттың суы мөп-мөлдір | Серік Үсен | төл | проза | 60 017 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3342) |
| 160 | Бозқырау | Зархум Баймерген | төл | проза | 59 635 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4235) |
| 161 | Төрт таған | Баймұрат Азнабаев | төл | проза | 58 111 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4118) |
| 162 | Тахауи Ахтанов 6-том | Тахауи Ахтанов | төл | проза | 57 436 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3462) |
| 163 | АЛТАЙ БАЛЛАДАСЫ | Асқар Алтай | төл | проза | 56 979 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4004) |
| 164 | Алтын құс | Ілияс Есенберлин | төл | проза | 54 777 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4102) |
| 165 | Ызғырық соққан жыл Том 1 | Шәкен Күмісбайұлы | төл | проза | 53 169 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1375) |
| 166 | Тағдыр мен тағылым | — | төл | проза | 52 967 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4129) |
| 167 | Өнерім - өмірім | Кәрім  Жұмағалиев | төл | проза | 52 762 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3753) |
| 168 | Келбет | Шілдебай Қабыл | төл | проза | 48 175 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4169) |
| 169 | Өмір өткелдері | Шайхан Жандаев | төл | проза | 46 376 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2746) |
| 170 | Алабұға аулаған күн | Толымбек Әбдірайым | төл | проза | 45 741 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1124) |
| 171 | Махаббат мейрамы | Ілияс Есенберлин | төл | проза | 42 693 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4103) |
| 172 | Өлгендер қайтып келеді | Айзат Рақыш | төл | проза | 40 257 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4036) |
| 173 | Мұз үстіндегі қызғалдақ | Айзат Рақыш | төл | проза | 39 824 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4038) |
| 174 | Cүйесің жүрек, күйесің... | Алғадай  Әбілғазыұлы | төл | проза | 36 433 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3493) |
| 175 | Қанат Тілеухан. Қараштың әңгімелері | Қанат Тілеухан | төл | проза | 35 995 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4001) |
| 176 | Сыбызғы сарыны | Ермұрат Зейіпхан | төл | проза | 30 297 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3759) |
| 177 | Өрімтал | Бейбіт Қойшыбаев | төл | проза | 29 121 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1271) |
| 178 | Жүрек пернесі | Ілия Жақанов | төл | эссе, естелік | 195 097 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3726) |
| 179 | «Сөйле десең, сөйлейін» | Көпен Әмірбек | төл | эссе, естелік | 160 585 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3731) |
| 180 | Өмір тағылымдары... | Серік Қирабаев | төл | эссе, естелік | 153 179 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3593) |
| 181 | Қайталанбас қас қағым...  Том 2 | Жанбота Досан | төл | эссе, естелік | 151 484 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3592) |
| 182 | Тарланбоз | Дүкенбай Досжан | төл | эссе, естелік | 145 015 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3724) |
| 183 | Әнші Әміре | Якуда Амандықов | төл | эссе, естелік | 119 653 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2735) |
| 184 | Ер Жәуке мінбегенмен алтын таққа | Жұмабек Кенжалин | төл | эссе, естелік | 119 331 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__583) |
| 185 | Ақиреттік аманат | Қорғанбек Аманжолов | төл | эссе, естелік | 118 471 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2787) |
| 186 | Оспан | Жәди Шәкенұлы | төл | эссе, естелік | 118 374 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3770) |
| 187 | Жүрген жолда қалған із | Жақып Мамадияр | төл | эссе, естелік | 117 783 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3711) |
| 188 | Ой өріс | Сейіт Қасқабасов | төл | эссе, естелік | 111 901 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3227) |
| 189 | Жақсы көру | Әлпейісова Камал | төл | эссе, естелік | 108 338 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3357) |
| 190 | Дарасөз | Құлбек Ергөбек | төл | эссе, естелік | 107 888 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3634) |
| 191 | Аққуды атпас болар | Қабдеш Жұмаділов | төл | эссе, естелік | 101 458 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3728) |
| 192 | Нұртас Оңдасынов туралы естеліктер | Гүлсім Оразалықызы | төл | эссе, естелік | 100 848 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4182) |
| 193 | Шығармалары 5 том | Сафуан Шаймерденов | төл | эссе, естелік | 99 121 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__892) |
| 194 | Шығармалары 5 том | Сырбай Мәуленов | төл | эссе, естелік | 96 383 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__903) |
| 195 | Абылайдың ақ жолы | Сарбас Ақтаев | төл | эссе, естелік | 95 982 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4109) |
| 196 | Мәжнүн жүрек | Айгүл Кемелбаева | төл | эссе, естелік | 95 103 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2860) |
| 197 | Көптомдық шығармалар жинағы 5 том | Тұрсынбек Кәкішев | төл | эссе, естелік | 91 615 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2844) |
| 198 | Көптомдық шығармалар жинағы 4 том | Тұрсынбек Кәкішев | төл | эссе, естелік | 91 527 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2843) |
| 199 | Егемендік лебі ел мен жер | Нұртөре Жүсіп | төл | эссе, естелік | 90 651 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2730) |
| 200 | Өмір өрінде | Тұрсын Әбдуәли | төл | эссе, естелік | 90 484 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2799) |
| 201 | Ешкім білмейтін айла | Зәкір Асабаев | төл | эссе, естелік | 90 256 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3716) |
| 202 | Кемел Тоқаев шығармалары 5 том | Кемел Тоқаев | төл | эссе, естелік | 87 231 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4143) |
| 203 | Дәуір дүлдүлдері | Орынбасар Дөңқабақ | төл | эссе, естелік | 86 998 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3327) |
| 204 | Шәмші Қалдаяқов – ән патшасы | Әкімқұлов Еркінбай | төл | эссе, естелік | 81 766 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__598) |
| 205 | Таңдамалы | Әлібек Асқаров | төл | эссе, естелік | 75 998 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3359) |
| 206 | Қызыл сызық | Қорғанбек Аманжолов | төл | эссе, естелік | 73 283 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4105) |
| 207 | Тұлғалар тағылымы | Әділғазы Қайырбеков | төл | эссе, естелік | 69 651 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3382) |
| 208 | Әлқисса | Дәурен Қуат | төл | эссе, естелік | 68 122 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3723) |
| 209 | Біртуар: Академик Евней Бөкетов туралы естеліктер | Қ.А. Бөкетов | төл | эссе, естелік | 65 215 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2733) |
| 210 | Өз елім – өзегім | Уахап Қыдырханұлы | төл | эссе, естелік | 59 505 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3782) |
| 211 | Солай болған | Нұртөре Жүсіп | төл | эссе, естелік | 53 490 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__2807) |
| 212 | Атақты айтқыштар | Ермахан Шайхыұлы | төл | эссе, естелік | 40 054 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4081) |
| 213 | Мырзашөлге сапар | Мылтықбай Ерімбетов | төл | эссе, естелік | 35 784 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4035) |
| 214 | Бабалар сөзі 83 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 117 593 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__521) |
| 215 | Бабалар сөзі 84 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 114 800 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__522) |
| 216 | Бабалар сөзі 96 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 107 734 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__945) |
| 217 | Бабалар сөзі 94 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 94 153 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__943) |
| 218 | Бабалар сөзі 93 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 71 133 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__942) |
| 219 | Бабалар сөзі 90 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 67 243 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__528) |
| 220 | Бабалар сөзі 91 том | Жақан  Д. | төл | фольклор (жыр, аңыз, айтыс) | 65 726 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__936) |
| 221 | Бабалар сөзі 81 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 61 816 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__519) |
| 222 | Бабалар сөзі 82 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 61 068 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__520) |
| 223 | Түркі аңыздары мен әпсаналары | — | төл | фольклор (жыр, аңыз, айтыс) | 59 752 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3129) |
| 224 | Бабалар сөзі 99 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 57 773 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__950) |
| 225 | Бабалар сөзі 66 том | Серікбай Қосан | төл | фольклор (жыр, аңыз, айтыс) | 54 769 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__736) |
| 226 | Бабалар сөзі 100 том | Әлбеков Тоқтар | төл | фольклор (жыр, аңыз, айтыс) | 52 311 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__952) |
| 227 | Катарина Блюмнің арынан айырылуы | Генрих Бёлль | аударма | проза | 157 164 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1508) |
| 228 | Бәлелі батпақ  Антуан мырзаның айыбы | Жорж Санд | аударма | проза | 148 861 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1461) |
| 229 | Естеліктен ескен леп | Валерий Поволяев | аударма | проза | 125 248 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__549) |
| 230 | Теңіз қорқауы | — | аударма | проза | 96 259 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4188) |
| 231 | Хикаяттар. Әңгімелер | Габриель Гарсиа Маркес | аударма | проза | 84 531 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1684) |
| 232 | Гекльберри Финнің басынан кешкендері | Марк Твен | аударма | проза | 77 430 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1252) |
| 233 | Қызығы мол сол жылдар | Эрнест Хемингуэй | аударма | проза | 73 442 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1437) |
| 234 | Томпыш Өмір | Ги де Мопассан | аударма | проза | 72 468 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1439) |
| 235 | Асқар таулар аңызы | Эдгар По | аударма | проза | 70 533 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1436) |
| 236 | Ғажайып жаз  Ай мен алау | Чезаре Павезе | аударма | проза | 68 627 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1435) |
| 237 | Крейцер сонатасы  Әзәзіл | Лев Толстой | аударма | проза | 68 103 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1446) |
| 238 | Оба | Альбер Камю | аударма | проза | 67 255 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1431) |
| 239 | Дерсу узала | — | аударма | проза | 66 727 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1255) |
| 240 | Ғаламат жұт шежіресі | Валерий Михайлов | аударма | проза | 66 221 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3124) |
| 241 | Періштелер | Алтантуяагийн Пүрэвмаа | аударма | проза | 55 167 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__4190) |
| 242 | Том Сойердің басынан кешкендері | Марк Твен | аударма | проза | 53 939 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1253) |
| 243 | Менің генералым | Альберт Лиханов | аударма | проза | 51 899 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__3224) |
| 244 | Сенбіден кейінгі күн | Габриель Гарсиа Маркес | аударма | проза | 43 451 | [adebiportal.kz](https://adebiportal.kz/kz/books/view/x__1438) |
