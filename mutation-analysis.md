# Лаб 16, Хэсэг 4 — Mutation testing (PIT) шинжилгээ

Тохиргоо: `pom.xml` — pitest-maven 1.16.1, JUnit5 plugin, мутаторууд `STRONGER`.
Ажиллуулах: `mvn -B test-compile org.pitest:pitest-maven:mutationCoverage`.

## 1. Starter (алдаатай код + 8 «аюулгүй» тест) — `results/pit-start.txt`

`Generated 31 mutations Killed 23 (74%)`, мөрийн хамралт 18/18 (100%). 100% хамралттай ч 8 мутант амьд үлдсэн:

| # | Мөр | Мутатор | Мутаци | Яагаад амьд үлдэв | PR #1-ийн аль тест алав |
|---|---|---|---|---|---|
| S1 | 33 | ConditionalsBoundary | `age < 0` → `age <= 0` | 0 нас тестлэгдээгүй | `basePriceAtBoundaries` (0 → 0, exception биш) |
| S2 | 33 | ConditionalsBoundary | `age > 120` → `age >= 120` | 120 нас тестлэгдээгүй | `basePriceAtBoundaries` (120 → 4000) |
| S3 | 33 | RemoveConditional | `age > 120` шалгалтыг устгах | 121 нас тестлэгдээгүй | `basePriceInvalidAgeThrows` (121) |
| S4 | 36 | ConditionalsBoundary | `age <= 6` → `age < 6` | 6 нас тестлэгдээгүй | `basePriceAtBoundaries` (5, 6) |
| S5 | 39 | ConditionalsBoundary | `age <= 17` → `age < 17` | 17 нас тестлэгдээгүй | `basePriceAtBoundaries` (17 → 5000) |
| S6 | 42 | ConditionalsBoundary | `age > 65` → `age >= 65` | 65 нас тестлэгдээгүй | `basePriceAtBoundaries` (64, 65) |
| S7 | 55 | Math | `price / 20` → `price * 20` | `weekendCostsMore` зөвхөн «их» эсэхийг шалгадаг (сул assert) | `finalPriceWeekendAndGroup` (30, true, 1 → 12000) |
| S8 | 57 | RemoveConditional | `groupSize >= 10` → `true` | groupSize < 10 үед хөнгөлөлтгүй гэдгийг тестлээгүй | `finalPriceWeekendAndGroup` (30, false, 9 → 10000) |

Амьд мутант бүр = тестийн сохор цэг. 8-аас 6 нь (S1-S6) **зааг утга** дээр байсан — нуугдсан 3 алдааны 2 нь (6/65 нас) яг энэ сохор цэгүүдэд байсан.

## 2. PR #1-ийн дараа (засагдсан код + 30 тест) — `results/pit-before.txt`

`Generated 32 mutations Killed 32 (100%)`. Мутацийн тоо 31 → 32 болсон: weekend-ийн томьёо `price / 20` → `price * 20 / 100`
болж хоёр арифметик үйлдэлтэй болсон тул Math мутатор нэмэлт мутант үүсгэсэн.

Бүх мутант үхсэн тул «амьд мутантыг алах» тест бичих боломжгүй: test-design.md-ийн BVA хүснэгт ангийн БҮХ заагийг (хоёр
талаас нь) хамарсан, weekend-ийн нэмэгдлийг ХЭМЖЭЭгээр нь (`assertEquals`) шалгасан тул PIT-ийн ConditionalsBoundary,
Math, RemoveConditional мутаторуудын үүсгэсэн өөрчлөлт бүр ядаж нэг тестийг унагаасан.

## 3. PR #2-ын нэмэлт тест — `results/pit-after.txt`

Score аль хэдийн 100% тул шинэ мутант алах боломжгүй, гэхдээ тестийн багцыг цааш бэхжүүлэхийн тулд
`finalPriceMatchesSpecForAllAges` нэмсэн: 0-120 бүх нас × 5 (weekend, groupSize) хослолоор спецификацийн томьёо, мөн
«үнэ сөрөг биш», «weekend + бүлэггүй үнэ хамгийн өндөр» гэсэн шинжүүдийг шалгана. Энэ нь ирээдүйд ангийн муж өөрчлөгдөх,
нэмэгдэл/хөнгөлөлтийн дараалал солигдох зэрэг өөрчлөлтийг цэгэн утгаас илүү найдвартай барина.
Үр дүн: `Generated 32 mutations Killed 32 (100%)` — тестийн хүч (test strength) 100% хэвээр.
