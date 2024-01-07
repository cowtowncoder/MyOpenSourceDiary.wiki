# Open Source Diary of @cowtowncoder -- current (2024)

This is my (incomplete) public record of Open Source activities.

For earlier years you can find entries here:

* [2023](2023)
* [2022](2022)
* [2021 and before](2021-and-before)

## 2024

### January

* 2023-01-01 (mon): Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/437 -- another OSS-Fuzz found NPE
* 2023-02-02 (tue): Worked on https://github.com/FasterXML/jackson-datatypes-collections/pull/144 -- PR for Guava `Range` deserialization from "Stringified"
* 2023-02-03 (wed):
    * Completed and merged fix for https://github.com/FasterXML/jackson-modules-java8/issues/296 -- Date/Time polymorphic serialization with `DEDUCTION`
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/144 -- Guava `Range` deserialization from "Stringified" representation
* 2023-02-04 (thu):
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/pull/440 -- Another Ion-related OSS-Fuzz issue
    * Implemented initial part of https://github.com/FasterXML/jackson-core/issues/1149 -- Add `JsonParser.getNumberTypeFP()`
* 2023-02-06 (sat):
    * Worked on https://github.com/FasterXML/jackson-dataformats-binary/issues/443 -- `JsonParser.getNumberTypeFP()` for Binary backends
        * https://github.com/FasterXML/jackson-dataformats-binary/pull/444 -- First: Avro
        * https://github.com/FasterXML/jackson-dataformats-binary/pull/445 -- Second: CBOR
        * https://github.com/FasterXML/jackson-dataformats-binary/pull/446 -- Third: Ion
        * https://github.com/FasterXML/jackson-dataformats-binary/pull/447 -- Fourth: Protobuf
        * https://github.com/FasterXML/jackson-dataformats-binary/pull/448 -- Fifth: Smile
   * Solving :
        * Merged https://github.com/FasterXML/jackson-databind/pull/4304 -- Make `TypeIdResolver`s `java.io.Serializable`
