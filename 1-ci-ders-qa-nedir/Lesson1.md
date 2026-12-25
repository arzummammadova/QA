### Müsahibə sualları (Yenilənmiş cavablar)

**1. QA, QC və testing arasında fərq nədir?**
Ümumi anlayış **QM** (Quality Management) iki hissəyə bölünür: **QA** və **QC**.

- **QA (Quality Assurance)** prosesə yönəlib — iş prosesini elə qururuq və yaxşılaşdırırıq ki, bug ümumiyyətlə yaranmasın (preventiv yanaşma).
- **QC (Quality Control)** hazır məhsula yönəlib — yazılmış kodda və məhsulda bug-ları tapıb keyfiyyətə nəzarət etməkdir (detektiv yanaşma).
- **Testing** isə QC-nin içindəki əsas fəaliyyətdir — proqramı işə salıb gözlənilən nəticə ilə müqayisə etmək. Bunu əsasən QA edir, bəzi səviyyələrdə developerlər də (məsələn, unit test).

**2. Error, defect və failure arasında fərq?**

- **Error** — developerin (insanın) etdiyi səhvdir (məsələn, diqqətsizlikdən səhv məntiq düşünmək).
- **Defect (Bug)** — həmin səhvin kodda yazılmış halıdır (məsələn, `filter` əvəzinə bütün siyahını silən kod sətri).
- **Failure** — o kod işə düşəndə istifadəçinin ekranda gördüyü yanlış nəticədir (məsələn, 1 taskı silmək istəyəndə bütün siyahının boşalması). *(Qeyd: "PR yoxlanmayıb, tələsilib" kimi əsas səbəblər isə **Root cause** adlanır.)*

**3. Root cause analysis niyə vacibdir?**
Təkcə bir bug-ı düzəltmək kifayət deyil. Root cause analysis defectin **əslində niyə yarandığını** (məsələn, qeyri-aydın tələbnamə, code review çatışmazlığı) tapmaq və **gələcəkdə eyni cür bug-ların təkrarlanmasının qarşısını almaq** üçün vacibdir.

**4. 7 testləmə prinsipini sadala və birini nümunə ilə izah et.**

1. Test bug-ın olduğunu göstərir, olmadığını sübut etmir (0 bug zəmanəti yoxdur).
2. Hər şeyi tam (exhaustive) test etmək mümkün deyil.
3. Erkən test vaxta və pula qənaət edir (shift-left).
4. Bug-lar adətən az sayda modulda cəmlənir (Defects cluster together — 80/20).
5. Eyni testlər zamanla köhnəlir (Tests wear out / Pesticide paradox).
6. Test kontekstdən asılıdır (bank tətbiqi ilə adi sayt eyni cür test olunmur).
7. Bugsız olmaq məhsulun uğurlu olması demək deyil (Absence-of-defects fallacy).

*Nümunə (4-cü prinsip):* Onlayn mağazada bug-ların çoxu ödəniş və səbət modulunda çıxırsa, növbəti release-də daha çox test vaxtını həmin modullara ayırırıq.

**5. Pesticide paradox nədir və necə mübarizə aparırsan?**
Eyni test case-ləri və eyni datanı təkrar-təkrar işlətsək, zamanla yeni bug-ları tuta bilmirik. Bununla mübarizə aparmaq üçün test case-ləri və test datasını vaxtaşırı yeniləyirik, yeni ssenarilər və **exploratory testing** (sərbəst araşdırma testi) əlavə edirik. *(Köhnə testləri isə regression üçün saxlayırıq.)*

**6. Bütün testlər keçibsə, məhsul release üçün hazırdırmı?**
Tək başına yox. 1-ci prinsipə görə testlərin keçməsi "0 bug var" demək deyil. Release qərarı üçün əlavə baxmaq lazımdır: tələblər tam örtülübmü (coverage), açıq kritik bug qalmayıbmı, risklər qəbul ediləndirmi və istifadəçi ehtiyaclarına cavab verirmi?

**7. Testing və debugging arasında fərq nədir?**

- **Testing** — proqramda bug/failure-ı **tapmaq** prosesidir (əsasən QA edir).
- **Debugging** — tapılan bug-ın kodun harasında və niyə yarandığını **araşdırıb düzəltmək** prosesidir (developer edir).

**8. Niyə developer öz kodunu test etsə kifayət deyil?**
Developer öz yazdığı koda "işləyir" gözü ilə baxır (confirmation bias — öz səhvini görmək çətin olur). QA isə kənardan, tənqidi və son istifadəçi gözü ilə baxır; təkcə kodun işləməyini yox, gözlənilməz ssenariləri, edge case-ləri və məhsulun istifadəçi üçün nə qədər düzgün işlədiyini yoxlayır.

**9. QA mühəndisi kimi gündəlik işin necə görünür?**

1. Səhər gecədən işləyən CI/CD pipeline və avtomatik test nəticələrinə baxmaq, qırılan testləri analiz etmək.
2. Agile komandada daily standup görüşündə iştirak etmək (status, bloklayan bug-lar).
3. Yeni feature-lərin tələblərini (user story, acceptance criteria) oxumaq, sualları dəqiqləşdirmək.
4. Test case yazmaq, manual/exploratory və ya automation testləri icra etmək.
5. Tapılan bug-ları Jira-da ətraflı yazmaq, düzəldilənləri retest və regression etmək.

**10. Front-end developerdən QA-ya niyə keçirsən?**
bezmişə ahahah işimi aldı ai
Kod yazarkən özümdə gördüm ki, məni ən çox cəlb edən hissə məhsulun keyfiyyəti, sistemin düzgün işləməsi və istifadəçiyə problemsiz çatmasıdır. Üstəlik frontend təcrübəm mənə böyük üstünlük verir: DOM, API, Network, DevTools və kodu yaxşı başa düşdüyüm üçün həm bug-ların kökünü tez tapıram, həm də Playwright/Selenium kimi automation testləri rahat yaza bilirəm.