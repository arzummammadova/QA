# QA müsahibə sualları və cavabları

Dərs 1–3-də verilmiş müsahibə sualları cavabları ilə. Dərs 1-də 21 dekabr 2026-da çatda yenilənmiş cavablar istifadə olunub.

---

## Dərs 1. QA nədir?

### 1. QA, QC və testing arasında fərq nədir?
Ümumi anlayış **QM** (Quality Management) iki hissəyə bölünür: **QA** və **QC**.
- **QA (Quality Assurance)** prosesə yönəlib: iş prosesini elə qururuq və yaxşılaşdırırıq ki, bug ümumiyyətlə yaranmasın (preventiv yanaşma).
- **QC (Quality Control)** hazır məhsula yönəlib: yazılmış kodda və məhsulda bug-ları tapıb keyfiyyətə nəzarət etməkdir.
- **Testing** QC-nin içindəki əsas fəaliyyətdir: proqramı işə salıb gözlənilən nəticə ilə müqayisə etmək. Bunu əsasən QA edir, bəzi səviyyələrdə developerlər də (məsələn, unit test).

### 2. Error, defect və failure arasında fərq nədir?
- **Error**: developerin (insanın) etdiyi səhvdir. Məsələn, diqqətsizlikdən səhv məntiq düşünmək.
- **Defect (Bug)**: həmin səhvin kodda yazılmış halıdır. Məsələn, `filter` əvəzinə bütün siyahını silən kod sətri.
- **Failure**: o kod işə düşəndə istifadəçinin ekranda gördüyü yanlış nəticədir. Məsələn, 1 taskı silmək istəyəndə bütün siyahının boşalması.

Qeyd: "PR yoxlanmayıb, tələsilib" kimi əsas səbəblər **root cause** adlanır, failure deyil.

### 3. Root cause analysis niyə vacibdir?
Təkcə bir bug-ı düzəltmək kifayət deyil. Root cause analysis defectin **əslində niyə yarandığını** (məsələn, qeyri-aydın tələb, code review çatışmazlığı) tapmaq və **gələcəkdə eyni cür bug-ların təkrarlanmasının qarşısını almaq** üçün vacibdir.

### 4. 7 testləmə prinsipini sadala və birini nümunə ilə izah et.
1. Test bug-ın olduğunu göstərir, olmadığını sübut etmir (0 bug zəmanəti yoxdur).
2. Hər şeyi tam (exhaustive) test etmək mümkün deyil.
3. Erkən test vaxta və pula qənaət edir (shift-left).
4. Bug-lar adətən az sayda modulda cəmlənir (defect clustering, 80/20).
5. Eyni testlər zamanla köhnəlir (tests wear out / pesticide paradox).
6. Test kontekstdən asılıdır (bank tətbiqi ilə adi sayt eyni cür test olunmur).
7. Bugsız olmaq məhsulun uğurlu olması demək deyil (absence-of-defects fallacy).

*Nümunə (4-cü prinsip):* Onlayn mağazada bug-ların çoxu ödəniş və səbət modulunda çıxırsa, növbəti release-də daha çox test vaxtını həmin modullara ayırırıq.

### 5. Pesticide paradox nədir və necə mübarizə aparırsan?
Eyni test case-ləri və eyni datanı təkrar-təkrar işlətsək, zamanla yeni bug-ları tuta bilmirik. Bununla mübarizə üçün test case-ləri və test datasını vaxtaşırı yeniləyirik, yeni ssenarilər və **exploratory testing** əlavə edirik. Köhnə testləri isə regression üçün saxlayırıq.

### 6. Bütün testlər keçibsə, məhsul release üçün hazırdırmı?
Tək başına yox. 1-ci prinsipə görə testlərin keçməsi "0 bug var" demək deyil. Release qərarı üçün əlavə baxmaq lazımdır: tələblər tam örtülübmü (coverage), açıq kritik bug qalmayıbmı, risklər qəbul ediləndirmi və məhsul istifadəçi ehtiyaclarına cavab verirmi?

