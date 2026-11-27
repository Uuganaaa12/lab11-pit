# Лаб 11: Mutation testing, PIT

Д.Ууганбаяр, b232270004
F.CSA313 Программ хангамжийн чанарын баталгаа ба туршилт

## Орчин

```
$ java -version
openjdk version "17.0.16" 2025-07-15
OpenJDK Runtime Environment Homebrew (build 17.0.16+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.16+0, mixed mode, sharing)
$ mvn -version
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: /opt/homebrew/Cellar/maven/3.9.16/libexec
Java version: 17.0.16, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.16/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8
OS name: "mac os x", version: "26.5.2", arch: "aarch64", family: "mac"
```

JUnit 5.10.2, JaCoCo 0.8.12, PIT 1.16.1 (STRONGER операторууд), бүгд starter-ийн pom.xml-ээс.

## Эхний хэмжилт

```bash
mvn clean verify 2>&1 | tee results/mvn-verify-start.txt
cp target/site/jacoco/jacoco.csv results/jacoco-start.csv
mvn test-compile org.pitest:pitest-maven:mutationCoverage 2>&1 | tee results/pit-start.txt
```

[results/jacoco-start.csv](results/jacoco-start.csv): LINE_MISSED 0, LINE_COVERED 25, BRANCH_MISSED 3, BRANCH_COVERED 38. Line 25/25 = 100%, Branch 38/41.

![JaCoCo эхлэл](jacoco-start.png)

