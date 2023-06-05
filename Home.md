# Open Source Diary of @cowtowncoder

This is my (incomplete) public record of Open Source activities.

Previous years:

* [2021 and before](2021-and-before)

## 2023

### January

* 2023-01-04 (wed): fixed https://github.com/FasterXML/jackson-databind/issues/3711 -- DEDUCTION, enums
* 2023-01-07 (sat):
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/363 -- CSV max number length checks
    * Merged https://github.com/FasterXML/jackson-core/pull/883 -- Delegate parser, end markers
    * Released JUG 4.1.0 (and fixed a few issues)
    * Fixed https://github.com/FasterXML/jackson-modules-java8/issues/259 -- Wrong module auto-registered
* 2023-01-14 (sat):
    * Woodstox 6.5.0 release (reverted OSGi metadata)
    * Merged https://github.com/FasterXML/jackson-databind/pull/3724 -- PR for fixing multiple Record bugs by unifying Creator handling
* 2023-01-15 (sun)
    * Follow-up work to resolve issues with DB#3724
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3063: `@JsonValue` with records
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3736: Avoid auto-detecting Fields
    * Fixed test issue wrt https://github.com/FasterXML/jackson-module-kotlin/issues/396 -- Kotlin test that now passes due fix in XML format module
* 2023-01-16 (mon, MLK day)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/890 -- `FilteringGeneratorDelegate` not setting context
    * Merged https://github.com/FasterXML/jackson-annotations/pull/211 -- new `JsonFormat.Feature` settings for Enums
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/190 -- Afterburner not working with custom filter changes
* 2023-01-17 (tue)
    * Merged https://github.com/FasterXML/jackson-jaxrs-providers/pull/167 -- unnecessary caching
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/12 -- unnecessary caching
* 2023-01-18 (wed): Fixed https://github.com/FasterXML/jackson-databind/issues/3742 -- wrong schemaType for `LongSerializer`
* 2023-01-19 (thu): Merged fix for https://github.com/FasterXML/jackson-databind/issues/3637 -- Add Enum features to `@JsonFormat`
* 2023-01-21 (sat):
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3741 -- missing delegation in StdDelegatingDeserializer
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3748 -- missing delegation in DelegatingDeserializer
* 2023-01-22 (sun): Jackson 2.13.5 patch release! https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.13.5
* 2023-01-23 (mon): https://github.com/FasterXML/jackson-databind/issues/3651 -- `BigDecimal` normalization via `JsonNodeFactory`
* 2023-01-25 (wed): Merged fix for https://github.com/FasterXML/jackson-module-kotlin/issues/580 -- Lazy load UNIT_TYPE (Kotlin)
* 2023-01-26 (thu): Changes related to https://github.com/FasterXML/jackson-databind/issues/3440 -- remove in-repo Javadocs for core components
* 2023-01-27 (fri):
    * Merged https://github.com/FasterXML/jackson-core/pull/899 -- Make `float`/`double` parsing deferred (lazy)
    * Merged https://github.com/FasterXML/jackson-databind/pull/3751 -- improvements to `TokenBuffer`, number parsing
    * Fixed: https://github.com/FasterXML/jackson-core/issues/898 -- minor flaw in `TokenFilterContext`
* 2023-01-28 (sat)
    * Jackson 2.14.2 release
    * Fixed https://github.com/FasterXML/jackson-core/issues/902 -- Add `JsonParser.getNumberValueDeferred()`
* 2023-01-29 (sun):
    * Merged https://github.com/FasterXML/jackson-databind/pull/3745 -- Mark rest of 2.x JsonSchema classes,methods deprecated
    * Merged https://github.com/ning/compress/pull/53 -- optional `sun.misc.unsafe` dep
         * Release 1.1.2 for `compress-lzf` ^^^
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/2536: Add `EnumFeature.READ_ENUM_KEYS_USING_INDEX` to work with existing "WRITE_ENUM_KEYS_USING_INDEX"

### February

* 2023-02-01 (wed): Merged https://github.com/FasterXML/jackson-core/pull/909 -- reverting 2.14.2 parsing code changes (Wrt licensing)
* 2023-02-03 (fri): Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/347 -- Add support for CBOR stringref extension
* 2023-02-04 (sat):
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/198 -- Gradle Module Metadata fixes
    * Fixed https://github.com/FasterXML/jackson-jr/issues/102 -- missing `module-info` dep from `annotationsupport`
    * Fixed https://github.com/FasterXML/jackson-jr/issues/103 -- missing LICENSE/NOTICE from jackson-jr
* 2023-02-05 (sun):
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/378 -- missing LICENSE/NOTICE
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/354 -- missing LICENSE/NOTICE
* 2023-02-06 (mon): Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/15 -- typo in LICENSE -- for many projects
* 2023-02-07 (tue):
    * Merged https://github.com/FasterXML/jackson-core/pull/917 -- Add method to replace `CsvTextBuffer`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3262: `InvalidDefinitionException` when calling `mapper.createObjectNode().putPOJO`
    * Merged https://github.com/FasterXML/jackson-module-jsonSchema/pull/151 -- Split JSON Schema module into JAXB, Jakarta
* 2023-02-08 (wed): Merged https://github.com/FasterXML/jackson-dataformats-text/pull/380 -- replace CSV-specific `TextBuffer` implementation with standard one from jackson-core
* 2023-02-09 (thu):
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/356 -- CBOR, minimal doubles feature
    * Merged https://github.com/FasterXML/jackson-databind/pull/3776 -- Enum, write as lower-case
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/373 -- YAML, quote positive numbers
* 2023-02-13 (mon):
    * Merged https://github.com/FasterXML/jackson-core/pull/864 -- fix [core#863] Max String value length limits
    * Merged https://github.com/FasterXML/jackson-databind/pull/3783 -- some databind tests
    * Merged PR for https://github.com/FasterXML/jackson-core/issues/844 -- SLSA release process