### 7. Testing və debugging arasında fərq nədir?
- **Testing**: proqramda bug / failure-ı **tapmaq** prosesidir (əsasən QA edir).
- **Debugging**: tapılan bug-ın kodun harasında və niyə yarandığını **araşdırıb düzəltmək** prosesidir (developer edir).

### 8. Niyə developer öz kodunu test etsə kifayət deyil?
Developer öz yazdığı koda "işləyir" gözü ilə baxır (confirmation bias, öz səhvini görmək çətin olur). QA isə kənardan, tənqidi və son istifadəçi gözü ilə baxır; təkcə kodun işləməsini yox, gözlənilməz ssenariləri, edge case-ləri və məhsulun istifadəçi üçün nə qədər düzgün işlədiyini yoxlayır.

### 9. QA mühəndisi kimi gündəlik işin necə görünür?
1. Səhər gecədən işləyən CI/CD pipeline və avtomatik test nəticələrinə baxmaq, qırılan testləri analiz etmək.
2. Agile komandada daily standup görüşündə iştirak etmək (status, bloklayan bug-lar).
3. Yeni feature-lərin tələblərini (user story, acceptance criteria) oxumaq, sualları dəqiqləşdirmək.
4. Test case yazmaq, manual / exploratory və ya automation testləri icra etmək.
5. Tapılan bug-ları Jira-da ətraflı yazmaq, düzəldilənləri retest və regression etmək.

### 10. Front-end developerdən QA-ya niyə keçirsən?
Kod yazarkən özümdə gördüm ki, məni ən çox cəlb edən hissə məhsulun keyfiyyəti, sistemin düzgün işləməsi və istifadəçiyə problemsiz çatmasıdır. Üstəlik frontend təcrübəm mənə böyük üstünlük verir: DOM, API, Network, DevTools və kodu yaxşı başa düşdüyüm üçün həm bug-ların kökünü tez tapıram, həm də Playwright / Selenium kimi automation testləri rahat yaza bilirəm.

---

## Dərs 2. SDLC, Agile və Scrum

*Bu suallar dərs 2 materialındakı müsahibə suallarıdır. Çatda ayrıca müsahibə sessiyası kimi keçilməyib.*

### 1. SDLC nədir və testləmə ona necə təsir edir?
SDLC proqramın tələblərdən dəstəyə qədər keçdiyi mərhələlərin modelidir. Seçilən model testin vaxtını, həcmini, sənədləşmə səviyyəsini və automation ehtiyacını müəyyən edir: Waterfall-da test sonda, Agile-da isə hər sprintdə davamlı aparılır.

### 2. V-model-in Waterfall-dan üstünlüyü nədir?
Hər development mərhələsinə uyğun test səviyyəsi var və test dizaynı erkən başlayır. Məsələn, acceptance testləri biznes tələbləri mərhələsində planlaşdırılır. Bu, tələblərdəki defectləri erkən tapmağa imkan verir. Amma o da ardıcıldır və dəyişikliklərə zəif uyğunlaşır.

### 3. Agile Manifesto-nun dəyərlərini de.
- İnsanlar və ünsiyyət, proseslər və alətlərdən daha dəyərlidir.
- İşləyən proqram, hərtərəfli sənədləşmədən daha dəyərlidir.
- Müştəri ilə əməkdaşlıq, müqavilə danışıqlarından daha dəyərlidir.
- Dəyişikliyə cavab vermək, plana əməl etməkdən daha dəyərlidir.

Sağ tərəf də vacibdir, sadəcə sol tərəf prioritetdir.

### 4. Scrum-da hansı rollar var və tester haradadır?
Product Owner, Scrum Master və Developers. Scrum Guide-da ayrıca tester rolu yoxdur: QA Developers-in bir hissəsidir, çünki Developers Increment yaratmaq üçün lazım olan bütün peşəkarlardır və keyfiyyət bütün komandanın məsuliyyətidir.

