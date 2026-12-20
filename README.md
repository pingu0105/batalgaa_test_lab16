# Лаб 16 — Эцсийн нэгтгэсэн даалгавар (TicketPricing)

**Овог нэр:** Ts. Todbileg
**Оюутны код:** B232270045
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)

### Орчны хувилбар (`results/versions.txt`)

```
java version "21.0.9" 2025-10-21 LTS
Java(TM) SE Runtime Environment (build 21.0.9+7-LTS-338)
Java HotSpot(TM) 64-Bit Server VM (build 21.0.9+7-LTS-338, mixed mode, sharing)
Apache Maven 3.9.12 (848fbb4bf2d427b72bdb2471c22fced7ebd9a7a1)
Maven home: C:\Program Files\apache-maven-3.9.12
Java version: 21.0.9, vendor: Oracle Corporation, runtime: C:\Program Files\Java\jdk-21
Default locale: en_US, platform encoding: UTF-8
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

Локал дээр JDK 21 ашигласан; `pom.xml` нь `maven.compiler.release = 17`-оор хөрвүүлдэг, CI нь Temurin 17 дээр ажилладаг.

---

## Товч үр дүн

| Үзүүлэлт | Эхлэл (starter) | Эцэст | Нотолгоо |
|----------|-----------------|-------|----------|
| Тестийн үр дүн | 8 тест, бүгд ногоон | PR #1: 32 тест — эхлээд 7 улаан, засварын дараа бүгд ногоон | `mvn-verify-start.txt`, `mvn-test-red.txt`, `mvn-verify-fixed.txt` |
| Мөрийн хамралт | 100% (LINE_MISSED = 0, LINE_COVERED = 18) | Хамралтын хаалга (>= 80%) давсан | `jacoco-start.csv`, `mvn-verify-fixed.txt` |
| Mutation score (STRONGER) | 31-ээс 23 (74%) | 31-ээс 31 (100%) | `pit-start.txt`, `pit-before.txt`, `pit-after.txt` |
| Mutation score (ALL) | — | 57-гоос 57 (100%) | `pit-after-all-mutators.txt` |
| Олдсон ба засагдсан алдаа | 0 | 3 | Доорх алдааны хүснэгт |

Pull request-ууд:
[PR #1 — спецификацийн тестүүд ба засвар](https://github.com/pingu0105/batalgaa_test_lab16/pull/1),
[PR #2 — mutation score](https://github.com/pingu0105/batalgaa_test_lab16/pull/2),
PR #3 — энэ README.

---

## 1. Тест дизайн (Хэсэг 1)

Бөглөсөн хүснэгт: **[test-design.md](test-design.md)** — EP ангиуд (basePrice-д E1–E6, finalPrice-д F1–F6),
BVA зааг утгууд (-1/0, 5/6, 17/18, 64/65, 120/121, groupSize 0/1 ба 9/10, weekend false/true),
24 мөр бүхий тестийн төлөвлөгөө (T1–T24). Хүлээгдэх утга бүрийг зөвхөн Javadoc-ийн спецификациас тооцсон.

Дизайн тестээс ӨМНӨ байсныг `git log` харуулна: `934a1d3 docs: EP/BVA test design from spec` нь
`5996f81 test: spec-based EP/BVA tests (7 failing)`-ээс өмнө, PR #1-ийн эхний commit.

## 2. Репо ба хамгаалагдсан main (Хэсэг 2)

Ruleset (Target: default branch `main`, Active, bypass list хоосон):
Require a pull request before merging (approvals 0), Require status checks to pass → `build`,
Block force pushes, Restrict deletions.

`main` руу шууд push хийх оролдлого татгалзагдсан (`results/direct-push-rejected.txt`):

```
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## 3. PR #1 — тестүүд алдааг илчилсэн (Хэсэг 3)

`feature/spec-tests` салбарт `@ParameterizedTest` + `@CsvSource`/`@ValueSource` ашиглан 24 тохиолдол нэмсэн;
эхлэлийн 8 тест регресс болж үлдсэн. `mvn -B test` → **32 тестээс 7 улаан** (`results/mvn-test-red.txt`),
PR-ын CI улаан болсон. Дараа нь алдаа бүрийг зөвхөн `src/main`-ийг өөрчилсөн тусдаа commit-оор засаж CI ногоон болсон.

### Алдааны хүснэгт

