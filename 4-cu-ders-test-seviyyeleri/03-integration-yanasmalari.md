# Integration yanaşmaları

Integration test hissələrin bir-biri ilə danışmasını yoxlayır. Hissələri birləşdirməyin bir neçə yolu var.

## Big bang

Bütün hissələr birdən birləşdirilib yoxlanır.

Sadədir, amma səhv çıxsa, hansı hissədən gəldiyini tapmaq çətindir.

## Top-down

Yuxarıdan, yəni istifadəçinin gördüyü hissədən başlanır.

Aşağıdakı hissə hələ hazır deyilsə, onun yerinə sadə saxta hissə qoyulur. Bu saxta hissəyə **stub** deyilir.

Məsələn, ödəniş servisi hazır deyilsə, həmişə “uğurlu” cavabı qaytaran stub qoyulur.

## Bottom-up

Aşağıdan, yəni əsas kiçik hissələrdən başlanır.

Onları çağıran yuxarı hissə hələ hazır deyilsə, onun yerinə saxta çağıran qoyulur. Buna **driver** deyilir.

## Stub və driver fərqi

- **Stub**: çağırılan, hələ hazır olmayan hissəni əvəz edir. Top-down yanaşmada istifadə olunur.
- **Driver**: test olunan hissəni çağıran hissəni əvəz edir. Bottom-up yanaşmada istifadə olunur.