* 2023-02-15 (wed):
    * Merged PR https://github.com/FasterXML/jackson-modules-java8/pull/266 -- Optimization for Date/Time
    * Added `@k163377` as Kotlin module maintainer
* 2023-02-16 (thu):
    * Fixed https://github.com/FasterXML/jackson-core/issues/912 -- Base64 padding failure
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/568 -- Configurable linefeed for XML pretty-printing
* 2023-02-20 (mon):
    * Merged https://github.com/FasterXML/jackson-modules-java8/pull/267: Normalize ZoneId on deserialization
    * Merged https://github.com/FasterXML/jackson-core/pull/921: Add `JsonFactory.Feature` to disable charset detection
* 2023-02-21 (tue):
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3784: `PrimitiveArrayDeserializers$ByteDeser.deserialize` ignores `DeserializationProblemHandler` for invalid Base64 content
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/374: validate escape char settings
* 2023-02-26 (sun):
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/390 -- SnakeYAML version upgrade
    * Merged https://github.com/FasterXML/jackson-core/pull/927 -- FastDoubleParser (0.6 -> 0.7)
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/389 -- YAML "boolean-like" parsing feature flag
* 2023-02-27 (mon): Fixed https://github.com/FasterXML/jackson-databind/issues/3796 -- Enum, polymorphic
* 2023-02-28 (tue): Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/105 -- Guava dep to 23.6.1-jre

### March 2023

* 2023-03-01 (wed): Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/104 -- Guava Multimap polymorphic ser
* 2023-03-02 (thu): Merged fix for https://github.com/FasterXML/jackson-databind/issues/3638 -- Enums case-insesitive, numbers
* 2023-03-03 (fri): Fixed https://github.com/FasterXML/jackson-core/issues/937 -- Add `StreamConstraintsException`
* 2023-03-04 (sat):
    * Fixed https://github.com/FasterXML/jackson-datatype-joda/issues/130 -- Remove "org.joda.time.DateMidnight" support from Jackson 3.x
    * Merged https://github.com/FasterXML/jackson-core/pull/942 -- FastDoubleParser 0.8.0
* 2023-03-06 (mon):
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/576 -- Nesting tests for XML
    * Merged https://github.com/FasterXML/jackson-databind/pull/3810 -- databind/tree read constraints tests
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/396 -- Readme for YAML config aspects
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/102 -- Guava, case-insensitive Range
* 2023-03-09 (thu):
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/366 -- CBOR, writeRawUTF8String() not using offset
    * Merged https://github.com/FasterXML/jackson-jaxrs-providers/pull/170 -- new JaxRsFeature to read all content
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/16 -- new JakartaRsFeature to read all content
* 2023-03-10 (fri): Merged https://github.com/FasterXML/jackson-databind/pull/3819: Add convenience method `SimpleBeanPropertyFilter.filterOutAll()` as symmetric counterpart of `serializeAll()`
* 2023-03-11 (sat): Fixed https://github.com/FasterXML/jackson-databind/issues/3816 -- TokenBuffer.writeString(Reader) not implemented
* 2023-03-12 (sun): Merged fix for https://github.com/FasterXML/jackson-databind/issues/2968 -- `@JsonTypeInfo` read as target type
* 2023-03-13 (mon):
    * Merged fix for https://github.com/FasterXML/jackson-dataformat-xml/issues/533 -- (Android) java.lang.NoClassDefFoundError: Failed resolution of: Ljavax/xml/stream/XMLInputFactory
    * Merged https://github.com/FasterXML/jackson-databind/pull/3826 -- Throwable->Exception catching improvement
* 2023-03-14 (tue):
    * Merged https://github.com/FasterXML/jackson-core/pull/948 -- Symbol tables to use `StreamConstraintsException`
    * Merged Kotlin 2.15 branch to master (finally)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/2667 -- Naming strategy for Enums
* 2023-03-17 (fri): Fixed https://github.com/FasterXML/jackson-databind/issues/3809 -- Add Stream-friendly alternative to `ObjectNode.fields()`: `Set<Map.Entry<String, JsonNode>> properties()`
* 2023-03-18 (sat): Jackson 2.15.0-rc1 release!!!
* 2023-03-20 (mon):
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/7 -- Guava Multimap, sorting
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/286 as fixed: Conflict between `@JsonIdentityInfo` and Unwrapped Lists
* 2023-03-22 (wed):
    * Merged https://github.com/FasterXML/jackson-databind/pull/3837 -- TransformerFactory settings (safety)  
    * Implemented https://github.com/FasterXML/jackson-core/issues/962 -- Add `JsonFactory.setStreamReadConstraints()`
