# Dərs 3. Müsahibə sualları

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