| Алдаа № | Мөр/код (starter) | Спецификаци юу гэдэг | Тест яаж барив (`results/mvn-test-red.txt`) | Төрөл | Засвар commit |
|---------|-------------------|----------------------|---------------------------------------------|-------|---------------|
| 1 | 36-р мөр: `if (age <= 6) { return 0; }` | 0-5 нас үнэгүй, 6-17 нас 5000 | `basePriceAtBoundaries` (age 6): `expected: <5000> but was: <0>` | Зааг (off-by-one, 5/6) | `29630e3` → `age <= 5` |
| 2 | 42-р мөр: `if (age > 65) { return 4000; }` | 65-120 нас (ахмад) 4000 | `basePriceAtBoundaries` (age 65): `expected: <4000> but was: <10000>` | Зааг (off-by-one, 64/65) | `a5113e6` → `age >= 65` |
| 3 | 55-р мөр: `price = price + price / 20;` | weekend үнэн бол суурь үнэ дээр 20% нэмэгдэл | `finalPriceFollowsSpec` (30, true, 1): `expected: <12000> but was: <10500>` | Тогтмол (20%-ийн оронд 5%) | `f0b4e67` → `price * 120 / 100` |

Алдаа #3 нь weekend-тэй 5 тестийг нэг дор унагасан (`expected: <12000> but was: <10500>`, `<6000>`/`<5250>`,
`<4800>`/`<4200>`, `<10200>`/`<8925>`, `<4080>`/`<3570>`) — **7 унасан тест = 3 алдаа**, тестийн тоо ≠ алдааны тоо.

Засварын дараа `mvn -B clean verify` → `Tests run: 32, Failures: 0`, `BUILD SUCCESS`, хамралтын хаалга давсан
(`results/mvn-verify-fixed.txt`).

Commit-ын түүх (тест эхэлж улаан → засвар → ногоон):

```
934a1d3 docs: EP/BVA test design from spec
5996f81 test: spec-based EP/BVA tests (7 failing)
29630e3 fix: bug #1 - age 6 belongs to child class (age <= 5 is free)
a5113e6 fix: bug #2 - age 65 is senior (age >= 65)
f0b4e67 fix: bug #3 - weekend surcharge is 20%, not 5%
24903be test: green verify log after fixes
```

## 4. PR #2 — mutation score (Хэсэг 4)