[results/pit-start.txt](results/pit-start.txt):

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 17 (27%)
>> Mutations with no coverage 0. Test strength 27%
```

Line coverage 100% ч 63 мутантын 46 нь амьд үлдсэн. Тестүүд мөр бүрийг ажиллуулдаг ч `assertNotNull`, `assertTrue(0 <= x <= 100)` гэх мэт үр дүнгийн утгыг шалгадаггүй тул код буруу утга буцаасан ч тест унахгүй. Хамралт нь код ажилласан эсэхийг л хэлдэг, тест алдааг барьж чадах эсэхийг хэлдэггүй.

## Хэсэг A: Амьд мутантуудын ангилал

46 амьд мутантыг PIT-ийн тайлангаас (`target/pit-reports/mn.edu.must.sqat/ScholarshipCalculator.java.html`) мөр мөрөөр нь үзэв. "removed conditional ... with true" нь тухайн нөхцөлийг үргэлж үнэн болгож шалгалтыг алгасдаг, "with false" нь үргэлж худал болгодог гэдгийг `javap -c`-ээр шалгаж харсан.

| Мөр | Мутаци (PIT-ийн тайлбар) | Тоо | Ангилал | Үндэслэл | Арга хэмжээ |
|---|---|---|---|---|---|
| 20 | changed conditional boundary (`score < 0` -> `<= 0`, `score > 100` -> `>= 100`) | 2 | Тест дутуу | 0 ба 100 хүчинтэй оноо тул мутант тэдгээрт exception шиднэ, зан төлөв өөрчлөгдөнө. | `letterGrade(0)="F"`, `letterGrade(100)="A"` |
| 23-26 | changed conditional boundary (`>= 90` -> `> 90` гэх мэт) | 4 | Тест дутуу | 90, 80, 70, 60 яг заагийн оноонд өөр үсэг буцна. | 90/89.99, 80/79.99, 70/69.99, 60/59.99 тест |
| 23-26 | removed conditional - replaced comparison check with true/false | 8 | Тест дутуу | Нөхцөл үргэлж үнэн/худал болж буруу үсэг буцаадаг ч `assertNotNull` үүнийг барихгүй. | `assertEquals("A", ...)` гэх мэт яг утга |
| 23-27 | replaced return value with "" for letterGrade | 5 | Тест дутуу | Хоосон мөр null биш тул `assertNotNull` давна, бодит үр дүн өөр. | Яг үсгийг шалгах |
| 36 | Changed switch default to be first case | 1 | Тест дутуу | "A" дүн default руу орж 0 оноо нэмэгдэнэ, голч буурна. | `gpa([95, 85]) = 3.5` яг утга |
| 38, 40 | Replaced double addition with subtraction (B: +3, D: +1) | 2 | Тест дутуу | Голч өөрчлөгдсөн ч 0-4 мужид үлддэг тул `assertTrue(муж)` давна. | `gpa` яг утгаар, B ба D-тэй массив |
| 44 | replaced double return with 0.0d for gpa | 1 | Тест дутуу | 0.0 мужид багтана, бодит голч өөр. | `gpa` яг утга |
| 48 | changed conditional boundary (`gpa < 0` -> `<= 0`, `credits < 0` -> `<= 0`) | 2 | Тест дутуу | gpa 0 ба кредит 0 хүчинтэй оролт, мутант тэдэнд exception шиднэ. | `scholarship(0, 0, false) = 0` |
| 48 | removed conditional - replaced comparison check with true (`gpa < 0` шалгалт алга) | 1 | Тест дутуу | Сөрөг голчтой тест байхгүй тул шалгалт хасагдсаныг мэдэхгүй. | `scholarship(-0.1, 10, false)` throw |
| 51 | removed conditional - replaced equality check with true/false | 2 | Тест дутуу | Зөрчил үл тоомсорлоход 100 буцна, үргэлж зөрчилтэй бол бүгд 0, хоёулаа 0-100 мужид. | Зөрчилтэй = 0, зөрчилгүй = 100 яг утга |
| 52 | boundary x2, removed conditional true x2, false x2 | 6 | Тест дутуу | 3.8 / 15 заагт 100 эсвэл 70 болж өөрчлөгдөнө, мужийн шалгалт ялгахгүй. | `(3.8, 15)=100`, `(3.79, 15)=70`, `(3.8, 14)=70` |
| 53 | boundary x2, removed conditional true x2, false x2 | 6 | Тест дутуу | 3.4 / 12 заагт 70 эсвэл 50 болж өөрчлөгдөнө. | `(3.4, 12)=70`, `(3.39, 12)=50`, `(3.4, 11)=50` |
| 54 | boundary, removed conditional true/false | 3 | Тест дутуу | 3.0 заагт 50 эсвэл 0 болно. | `(3.0, 0)=50`, `(2.99, 0)=0` |
| 52, 53, 54 | replaced int return with 0 for scholarship | 3 | Тест дутуу | 0 нь хүчинтэй хувь тул `assertTrue(0 <= s <= 100)` давна. | 100, 70, 50 яг утга |

Нийт 2+4+8+5+1+2+1+2+1+2+6+6+3+3 = 46. Equivalent гэж ангилсан мутант байхгүй: бүгд ямар нэг оролтод буцаах утга эсвэл exception-ийг өөрчилдөг. Ялгаа нь зөвхөн тестүүд яг утга шалгадаггүй (B1) ба заагийн оролт байхгүй (B2) байгаад.

## Хэсэг B: Тестүүдээ хүчтэй болгох

### B1: Assertion-уудыг яг утгатай болгосон

Оролтуудыг хэвээр нь үлдээж `assertNotNull`, `assertTrue(муж)`-ийг `assertEquals` болгосон: `letterGrade(95)="A"`, ..., `letterGrade(30)="F"`; `gpa([95, 85])=3.5`, `gpa([75, 65])=1.5`, `gpa([40])=0.0`; `scholarship(3.9, 16, false)=100`, `(3.5, 13)=70`, `(3.1, 5)=50`, `(2.0, 1)=0`, `(4.0, 20, true)=0`.

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage 2>&1 | tee results/pit-B1.txt
```

[results/pit-B1.txt](results/pit-B1.txt):

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 45 (71%)
>> Mutations with no coverage 0. Test strength 71%
```

27% -> 71%. "replaced return value", subtraction, switch, 51-р мөрийн зөрчлийн мутантууд бүгд үхсэн. Үлдсэн 18 нь бүгд зааг: 20, 23-26, 48, 52-54-р мөрийн boundary, мөн 48-р мөрийн `gpa < 0`, 52-53-р мөрийн нэг талын нөхцөл (жишээ нь кредитийн шалгалт) алгасагдсан "with true" мутантууд. Тестийн оролтууд заагаас хол (3.9/16, 3.5/13) учраас нөхцөлийн нэг тал хасагдсан ч үр дүн өөрчлөгдөхгүй байна.

### B2: Зааг утгын тестүүд

Нэмсэн тестүүд:
- `letterGrade`: 100, 90/89.99, 80/79.99, 70/69.99, 60/59.99, 0 ба гаднах -0.01, 100.01 exception.
- `gpa([95, 85, 75, 65, 30]) = 2.0`: switch-ийн A-F бүх дүн нэг массивт.
- `scholarship`: `(3.8, 15)=100`, `(3.79, 15)=70`, `(3.8, 14)=70`; `(3.4, 12)=70`, `(3.39, 12)=50`, `(3.4, 11)=50`; `(3.0, 0)=50`, `(2.99, 0)=0`; оролтын хязгаар `(0, 0)=0`, `(4.0, 0)=50`, `(-0.1, 10)` ба `(4.01, 10)` exception.

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage 2>&1 | tee results/pit-B2.txt
```