* 2023-03-23 (thu): Fixed https://github.com/FasterXML/jackson-core/issues/965 -- Gradle Module Metadata removed by shade plugin
* 2023-03-26 (sun): Filed https://github.com/FasterXML/jackson-dataformats-text/issues/406 -- SnakeYAML OSS-Fuzz -- also added failing unit test
* 2023-03-28 (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3836 -- `Optional<Boolean>` is not recognized as boolean field
    * Jackson 2.15.0-rc2 release
* 2023-03-30 (thu)
    * Merge https://github.com/FasterXML/jackson-databind/pull/3848 -- More testing for null-handling for `Record`s
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/578 -- XmlMapper duplicates `@JsonAppend` virtual properties
* 2023-03-31 (fri): Fixed https://github.com/FasterXML/jackson-databind/issues/3566 -- Enum factory problems 

### April 2023

* 2023-04-02 (sun): Merged https://github.com/FasterXML/jackson-benchmarks/issues/3 -- Currency/floating-point perf tests
* 2023-04-04 (tue): Fix https://github.com/FasterXML/jackson-core/issues/967 -- `BigDecimalParser` performance
* 2023-04-05 (wed):
    * Merged https://github.com/FasterXML/jackson-core/pull/979 -- BigInteger tests
    * PR for issue core/968: https://github.com/FasterXML/jackson-core/pull/980
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3814 -- StdJsonNodeDeserializer
    * Merged PR https://github.com/FasterXML/jackson-databind/pull/3791 -- Flush needs to flush read-only map too
* 2023-04-06 (thu):
    * https://github.com/FasterXML/jackson-core/pull/980 -- Fix [core#968] (BigInteger coercion, perf)
    * https://github.com/FasterXML/jackson-core/pull/981 -- SLSA debug for CI
    * Fix for https://github.com/FasterXML/jackson-core/issues/730 -- Number accuracy
* 2023-04-07 (fri): Fix https://github.com/FasterXML/jackson-core/issues/984 -- JsonGenerator.copyCurrentEventExact()
* 2023-04-08 (sat):
    * Merged test https://github.com/FasterXML/jackson-databind/pull/3867 -- JsonTypeId conflict
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/31 -- JSONP, BigInteger handling
* 2023-04-09 (sun):
    * Merged test https://github.com/FasterXML/jackson-dataformat-xml/pull/591 -- E-notation for XML root values
    * Merged PR https://github.com/FasterXML/jackson-datatypes-misc/pull/32 -- JSONP equivalent of JSR-353 BigDecimal/BigInteger fix
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/33 -- Same/similar to 32 ^^^
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/34 -- Jakarta-json-api version upgrade
* 2023-04-11 (tue):
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/411 -- TOML/fuzz + boundary condition
    * Merged fix for https://github.com/FasterXML/jackson-databind/pull/3854 -- Strict type ids
* 2023-04-12 (wed): Merged fix for https://github.com/FasterXML/jackson-databind/issues/3876 -- TypeFactory, specializedType, caching
* 2023-04-14 (fri):
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/415 -- Use LoaderOptions for enforce-unique-keys
    * Fixed https://github.com/FasterXML/jackson-datatypes-misc/issues/35 -- Update `org.json` dependency
* 2023-04-17 (mon): Fixed https://github.com/FasterXML/jackson-annotations/issues/221: Add `JsonFormat.Feature.READ_DATE_TIMESTAMPS_AS_NANOSECONDS`
* 2023-04-18 (tue): Lots.
    * Woodstox 6.5.1 release (after merging PR 172 for issue 170)
    * `jackson-dataformat-xml`, JAX-RS/Jakarta-RS providers: Woodstox 6.5.1 dep upgrade
* 2023-04-22 (sat):
    * Merged https://github.com/FasterXML/jackson-databind/pull/3880 -- Additional ObjectId tests, Javadoc improvements
    * Jakarta-RS upgrade of RESTeasy client dep
    * Merged https://github.com/FasterXML/jackson-jaxrs-providers/pull/173 --same for JAX-RS provider
* 2023-04-24 (sun): JACKSON 2.15.0 RELEASE !!!
* 2023-04-27 (thu):
    * Fix https://github.com/FasterXML/jackson-bom/issues/63 -- Gradle Module Metadata plugin 0.3.0 -> 0.4.0
    * Fix https://github.com/FasterXML/jackson-core/issues/999 -- GMM includes shaded dependency, shouldn't
    * Fix https://github.com/FasterXML/jackson-modules-base/issues/204 -- GMM shaded Asm for Afterburner, MrBean
* 2023-04-28 (fri):
    * Merged https://github.com/FasterXML/jackson-integration-tests/pull/19 -- Gradle Module Metadata test improvements
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/111 -- backport of Guava fix to 2.14
    * Merged https://github.com/FasterXML/jackson-core/pull/1003 -- jackson-core, FDP license/NOTICE
* 2023-04-30 (sun): Fix https://github.com/FasterXML/jackson-core/issues/1007 -- Improve `StreamReadConstraints` failure message

### May 2023

* 2023-05-01 (mon):
    * Merged https://github.com/FasterXML/jackson-databind/pull/3902 -- tests for SimpleModule
    * Merged fix for https://github.com/cowtowncoder/java-uuid-generator/issues/69 -- UUID Version 7
         * Release JUG 4.1.1 with fix ^^^
    * Merge fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/90 -- Guava Cache serializer
    * Fix https://github.com/FasterXML/jackson-datatypes-collections/issues/113 -- Guava dep 23.x->25.x
* 2023-05-03 (wed):
    * Merged https://github.com/FasterXML/jackson-databind/pull/3894 -- Only ignore Record Fields for Deserialization
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3913 -- NPE for StreamReadConstraints
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1012 -- `TextBuffer` overrun (negative array index)
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/116 -- Guava Cache deserialization
    * Fix https://github.com/FasterXML/jackson-databind/issues/3914, https://github.com/FasterXML/jackson-dataformats-text/issues/404: YAML type id for `DEDUCTION` type
* 2023-05-04 (thu):
    * Marked https://github.com/FasterXML/jackson-databind/issues/3895 as fixed (via different issue/PR)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3897 -- Record/POJO, 1-arg
* 2023-05-05 (fri):
    * Jackson 2.14.3 release!
    * Merged https://github.com/FasterXML/jackson-core/pull/1016 -- always follow CANONICALIZE
* 2023-05-06 (sat): Completed Jackson 2.15 Overview Blog Post: https://cowtowncoder.medium.com/jackson-2-15-release-overview-ecd10926aa83
* 2023-05-13 (sat): Fixed https://github.com/FasterXML/jackson-core/issues/1014 -- Max string value length too low (5 M)
* 2023-05-14 (sun)
    * Mother's day
    * Merged https://github.com/cowtowncoder/java-uuid-generator/pull/72 for UUID generator, new method; publish 4.2.0
* 2023-05-16 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3882 -- JsonNode.withArray()
    * Fixed https://github.com/FasterXML/jackson-core/issues/1023 -- FilterGeneratorDelegate, writeStartArray() delegation
    * Jackson 2.15.1 release!
* 2023-05-18 (thu):
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/379 -- Avro logback-test.xml in wrong place
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1027 -- multiple module-info.class files
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1028 -- Wrong checksum for `jackson-core`
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1032 -- missing LICENSE in 2.15.1
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3938: Record setter not included from interface (2.15 regression)
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/208 -- fixes Mr Bean Asm Maven dependency inclusion
* 2023-05-20 (sat): Released version `52` of https://github.com/FasterXML/oss-parent (after merging Dependabot-provided plug-in dep updates)
* 2023-05-21 (sun)
    * Merged https://github.com/FasterXML/jackson-core/pull/1019 -- Allow override of `StreamReadContraints` default with `overrideDefaultStreamReadConstraints()`
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/597 -- Serializing `Iterator` etc (fixes 3 issues)
    * Fix https://github.com/FasterXML/jackson-core/issues/1035 -- `DataInput`-backed parser, root value separator fix
* 2023-05-22 (mon)
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/209 -- Add Guice7 module
    * Merged https://github.com/FasterXML/jackson-core/pull/1036/ -- after re-creating as new PR -- add "Include Arrays" filter
* 2023-05-24 (wed) Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/599 -- Use `IterationType` for XML module
* 2023-05-25 (thu) -- Leia's Birthday, no OSS work!!!
* 2023-05-26 (fri) Merged https://github.com/FasterXML/jackson-databind/pull/3953 -- Use `JsonTypeInfo.Value`
* 2023-05-29 (mon)
    * Added test for https://github.com/FasterXML/jackson-dataformat-xml/issues/579 -- and closed as "working as intended"
    * Fixed https://github.com/FasterXML/jackson-core/issues/991 -- Change `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` default to `false`

### June 2023

* 2023-06-03 (sat):
    * https://github.com/FasterXML/jackson-core/issues/1039 -- Indicate "Redacted" (over "unknown") for non-included source
    * https://github.com/FasterXML/jackson-core/issues/1041 -- start using AssertJ for `jackson-core`

------

## 2022

### January

* 2022-01-02: Work on issues from TODO list
    * (core) https://github.com/FasterXML/jackson-core/issues/715 -- `TokenFilter`, empty Array / Object filtering
    * (core) https://github.com/FasterXML/jackson-core/issues/733 -- Add `StreamReadCapability.EXACT_FLOATS` to indicate whether parser reports exact floating-point values or not
* 2022-01-09: (sunday) Some more minor work:
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/162 -- Blackbird, fix classloader for Java 17
    * Merged https://github.com/FasterXML/jackson-jr/issues/91 -- jackson-jr, Enum + `@JsonCreator` / `@JsonValue`
* 2022-01-12: (wed) [dataformats-text#303](../../jackson-dataformats-text/issues/303): Update to SnakeYAML 1.30
* 2022-01-13: (thu) Woodstox 6.2.8 release after module-info fix
* 2022-01-14: (fri)
    * Aalto 1.3.1 release after merging PR: https://github.com/FasterXML/aalto-xml/pull/75
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3369 -- Enum from Object fail (14-Jan-2022)
* 2022-01-15: (sat) Add `StreamReadCapability.EXACT_FLOATS` defaults to binary formats (part via PR, part I had to add)
* 2022-01-16: (sun) Implement https://github.com/FasterXML/jackson-databind/issues/3373 -- writeTypeId with `null` ignored/skipped
* 2022-01-17: (mon, MLK) Minor work on https://github.com/FasterXML/jackson-databind/issues/3352 -- Modules, setAccess(), Records
* 2022-01-18: (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3368 -- SnakeCaseStrategy, mismatch?
* 2022-01-24: (mon) -- minor work, merged a test improvement (`jackson-core`)
* 2022-01-25: (tue) -- some more work
    * https://github.com/FasterXML/jackson-databind/pull/3293 -- use `getParameterCount()` since JDK8 can be used
* 2022-01-26: (wed) https://github.com/FasterXML/jackson-modules-base/issues/152 -- Jakarta XML Bind annotation dep (2.13.2)
* 2022-01-28 (fri) https://github.com/FasterXML/jackson-bom/issues/46 -- Module-info, JDK-11 -> JDK-9
* 2022-01-31 (mon) https://github.com/FasterXML/jackson-dataformats-text/issues/306 -- Error when generating/serializing keys with multilines and colon

### February

* 2022-02-11 (fri): Met with nice folks of [OSTIF](https://ostif.org/) wrt Google's New OSS security effort ("SOS"?) -- https://security.googleblog.com/2021/10/introducing-secure-open-source-pilot.html
* 2022-02-12 (sat): https://github.com/FasterXML/jackson-dataformats-text/issues/308 -- CSV, default view, schema
* 2022-02-13: (sun)
    * Release note updates wrt "Ion/#302" (fixed in 2.13.1), filed "databind#3397" (JsonNodeDeserializer, fixed in 2.13.0), links to README of `smile-format-specification` ("smile-format-specification#18")
    * Investigation, thinking towards solving Performance/Security issues:
        * [core#637](https://github.com/FasterXML/jackson-core/issues/637) -- Processing Limits for streaming API
        * [core#736](https://github.com/FasterXML/jackson-core/issues/736) -- `JsonPointer`, excessive memory usage
        * [databind#2816](https://github.com/FasterXML/jackson-databind/issues/2816) -- `UntypedObjectDeserializer`, recursion, OOME
* 2022-02-20 (sun): Fixed https://github.com/FasterXML/smile-format-specification/issues/17 -- Smile spec expected handling of "unused" bits encoding
* 2022-02-25 (fri): Added tests for https://github.com/FasterXML/jackson-dataformats-binary/issues/312 -- Names with `null` bytes colliding
* 2022-02-26 (sat):
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/312 -- Names with `null` bytes colliding
    * Evaluated https://github.com/FasterXML/jackson-databind/issues/3404 and added a (passing) unit test (duplicate)

### March

* 2022-03-02 (wed) https://github.com/FasterXML/jackson-databind/issues/3405 -- preliminary work (create issue, start branch) on `JSTEP-7`  / `DataTypeFeature`
* 2022-03-04 (fri) merged https://github.com/FasterXML/jackson-dataformats-binary/issues/311 -- `IonObjectMapper` does not throw JacksonException for some invalid Ion
    * continue work on https://github.com/FasterXML/jackson-databind/issues/3405 -- `DataTypeFeature` scaffolding
* 2022-03-05 (sat) Bit of work on issue #3405 (see above)
* 2022-03-06 (sun) Jackson 2.13.2 release! https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.13.2
* 2022-03-08 (tue) Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/20 -- JSON-P/jsr-353: missing `JsonValue` to `null`
* 2022-03-09 (wed) https://github.com/FasterXML/jackson-databind/issues/3412: Revert earlier [databind#3293] for 2.13 to help with Android compatibility
* 2022-03-17 (thu) Released 2.13.2 of Kotlin module
* 2022-03-19 (sat) Major work on https://github.com/FasterXML/jackson-databind/issues/3405 -- `DatatypeFeature` -- finally
* 2022-03-20 (sun) Implemented https://github.com/FasterXML/jackson-databind/issues/3421 -- Add `JsonNodeFeature.READ_NULL_PROPERTIES`
* 2022-03-21 (mon): 
    * Merge fix for https://github.com/FasterXML/jackson-databind/issues/3419 -- `UnresolvedForwardReference` performance improvements
    * Merged 2.13 fix for https://github.com/FasterXML/jackson-databind/issues/2816 -- Deep UntypedObjectDeserializer -- need to release a micro-patch
* 2022-03-24 (thu) Released Jackson 2.13.2.1 micro-release for [CVE-2020-36518]
* 2022-03-26 (sat) Released Jackson 2.12.6.1 micro-release for [CVE-2020-36518]
* 2022-03-28 (mon):
    * Released Jackson 2.13.2.2 micro-release to fix issues wrt GMM in 2.13.2.1
    * Merged for Joda: https://github.com/FasterXML/jackson-datatype-joda/pull/125

### April

* 2022-04-01 (fri): Merged https://github.com/FasterXML/jackson-core/pull/744: (too long exception for BigDecimal parse)
* 2022-04-05 (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3446 -- can't deserialize `java.lang.StringBuffer`
    * Backported https://github.com/FasterXML/jackson-databind/pull/3422 fix in 2.13.3
* 2022-04-07 (thu): Merged  https://github.com/FasterXML/jackson-databind/pull/3445 -- Do not strip generic type from `Class<C>` when resolving `JavaType`
* 2022-04-20 (wed)
    * Merged https://github.com/FasterXML/jackson-core/issues/750 -- Remove workaround for old issue with a particular double
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3450 -- DeserializationProblemHandler is not working with wrapper type when returning null
* 2022-04-21 (thu) Merged https://github.com/FasterXML/jackson-modules-java8/pull/240 -- `LocalDateDeserializer` should use CoercionConfig
* 2022-04-24 (sun)
    * Fixed https://github.com/FasterXML/aalto-xml/issues/78 -- Async parsing turns &quot; inside element content into apostrophe
    * Release Aalto 1.3.2 with above fix
* 2022-04-25 (mon) Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/322 (to fix matching 317) -- Ion error handling
* 2022-04-28 (thu) Added unit test for https://github.com/FasterXML/jackson-modules-java8/issues/234 -- Problem with Enum, `@JsonCreator`, parameter names
* 2022-04-29 (fri)
    * Merged Woodstox PR for issue 242: `XMLEventReader` always returns the full content in text events, even if coalescing disabled
    * Merged https://github.com/FasterXML/jackson-modules-java8/pull/242 -- Fix InstantSerializer ignoring the JsonFormat shape

### May

* 2022-05-01 (sun) Merged https://github.com/FasterXML/jackson-databind/pull/3417 -- Allow (de)serializing records using Bean(De)SerializerModifier even when reflection is unavailable
* 2022-05-03 (tue, day-off)
    * https://github.com/FasterXML/jackson-core/pull/745 -- `jackson-core` Java minimum to Java 8
    * https://github.com/FasterXML/jackson-jr/issues/95 -- Java 8 baseline for `jackson-jr`
    * https://github.com/FasterXML/jackson-databind/issues/3476 -- Implement `JsonNodeFeature.WRITE_NULL_PROPERTIES`
    * https://github.com/FasterXML/jackson-databind/issues/3447 -- Deeply nested JsonNode throws StackOverflowError for toString()
* 2022-05-04 (wed)
    * https://github.com/FasterXML/jackson-modules-base/issues/169 -- Blackbird fail b/w ClassLoaders
* 2022-05-14 (sat): Jackson 2.13.3 release
* 2022-05-15 (sun):
    * Some 2.13.3 performance benchmark runs
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/324 -- `@AvroNamespace` annotation
* 2022-05-16 (mon)
    * Investigated https://github.com/FasterXML/jackson-dataformat-xml/issues/498 -- found an issue with `jackson-databind`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3357 -- `@JsonIgnore` vs `@JsonProperty`
* 2022-05-20 (fri)
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/95 -- fix to "Pair" etc of `eclipse-collections`
* 2022-05-24 (tue)
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/177 -- Jakarta XML Bind, fix activation dependency
* 2022-05-26 (thu):
    * https://github.com/FasterXML/jackson-bom/issues/53 -- explain "micro-patch" in `jackson-bom` README
    * https://github.com/FasterXML/jackson-databind/issues/3275 -- JDK 17, Exception serialization
* 2022-05-27 (fri): https://github.com/FasterXML/jackson-databind/issues/3497 -- Deserialization of Throwables with PropertyNamingStrategy does not work
* 2022-05-31 (mon): (finished) https://github.com/FasterXML/jackson-databind/issues/3473 -- re-implementation of \#2816 for 2.14

### June

* 2022-06-09 (thu): (databind) https://github.com/FasterXML/jackson-databind/pull/2541 -- Polymorphic deser, merge
* 2022-06-10 (fri): (core) https://github.com/FasterXML/jackson-core/pull/763: `JsonFactory.createParser()` with `File` may leak `InputStream`s
* 2022-06-12 (sun)
    * (core) https://github.com/FasterXML/jackson-core/pull/764: `JsonFactory.createGenerator()` with `File` may leak `OutputStream`s
* 2022-06-14 (tue)
    * (java-uuid-generator) https://github.com/cowtowncoder/java-uuid-generator/issues/41 -- Add support for Variant 6
* 2022-06-16 (thu)
    * (core) https://github.com/FasterXML/jackson-core/pull/762 -- Make JsonPointer java.io.Serializable
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3338 -- `configOverride.setMergeable(false)` not supported by `ArrayNode`
* 2022-06-19 (sun, Father's day :) )
    * (java8 date/time) https://github.com/FasterXML/jackson-modules-java8/pull/245 -- Failing tests for issue 244 (timezone/offset handling)
    * (java-uuid-generator) https://github.com/cowtowncoder/java-uuid-generator/pull/52 -- Add "fromEgressInterface" variants
* 2022-06-20 (mon, Juneteenth)
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3493 -- serialization of `ByteArrayOutputStream`
        * Follow-up issue: https://github.com/FasterXML/jackson-databind/issues/3522
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3481 -- Filter to check `null`s every time
        * Merge PR https://github.com/FasterXML/jackson-databind/pull/3486
    * (databind) https://github.com/FasterXML/jackson-databind/pull/3475 -- Use "fast double parser" (merged via jackson-core)
* 2022-06-21 (tue)
    * (streaming) Merged https://github.com/FasterXML/jackson-core/pull/773 -- Add option to accept non-standard trailing decimal point
    * (streaming) Merged https://github.com/FasterXML/jackson-core/pull/749 -- Fast floating-point writes too
* 2022-06-23 (thu)
    * (streaming) Merged https://github.com/FasterXML/jackson-core/pull/774 -- Add option to accept leading plus sign for numbers
* 2022-06-26 (sun)
    * (CSV) Merged https://github.com/FasterXML/jackson-dataformats-text/pull/314 -- Support fast FP reads, writes, for CSV
    * ... many fixes to testing, handling of `jackson-core` non-standard JSON parsing
* 2022-06-27 (mon)
    * (woodstox) https://github.com/FasterXML/woodstox/pull/151 -- OSGi metadata
    * Woodstox 6.3.0
* 2022-06-30 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/3531 -- New `LRUMap` impl (issue [databind#3530])
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3311 -- Limit `SerializerCache` size (for 2.x too)
    * Merged https://github.com/FasterXML/jackson-databind/pull/3509 -- Int-to-Float Coercion Config settings

### July

* 2022-07-01 (fri)
    * (uuid) https://github.com/cowtowncoder/java-uuid-generator/issues/46 -- Add Variant v7
    * (uuid) https://github.com/cowtowncoder/java-uuid-generator/issues/55 -- Add "Main-Class" make executable jar
* 2022-07-03 (sun): (core) https://github.com/FasterXML/jackson-core/issues/788 -- Fix `JsonPointer.empty()` behavior
* 2022-07-05 (tue):
    * (ion) Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/325 -- auto-close
* 2022-07-10 (sun):
    * (core) https://github.com/FasterXML/jackson-core/issues/793 -- Start "com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-13 (wed): (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/96 -- "com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-14 (thu):
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3542 -- com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
    * (dataformats-binary) https://github.com/FasterXML/jackson-dataformats-binary/issues/332 -- com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-16 (sat): (dataformat-xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/539 -- com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-17 (sun): (modules-base) https://github.com/FasterXML/jackson-modules-base/issues/182 -- com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-22 (fri): (dataformats-text) https://github.com/FasterXML/jackson-dataformats-text/issues/320 -- com.fasterxml.jackson" -> "tools.jackson" rename (for JSTEP-1)
* 2022-07-25 (mon):
    * (core): https://github.com/FasterXML/jackson-core/pull/798 -- Avoid copy when parsing `BigDecimal`
    * (core): https://github.com/FasterXML/jackson-core/issues/478 -- Provide implementation of async JSON parser fed by `ByteBufferFeeder`
        * via PR https://github.com/FasterXML/jackson-core/pull/795
* 2022-07-26 (tue): Convert `jackson-modules-java8` to "tools.jackson"
* 2022-07-28 (thu):
    * (databind) https://github.com/FasterXML/jackson-databind/issues/1980 -- Add JsonNode.withObject(JsonPointer)` / `withArray(JsonPointer)`
    * (core) https://github.com/FasterXML/jackson-core/issues/785 -- Make JsonGenerator.writeXxx() methods chainable

### August

* 2022-08-01 (mon): (databind) https://github.com/FasterXML/jackson-databind/issues/3559: Support `null`-valued `Map` fields with "any setter"
* 2022-08-02 (tue):
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3394:  Allow use of `JsonNode` field for `@JsonAnySetter`
    * (core) https://github.com/FasterXML/jackson-core/issues/768: Jackson bundles are missing OSGi's osgi.serviceloader metadata
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3500: Add optional explicit `JsonSubTypes` repeated names check
* 2022-08-03 (wed):
    * (date/time) https://github.com/FasterXML/jackson-modules-java8/issues/224: DurationSerializer ignores format pattern if nano-second serialization enabled
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3551: Kotlin, Creator -- [NOT VALID BUG]
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3530: Deserialize missing value of `EXTERNAL_PROPERTY` type using custom `NullValueProvider`
* 2022-08-13 (sat):
    * (core) https://github.com/FasterXML/jackson-core/issues/811 -- Add Bounds checks to fix OSS-Fuzzer found problems
    * (woodstox) Release version 6.3.1
    * (jaxrs-providers) https://github.com/FasterXML/jackson-jaxrs-providers/issues/158 -- rename as "tools.jackson"
    * (jakarta-providers) https://github.com/FasterXML/jackson-jakarta-rs-providers/issues/6 -- rename as "tools.jackson"
    * (datatypes-collections) https://github.com/FasterXML/jackson-datatypes-collections/issues/98 -- rename as "tools.jackson"
* 2022-08-21 (sun):
    * (csv) https://github.com/FasterXML/jackson-dataformats-text/issues/285 -- Missing columns from header line
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3565 -- `Arrays.asList()` value deserialization has changed from mutable to immutable in 2.13
* 2022-08-23 (tue): (databind) https://github.com/FasterXML/jackson-databind/issues/3582 -- Prevent deeply-nested wrapper Arrays
* 2022-08-30 (tue):
    * (yaml) Merged https://github.com/FasterXML/jackson-dataformats-text/issues/329 -- upgrade to SnakeYAML 1.31
    * (xml) Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/544 -- `@XmlText`, `@JsonRawValue` not playing nice together

### September

* 2022-09-06 (tue)
    * (databind) https://github.com/FasterXML/jackson-databind/issues/3590 -- Too deep nesting for unwrap-array, primitives
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/491 -- XmlMapper 2.12 regression: no default no-arg ctor found
    * (xml) https://github.com/FasterXML/jackson-dataformat-xml/issues/538 -- Required attribute of @JsonProperty is ignored when deserializing from XML
* 2022-09-07 (wed): (cbor) Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/338 -- pass "current value" with `writeStartObject()` overload
* 2022-09-10 (sat):
    * (jackson-jr) https://github.com/FasterXML/jackson-jr/issues/98 -- Bad module-info
    * (properties) https://github.com/FasterXML/jackson-dataformats-text/issues/169 -- (merged PR) Add path separator configuration
* 2022-09-11 (sun): (xml) https://github.com/FasterXML/jackson-dataformat-xml/pull/531 -- (merged PR) Add processors to allow transforming invalid XML names into valid
* 2022-09-13 (tue): (yaml) https://github.com/FasterXML/jackson-dataformats-text/pull/334 -- (merged PR) Add  `YAMLParser.Feature.USE_LONG_KEYS` for keys above 128 character
* 2022-09-23 (fri): (date/time) https://github.com/FasterXML)/jackson-modules-java8/issues/249: `YearMonthDeserializer` fails for year > 9999
* 2022-09-24 (sat): Merge PR for https://github.com/FasterXML/jackson-dataformats-text/issues/337 -- Allow override of SnakeYAML parse size limit
* 2022-09-25 (sun): Release 2.14.0-rc1
* 2022-09-30 (fri):
    * Merge PR https://github.com/FasterXML/jackson-dataformats-binary/pull/341 -- Ion library dependency upgrade
    * Merge PR https://github.com/FasterXML/jackson-databind/pull/3505 -- Fix deduction deserializer with DefaultTypeResolverBuilder

### October

* 2022-10-02 (Sun)
    * Merge PR https://github.com/FasterXML/jackson-databind/pull/3608 -- CoercionConfig check for "Int to String" coercion
* 2022-10-04 (Tue)
    * Merge PR https://github.com/FasterXML/jackson-core/issues/717 -- Allow configuring of upper-/lower-case of Hex escapes
    * Merge PR https://github.com/FasterXML/jackson-databind/pull/3609 -- Allow non-boolean return type for "is-getters" with `MapperFeature.ALLOW_IS_GETTERS_FOR_NON_BOOLEAN`
    * Update YAML format module to use "max document size" setting for "snakeyaml-engine" in 3.0
    * Fix https://github.com/FasterXML/jackson-core/issues/818 -- `JsonPointer` parsing, recursion
* 2022-10-05 (Wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3613 -- float/boolean to String coercion checks
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3484 -- Update `MapDeserializer` to support `StreamReadCapability.DUPLICATE_PROPERTIES`
* 2022-10-10 (Mon): Jackson 2.14.0-rc2 release
* 2022-10-11 (Tue):
    * Fixed https://github.com/FasterXML/jackson-core/issues/736 -- `JsonPointer`, nesting, OOME
* 2022-10-22: (Sat)
    * Merged https://github.com/FasterXML/jackson-core/pull/826 -- Use BigDecimalParser for long BigIntegers
    * Merged https://github.com/FasterXML/jackson-module-kotlin/pull/590 -- Kotlin 1.5 test workaround
* 2022-10-23: (Sun)
    * https://github.com/FasterXML/jackson-databind/issues/3633 -- expose `PropertyNamingStrategy.translate()`
    * Merged https://github.com/FasterXML/jackson-core/pull/828 -- Lazy parsing for `BigInteger`
    * Merged https://github.com/FasterXML/jackson-module-kotlin/pull/583 -- Ignore open-ended property (to fix Kotlin 1.7.20 support)
* 2022-10-28: (Fri) Released Jackson 2.14.0-rc3
* 2022-10-29: (Sat) https://github.com/FasterXML/jackson-core/issues/834 -- ReaderBaseJsonParser._verifyRootSpace() can cause buffer boundary failure

### November

* 2022-11-02 (Wed):
    * Publish Jackson Security Audit doc by AdaLogics/OSTIF
    * https://github.com/FasterXML/jackson-modules-base/issues/187 -- Remove stack trace from Blackbirds warnings wrt missing MethodHandles.lookup() (on Java 8)
* 2022-11-05 (Sat):
    * Jackson 2.14.0 release !!!
* 2022-11-11 (Fri): Investigated: https://github.com/FasterXML/jackson-dataformat-xml/issues/553 -- SUE
* 2022-11-15 (Tue): Merged PR for: https://github.com/FasterXML/jackson-databind/issues/3655 -- Array unwrapping, Enums
* 2022-11-15 (Wed): Merged PR to fix: https://github.com/FasterXML/jackson-dataformats-text/issues/352 -- Disabling `CsvParser.Feature.FAIL_ON_MISSING_HEADER_COLUMNS` has no effect
* 2022-11-18 (Fri) -- No OSS work; the Annual Beaujolais Nouveau Party instead!!!
* 2022-11-20 (Sun):
    * Merged PR https://github.com/FasterXML/jackson-datatypes-misc/pull/26 -- Json Patch fix
    * Merged PR https://github.com/FasterXML/jackson-databind/pull/3675 -- Increased heap usage in 2.14.0
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/547 -- actually via https://github.com/FasterXML/jackson-databind/issues/3676 -- Allow "JsonCreator.Mode.PROPERTIES" creators' use for "empty" coercion
* 2022-11-21 (Mon):
    * Merged PR https://github.com/FasterXML/jackson-dataformats-binary/pull/344 -- Smile decoding improvement
    * Jackson 2.14.1 release!
* 2022-11-22 (Tue): Merged PR https://github.com/FasterXML/jackson-dataformats-text/pull/356 -- TOML parsing fix
* 2022-11-25 (Fri):
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3682: Transient `Field`s are not ignored as Mutators if there is visible Getter
    * Merged PRs for "limit number length" like https://github.com/FasterXML/jackson-core/pull/845
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1751 -- Allow "int" as Type Id
* 2022-11-29: (Tue)
    * Fixed https://github.com/FasterXML/jackson-datatypes-misc/issues/28 -- Serializers for JsonPatch/JsonMergePatch

### December

* 2022-12-01: (Thu) https://github.com/FasterXML/jackson-databind/issues/3654 -- Infer "DELEGATING" from `@JsonValue`
* 2022-12-02: (Fri) Merged -- https://github.com/FasterXML/jackson-core/pull/851 -- Add `StreamReadFeature.USE_FAST_BIG_DECIMAL_PARSER` to enable faster `BigDecimal`, `BigInteger` parsing
* 2022-12-xx: (missing entries wrt merging various max-num-len PRs)
* 2022-12-14: (Wed) Fixed merge issue with YAML/3.0 -- https://github.com/FasterXML/jackson-dataformats-text/pull/362
* 2022-12-16: (Fri) Merged https://github.com/FasterXML/jackson-modules-java8/pull/255 -- Date/Time, schema generation
* 2022-12-17: (Sat) Merged fix for https://github.com/FasterXML/jackson-datatype-hibernate/issues/158 -- Hibernate 6 module
* 2022-12-20: (Tue) Merged fix for https://github.com/FasterXML/jackson-databind/issues/3699 -- Allow custom ObjectNode

-----

## 2021

(way too incomplete, partly due to starting my new job at DataStax in July)

### December

* 2021-12-15: Jackson 2.12.6 patch (last 2.12)
    * 1 CVE
* 2021-12-18: Jackson 2.13.1 patch
    * Same CVE as 2.12.6
* 2021-12-19: Blogged about "Jackson & log4j/Logback"; sent an email about CVE/sec-issue DB#3328
* 2021-12-26: Fixed a few issues from TODO list, thanks to being snowed in
* 2021-12-27: more of the same
* 2021-12-31:
    * https://github.com/FasterXML/jackson-core/pull/732: Maven wrapper for `jackson-core`
    * Blog:https://cowtowncoder.medium.com/converting-between-java-util-uuid-and-byte-d53042789620

### November

* 2021-11-20: Woodstox 6.2.7 release

### September

* 2021-09-30: Jackson 2.13.0 release -- right at the end of Q3 (time crunch)

## 2020

### March

* Jackson 2.11.0.rc1 (first and only release candidate)

### April

* Week of 21.4 2020: [Jackson 2.11](https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.11) released!

-----

## 2019

### September

* Week of 9. 9. 2019
    * Joined Tidelift as Lifter, subscribed the first packages
    * Furious work towards Jackson 2.10 release
    * BufferRecycler fixes for Aalto, Woodstox

-----

## 2018

### August

* Week of 22. 8. 2016:
    * Released Jackson 2.7.7 patch
* Week of 29. 8. 2016:
    * Released Jackson 2.8.2

-----

## 2012

### April

* [Week of 16. 4. 2012](wiki/WeekOf2012_04_16): starting Diary, minor Woodstox fixes
* [Week of 23. 4. 2012](wiki/WeekOf2012-04-23): Jackson fixes, 2.0.1 release; ClassMate progress
* [Week of 30. 4. 2012](wiki/WeekOf2012-04-30): Jackson fixes, 1.9.7 release; YAML plug-in 2.0.0

### May

* [Week of 7. 5. 2012](wiki/WeekOf2012-05-07): Minor Async HTTP Client cleanup
* [Week of 14. 5. 2012](wiki/WeekOf2012-05-14): Jackson 2.0.2 releases, Ning/compress work
* [Week of 21. 5. 2012](wiki/WeekOf2012-05-21): Work on Ning/compress, AHC, Jackson/Smile, Jackson/XML

### June

* [Week of 11. 6. 2012](wiki/WeekOf2012-06-11): Streaming binary handling for Jackson, modules
* Week of Vacation -- no activities beyond some email exchanges
* [Week of 25. 6. 2012](wiki/WeekOf2012-06-25): Jackson 2.0.4 updates, completing binary handling, initial draft of Jackson 2.1 scope