| Хэмжилт | Үр дүн | Файл |
|---------|--------|------|
| Starter (8 тест, алдаатай код) | `>> Generated 31 mutations Killed 23 (74%)` | `results/pit-start.txt` |
| Өмнө (PR #1-ийн дараа) | `>> Generated 31 mutations Killed 31 (100%)` | `results/pit-before.txt` |
| Дараа (PR #2-ын тестүүдтэй) | `>> Generated 31 mutations Killed 31 (100%)` | `results/pit-after.txt` |
| Дараа, `-Dmutators=ALL` | `>> Generated 57 mutations Killed 57 (100%)` | `results/pit-after-all-mutators.txt` |

**Яагаад PR #2-оос өмнө аль хэдийн 100% байв.** Starter дээр амьд үлдсэн 8 мутант бүгд PR #1-ийн зааг тестүүдэд баригдсан:

| Starter дээрх амьд мутант | Яагаад амьд байсан | Одоо алж буй тест |
|---------------------------|--------------------|-------------------|
| `age < 0` → `age <= 0` (зааг) | 0 настайг хэн ч шалгаагүй | `basePriceAtBoundaries` (0 → 0) |
| `age > 120` → `age >= 120` (зааг) | 120 настайг шалгаагүй | `basePriceAtBoundaries` (120 → 4000) |
| `age > 120` шалгалтыг устгасан | 121 настайг шалгаагүй | `basePriceRejectsAgeOutsideRange` (121) |
| Багачууд/хүүхдийн заагийн `<=` → `<` | 5/6 заагийг шалгаагүй | `basePriceAtBoundaries` (5 → 0, 6 → 5000) |
| `age <= 17` → `age < 17` | 17/18 заагийг шалгаагүй | `basePriceAtBoundaries` (17 → 5000, 18 → 10000) |
| Ахмадын заагийн `>` ↔ `>=` | 64/65 заагийг шалгаагүй | `basePriceAtBoundaries` (64 → 10000, 65 → 4000) |
| Weekend томьёонд хуваахыг үржүүлэх болгосон | `weekendCostsMore` зөвхөн `>` чиглэл шалгадаг | `finalPriceFollowsSpec` (яг 12000, 6000, 4800 гэх мэт) |
| `groupSize >= 10` → үргэлж `true` | 10-аас бага бүлгийг хөнгөлөлттэй харьцуулаагүй | `finalPriceFollowsSpec` (30, false, 1 → 10000; 30, false, 9 → 10000) |

Тиймээс PR #2-т амьд мутант үлдээгүй (лабын удирдамжид "PR #1-ийн зааг тестүүд сайн бол 100% гарч болно" гэсэнтэй таарна).
Тестийн чанарыг цааш нь бэхжүүлэхийн тулд PR #2-т 0-120 **бүх** насан дээр ажилладаг 2 шинж чанарын (property) тест нэмсэн
(доорх "Нэмэлт даалгавар"-ыг үз). Илүү хатуу `ALL` мутаторын олонлог (57 мутант) дээр ч бүгд үхсэн нь
100% нь санамсаргүй биш гэдгийг харуулж байна.

## 5. Review

PR #1-ийг `review-checklist.md`-ийн чиглэлүүдээр self-review хийж, inline сэтгэгдэл бичсэн:
**1. Зөв байдал** — off-by-one (`age <= 5`) ба `price * 120` дээр int overflow байхгүйг шалгасан;
**2. Тестүүд** — `weekendCostsMore` сул assert (зөвхөн чиглэл) болохыг тэмдэглэсэн;
**3. Уншигдах байдал** — 5, 17, 65, 120 гэх мэт "шидэт тоо"-г нэрлэсэн тогтмол болгох санал.

## 6. Дүгнэлт

EP/BVA-ийн зааг утгын тестүүд гурван алдааны хоёрыг (5/6 ба 64/65 зааг) шууд барьсан нь "алдаа зааг дээр амьдардаг"
гэдгийг харуулав.
Гурав дахь алдааг (20%-ийн оронд 5% нэмэгдэл) weekend-ийн хүлээгдэх үнийг спецификациас яг тоогоор тооцсон EP тестүүд барьсан.
Starter-ийн 8 тест ангиудын дундаас (3, 12, 30, 70 нас) утга авсан тул заагийн зөрүүг хэзээ ч хөндөөгүй,
харин weekend тест нь зөвхөн "илүү үнэтэй" гэдгийг шалгадаг сул assert байсан.
Гэсэн хэдий ч тэр 8 тест 100% мөрийн хамралттай байсан — мөр бүр ажилласан ч зөв утга буцааж буйг шалгаагүй.
Mutation score (74%) энэ сул талыг шууд ил гаргасан: амьд 8 мутантын ихэнх нь зааг солих мутант байсан.
Өөрөөр хэлбэл хамралт "код ажилласан уу" гэдгийг, харин mutation score "тест алдааг барих чадвартай юу" гэдгийг хэмждэг.
PR #1-ийн дараа score 31/31 (100%) болж, `ALL` мутатор дээр ч 57/57 болсон нь зааг тестүүд хангалттай хүчтэйг баталлаа.
Тест дизайныг кодоос өмнө commit хийж, улаан → засвар → ногоон дарааллыг PR-ын түүхэнд үлдээсэн нь хүлээгдэх үр дүнг
кодоос биш спецификациас авсныг нотолж байна.
Бодит ажилд шинэ функц бүрт эхлээд EP/BVA хүснэгт гаргаж, branch protection ба CI хаалгатай PR-аар ажиллаж,
хамралтаас гадна PIT-ийг тогтмол ажиллуулж тестийн чанарыг хэмжих болно.
Ингэснээр алдаа хэрэглэгчид хүрэхээс өмнө review болон CI шатанд баригдана.

## 7. Нэмэлт даалгавар (б) — property-based шинжүүд

`TicketPricingTest`-д хүчинтэй насны бүх утга (0-120, `@MethodSource`) дээр дараах шинжүүдийг шалгасан:
(1) эцсийн үнэ хэзээ ч сөрөг биш; (2) амралтын өдрийн үнэ ажлын өдрийнхөөс хэзээ ч бага биш бөгөөд яг `basePrice * 120 / 100`;
(3) groupSize 2-9 үед үнэ ганц хүнийхтэй ижил; (4) groupSize >= 10 үед үнэ хэзээ ч өсөхгүй бөгөөд яг 15% хямдарна.
Санамсаргүй түүвэр биш, хүчинтэй мужийг бүхэлд нь шалгадаг тул нэг ч насны утга алгасагдахгүй.
Эдгээр шинжүүд бүгд ногоон, PIT-ийн score-ийг 100%-д хэвээр барьсан.

---

## results/ файлууд

| Файл | Агуулга |
|------|---------|
| `versions.txt` | `java -version`, `mvn -version` |
| `mvn-verify-start.txt`, `jacoco-start.csv` | Starter: 8 тест ногоон, мөрийн хамралт 100% |
| `pit-start.txt` | Starter: 31-ээс 23 (74%) |
| `direct-push-rejected.txt` | `main` руу шууд push татгалзсан |
| `mvn-test-red.txt` | Спецификацийн тестүүд: 32-оос 7 улаан |
| `mvn-verify-fixed.txt` | Засварын дараа: бүх тест ногоон, хамралтын хаалга давсан |
| `pit-before.txt`, `pit-after.txt` | PIT: 31-ээс 31 (100%) |
| `pit-after-all-mutators.txt` | PIT `ALL`: 57-гоос 57 (100%) |

## Командууд

```bash
mvn -B clean verify                                          # 3 хаалга: checkstyle + тест + хамралт (>= 80%)
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage # тайлан: target/pit-reports/index.html
```