[results/pit-B2.txt](results/pit-B2.txt):

```
>> Line Coverage (for mutated classes only): 25/25 (100%)
>> Generated 63 mutations Killed 63 (100%)
>> Mutations with no coverage 0. Test strength 100%
```

![PIT эцсийн тайлан](pit-B2.png)

| Хэмжилт | Killed | Mutation Coverage |
|---|---|---|
| Эхлэл ([pit-start.txt](results/pit-start.txt)) | 17 / 63 | 27% |
| B1 ([pit-B1.txt](results/pit-B1.txt)) | 45 / 63 | 71% |
| B2 ([pit-B2.txt](results/pit-B2.txt)) | 63 / 63 | 100% |

Хэсэг A-д бүгдийг "тест дутуу" гэж ангилсан нь зөв байсан: B2-ын дараа нэг ч амьд мутант үлдээгүй тул equivalent гэж хасах зүйл гарсангүй. Line coverage гурван хэмжилтэд бүгд 25/25 байсан.

## Хэсэг C: Гараар нэг мутант

52-р мөрийн `gpa >= 3.8`-ийг гараар `gpa > 3.8` болгоод тест ажиллуулсан:

```bash
mvn test 2>&1 | tee results/mvn-test-manual-mutant.txt
git restore src/main
```

[results/mvn-test-manual-mutant.txt](results/mvn-test-manual-mutant.txt):

```
[ERROR] Tests run: 13, Failures: 1, Errors: 0, Skipped: 0
[ERROR]   ScholarshipCalculatorTest.scholarship_100_boundary:100 expected: <100> but was: <70>
```

B2-д нэмсэн `scholarship_100_boundary` тест унасан: `scholarship(3.8, 15, false)` 100 буцаах ёстой ч мутант 3.8-ыг ">" шалгалтаар хасаад 70 буцаасан. Үүний дараа `git restore src/main`-ээр буцааж, `git diff 32da5c1 -- src/main` хоосон гэдгийг шалгасан. Мутацитай кодыг commit хийгээгүй.

Өөрийн equivalent мутант: 24-р мөрийн `if (score >= 80) return "B";`-ийг `if (score >= 80 && score < 90) return "B";` болгох. 23-р мөр 90 ба түүнээс дээш оноонд аль хэдийн "A" буцаасан тул 24-р мөрд ирэх оноо үргэлж 90-ээс бага, нэмсэн `score < 90` үргэлж үнэн байх тул ямар ч оролтод үр дүн өөрчлөгдөхгүй, ямар ч тест үүнийг барьж чадахгүй. Туршиж үзэхэд 13 тест бүгд тэнцсэн, дараа нь кодыг буцаасан.

## Дүгнэлт

Starter-ийн тестүүд line 100%, branch 38/41 өгч байсан ч 63 мутантын зөвхөн 17-г (27%) барьсан. Хамралт нь мөр, салаа ажилласан эсэхийг л хэмждэг бол mutation score нь кодыг өөрчлөхөд тест унаж байгаа эсэхийг хэмждэг. `assertNotNull` эсвэл мужийн шалгалттай тест мөр бүрийг ажиллуулж хамралтыг өсгөдөг ч буруу утгыг барьдаггүй. Assertion-уудыг яг утгатай болгоход (B1) score 71% болж, зааг утгын тестүүд нэмэхэд (B2) 100% болсон. Line coverage энэ бүх хугацаанд 25/25 хэвээр байсан нь хамралт тестийн чанарыг хэлдэггүйг харуулж байна. AI тест бичихдээ ихэвчлэн кодыг дуудаад ерөнхий шалгалт хийдэг тул хамралт өндөр гарч болох ч алдааг барихгүй байх магадлалтай. Тиймээс AI-ийн бичсэн тестийг хамралтаар биш mutation score-оор шалгаж, амьд үлдсэн мутант бүрийг харах хэрэгтэй. Equivalent мутант байж болох тул 100% хүрэхгүй үед амьд мутант бүрийг гараар шалгах шаардлагатай.
