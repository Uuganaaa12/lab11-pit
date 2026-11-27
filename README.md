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
