# Dərs 2. Müsahibə sualları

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
