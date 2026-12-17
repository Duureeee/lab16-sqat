# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

Тест БИЧИХЭЭС ӨМНӨ бөглөсөн. Спецификаци — `TicketPricing.java`-гийн Javadoc.
Хүлээгдэх үр дүн бүрийг зөвхөн СПЕЦИФИКАЦИАС тооцсон (кодыг «үнэн» гэж аваагүй).

## 1. Equivalence partitioning — ангиуд

basePrice(age):

| № | Анги | Муж | Хүлээгдэх үр дүн |
|---|------|-----|------------------|
| E1 | Хүчингүй доод | age < 0 | IllegalArgumentException |
| E2 | Багачууд | 0 <= age <= 5 | 0 |
| E3 | Хүүхэд | 6 <= age <= 17 | 5000 |
| E4 | Том хүн | 18 <= age <= 64 | 10000 |
| E5 | Ахмад | 65 <= age <= 120 | 4000 |
| E6 | Хүчингүй дээд | age > 120 | IllegalArgumentException |

finalPrice(age, weekend, groupSize) — нэмэлт хэмжигдэхүүнүүд:

| № | Анги | Муж/утга | Хүлээгдэх нөлөө |
|---|------|----------|-----------------|
| F1 | Хүчингүй бүлэг | groupSize < 1 | IllegalArgumentException |
| F2 | Жижиг бүлэг | 1 <= groupSize <= 9 | хөнгөлөлтгүй |
| F3 | Том бүлэг | groupSize >= 10 | (нэмэгдлийн дараах үнээс) 15% хөнгөлөлт: price * 85 / 100 |
| F4 | Ажлын өдөр | weekend = false | нэмэгдэлгүй (суурь үнэ) |
| F5 | Амралтын өдөр | weekend = true | суурь үнэ дээр 20% нэмэгдэл: price + price * 20 / 100 |
| F6 | Нас хүчингүй | age ∈ E1 ∪ E6 | basePrice-аас IllegalArgumentException дамжина |

Тооцооны жишээ (спецификациас, int): 10000 → weekend 12000 → бүлэг 10200; 5000 → weekend 6000;
4000 → weekend 4800 → бүлэг 4080; 0 → ямар ч тохиолдолд 0.

## 2. Boundary value analysis — зааг утгууд

| Зааг | Тестлэх утгууд | Яагаад |
|------|----------------|--------|
| -1 / 0 | -1, 0 | E1/E2: хүчингүй/багачуудын зааг |
| 5 / 6 | 5, 6 | E2/E3: үнэгүй → 5000 |
| 17 / 18 | 17, 18 | E3/E4: 5000 → 10000 |
| 64 / 65 | 64, 65 | E4/E5: 10000 → 4000 |
| 120 / 121 | 120, 121 | E5/E6: ахмад/хүчингүй дээд зааг |
| groupSize 0 / 1 | 0, 1 (+ -5 дотоод утга) | F1/F2: хүчингүй/хүчинтэй бүлэг |
| groupSize 9 / 10 | 9, 10 | F2/F3: хөнгөлөлтгүй → 15% хөнгөлөлт |
| weekend false / true | false, true | F4/F5: нэмэгдлийн ХЭМЖЭЭ (20%) — зөвхөн чиглэл биш |

## 3. Тестийн төлөвлөгөө

| ID | Дуудлага | Хүлээгдэх үр дүн | EP/BVA эх |
|----|----------|------------------|-----------|
| T1 | basePrice(-1), basePrice(121) | IllegalArgumentException | E1, E6 зааг |
| T2 | basePrice(0) | 0 | E2 доод зааг |
| T3 | basePrice(5) | 0 | E2 дээд зааг |
| T4 | basePrice(6) | 5000 | E3 доод зааг |
| T5 | basePrice(17) | 5000 | E3 дээд зааг |
| T6 | basePrice(18) | 10000 | E4 доод зааг |
| T7 | basePrice(64) | 10000 | E4 дээд зааг |
| T8 | basePrice(65) | 4000 | E5 доод зааг |
| T9 | basePrice(120) | 4000 | E5 дээд зааг |
| T10 | finalPrice(30, false, 1) | 10000 | F2, F4; groupSize 1 зааг |
| T11 | finalPrice(30, true, 1) | 12000 | F5: 20% нэмэгдлийн хэмжээ |
| T12 | finalPrice(30, false, 9) | 10000 | F2 дээд зааг |
| T13 | finalPrice(30, false, 10) | 8500 | F3 доод зааг |
| T14 | finalPrice(30, true, 9) | 12000 | F5 + F2 |
| T15 | finalPrice(30, true, 10) | 10200 | F5 + F3: хөнгөлөлт нэмэгдлийн ДАРАА |
| T16 | finalPrice(12, true, 1) | 6000 | E3 + F5 |
| T17 | finalPrice(70, true, 10) | 4080 | E5 + F5 + F3 |
| T18 | finalPrice(3, true, 10) | 0 | E2 + F5 + F3 (0-ийн 20%, 15% = 0) |
| T19 | finalPrice(30, false, 0), finalPrice(30, false, -5) | IllegalArgumentException | F1 |
| T20 | finalPrice(121, false, 1) | IllegalArgumentException | F6 |

JUnit-д: T2-T9 → `basePriceAtBoundaries` (@CsvSource), T1 → `basePriceInvalidAgeThrows`,
T10-T18 → `finalPriceWeekendAndGroup`, T19 → `finalPriceInvalidGroupThrows`, T20 → `finalPriceInvalidAgeThrows`.
Эхлэлийн 8 тестийг регресс болгон хадгална.
