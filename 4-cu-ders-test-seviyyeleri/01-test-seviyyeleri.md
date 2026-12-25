# Test səviyyələri

Test səviyyəsi proqramı hansı böyüklükdə yoxladığımızı göstərir. Proqramı bir dəfəyə yox, kiçik hissədən bütöv sistemə qədər yoxlayırıq.

Mətbəxdə tort bişirmək kimi düşün: əvvəl hər inqrediyenti ayrıca yoxlayırsan, sonra onları birləşdirirsən, sonra bütün torta baxırsan, axırda da qonaq dadır.

## Səviyyələr kiçikdən böyüyə

1. **Unit (component) testing**: bir kiçik hissəni tək yoxlamaq. Məsələn, bir funksiya düzgün hesablayırmı? Bunu adətən developer edir.
2. **Integration testing**: hissələrin bir-biri ilə düzgün danışmasını yoxlamaq. Məsələn, səbət səhifəsi ödəniş hissəsinə düzgün məlumat göndərirmi?
3. **System testing**: bütün proqramı əvvəldən axıra yoxlamaq. Məsələn, login-dən sifarişə qədər. Bu, əsasən QA-nın işidir.
4. **Acceptance testing**: istifadəçi və ya müştəri baxır ki, proqram onun işinə yarayırmı.

## Qısa yadda saxla

- Unit tək parçanı yoxlayır.
- Integration parçaların əlaqəsini yoxlayır.
- System bütün proqramı yoxlayır.
- Acceptance istifadəçinin razılığını yoxlayır.