### 5. Scrum event-lərini sadala və QA-nın hər birindəki rolunu izah et.
Sprint, Sprint Planning (test səyini qiymətləndirirəm), Daily Scrum (test statusu və blokerlər), Sprint Review (keyfiyyət statusu, demo), Retrospective (test prosesinin yaxşılaşdırılması). Əlavə olaraq refinement-də acceptance criteria və edge case-ləri qaldırıram.

### 6. Definition of Ready və Definition of Done fərqi nədir?
DoR story-nin sprintə götürülməyə hazır olma şərtləridir (aydın acceptance criteria, dizayn, asılılıqlar). DoD isə işin bitmiş sayılması üçün ümumi standartdır (review, testlər, bug yoxdur, deploy). DoD Scrum Guide-da rəsmi commitment-dir, DoR isə komanda praktikasıdır.

### 7. Acceptance criteria ilə DoD eynidirmi?
Xeyr. Acceptance criteria konkret story-nin funksional şərtləridir; DoD bütün story-lərə tətbiq olunan keyfiyyət standartıdır. Story həm öz acceptance criteria-sını, həm də DoD-u ödəməlidir.

### 8. Story point nədir, niyə saat yox?
Story point həcm, mürəkkəblik və qeyri-müəyyənliyin nisbi ölçüsüdür. İnsanlar mütləq vaxtı pis, nisbi ölçünü daha yaxşı qiymətləndirir; həm də fərqli təcrübəli üzvlər eyni story-yə fərqli saat sərf edir. Velocity ilə birlikdə planlaşdırmaya kömək edir. QA kimi test səyinin də qiymətləndirməyə daxil olmasına çalışıram.

### 9. Kanban və Scrum arasında fərq nədir?
Scrum sabit sprintlər, rollar və event-lərlə işləyir; Kanban isə davamlı axın və WIP limitləri ilə. Kanban dəstək və bug axını üçün, Scrum məhsul inkişafı üçün daha uyğundur. Kanban-da QA "In testing" sütununun darboğaza çevrilməsini WIP limiti ilə görür.

### 10. Shift-left nədir? Konkret nümunə ver.
Testləmənin SDLC-də daha erkən aparılmasıdır. Məsələn, refinement-də köçürmə story-sində "maksimum məbləğ nə qədərdir?" sualını verib tələbdəki boşluğu kod yazılmadan tapmaq; və ya CI-da hər PR-da smoke testlərin işləməsi.

### 11. Sprintin son günü 5 story "Ready for QA" vəziyyətinə gəlibsə, nə edərsən?
Riskə görə prioritetləşdirərdim, Sprint Goal üçün kritik story-ləri əvvəl test edərdim, developerləri testə cəlb edərdim (whole team), bitməyənləri "Done" saymazdım, çünki DoD-dan güzəştə getmirik. Retro-da isə səbəbi (mini-waterfall) qaldırıb WIP limiti və daha kiçik story-lər təklif edərdim.

### 12. Sprint ərzində PO yeni təcili tələb gətirsə, nə olar?
Sprint Goal-u təhlükəyə salan dəyişiklik edilmir. Developers PO ilə Sprint Backlog-un əhatəsini müzakirə edə bilər; təcili iş varsa, nəyinsə çıxarılması müzakirə olunur. Sprint Goal köhnəlibsə, yalnız PO sprinti ləğv edə bilər.

---

## Dərs 3. STLC

### Çatda keçilən suallar

#### 1. STLC nədir və onun ilk mərhələsi hansıdır?
STLC (Software Testing Life Cycle) testləmənin addım-addım aparılmasıdır. SDLC bütün məhsulun həyat dövrüdür, STLC isə onun içində testə aid hissədir. İlk mərhələ **requirement analysis**-dir (çox adam səhvən test planning deyir).

Mərhələlər: requirement analysis → test planning → test case development → test environment setup → test execution → test cycle closure.

