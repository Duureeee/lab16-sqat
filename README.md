# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Б.Дүүрэнбилэг
- **Оюутны код:** B232270032
- **GitHub:** Duureeee — https://github.com/Duureeee/lab16-sqat
- **Хэлбэр:** ганцаарчилсан, review — self-review (`review-checklist.md`-ээр)

`results/versions.txt`:

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.9 (8e8579a9e76f7d015ee5ec7bfcdc97d260186937)
Maven home: /opt/apache-maven-3.9.9
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "5.15.167.4-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```

Кино театрын тасалбарын үнийн логик (`TicketPricing`): спецификаци (Javadoc) → тест дизайн → тест → алдаа илрүүлж засах →
хамралт → mutation testing, бүгд хамгаалагдсан `main` дээр PR + ногоон CI-аар.

## Урсгал ба нотолгоо

| Алхам | Нотолгоо |
|---|---|
| Эхлэлийн байдал | `results/mvn-verify-start.txt` (8 тест ногоон), `results/jacoco-start.csv` (LINE_MISSED = 0), `results/pit-start.txt` |
| Тест дизайн (кодоос өмнө) | [`test-design.md`](test-design.md) — PR #1-ийн эхний commit |
| Хамгаалагдсан main | Ruleset `protect-main`, `results/direct-push-rejected.txt` |
| PR #1 — тестүүд алдааг илчилнэ | https://github.com/Duureeee/lab16-sqat/pull/1 — `results/mvn-test-red.txt` (улаан) → 3 засвар → `results/mvn-verify-fixed.txt` (ногоон) |
| PR #2 — mutation score | https://github.com/Duureeee/lab16-sqat/pull/2 — `results/pit-before.txt`, `results/pit-after.txt`, [`mutation-analysis.md`](mutation-analysis.md) |

## Эхлэлийн байдал: 100% хамралт ≠ зөв код

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
>> Line Coverage (for mutated classes only): 18/18 (100%)
>> Generated 31 mutations Killed 23 (74%)
```

`results/jacoco-start.csv`: `LINE_MISSED = 0`, `LINE_COVERED = 18` — бүх мөр хамрагдсан ч код 3 алдаатай байсан.

## Хамгаалагдсан main

Ruleset `protect-main` (Target: default branch, Active, Bypass list хоосон): Require a pull request (approvals 0 —
ганцаарчилсан), Require status checks → `build` + up to date, Block force pushes, Restrict deletions.

```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## PR #1: алдааны хүснэгт

`results/mvn-test-red.txt`: **Tests run: 30, Failures: 7, Errors: 0, Skipped: 0** — 7 унасан тест, гэхдээ **3 алдаа** (нэг алдаа хэд хэдэн тест унагаасан).

| Алдаа № | Мөр / код | Спецификаци юу гэдэг | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл | Засвар (commit) |
|---|---|---|---|---|---|
| 1 | 36: `if (age <= 6)` | 0-5 нас үнэгүй, 6-17 нас 5000 | `basePriceAtBoundaries` [3] (age 6): `expected: <5000> but was: <0>` | Зааг (off-by-one) | `age <= 5` — `fix: bug 1 ...` |
| 2 | 42: `if (age > 65)` | 65-120 нас (ахмад) 4000 | `basePriceAtBoundaries` [7] (age 65): `expected: <4000> but was: <10000>` | Зааг (`>` ба `>=` андуурсан) | `age >= 65` — `fix: bug 2 ...` |
| 3 | 55: `price = price + price / 20;` | weekend үед суурь үнэ дээр **20%** нэмэгдэл | `finalPriceWeekendAndGroup` [2] (30, true, 1): `expected: <12000> but was: <10500>`; мөн [5], [6], [7], [8] | Буруу тогтмол (`/20` = 5%) | `price * 20 / 100` — `fix: bug 3 ...` |

Унасан тестийн бүрэн мөрүүд:

```
[ERROR]   TicketPricingTest.basePriceAtBoundaries:89 expected: <5000> but was: <0>
[ERROR]   TicketPricingTest.basePriceAtBoundaries:89 expected: <4000> but was: <10000>
[ERROR]   TicketPricingTest.finalPriceWeekendAndGroup:113 expected: <12000> but was: <10500>
[ERROR]   TicketPricingTest.finalPriceWeekendAndGroup:113 expected: <12000> but was: <10500>
[ERROR]   TicketPricingTest.finalPriceWeekendAndGroup:113 expected: <10200> but was: <8925>
[ERROR]   TicketPricingTest.finalPriceWeekendAndGroup:113 expected: <6000> but was: <5250>
[ERROR]   TicketPricingTest.finalPriceWeekendAndGroup:113 expected: <4080> but was: <3570>
```

Засвар бүр тусдаа commit, зөвхөн `src/main` өөрчлөгдсөн. Засварын дараа (`results/mvn-verify-fixed.txt`):

