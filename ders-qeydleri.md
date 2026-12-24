# QA dərsləri: qısa qeydlər (Dərs 1–3)

Bu faylda indiyə qədər keçdiyimiz QA dərslərinin qısa xülasəsi var: Dərs 1, Dərs 2 və Dərs 3.

---

## Dərs 1. QA nədir?

**Testləmə** proqramın keyfiyyətini qiymətləndirmək və istifadə zamanı xəta (failure) riskini azaltmaq üçün görülən işlərin hamısıdır. Testləmə təkcə düymələri basmaq deyil: tələbləri oxumaq, plan qurmaq, test case yazmaq, icra etmək və nəticəni bildirmək də bura daxildir.

### QA, QC və Testing
Ümumi anlayış **QM (Quality Management)** iki hissəyə bölünür: QA və QC.
- **QA (Quality Assurance)**: prosesə yönəlib. Prosesi elə qurur ki, bug yaranmasın. Məsələn: standartlar, kod review qaydası, Definition of Done.
- **QC (Quality Control)**: məhsula yönəlib. Hazır məhsulda bug-ları tapır.
- **Testing**: QC-nin əsas hissəsidir, proqramı işlədib yoxlamaqdır.

### Error → Defect → Failure
- **Root cause (kök səbəb)**: səhvin niyə baş verdiyinin ən əsas səbəbi (məsələn, tələb aydın yazılmayıb).
- **Error**: insanın etdiyi səhv (developer səhv məntiq düşünür).
- **Defect (Bug)**: o səhvin kodda yazılmış halı.
- **Failure**: kod işləyəndə istifadəçinin gördüyü səhv nəticə.
- Hər defect failure yaratmır: səhv kod heç işə düşmürsə, defect var, amma failure yoxdur.

### Testing və debugging
- **Testing**: bug-ı / failure-ı tapır (əsasən QA edir).
- **Debugging**: bug-ın səbəbini tapıb düzəldir (developer edir). Sonra QA həmin bug-ı yenidən yoxlayır (retest).

### ISTQB-nin 7 testləmə prinsipi
1. Test bug-ın olduğunu göstərir, olmadığını sübut etmir.
2. Hər şeyi tam (exhaustive) test etmək mümkün deyil.
3. Erkən test vaxta və pula qənaət edir (shift-left).
4. Bug-lar az sayda modulda toplanır (defect clustering).
5. Eyni testlər zamanla köhnəlir (pesticide paradox / tests wear out).
6. Test kontekstdən asılıdır (bank tətbiqi ilə adi sayt eyni cür test olunmur).
7. Bugsız olmaq məhsulun uğurlu olması demək deyil (absence-of-defects fallacy).

### Faydalı sözlər
- **Stakeholder**: layihənin nəticəsində marağı olan hər kəs (müştəri, PO, komanda, istifadəçilər).
- **Release**: proqramın yeni versiyasının canlıya (production) çıxması.
- **Hotfix**: canlıda çıxan kritik bug-ın təcili düzəldilməsi.
- **Rollback**: problemi olan versiyadan əvvəlki işlək versiyaya qayıtmaq.

---

## Dərs 2. SDLC, Agile və Scrum

### SDLC nədir?
**SDLC (Software Development Life Cycle)** proqramın ideyadan canlıya çıxana və dəstəyinə qədər keçdiyi mərhələlərdir: tələblər → dizayn → kodlaşdırma → testləmə → yerləşdirmə → dəstək.

### Modellər
- **Waterfall (şəlalə)**: mərhələlər ardıcıl gedir. Test ən sonda başlayır, ona görə bug gec tapılır və düzəltmək bahalaşır.
- **V-model**: Waterfall-un təkmilləşmiş forması. Hər hazırlıq mərhələsinin qarşısında bir test səviyyəsi var. Test planı erkən hazırlanır.
- **Iterative**: məhsul təkrarlanan dövrlərlə yaxşılaşdırılır.
- **Incremental**: məhsul hissə-hissə qurulur, hər hissə yeni işlək funksiya əlavə edir. Hissələr artdıqca köhnələrin pozulmadığını yoxlamaq (regression) lazım olur.

### Agile Manifesto-nun 4 dəyəri
1. İnsanlar və ünsiyyət, proses və alətlərdən daha vacibdir.
2. İşləyən proqram, uzun sənədlərdən daha vacibdir.
3. Müştəri ilə əməkdaşlıq, müqavilə danışıqlarından daha vacibdir.
4. Dəyişikliyə uyğunlaşmaq, plana əməl etməkdən daha vacibdir.

Müsahibə tələsi: "Agile-da sənədləşmə yoxdur" demək səhvdir. Sənədləşmə var, sadəcə lazım olan qədər.

### Scrum rolları
- **Product Owner**: məhsulun nə olacağına qərar verir, Product Backlog-u idarə edir.
- **Scrum Master**: komandanın Scrum-u düzgün işlətməsinə kömək edir, maneələri aradan qaldırır.
- **Developers**: işlək hissə yaradan bütün peşəkarlardır. QA da bura daxildir, Scrum-da ayrıca "tester" rolu yoxdur.

### Scrum artefaktları
- **Product Backlog**: məhsul üçün lazım olan hər şeyin sıralı siyahısı.
- **Sprint Backlog**: bu sprint üçün seçilmiş işlər.
- **Increment**: sprintin sonunda hazır, yoxlanmış işlək hissə.