#### 2. Entry criteria ilə exit criteria arasındakı fərq nədir?
**Entry criteria** Definition of Ready kimidir: işə başlamazdan əvvəl nələrin hazır olmalı olduğunu deyir (məsələn, mühit hazırdır, test case-lər yazılıb). **Exit criteria** iş bitəndən sonra edilən addımlar deyil, işin **bitmiş sayılması üçün** ödənməli şərtlərdir, yəni Definition of Done kimidir. Məsələn, planlaşdırılmış testlər icra olunub və açıq kritik bug qalmayıb.

#### 3. Severity ilə priority arasındakı fərq nədir?
**Severity** bug-ın sistemə nə qədər ziyan verdiyidir, adətən QA təyin edir. **Priority** onun nə qədər tez düzəldilməli olduğudur, adətən Product Owner və ya biznes tərəfi təyin edir.

Nümunə (low severity + high priority): bankın ana səhifəsində loqonun və ya bank adının səhv göstərilməsi. Funksiya pozulmayıb, amma reputasiya üçün dərhal düzəlməlidir.

#### 4. RTM nədir və nə üçün lazımdır?
RTM (Requirements Traceability Matrix) tələblərlə test case-ləri birləşdirən cədvəldir. Hər tələbin test olunub-olunmadığını göstərir. Tələb dəyişəndə hansı testlərin yenilənməli olduğunu da tez tapmağa kömək edir.

### Dərs 3 materialındakı digər müsahibə sualları

*Bu suallar dərs 3 faylındadır, çatda ayrıca verilməyib.*

#### 5. SDLC ilə STLC arasında fərq nədir?
SDLC bütün məhsulun inkişaf həyat dövrüdür; STLC onun içində testləməyə aid hissədir. STLC SDLC ilə paralel gedir: tələb mərhələsində QA artıq requirement analysis edir.

#### 6. Test plan ilə test strategy arasında fərq nədir?
Test strategy daha ümumi, təşkilat və ya layihə səviyyəsində yanaşmadır (hansı səviyyələr, tiplər, alətlər, automation yanaşması). Test plan konkret layihə / release üçündür: əhatə, cədvəl, resurslar, risklər, entry / exit criteria. Strategy "necə test edirik", plan "bu release-də nəyi, kim, nə vaxt" sualına cavab verir.

#### 7. Defect life cycle-ı izah et.
New → Assigned → Open → Fixed → Retest → Closed. Retest uğursuz olarsa Reopened. Triage zamanı Rejected (defect deyil), Duplicate və ya Deferred (növbəti release-ə) ola bilər. Dəqiq statuslar alətə və komandaya görə dəyişir.

#### 8. Developer bug-ı "not reproducible" deyib bağlayırsa, nə edirsən?
Mühiti, build versiyasını, test data-nı və addımları yenidən yoxlayıram; video, console / network log, HAR əlavə edirəm; mümkünsə developerlə birgə ekranda təkrarlayıram. Fərq mühitdədirsə (brauzer, cache, rol), bunu report-a yazıram. Təkrarlana bilməyən intermittent bug-ları da tezliyi ilə qeyd edirəm.

#### 9. Test environment hazır deyilsə, test icrasına başlaya bilərikmi?
Rəsmi olaraq yox: bu, entry criteria-nın pozulmasıdır və nəticələr etibarsız olar. Amma vaxtı səmərəli istifadə edirəm: test case və data hazırlığı, API mock-larla erkən test, statik test. Riski test lead / PO-ya bildirirəm.

#### 10. Testləməni nə vaxt dayandırmaq olar?
Exit criteria ödəniləndə: planlaşdırılmış coverage əldə olunub, kritik defectlər bağlanıb, pass rate həddə çatıb, qalıq risk stakeholder-lər tərəfindən qəbul olunub. Vaxt və ya büdcənin bitməsi də qərar ola bilər, amma yalnız qalıq risklər açıq bildirilib qəbul edildikdə.

#### 11. Test closure-də hansı metrikləri təqdim edirsən?
İcra olunan / planlaşdırılmış testlər, pass / fail / blocked faizi, severity-yə görə defectlər, açıq defectlər və qalıq risklər, requirement coverage, defect leakage (production-a keçən bug-lar), plana nisbətən sapmalar və lessons learned.
