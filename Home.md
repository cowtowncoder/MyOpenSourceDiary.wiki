# Open Source Diary of @cowtowncoder -- current (2023)

This is my (incomplete) public record of Open Source activities.

For earlier years you can find entries here:

* [2023](2023)
* [2022](2022)
* [2021 and before](2021-and-before)

## 2024

### January

* 2023-01-01 (mon):
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/437 -- another OSS-Fuzz found NPE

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

* 2023-06-03 (sat): (Lila's Prom day)
    * https://github.com/FasterXML/jackson-core/issues/1039 -- Indicate "Redacted" (over "unknown") for non-included source
    * https://github.com/FasterXML/jackson-core/issues/1041 -- start using AssertJ for `jackson-core`
* 2023-06-04 (sun): (Leia's Graduation party from UW Foster School of Business)
    * Merge https://github.com/FasterXML/jackson-databind/pull/3962 (for #3924) -- Fix for incorrect coercion fail type wrt to-String from Array/Object
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/119 (fix for #117) -- `ImmutableRangeSet` deserialization
* 2023-06-05 (mon): Merged https://github.com/FasterXML/jackson-datatype-hibernate/pull/173 -- Hibernate, PersistentSet/Collection serialization
* 2023-06-06 (tue):
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/120 -- Guava, RangeSetDeserializer backport from 3.0.
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3877 -- Add new `OptBoolean` valued property in `@JsonTypeInfo`, handling, to allow per-polymorphic type loose Type Id handling
* 2023-06-07 (wed): Merged https://github.com/FasterXML/jackson-databind/pull/3970 -- follow-up to #3877 (see above)
* 2023-06-12 (mon):
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3838 -- ObjectId failure not happening in some cases
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3968 -- Record alt. constructor detection problems
* 2023-06-13 (tue): -- Lila's HS Grad party!
    * Merged https://github.com/FasterXML/jackson-core/pull/1042 -- configurable Spacing for indentation
* 2023-06-15 (thu): Merged fix for https://github.com/FasterXML/jackson-databind/issues/2787: Mix-ins do not work for `Enum`s
* 2023-06-17 (sat): Merged https://github.com/FasterXML/jackson-databind/pull/3991 -- further improvements to Enum handling wrt annotations
* 2023-06-18 (sun): -- Fathers' day!
    * Merged PR to fix https://github.com/FasterXML/jackson-core/issues/1050 -- `Version` & snapshot-info
* 2023-06-19 (mon): Juneteenth (day-off from work)
    * Merged PR to fix https://github.com/FasterXML/jackson-modules-java8/issues/272 -- `Instant` deserialization, nano-second override
    * Merged PR https://github.com/FasterXML/jackson-databind/pull/3996 -- helper method `JsonTypeResolverBuilder.withSettings()`
    * Implemented https://github.com/FasterXML/jackson-databind/issues/3965 -- `ObjectNode` + JsonNodeFeature.WRITE_SORTED_PROPERTIES
    * Merged https://github.com/FasterXML/jackson-databind/pull/3994 -- test refactoring wrt Records
    * Fix to Smile format backend, buffer recycling with https://github.com/FasterXML/jackson-dataformats-binary/pull/385
    * Merge https://github.com/FasterXML/jackson-core/pull/1051 -- adding `JsonGeneratorDelegate`
* 2023-06-20 (tue): Merged PR https://github.com/FasterXML/jackson-modules-java8/pull/278 -- clean up for base-class constructors
* 2023-06-21 (wed): Merged PR https://github.com/FasterXML/jackson-modules-base/issues/181 -- Blackbird Proxy, JDK 17

(Vacation in Istanbul from 21st to 2023-07-02)

### July 2023

* 2023-07-04 (tue): (US Independence Day)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4008 -- Optimize `ObjectNode.findValue(s)` etc
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4011 -- `TypeParser`, nesting
* 2023-07-06 (thu): Fixed https://github.com/FasterXML/jackson-databind/issues/4009 -- `Locale` from "" 
* 2023-07-07 (fri): Merged fix for https://github.com/FasterXML/jackson-core/issues/1048 -- StreamWriteConstraints, max nesting depth
* 2023-07-10 (mon):
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4021 -- TooDeepNesting for JsonNode serialization
    * Merged https://github.com/FasterXML/jackson-databind/pull/4024/ -- EnumNaming test improvements
* 2023-07-11 (tue):
    * Merged https://github.com/FasterXML/jackson-core/pull/1059 -- `ByteArrayBuilder` fix (harmless)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/602 -- StreamWriteConstraints for XML backend
    * Merged https://github.com/FasterXML/jackson-databind/pull/4025 -- further Enum handling improvements
* 2023-07-13 (thu):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4032 -- Enum handling clean-up
    * Merged https://github.com/FasterXML/jackson-databind/pull/4033 -- Enum handling clean-up
    * Merged https://github.com/FasterXML/jackson-databind/pull/4034 -- Enum handling clean-up
* 2023-07-15 (sat):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4036 -- Support `@JsonProperty` for Enums even when using `toString()`
    * Merged https://github.com/FasterXML/jackson-databind/pull/4037 -- Fix `Enum` deserialization to use `@JsonProperty`, `@JsonAlias` even if `EnumNamingStrategy` used
    * Merged https://github.com/FasterXML/jackson-databind/pull/4038 -- Enum deser clean-up
    * Merged https://github.com/FasterXML/jackson-databind/pull/4039 -- Enum serialization improvements
    * Merged https://github.com/FasterXML/jackson-databind/pull/4040 -- Enum serialization improvements
    * Merged https://github.com/FasterXML/jackson-databind/pull/4041 -- EnumValues caching bug fix
* 2023-07-17 (mon):
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/37 -- JSON-P, classpath scanning optimization (use Provider)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4043 -- Enum serialization fix (minor) wrt lower-casing
* 2023-07-18 (tue): Fixed https://github.com/FasterXML/jackson-jr/issues/106 -- Double-closing of `JsonGenerator` in `JSON` (3.0.0)
* 2023-07-19 (wed): Fixed https://github.com/FasterXML/jackson-databind/issues/3948 -- `@JsonIgnore` on `transient` Field ignored
* 2023-07-24 (mon): Fixed https://github.com/FasterXML/jackson-databind/issues/3992 -- Record, `@JsonIgnore`, deserialization
* 2023-07-25 (tue):
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3906 -- Record, Constructor auto-detection
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4047 -- `ObjectMapper.valueToTree()` will ignore the configuration `SerializationFeature.WRAP_ROOT_VALUE`
* 2023-07-26 (wed): Merged https://github.com/FasterXML/jackson-databind/pull/4056 -- add `ObjectMapper.treeToValue(JsonNode, TypeReference)`
* 2023-07-27 (thu): Merged https://github.com/FasterXML/jackson-databind/pull/4060 -- expose method to know if running on GraalVM
* 2023-07-28 (fri):
    * Merged https://github.com/FasterXML/jackson-core/pull/1067 -- Add `ErrorReportConstraints`
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/216 -- Disable Afterburner, Blackbird, when running under GraalVM
* 2023-07-31 (mon):
    * Merged https://github.com/FasterXML/jackson-core/pull/1068 -- more work on `ErrorReportConstraints`

### August 2023

* 2023-08-02 (wed):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4063 -- `NativeImageUtil` changes
    * Merged https://github.com/FasterXML/jackson-core/pull/1075 -- ParserBase.growArrayBy() changes
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/217 -- Afterburner/Blackbird to use NativeImageUtil helper method(s)
    * Merged https://github.com/FasterXML/jackson-core/pull/1072 -- Last part of `ErrorReportConfiguration`
* On vacation -- August 03 - 16
* 2023-08-18 (fri):
    * Merged https://github.com/FasterXML/jackson-core/pull/1081 -- Perf optimization for non-UTF-8 input sources
    * Merged https://github.com/FasterXML/jackson-annotations/pull/234 -- Add new `JsonTypeInfo.Id.SIMPLE_NAME`
* 2023-08-19 (sat):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4080 -- `java.desktop` module no longer optional
    * Merged https://github.com/FasterXML/jackson-databind/pull/4086 -- make order of `NamedType` resolution stable
    * Merged https://github.com/FasterXML/jackson-databind/pull/4072 -- custom `Throwable` sub-class deserialization
    * Fix https://github.com/FasterXML/jackson-databind/issues/4082 -- Block Java 8 Optional ser/deser if no module registered
* 2023-08-20 (sun):
    * Work on BufferRecycler (add PR 4082)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4090 -- Support sequenced collections
* 2023-08-23 (wed):
    * Fixed https://github.com/cowtowncoder/java-uuid-generator/pull/80 -- UUIDClock for epoch-generator
    * Merged https://github.com/FasterXML/jackson-core/pull/1088 -- Refactor `CharsToNameCanonicalizer`
* 2023-08-24 (thu):
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/426 -- update to SnakeYAML 2.1
        * Fixes 2 YAML issues (400, 420)
* 2023-08-25 (fri): Merged https://github.com/FasterXML/jackson-databind/pull/4065 -- Add `JsonTypeInfo.Id.SIMPLE_NAME` support
* 2023-08-28 (mon): Merged fix for https://github.com/FasterXML/jackson-core/issues/1047 -- StreamingReadConstraints + maxNameLength validation
* 2023-08-30 (wed): Merged https://github.com/FasterXML/jackson-core/pull/1064 -- BufferRecyclerPool implementations

### September 2023

* 2023-09-02 (sat): Work on https://github.com/FasterXML/jackson-databind/pull/4066 -- Kotlin support
* 2023-09-04 (mon, labor day): Merged https://github.com/FasterXML/jackson-databind/pull/4101 -- Configurable cache, initial part of [databind#2502]
* 2023-09-08 (thu): Implemented https://github.com/FasterXML/jackson-core/issues/1046 -- Add max-doc-len limit
* 2023-09-11 (mon): Merged https://github.com/cowtowncoder/java-uuid-generator/pull/84 -- Add `construct()` methods
* 2023-09-12 (tue): Merged https://github.com/FasterXML/jackson-databind/pull/4114 -- Add `contents()` to `LookupCache`
* 2023-09-13 (wed): Merged https://github.com/FasterXML/jackson-core/pull/1106 -- fixes to `BufferRecyclerPool` handling
* ... week with relative(s) visiting; work trip ...
* 2023-09-20 (wed): Merged https://github.com/FasterXML/jackson-databind/pull/4121 -- preserve Array type on Merge
* 2023-09-22 (fri): Merged https://github.com/FasterXML/jackson-databind/pull/4111 -- SerializerCache configuration
* 2023-09-23 (sat): Merged https://github.com/FasterXML/jackson-core/pull/1111 -- fix for FilteringParserDelegate
* 2023-09-25 (mon): Merged https://github.com/FasterXML/jackson-databind/pull/4115 -- TypeFactory cache size overrides
* 2023-09-26 (tue):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4122 -- `TypeFactory`, recursive types
    * Merged tests for JSR-353/org.json Number handling
    * Continue work on https://github.com/FasterXML/jackson-core/pull/1115 -- generic `BufferRecyclerPool`
* 2023-09-29 (fri):
    * Implemented https://github.com/FasterXML/jackson-databind/issues/4095 -- `JsonNode.withObjectProperty()`
    * Implemented https://github.com/FasterXML/jackson-databind/issues/4096 -- `JsonNode.withObject(exprOrProperty)`
* 2023-09-30 (sat): Merged https://github.com/FasterXML/jackson-databind/pull/4070 -- fix for `@JsonValue` + `@JsonIgnoreProperties`

### October 2023

* 2023-10-02 (mon):
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/219 -- Jakarta XML Bind annotations, OSGi
    * Implemented https://github.com/FasterXML/jackson-databind/issues/4138 -- test for Double vs BigDecimal
    * Added test for https://github.com/FasterXML/jackson-databind/issues/3251 to verify it has been fixed by 2.16.0
* 2023-10-03 (tue) Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/404 -- Remove Smile-specific buffer recycling
* 2023-10-06 (fri) Fixed https://github.com/FasterXML/jackson-databind/pull/4146 -- null checks for `ArrayNode` ctor
* 2023-10-09 (mon) Reverted https://github.com/FasterXML/jackson-databind/issues/4118 -- fix for Wildcard type parameters (but with nasty side effects)
* 2023-10-10 (tue)
    * Release `stax2-api` 4.2.2 (minor LICENSE file inclusion)
    * Release `StaxMate` 2.4.1 (dependency upgrades only, wrt Woodstox)
    * Fixed https://github.com/FasterXML/jackson-jr/issues/107 -- `null` for `byte[]` should work
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4153 -- missing `ObjectReader.forType(java.lang.reflect.Type)`
    * Fixed https://github.com/FasterXML/java-classmate/pull/77 -- Make `GenericType` not implement `java.io.Serializable`
    * Release `ClassMate` 1.6.0 (to move to 1.7 with Java 8)
* 2023-10-11 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4152 -- minor improvements to `AnnotatedMethod.hashCode()`
    * Merged https://github.com/FasterXML/jackson-databind/pull/4144 -- warn on deprecated `PropertyNamingStrategy`
* 2023-10-12 (thu)
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.15.3
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/435 -- YAML number, OSS-Fuzz found decoding issue
* 2023-10-16 (mon) Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/122 -- PCollections has wrong Module Name in `module-info.class`
* 2023-10-17 (tue)
    * Merged -- https://github.com/FasterXML/jackson-databind/pull/4164 -- Do not rewind `position` when serializing direct `ByteBuffer`
    * https://github.com/FasterXML/jackson-databind/pull/4130 -- JDK 21 for CI -- after fixing JDK 21 test fails for `jackson-databind`
    * Merged Dependabot suggested Maven plugin version update in `oss-parent`
    * Merged https://github.com/FasterXML/jackson-databind/pull/4159 -- DefaultTyping for Enums
* 2023-10-18 (wed)
    * Follow-up work on https://github.com/FasterXML/jackson-datatypes-collections/issues/122 -- PCollections module-info
    * Merge https://github.com/FasterXML/jackson-dataformats-text/pull/437 -- SnakeYAML 2.2
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/438 -- CSV, quoting, BigDecimal/BigInteger
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/198 -- CSV, force quoting of Numbers
* 2023-10-20 (fri): Jackson 2.16.0-rc1
* 2023-10-23 (mon):
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/223 -- problem with default methods from interface
    * Merged fix/verification for https://github.com/FasterXML/jackson-databind/issues/1172 -- JsonView with JsonCreator
* 2023-10-24 (tue): Merged dependabot PRs for `oss-parent`
* 2023-10-25 (Wed):
    * Merged test(s) for https://github.com/FasterXML/jackson-databind/issues/4175 -- `private` record deser failing
    * Merged ion-java upgrade PR -- https://github.com/FasterXML/jackson-dataformats-binary/pull/411
* 2023-10-26 (thu): Merged fix for https://github.com/FasterXML/jackson-databind/issues/4175 -- `private` record deser failing
* 2023-10-27 (fri): Merged PR https://github.com/FasterXML/jackson-databind/pull/4179 -- allow `null` for `InvalidNullException` constructor

### November 2023

* 2023-11-02 (thu): Merged clean-up to `jackson-dataformats-binary` (hand-picked from PR)
* 2023-11-03 (fri): Fixed https://github.com/FasterXML/jackson-databind/issues/4184 -- currentValue updated wrong for Empty Objects
* 2023-11-05 (sun): Merged https://github.com/FasterXML/jackson-databind/pull/4189 -- fix for External Type Id handling problem
* 2023-11-06 (mon): Merged https://github.com/FasterXML/jackson-modules-base/pull/228 -- remove Moditect plugin version override
* 2023-11-07 (tue):
    * Merged `oss-parent` dependency update PRs by Dependabot
    * Merged https://github.com/FasterXML/jackson-core/pull/1136 -- improved parsing error message
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/1770 -- `BigDecimal`, NaN
* 2023-11-11 (sat): Fix https://github.com/FasterXML/jackson-modules-java8/issues/281 -- Allow disabling ZoneId normalization
* 2023-11-14 (tue): Merge https://github.com/FasterXML/jackson-modules-java8/pull/269 -- JavaTimeFeature for accepting "Stringified" timestamps
* 2023-11-15 (wed):
    * Merged https://github.com/FasterXML/jackson-annotations/pull/239 -- Javadoc improvement for `@JsonProperty.required`
    * Jackson 2.16.0 release!
* 2023-11-19 (sun): Blog post: https://medium.com/@cowtowncoder/jackson-2-16-0-released-815198562b5b
* 2023-11-20 (mon):
    * Fixed https://github.com/FasterXML/jackson-modules-java8/issues/288 -- Java 8 Date/Time `LocalDateTimeSerializer` failure
    * Fixed https://github.com/FasterXML/jackson-modules-java8/issues/286 -- Add back deprecated `InstantDeserializer` constructor
* 2023-11-21 (tue): Merge fix https://github.com/FasterXML/jackson-core/pull/1142 -- Version.equals() NPE
* 2023-11-22 (wed):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4212 -- Make `BeanDeserializerModifier` implement `java.io.Serializable`
    * Blog post: https://cowtowncoder.medium.com/jackson-2-16-faster-bigdecimal-reads-b65eb127b899 (written earlier)
* 2023-11-25 (sat):
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4216 -- `BeanDeserializerModifier` with primitive arrays.
    * Fixed https://github.com/FasterXML/jackson-core/issues/1146: `JsonParserDelegate` missing overrides for `canParseAsyn()`, `getNonBlockingInputFeeder()`
* 2023-11-27 (mon):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4217 -- Test conversion to JUnit 5
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4214 -- Polymorphic Deserialization of `EnumSet`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4205 -- Add "sun.*" as JDK package wrt handling
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4200 -- Content nulls for Delegating `@JsonCreator`
* 2023-11-28 (tue):
    * Merged https://github.com/FasterXML/jackson-databind/pull/4231 -- Tests to verify fix for older issue (3133)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4229 -- regression of `JsonNode.findValues()`
    * Merged https://github.com/FasterXML/jackson-databind/pull/4195 -- Add `JsonNodeFeature.FAIL_ON_NAN_TO_BIG_DECIMAL_COERCION` to determine what happens on `JsonNode` coercion to `BigDecimal` with NaN
* 2023-11-29 (wed):
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/414 -- simplify NaN detection with `Double.isFinite(double)`
    * Merged https://github.com/FasterXML/jackson-core/pull/1135 -- Show `JsonParser.isNaN()` instability

### December 2023

* 2023-12-02 (sat): Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/616 -- Missing `setNextIsWrapped()` for filtered case
* 2023-12-03 (sun): Fix https://github.com/FasterXML/jackson-databind/issues/4160 -- deprecate `DefaultTyping.EVERYTHING`
* 2023-12-04 (mon):
    * Merged tons of Dependabot-submitted dep updates
    * https://github.com/FasterXML/jackson-dataformat-xml/pull/621 -- Woodstox-specific test refactoring
    * Worked on https://github.com/FasterXML/jackson-dataformat-xml/pull/619 -- OSS-Fuzz found problems with SJSXP
* 2023-12-05 (tue):
    * Merged https://github.com/FasterXML/oss-parent/pull/114 (and other) -- Dependabot plug-in update PRs
    * Merged fix for https://github.com/FasterXML/jackson-dataformat-xml/issues/618 -- XML OSS-Fuzz, wrt SJSXP
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/418 -- Ion, OSS-Fuzz Assert
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/125 -- NPE check for Guava, Eclipse-collection deserializers
* 2023-12-06 (wed): Created https://github.com/FasterXML/jackson-databind/pull/4245 -- `JsonNodeDeserializer` wrt `isNaN()`
* 2023-12-07 (thu):
    * Merged https://github.com/FasterXML/jackson-core/pull/1157 -- remove custom `BigDecimalParser` logic, use FDP
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4248 -- ThrowableDeserializer with `null` for "cause"
* 2023-12-09 (sat) Fixed https://github.com/FasterXML/jackson-databind/issues/4250 -- Pre-validate `NumberDeserializers` FP deserializers, "stringified"
* 2023-12-10 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1161 -- NPE from FastDoubleParser (multiple PRs)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4251 -- Databind /contextual test conversion to JUnit 5
* 2023-12-11 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1165, backport of https://github.com/FasterXML/jackson-core/issues/1161 fix for 2.16.1
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/446 -- YAML, Fuzz problem with `_cleanedTextValue`
    * Fix https://github.com/FasterXML/jackson-datatypes-collections/pull/129 -- `HostAndPort` deserialization, NPE
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/128 -- Fix for `Range` deserialization `@JsonFormat` overrides
* 2023-12-13 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4259 -- Test to verify fix of [databind#3277]
    * Merged https://github.com/FasterXML/oss-parent/pull/115 -- oss-parent upgrade of Surefire (unit tests) plugin
    * Fixed https://github.com/FasterXML/jackson-databind/pull/4260 -- OSS-Fuzz found problem wrt `TokenBuffer`
    * Fixed https://github.com/FasterXML/jackson-databind/pull/4261 -- OSS-Fuzz found problem wrt `ThrowableDeserializer`
    * Fixed https://github.com/FasterXML/jackson-datatypes-collections/pull/132 -- Guava, `MultisetDeserializer`, `null` values
    * Fixed https://github.com/FasterXML/jackson-core/issues/1169 -- OSS-Fuzz found problem wrt Number parsing, leading '+'
    * https://github.com/FasterXML/jackson-databind/pull/4264 -- `ObjectArrayDeserializer` parameterization removal
* 2023-12-14 (thu)
    * Merged PR for https://github.com/FasterXML/jackson-databind/issues/736 -- `MapperFeature.REQUIRE_GETTERS_FOR_SETTERS`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4262 -- NPE for `TreeSet` null add
    * Fixed https://github.com/FasterXML/jackson-core/issues/1145 -- Escape 'property' for `JsonPointer.append(String)`
    * Fixed https://github.com/FasterXML/jackson-core/issues/1168 -- `JsonPointer.append()` with `JsonPointer.tail()`
* 2023-12-15 (fri)
    * Fix https://github.com/FasterXML/jackson-dataformats-binary/pull/423 -- `SmileParser.getTextLength()`, NPE
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/420 -- Ion IndexArrayOutOfBoundsException (OSS-Fuzz)
    * https://github.com/FasterXML/jackson-jaxrs-providers/issues/178 -- LRUMap, `jackson-jaxrs-providers`
    * https://github.com/FasterXML/jackson-jakarta-rs-providers/issues/23 -- LRUMap, `jackson-jakarta-rs-providers`
* 2023-12-17 (sun)
    * Merged https://github.com/FasterXML/jackson-databind/pull/4267 -- JUnit 5 conversion
    * Merged https://github.com/FasterXML/jackson/pull/201 -- Jackson Coding Style
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/136 -- Guava Optional+Unwrapped fix
* 2023-12-18 (mon)
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/139 -- `GuavaCollectionDeserializer` still throws NPE in some circumstances
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/424 -- Another NPE for `IonParser`
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/426 -- `SmileParser`, invalid 7-bit binary encoding, `nextTextValue()`
* 2023-12-19 (tue)
    * Merged https://github.com/FasterXML/oss-parent/pull/117 -- oss-parent update of `maven-plugin-compiler` plugin
    * Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/140 -- Guava `Cache` deserializer, nulls
    * Marked https://github.com/FasterXML/jackson-dataformats-binary/issues/303 as fixed -- Ion, decoding, NPE
* 2023-12-20 (wed)
    * Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/142 -- Guava `RangeSet` deserializer, NPEs
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/231 -- Jakarta XMLBind dep to jakarta.activation
    * Merged fix for https://github.com/FasterXML/woodstox/issues/67 -- Location info for DTD Subset
* 2023-12-21 (thu)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/pull/429 -- OSS-Fuzz for Ion, corrupt number
    * Add failing tests with https://github.com/FasterXML/jackson-dataformats-binary/pull/430 -- for Ion/428, int/long over-/underflow
    * Merge fix for https://github.com/FasterXML/jackson-databind/issues/437 -- Allow failing on properties not part of active View.
* 2023-12-29 (fri)
    * Work on getting https://github.com/FasterXML/jackson-core/pull/1178 merged -- `DefaultPrettyPrinter` improvements
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/433 -- Ion OSS-Fuzz fix
* 2023-12-30 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/434 -- Ion OSS-Fuzz fix wrt parser.getNumberType()
    * Merged https://github.com/FasterXML/jackson-databind/pull/4296 -- More JUnit5 test conversions
* 2023-12-31 (sun) Merged https://github.com/FasterXML/jackson-core/pull/1178 -- Improvements to `DefaultPrettyPrinter`