```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 30, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

Starter-ийн `weekendCostsMore` тест (`assertTrue(weekend > weekday)`) алдаа 3-ыг барьж чадаагүй: 10500 > 10000 үнэн тул
5%-ийн нэмэгдэл ч «ногоон» байсан — чиглэлийг шалгаж, хэмжээг шалгаагүй сул assert.

### Self-review (PR #1)

PR #1 дээр `review-checklist.md`-ийн чиглэлээр 3 inline сэтгэгдэл бичиж, бүгдэд нь хариулсан:

| # | Мөр | Чиглэл | Сэтгэгдэл | Хариу |
|---|---|---|---|---|
| 1 | `TicketPricingTest.java` — `assertEquals(expected, tp.finalPrice(...))` | 2. Тестүүд | Starter-ийн `weekendCostsMore` сул assert байсан (5% ч давсан); энэ assertEquals хэмжээг шалгаж байгаа нь хангалттай юу? | Тийм: регресс тестийг хадгалж, хэмжээг (12000, 10200 г.м.) assertEquals шалгадаг |
| 2 | `TicketPricing.java` — `price + price * 20 / 100` | 1. Зөв байдал | int overflow, бутархай алдагдах эрсдэл? | Үгүй: 10000 × 20 = 200000 ≪ int max; бүх суурь үнэ 5-д хуваагдана |
| 3 | `TicketPricing.java` — `if (age >= 65)` | 3. Уншигдах байдал | «Шидэт тоо»-г нэртэй тогтмол болгох уу? | Жижиг PR зарчмаар тусад нь refactor; заагийг BVA тестүүд хамгаална |

## PR #2: Mutation testing (PIT)

| Хэмжилт | Файл | Generated | Killed | Score |
|---|---|---|---|---|
| Starter (алдаатай код, 8 тест) | `results/pit-start.txt` | 31 | 23 | 74% |
| PR #2-ын өмнө (PR #1-ийн дараа) | `results/pit-before.txt` | 32 | 32 | 100% |
| PR #2-ын дараа | `results/pit-after.txt` | 32 | 32 | 100% |

Starter дээр амьд үлдсэн 8 мутантын 6 нь зааг утгын (`ConditionalsBoundary`), 1 нь weekend-ийн арифметик (`Math`), 1 нь
groupSize-ийн нөхцөл (`RemoveConditional`) байсан — дэлгэрэнгүй [`mutation-analysis.md`](mutation-analysis.md).
PR #1-ийн BVA тестүүд тэдгээрийг бүгдийг нь алсан тул PR #2-ын өмнө score аль хэдийн 100% байв; иймд «амьд мутант алах»
тест бичих боломжгүй байсан (лабын зааврын «PR #1-ийн зааг тестүүд сайн бол 100% гарч болно» тохиолдол). PR #2-т
бүх нас × weekend × groupSize хослолоор спецификацийн томьёо ба шинжүүдийг шалгах `finalPriceMatchesSpecForAllAges`
тест нэмж, score 100% хэвээр байгааг баталсан. Мутацийн тоо 31 → 32 болсон нь weekend-ийн томьёо хоёр арифметик
үйлдэлтэй болсонтой холбоотой.

## Дүгнэлт

Гурван алдааг гурвууланг нь спецификациас гаргасан BVA зааг тестүүд барьсан: 6 ба 65 насны off-by-one алдааг яг ангийн
ирмэг дээрх утгууд, weekend-ийн 5% ↔ 20% алдааг үр дүнгийн хэмжээг `assertEquals`-ээр шалгасан тест олсон. Starter-ийн
8 «ногоон» тест юу ч олоогүй, учир нь бүгд ангийн ДУНДААС утга авсан (3, 12, 30, 70 нас) бөгөөд алдаа ирмэг дээр амьдардаг;
weekend-ийн тест зөвхөн чиглэлийг шалгасан сул assert байсан. Хамралт 100% (LINE_MISSED = 0) байсан нь «мөр бүр ажилласан»
гэсэн үг л бөгөөд «мөр бүр зөв шалгагдсан» гэсэн үг биш. Mutation score (74%) энэ ялгааг тоогоор харуулсан: амьд үлдсэн 8
мутант яг тестийн сохор цэгүүдийг, тэр дундаа нуугдсан алдаануудын байрлалыг заасан. Тест дизайныг кодоос өмнө
спецификациас хийсэн нь кодын буруу зан төлөвийг «хүлээгдэх үр дүн» болгох (Лаб 14-ийн алдаа) эрсдэлийг арилгасан.
Улаан CI-тэй PR нь «тест түрүүлж, засвар дараа нь» гэсэн түүхийг Checks дээр баримтжуулж, засвар бүрийг тусдаа commit
болгосон нь алдаа бүрийг аль мөрөнд, юуг зассаныг тодорхой харуулсан. Бодит ажилд энэ урсгалыг шаардлага бүрээс EP/BVA
хүснэгт гаргах, тестийг засвараас өмнө PR-д оруулах, хамгаалагдсан main + CI хаалгаар (Checkstyle, тест, хамралт)
регрессээс сэргийлэх, үе үе PIT ажиллуулж тестийн чанарыг хэмжих байдлаар хэрэглэнэ. Хамгийн чухал сургамж: ногоон тест ба
өндөр хамралт нь итгэлийн шалгуур биш — зөв oracle (спецификаци) ба зааг утгууд л алдааг олдог.

## AI ашиглалт

Лабын алхмуудыг Claude (Anthropic)-ийн тусламжтайгаар гүйцэтгэсэн. Тест дизайн, хүлээгдэх утга бүрийг спецификацитай
тулгаж шалгасан; тоо бүр `results/` файлуудаас автоматаар орсон бөгөөд локал болон CI дээр дахин ажиллуулж баталсан.