### Scrum event-ləri
- **Sprint**: 1 aydan çox olmayan dövr, çox vaxt 2 həftə.
- **Sprint Planning**: sprintin əvvəlində nə ediləcəyi seçilir. QA test həcmini qiymətləndirir.
- **Daily Scrum**: hər gün 15 dəqiqə. QA test statusunu və blokerləri deyir.
- **Sprint Review**: sprintin sonunda işlək nəticə maraqlı tərəflərə göstərilir.
- **Sprint Retrospective**: komanda işi necə yaxşılaşdıracağını müzakirə edir.

### User story, acceptance criteria, story points
- **User story**: funksiyanın istifadəçi gözü ilə qısa təsviri: "As a ..., I want ..., so that ...".
- **Acceptance criteria**: story-nin nə vaxt düzgün işlədiyini göstərən şərtlər. Çox vaxt **Given / When / Then** ilə yazılır.
- **Story points**: işin nə qədər böyük və çətin olduğunu göstərən nisbi qiymət, saat deyil (1, 2, 3, 5, 8, 13...).
- **Velocity**: komandanın bir sprintdə bitirdiyi story point-lərin ortalaması.

### DoR və DoD
- **Definition of Ready (DoR)**: story işə başlamazdan əvvəl hazırdırmı? (aydın story, acceptance criteria, asılılıqlar). Komanda praktikasıdır.
- **Definition of Done (DoD)**: iş bitibmi? (kod review, testlər, kritik açıq bug yoxdur). Scrum Guide-da rəsmidir.
- Acceptance criteria ilə DoD eyni deyil: acceptance criteria bir konkret story üçündür, DoD bütün story-lər üçün ümumi standartdır.

### Kanban və Scrum
- **Scrum**: sabit sprintlər, rollar və görüşlər var.
- **Kanban**: sprint yoxdur, iş davamlı axınla gedir, lövhədə sütunlar var (To Do, In Progress, In Testing, Done). **WIP limiti** eyni anda görülən işlərin sayını məhdudlaşdırır.

### Shift-left
Testləməni daha erkən başlamaqdır. Məsələn, QA tələbləri kod yazılmazdan əvvəl oxuyur və boşluqları tapır. Bug nə qədər tez tapılsa, düzəltmək bir o qədər ucuzdur.

### Dərs 2 praktikası
- Sauce Demo checkout üçün user story və acceptance criteria.
- Automation Exercise "Register User" üçün DoR və DoD.
- DemoQA funksiyalarını story points ilə qiymətləndirmək.
- ParaBank funksiyaları üçün Kanban lövhəsi.

---

## Dərs 3. STLC

### STLC nədir?
**STLC (Software Testing Life Cycle)** testləmənin addım-addım, səliqəli aparılmasıdır. SDLC bütün məhsulun həyat dövrüdür, STLC isə onun içində testə aid hissədir.

### STLC-nin 6 mərhələsi
1. **Requirement analysis**: tələbləri oxumaq, aydın olmayan yerləri soruşmaq.
2. **Test planning**: nəyi, necə, kim və nə vaxt test edəcəyini planlaşdırmaq.
3. **Test case development**: test case-lər və test data hazırlamaq.
4. **Test environment setup**: test mühitini hazırlamaq.
5. **Test execution**: testləri icra etmək, nəticələri müqayisə etmək, bug yazmaq.
6. **Test cycle closure**: nəticələri yekunlaşdırmaq (test summary report), lessons learned.

Müsahibə tələsi: STLC-nin ilk mərhələsi test planning yox, **requirement analysis**-dir.

### Entry və exit criteria
- **Entry criteria**: işə başlamazdan əvvəl nə hazır olmalıdır (mühit, test data, test case-lər). DoR kimidir.
- **Exit criteria**: işin bitmiş sayılması üçün hansı şərtlər ödənməlidir (planlaşdırılmış testlər icra olunub, açıq kritik bug yoxdur). DoD kimidir.

### Test plan
Qısa test planda bunlar olur: **scope** (nə test olunur, nə olunmur), approach, entry/exit criteria, risklər.

### Test case
Test case-də addımlar və **gözlənilən nəticə** olur.
- **Müsbət test**: düzgün məlumatla sistemin işlədiyini yoxlayır.
- **Mənfi test**: səhv və ya boş məlumatla sistemin düzgün xəta verdiyini yoxlayır.
- **Pass**: sayt gözlənilən kimi davrandı. **Fail**: gözləniləndən fərqli davrandı.
- Diqqət: mənfi testdə giriş alınmayıbsa və xəta mesajı çıxıbsa, bu **Pass**-dır.

### Severity və Priority
- **Severity**: bug-ın sistemə nə qədər ziyan vurması (adətən QA təyin edir).
- **Priority**: bug-ın nə qədər tez düzəldilməli olması (adətən PO / biznes təyin edir).
- Nümunə: ana səhifədə şirkət adının səhv yazılması low severity, high priority ola bilər.

### RTM
**RTM (Requirements Traceability Matrix)** tələbləri test case-lərlə bağlayan cədvəldir. Hansı tələbin test olunmadığını göstərir.

### Defect life cycle (qısa)
Bug tapılır → developera verilir → düzəldilir → QA yenidən yoxlayır (retest) → bağlanır. Retest uğursuz olsa, bug yenidən açılır (Reopened).

### Dərs 3 praktikası
- The Internet login səhifəsi üçün mini STLC: 5 sual, mini test plan, 8 test case, icra və closure report (edildi).
- Qalanlar: RTM, Sauce Demo defect report, ParaBank entry/exit criteria.
