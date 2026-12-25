# Open Source Diary of @cowtowncoder -- current (2026)

This is my (incomplete) public record of Recent Open Source activities.

For earlier years you can find entries here:

* [2025](2025)
* [2024](2024)
* [2023](2023)
* [2022](2022)
* [2021 and before](2021-and-before)

------

## 2026

### January

* 2026-01-02 (fri) 
    * Fixed https://github.com/FasterXML/java-classmate/issues/117 -- SOE for raw recursive types
        * PR with Claude: https://github.com/FasterXML/java-classmate/pull/118
    * ClassMate 1.7.3 release with ^^^
    * LZF 1.2.0 release
* 2026-01-03 (sat)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5537 -- `@JsonIdentityInfo`, unwrapped `Collection`s
    * Merged https://github.com/FasterXML/jackson-databind/pull/5541 -- `@JsonIdentityInfo`, unwrapped `Object[]`s
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5542 -- `ObjectReader.readValue()`, unresolved Object Id refs
    * Merged https://github.com/FasterXML/jackson-databind/pull/5536 -- `@JsonInclude.content` for Arrays too
* 2026-01-04 (sun): Fixed https://github.com/FasterXML/jackson-databind/issues/5188 -- No Managed/Back refs for Record-valued properties
* 2026-01-05 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1419 -- `Map.Entry` deser "as POJO", overrides
    * Merged fix for https://github.com/FasterXML/jackson-jaxrs-providers/issues/226 -- New Ctors for sub-classes
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/63 -- Same as ^^^ but for Jakarta-RS
* 2026-01-07 (wed): Fixed https://github.com/FasterXML/jackson-databind/issues/1649 -- Map content inclusion
* 2026-01-08 (thu)
    * Implemented https://github.com/FasterXML/jackson-databind/issues/4708 -- Deduction PM, remove abstract types -- with Claude
    * Implemented https://github.com/FasterXML/jackson-databind/issues/4277 -- Fail on POJO-as-Array, External-property -- with Claude
* 2026-01-09 (fri)
    * Fix https://github.com/FasterXML/jackson-databind/issues/4118 -- Wildcard type resolution -- with Claude
    * Implement https://github.com/FasterXML/jackson-databind/issues/4157 -- Records, ignore "getXxx()" methods
* 2026-01-10 (sat)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2580 -- 3.0 ext type id regression
        * also fixes: https://github.com/FasterXML/jackson-databind/issues/1288
        * also fixes: https://github.com/FasterXML/jackson-databind/issues/4742
* 2026-01-11 (sun)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2124 -- `null` for String-value from `[]` with legacy feature
* 2026-01-12 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5570 -- Wrapper type defaulting
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5575 -- Default ser/deser view for Mapper
* 2026-01-14 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5558 -- `NullNode`, defaulting
    * Implemented https://github.com/FasterXML/jackson-databind/issues/5579 -- Add `JsonNode.map()`
    * Implemented https://github.com/FasterXML/jackson-databind/issues/5581 -- Add `JsonNode.nullAs()`/`.missingAs()`
    * Implemented https://github.com/FasterXML/jackson-databind/issues/5583 -- Improve `asXxx()` method impls of `MissingNode`, `POJONode(null)`, to work like `NullNode`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5586 -- `ArrayNode` exception used
* 2026-01-15 (thu)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1534 -- Type parameter for `TreeCodec`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5485 -- databind match for ^^^
    * Merged https://github.com/FasterXML/jackson-jr/pull/214 -- jackson-jr match for ^^^
    * Merged https://github.com/FasterXML/jackson-module-kotlin/pull/1090 -- Kotlin match for ^^^
    * Merged https://github.com/FasterXML/jackson-module-scala/pull/791 -- Scala match for ^^^
* 2026-01-16 (fri): https://github.com/FasterXML/jackson-databind/issues/5568 -- Test coverage increase
* 2026-01-17 (sat): Merged https://github.com/FasterXML/jackson-modules-base/pull/229 -- `jackson-module-spi-subtypes` module
* 2026-01-18 (sun): Jackson 2.21.0 release!
* 2026-01-19 (mon) -- MLK day
    * Jackson 2.20.2 release
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/601 -- Reader should allow separating plain `nullValue` and quoted value `"nullValue"`
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/604 -- `CsvParser` mutability
* 2026-01-20 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/579 -- Missing header columns
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/514 -- avro 1.12.1
        * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/645 -- partial backport of ^^^
    * Merged fix for https://github.com/FasterXML/jackson-module-jsonSchema/issues/166 -- JSON Schema module for Jackson 3(.1)
* 2026-01-21 (wed)
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.0.4 release
    * Merged https://github.com/FasterXML/jackson-databind/pull/5595 -- FunctionalScalarDeserializer
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2617 -- Converter with type annotations
* 2026-01-23 (fri)
    * Fixed https://github.com/FasterXML/jackson-datatypes-collections/issues/211 -- Accept-single-as-array for MultimapDeserializer
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/157 -- Guava ImmutableInt/DoubleArray support for 2.22
    * Merged https://github.com/FasterXML/jackson-jaxrs-providers/pull/162 -- JAX-RS configurable match for empty Content-Type
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/2624 -- Override "withBuilder" with `@JsonDeserializer.builderPrefix`
* 2026-01-25 (sun): Implemented https://github.com/FasterXML/jackson-databind/issues/2343 -- `JsonNode.asArray()` etc
* 2026-01-26 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5616 -- Optional, sub-type, serialization
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3284 -- Allow changing "Z" back to "+00:00" for java.util.Date serialization
    * Implemented https://github.com/FasterXML/jackson-core/issues/1538 -- Increase default `StreamReadConstraints.maxStringLength` to 100M (from 20M)
* 2026-01-27 (tue)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5621 -- fix typo in exception name
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/1391 -- Defaulting typing, block with `@JsonTypeInfo(use = Id.NONE)`

### February

* 2026-02-02 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5631 -- rename `StdDelegatingSerializer` as `StdConvertingSerializer`
* 2026-02-03 (tue)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5630 -- add `DelegatingSerializer`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3188 -- `MapDeserializer`, null/Enum
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5285 -- Generic type resolution -- with Claude
* 2026-02-04 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5642 -- java.time error handling
    * Merge fix for https://github.com/FasterXML/jackson-databind/issues/5223 -- Default Typing, Records
* 2026-02-05 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5628 -- backport of Record, `@JsonIgnore` fix from 3.x
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5646 -- ObjectArrayDeserializer, ArrayStoreException
* 2026-02-06 (fri): Merged https://github.com/FasterXML/jackson-databind/pull/5649 -- more `java.time` error handling improvements
* 2026-02-07 (sat)
    * Wrote https://medium.com/@cowtowncoder/jackson-2-21-released-ce0b6582ae67 !!!
    * Fixed https://github.com/FasterXML/jackson-core/issues/1541 -- UTF-8 name surrogate fixing
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3786 -- Generic Record, `EXTERNAL_PROPERTY`, "natural" types.
* 2026-02-08 (sun)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5312 -- Records, NON-DEFAULT
    * Fixed https://github.com/FasterXML/jackson-databind/issues/429 -- `StackTraceElement` deser, mix-in overrides
* 2026-02-09 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3079 -- ObjectMapper.updateValue() & Records
    * Unit test coverage improvements f.ex https://github.com/FasterXML/jackson-databind/pull/5660
    * Marked https://github.com/FasterXML/jackson-databind/issues/5395 as fixed (add tests)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4729 -- Records, Object Id
* 2026-02-10 (tue): Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/215 -- Guava ImmutableCollection optimization
* 2026-02-11 (wed)
    * Merged fix https://github.com/FasterXML/jackson-datatypes-collections/pull/218 -- error message formatting
    * Fix https://github.com/FasterXML/jackson-databind/issues/3334 -- ArrayList, String, DeserializationProblemHandler
* 2026-02-12 (thu)
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/219/ -- fix for Eclipse Collections number-key deserialization
    * Merged improvement wrt https://github.com/FasterXML/jackson-databind/issues/3304 -- better exception message
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/221 -- fix for Guava IAEs
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/new/tatu/3.1/ci-fix-versioning -- CI, Guava version minor bump
* 2026-02-13 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5674 -- `ThrowableDeserializer`, "cause", `null` -> NPE
        * Backport to 2.21(.1): https://github.com/FasterXML/jackson-databind/pull/5675
    * Major test refactoring for `jackson-databind`.
    * Fix https://github.com/FasterXML/jackson-modules-base/issues/334 -- BlackBird module not `java.io.Serializable`
* 2026-02-14 (sat)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5685/ -- `StdDelegatingSerializer::isEmpty()` wrong value passed
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5683 -- ObjectMapper.treeToValue()
* 2026-02-15 (sun)
    * Fixed https://github.com/FasterXML/jackson-datatypes-collections/pull/223 -- Guava `Range` deser
    * https://github.com/FasterXML/jackson-dataformats-text/pull/610 -- SnakeYAML 2.5 (for 2.21.1)
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/611 -- partial generator-side catching of snakeyaml-engine thrown exceptions
* 2026-02-16 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5691 -- improvement to `ByteBufferBackedInputStream.read()` input validation
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/609 -- YAML exception handling
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/608 -- UTF-8 surrogate decoding fixes for csv, toml, yaml
* 2026-02-17 (tue)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5695 -- failing test for databind/2780
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3084 -- List<Record> Nulls.AS_EMPTY
* 2026-02-18 (wed)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1548 -- `StreamReadConstraints.maxDocumentLength` not checked when creating parser with fixed buffer
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/649 -- ^^^ for CBOR, Smile
    * Backported above 2 (^^^) into 2.18(.6) too
* 2026-02-19 (thu)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1553 -- DataInput, nesting checks
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/613 -- CSV, maxDocLength, reads (2.18)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3163 -- Windows nio.path checking
* 2026-02-20 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1288 -- `JsonParser.readString()`
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/651 -- Smile, maxTokens validation
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/652 -- CBOR, maxTokens validation
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/164 -- Broken Avro test
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/653 -- minor bug fixes for Avro
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/654 -- minor bug fixes for CBOR, Smile
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/73 -- protoc, nested definitions
* 2026-02-21 (sat)
    * Fixed `TokenBuffer` serialization fails when buffer contains integer encoded as String -- `TokenBuffer` number-as-string serialization
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/436 -- IonParser, init state
* 2026-02-22 (sun)
    * Merged https://github.com/FasterXML/jackson-core/pull/1555 -- async number parsing, constraints
    * Jackson 2.18.6 Release!
    * Jackson 2.21.1 Release!
* 2026-02-23 (mon)
    * Jackson 3.1.0 Release!
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/387 -- Avro, StreamWriteConstraints.maxNestingDepth
    * Marked https://github.com/FasterXML/jackson-dataformats-binary/issues/359 as fixed -- no more shading of protoparser dependency.
    * Marked https://github.com/FasterXML/jackson-dataformats-binary/issues/348 as fixed, after adding tests to verify (real fix via [jackson-dataformats-binary#167])
* 2026-02-24 (tue)
    * Marked https://github.com/FasterXML/jackson-dataformats-binary/issues/337 as fixed (dup) -- added testing
    * Fixed https://github.com/FasterXML/jackson-bom/issues/120 -- Add "Animal Sniffer" defaults to jackson-base
    * Fixed https://github.com/FasterXML/jackson-core/issues/1545 -- jackson-core Android SDK dep to 34
    * Merged https://github.com/FasterXML/jackson-databind/pull/5711 -- jackson-databind Android SDK override removal
    * Merged https://github.com/FasterXML/jackson-core/pull/1544 -- bounds checks for `UTF32Reader`, `MergedStream`
    * Fixed https://github.com/FasterXML/jackson-core/issues/679 -- Number parsing should fail for trailing dot (period)
* 2026-02-25 (wed): Fixed https://github.com/FasterXML/jackson-databind/issues/5710 -- ObjectWriter.valueToTree() incomplete
* 2026-02-27 (fri): Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/669 -- CBOR, StringRef
* 2026-02-28 (sat)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5716 -- Record, @JsonUnwrapped, serialization order
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/615 -- Feature `CsvReadFeature.EMPTY_UNQUOTED_STRING_AS_NULL` ignored
        * Backported in 2.18(.7)

### March

* 2026-03-01 (sun)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3216 -- Delegating @JsonCreator not enough to prevent bogus failure
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/662 -- Remove `IOException` from `AvroMapper.schemaFrom()` method signatures
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3591 -- Ignored fields not consistently exposed via `BeanDescription.getIgnoredPropertyNames()`
* 2026-03-02 (mon)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1562 -- `module-info.class` to root, not under versions
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/674 -- SmileParser not updating context (index, entries)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1564 -- https://github.com/FasterXML/jackson-core/issues/1564
* 2026-03-03 (tue)
    * Fixed https://github.com/FasterXML/jackson-datatype-joda/issues/175 -- Services metadata (SPI) revert
    * Prep for possible 2.19.5 release
    * Improve Matrix Build for GH Actions, wrt Joda and Collections datatype repos
    * Merged https://github.com/FasterXML/jackson-core/pull/1567 -- limited fix for [#1541] for 2.21.2
* 2026-03-05 (thu): Fixed https://github.com/FasterXML/jackson-databind/issues/5729 -- `java.util.Date` regression in 2.21.0
* 2026-03-06 (fri)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1622 -- Failure to deserialize child object when using `@JsonIgnoreProperties` to break cycle
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3355 -- Deserialization fails depending on the order of deserialized objects with "Cannot construct instance (although at least one Creator exists)"
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5728 -- `@JsonUnwrapped`, delegating
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5734 -- Add `DeserializationFeature.FAIL_ON_ABSENT_FOR_PRIMITIVES` to allow preventing absent-primitive failure
* 2026-03-07 (sat)
    * Re-do fix of https://github.com/FasterXML/jackson-databind/issues/5734 -- no new `DeserializationFeature` needed
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1755 -- `@JsonIgnoreProperties`, contextualization
* 2026-03-08 (sun)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5741 -- GenAI test refactoring, batch 11
    * Tried to fix https://github.com/FasterXML/jackson-databind/issues/5615 -- Race condition for polymorphic serialization -- only partial fix, not fully successful -- EDIT: might be complete!
* 2026-03-09 (mon)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1570 -- DataInput-backed parser, max doc length
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3194 -- DefaultTyping, 2-D Arrays
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5727 -- `VisibilityChecker.hashCode()` missing
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1515 -- Static/Dynamic typing override
    * Marked https://github.com/FasterXML/jackson-databind/issues/1811 -- @JsonUnwrapped vs @JsonAnySetter
* 2026-03-10 (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/639 -- `@JacksonInject` with `@JsonIdentityInfo` causes deserialization failure (unresolved forward reference)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1075 -- `@JsonUnwrapped` fields with matching `@JsonIgnore`d getter in outer class are ignored
    * Marked https://github.com/FasterXML/jackson-databind/issues/1281 as fixed -- Json any getter, `@JsonIgnoreProperties`
    * Marked https://github.com/FasterXML/jackson-databind/issues/1687 as fixed -- `ObjectWriter.valueToTree()` with View
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1706 -- Delegating `@JsonCreator`, Object Id
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1757 -- Regression in `JsonInclude.Include.NON_DEFAULT` set as global default serialization inclusion (add new `MapperFeature.USE_REAL_INCLUDE_NON_DEFAULT`)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3030 -- Correctly deserialize forward `@JsonIdentityInfo` references when using `@JsonCreator`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3573 -- `UUID`, `JsonInclude.Include.NON_DEFAULT`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5762 -- Object[], ObjectId handling improvement
* 2026-03-11 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5763 -- `EnumMap`, ObjectId handling improvement
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1329 -- External Type Id visibility
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5353 -- `@JsonAnySetter` props ordering via Creator
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1410 -- `As.PROPERTY`, existing property, overlap on serialization
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1298 -- `@JsonUnwrapped` vs `@JsonIdentityInfo`
* 2026-03-12 (thu)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3064 -- Add `MapperFeature.SORT_PROPERTIES_BY_INDEX`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5770 -- refactoring
    * Merged https://github.com/FasterXML/jackson-databind/pull/5771 -- more test coverage
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2780 -- Default Typing vs `@JsonIdentityInfo`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5773 -- remove obsolete test (for issue closed as "wont-fix")
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2039 -- disallow `@JsonUnwrapped`-with-Ext-Type-Id combo
    * Partial fix for https://github.com/FasterXML/jackson-databind/issues/1496 -- Builder with `@JsonIdentityInfo`: support some use; prevent what cannot be supported (and fail with clearer messages)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5775 -- remove obsolete test (for issue closed as "wont-fix")
* 2026-03-13 (fri)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2572 -- `Nulls.AS_EMPTY`, POJO has no default Creator
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/803 -- Fixes Object Id vs Default Typing handling for XML backend
    * Merged https://github.com/FasterXML/jackson-databind/pull/5779 -- fix to regression wrt GH-54
* 2026-03-14 (sat)
    * Jackson 3.1.0 Blog Post: https://cowtowncoder.medium.com/jackson-3-1-0-released-f3c962e4329d
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/802 -- XML external type id, wrapper
* 2026-03-15 (sun) (St Patrick's Day run, celebration)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/808 -- failing test
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/8 -- serialization of `Object`-valued property with List value
    * Merging contributed https://github.com/FasterXML/jackson-dataformat-xml/pull/806 -- `@JsonCreator` with element wrapping
         * Fixed SIX (!) separate (but overlapping/related) issues!
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/810 -- related to fix above ^^^ (broken test)
* 2026-03-16 (mon)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/812 -- fixed FOUR (!) separate but overlapping issues
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/813 -- fixed THREE separate but overlapping issues
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5330 -- Enums with `@JsonFormat.shape = Shape.NUMBER`
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/814 -- Test refactoring
* 2026-03-17 (tue)
    * Fixed https://github.com/FasterXML/jackson-annotations/issues/339 -- Add `@JsonIncludeProperties.order`
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1576 -- Use JDK intrinsic multiplyHigh
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3083 -- Use `@JsonIncludeProperties` for ordering if `order` is `OptBoolean.TRUE`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/4758 -- `ConfigOverride` using `Nulls.AS_EMPTY` does not work with `@JsonManagedReference`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5786 -- `TokenBuffer` regression in 3.1.0 wrt "force BigDecimal"
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/27 -- Wrapper name conflict
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/334 -- `@JacksonXmlElementWrapper(useWrapping=false)` fails when using a `DeserializerModifier` that delegates
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/665 -- `@JacksonXmlProperty`, Records
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/817 -- Fixes 2 issues related to blank Strings, `@JacksonXmlText`
    * Marked https://github.com/FasterXML/jackson-databind/issues/917 fixed (in 2.19.0) -- added regression test
* 2026-03-18 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5785 -- wrong path for Builder exception
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/192 as fixed -- name conflict b/w 2 wrapped Lists
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/248 as fixed -- `@JacksonXmlProperty` with attributes raises an exception when used with `@JsonIdentityInfo`
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/329 as fixed -- `Stream` support -- and added a regression test
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/538 as fixed -- required properties check (already had passing test even; fixed in 2.14.0)
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/561 -- Defaulting for empty String for date/time not `null` but "empty"
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/629 -- `@JsonAnyGetter`/`-Setter`, empty Element
* 2026-03-19 (thu)
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/344 -- `null` in Lists, polymorphic
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/496 -- Root name lost during parsing
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/608 -- Jackson fails to instantiate class when only text node is present
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/627 -- Disabling wrapper on list (`defaultUseWrapper = false`) does not serialize/deserialize `null` lists as expected
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5814 -- Enums, JsonFormat.Feature, case-insensitive matching
* 2026-03-20 (fri): Trip to Portland (for Seattle Reign game)
* 2026-03-21 (sat): Fixed https://github.com/FasterXML/jackson-databind/issues/5819 -- `JsonNodeFeature.STRIP_TRAILING_BIGDECIMAL_ZEROES` vs `BigDecimal` with `ObjectMapper.valueToTree()`
* 2026-03-22 (sun)
    * Merged https://github.com/FasterXML/jackson-core/pull/1575 -- Implement document length tracking for `DataInput`-backed JSON parsers via subclass
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/3166 -- Add `SerializationFeature.ORDER_SET_ELEMENTS`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5813 -- concurrency with custom serializer access
    * Merged https://github.com/FasterXML/jackson-databind/pull/5821 -- Fix dead code and side-effect bug in `BeanPropertyWriter.toString()`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5825 -- Refactoring of simpler `SerializerCache` fix from 3.1.1
    * Merged https://github.com/FasterXML/jackson-databind/pull/5832 -- `AnnotatedClass.getSuperTypes()`
* 2026-03-23 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3604 -- Allow use of `JsonNode` field for `@JsonAnyGetter`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5836 -- helper method for detecting True base type
* 2026-03-24 (tue): Fixed https://github.com/FasterXML/jackson-databind/issues/3229 -- Existing instance of a local/anonymous Class cannot be updated
* 2026-03-25 (wed):
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1211 -- `JsonParser.willInternPropertyNames()`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4014 -- No way to combine @JsonTypeInfo(include = As.PROPERTY) and @JsonIdentityInfo(generator = PropertyGenerator.class)
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/681 -- [core#1211] overrides
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/619 -- [core#1211] overrides
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/835 -- [core#1211] overrides
* 2026-03-26 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4983 -- PM base type, minimal-class
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/514 -- unwrapped list, PM Deduction
* 2026-03-27 (fri)
    * Merged `oss-parent` updates for Assert4j, JUnit; switching Jackson 3.1.1 to JUnit 6
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5840 -- `@JsonCreator` conflict, regression
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/9 -- CSV, mapping iterator[]
    * Merged fix https://github.com/FasterXML/jackson-dataformats-text/pull/624 -- for YAML, anchor replaying parser
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/358 -- allow skipping "XML Schema instance" (xsi) attributes
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/314 -- Afterburner method conflict
* 2026-03-28 (sat) -- Day off OSS Coding (trip to Spokane)
* 2026-03-29 (sun): Fixed https://github.com/FasterXML/jackson-databind/issues/5851 -- Type + Object Id regression
* 2026-03-30 (mon)
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/247 -- XML Root name enforcement on Deser
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/448 as passing -- Allow use of `@JsonRawValue` without wrapping element
* 2026-03-31 (tue)
    * `stax2-api` 4.3.0 release
    * Merged https://github.com/FasterXML/stax2-api/pull/33 -- minor Stax2-api fix
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5857 -- `TypeFactory`, `StackOverflowError`
    * Fixed https://github.com/FasterXML/jackson-annotations/pull/342 -- add `@JsonTypeInfo.writeTypeIdForDefaultImpl`
    * Implemented https://github.com/FasterXML/jackson-databind/issues/5860 -- `GeneratorInitializer`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5861 -- absent `JsonNode` as `MissingNode` (optionally)

### April

* 2026-04-01 (wed)
    * Merged https://github.com/FasterXML/woodstox/pull/249 -- minor perf tweaks, clean up
    * Fixed https://github.com/FasterXML/jackson-core/issues/1586 -- bad core version in README.md
    * Merged https://github.com/FasterXML/jackson-core/pull/1587 -- CI update job for README.md
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5865 -- `@JsonIgnoreProperties`, creator props
    * Fixed https://github.com/FasterXML/jackson-databind/issues/644 -- `@JsonTypeInfo`, skip default type id write
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/623 -- YAML, NaN, Octal numbers
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/339 -- `@JsonView`, BlackBird, v2.x
* 2026-04-02 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5867 -- Fix to `Map.Entry`, `Shape.NATURAL` override
    * Merged https://github.com/FasterXML/jackson-databind/pull/5868 -- minor fix in earlier PR
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5870 -- EnumMap, Set, converting deserializer
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5872 -- ObjectId resolution with Builder fails for interface types
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/292 -- YAML native Object id, Builders
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/355 -- CSV empty columns as missing option
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/368 -- Allow skipping empty rows
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/631 -- Configurable max String escaping check (csv)
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/634 -- Enforce Max Name Length with CSV too
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/636 -- Support for `StreamReadConstraints.maxNameLength` and `maxStringLength` for YAML parsing
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/638 -- Support for `StreamReadConstraints.maxNameLength` and `maxStringLength` for Properties parsing
* 2026-04-03 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5877 -- fix for [dataformats-text#25] (YAML, Anchors)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5878 -- Backport of [databind#5870] fix from 3.1
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/25 -- YAML, Anchors, Polymorphism
    * Marked https://github.com/FasterXML/jackson-dataformats-text/issues/264 -- CSV, Records, property order
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/276 -- YAML, Octal numbers
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/327 -- CSV duplicate column names check
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/643 -- CSV, space trimming
* 2026-04-04 (sat): Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/109 -- YAMLMapper not closing File on error
* 2026-04-05 (sun): Easter Sunday
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/36 -- YAMLGenerator.writeComment()
* 2026-04-06 (mon)
    * Fixed https://github.com/FasterXML/jackson-annotations/issues/344 -- @JsonFormat.locale handling improvement
    * Fixed https://github.com/FasterXML/jackson-core/issues/1561 -- 3.1.0 Javadocs broken
    * Fixed https://github.com/FasterXML/jackson-core/issues/1589 -- misleading Javadoc
    * Implemented https://github.com/FasterXML/jackson-core/issues/1593 -- Add `JsonGenerator.writeComment(String)`, `JsonGenerator.canWriteComments()`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5884 -- Exception when using @JsonUnwrapped alongside with @JsonAlias on another property
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/214 -- `YAMLParser.getRawTag()`
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/pull/648 -- CSV, `TextBuffer` AIOOBE
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/653 -- 2 minor fixes to Properties backend
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/845 -- `ToXmlGenerator.writeComment()`
* 2026-04-07 (tue)
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/184 -- Joda 2.14.1 dep upgrade
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/210 -- Quote strings with leading/trailing spaces in csv (`CsvWriteFeature.QUOTE_STRINGS_WITH_LEADING_TRAILING_WHITESPACE`)
    * Implemented https://github.com/FasterXML/jackson-dataformats-text/issues/657 -- case-insensitive csv headers
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3205 -- Map, merge values override
* 2026-04-08 (wed): Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/686 -- CBOR Long ascii decoding
* 2026-04-09 (thu): Merged fix for https://github.com/FasterXML/jackson-databind/issues/5891 -- numMapDeserializer._deserializeUsingProperties() corrupts parser state after skipping unknown enum keys
* 2026-04-10 (fri): Nothing! (went hiking)
* 2026-04-11 (sat)
    * Released Jackson 3.1.2 -- https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.2
    * Fix https://github.com/FasterXML/jackson-databind/issues/5898 -- allow "+INF"/"+Infinity"
* 2026-04-12 (sun)
    * Marked https://github.com/FasterXML/jackson-databind/issues/1528 as fixed
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1546 -- Resolving forward references of collections might result in corrupt behaviour
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2736 -- Unable to deserialize `@JsonUnwrapped` `Optional<>` field
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2955 -- allow unresolvable Object refs
        * Had to revert first "fix"; regression (rare one for Claude)
* 2026-04-13 (mon)
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/343 -- Afterburner, fail on unknown
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/345 -- Afterburner deser optimization, tests
    * Implemented https://github.com/FasterXML/jackson-modules-base/pull/347 -- Afterburner test module (3.2)
    * Fixed https://github.com/FasterXML/jackson-modules-base/issues/348 -- Afterburner quiet fail
    * Implemented https://github.com/FasterXML/jackson-modules-base/pull/349 -- Blackbird test module (3.2)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1496 -- ObjectIds with Builders
* 2026-04-14 (tue): Marked https://github.com/FasterXML/jackson-databind/issues/3169 as fixed -- ObjectId w/ @JsonIgnoreProperties
* 2026-04-15 (wed)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5911 -- `@JsonUnwrapped` with `@JsonAlias`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5897 -- Excessive `TokenBuffer`s for Records
* 2026-04-16 (thu)
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/85/ -- update `jakarta-mail` to 2.0.2
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3209 -- Ext property, aliases
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5918 -- Creator properties always come first in 3.x
* 2026-04-17 (fri): Merged https://github.com/FasterXML/jackson-databind/pull/5925 -- fix for Iterable serializer handling
* 2026-04-18 (sat)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2883 -- `@JsonUnwrapped`, dup properties.
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3178 -- `@JsonUnwrapped` deserialization results in empty nested object when using prefix
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3547 -- `@JsonValue`, `As.EXTERNAL_PROPERTY` with `null`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5923 -- `@JsonCreator`, `@JsonValue`
* 2026-04-19 (sun)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2100 -- Using `ObjectReader.withValueToUpdate()` with JsonPOJOBuilder no longer working
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/150 -- write `DOCTYPE` declaration
* 2026-04-20 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1581 -- partial fix for async parser, Surrogate chars in names
    * Merged https://github.com/FasterXML/jackson-core/pull/1597 -- 3rd party jar license packaging fix
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1598 -- `BufferRecycler` concurrency concern
    * Merged https://github.com/FasterXML/jackson-databind/pull/5931 -- fix to `AtomicLong` from coerced String
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/849 -- Add prolog Comments
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/452 -- Add prolog PIs
* 2026-04-21 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-annotations/issues/78 -- `@JsonApplyView`
    * Merged https://github.com/FasterXML/jackson-core/pull/1600 -- 3rd party License, 2.18
* 2026-04-22 (wed)
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/207 -- Allow custom prefixes for Namespaces
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/541 -- Allow specifying URI of the default namespace for root element
    * Marked https://github.com/FasterXML/jackson-dataformat-xml/issues/853 as fixed -- (fixed earlier for 3.2.0)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1921 -- Immutable POJO, updatingReader()
    * Fixed https://github.com/FasterXML/jackson-databind/issues/2747 -- External Type Id, streamContext
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5281 -- Reading into existing instance uses creator property setup instead of mutator (setter, field)
    * Implemented https://github.com/FasterXML/jackson-databind/pull/5937 -- `SerializationContext.withActiveView()`
* 2026-04-23 (thu)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1602 -- DataInput-backed parser, maxNameLen enforcement
    * Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/315 -- custom XML Declaration
    * Merged fix https://github.com/FasterXML/jackson-dataformat-xml/pull/857 -- XmlTest with Unwrapped Lists
* 2026-04-24 (fri)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5941 -- `addModule()` missing addition of transitive dependencies
    * Merged https://github.com/FasterXML/jackson-databind/pull/5942 -- backport of \#5911 fix
    * Released Jackson 2.18.7: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.7
* 2026-04-26 (sun): Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/556 -- explicit fail on nested array serialization
* 2026-04-27 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5909 -- Object Id with Builders
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5946 -- Object with `T[]`
* 2026-04-30 (thu)
    * Backported https://github.com/FasterXML/jackson-databind/pull/5931 -- fix to `AtomicLong` from coerced String -- into 2.21
    * Backported https://github.com/FasterXML/jackson-databind/issues/3316 -- fix to Dates, Locale handling -- into 2.22
    * Backported https://github.com/FasterXML/jackson-databind/issues/3573 -- fix to UUID exclusion -- into 2.22

### May

* 2026-05-01 (fri)
    * Jackson 3.1.3: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.3
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/90 -- Add Root attributes
* 2026-05-02 (sat): Implemented https://github.com/FasterXML/jackson-dataformat-xml/issues/484 -- Allow Root element wrapping
* 2026-05-04 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5745 -- Support `@JsonApplyView`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5950 -- fix `UUIDDeserialize` vs AIOOBE 
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5952 -- `@JsonIgnore` vs `@JsonAnySetter`
    * Merged https://github.com/FasterXML/jackson-databind/pull/5956 -- fix for float-to-Byte coercion range check
* 2026-05-05 (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5951 -- `InetSocketAddress` resolving
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5957 -- `MonthDeserializer`, unwrap array checks
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5958 -- Ext Type Id deser, Views
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5960 -- deprecate `SubTypeValidator`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5962 -- Case-insensitive deserialization may use wrong `@JsonIgnoreProperties`
* 2026-05-06 (wed)
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5967 -- Renamed ignored + renamed setter
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5969 -- `@JsonView` by-passed for some "setterless" creator properties
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5971 -- `@JsonView` by-passed for unwrapped creator parameters
    * Merged https://github.com/FasterXML/jackson-databind/pull/5972 -- Refactor Record tests (combine test classes)
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5974 -- `@JsonIgnore` on Record property ignored with `PropertyNamingStrategy`
* 2026-05-07 (thu)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5975 -- Parameters with an `ImplicitPropertyName` that matches the name of a property marked as `READ_ONLY` are ignored during deserialization
    * Merged https://github.com/FasterXML/jackson-databind/pull/5977 -- Apply per-property DYNAMIC typing override to `ObjectArraySerializer`
* 2026-05-08 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5979 -- complete [databind#1075] fix
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5981 -- PolymorphicTypeValidator, allowArrays fix
* 2026-05-11 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/5987 -- Failing test for [databind#4672]
    * Fixed https://github.com/FasterXML/jackson-databind/pull/5988 -- Validation for Generic Type Parameters for Polymorphic deserialization
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/691 -- CBOR Ascii decoding tests, minor refactoring
* 2026-05-12 (tue)
   * Fixed https://github.com/FasterXML/woodstox/issues/113 -- `IllegalStateException` on invalid close tags
   * Merged fix for https://github.com/FasterXML/woodstox/issues/179 -- Schema validation problems
   * Fixed https://github.com/FasterXML/woodstox/issues/226 -- XMLResolver for SAX Factory
   * Fixed https://github.com/FasterXML/woodstox/pull/266 -- Exception construction streamlining
* 2026-05-13 (wed)
    * Tons of Woodstox issues fixed, f.ex
        * https://github.com/FasterXML/woodstox/issues/12 -- Name hashing improvements
        * https://github.com/FasterXML/woodstox/issues/33 -- `xml:lang`, DTD validation
        * https://github.com/FasterXML/woodstox/issues/91 -- Location, external entities
        * https://github.com/FasterXML/woodstox/issues/95 -- writeRaw() closing START_ELEMENT
        * https://github.com/FasterXML/woodstox/issues/156 -- StreamScanner.getLocation() Javadocs wrong
        * https://github.com/FasterXML/woodstox/issues/184 -- Notations from ext subset fail
        * https://github.com/FasterXML/woodstox/issues/201 -- Invalid char checking for CDATA
        * https://github.com/FasterXML/woodstox/pull/277 -- MSV validation error improvements
        * https://github.com/FasterXML/woodstox/pull/278 -- Failing test for MSV validation issue
        * https://github.com/FasterXML/woodstox/issues/279 -- deprecate unused `WstxInputProperty`
        * https://github.com/FasterXML/woodstox/pull/283 -- Failing test for [woodstox#87] (SOE on large `maxOccurs` on XML Schema)
* 2026-05-14 - 17 (thu-sun): Vacation to Napa!
* 2026-05-18 (mon)
    * Aalto Backlog Bash:
        * Implemented https://github.com/FasterXML/aalto-xml/issues/5 -- Writer-side validation
        * Fixed github.com/FasterXML/aalto-xml/issues/66 -- getAttributeValue(), `null` namespace URI
        * Fixed https://github.com/FasterXML/aalto-xml/issues/73 -- getLocation(), non-UTF8 prolog)
        * Fixed https://github.com/FasterXML/aalto-xml/issues/79 -- DTDName truncation in Async
        * Fixed https://github.com/FasterXML/aalto-xml/issues/80 -- SAX `Attributes.getValue(String qName)` sometimes returns values from previous elements
        * Fixed https://github.com/FasterXML/aalto-xml/issues/97 -- Default NS, "" vs `null`
        * Fixed https://github.com/FasterXML/aalto-xml/issues/100 -- Write CDATA, `]]>`
        * Fixed https://github.com/FasterXML/aalto-xml/issues/129 -- CDATA, `]]>`, buffer boundary
    * Merged fix https://github.com/FasterXML/jackson-dataformats-text/pull/672 -- TOML number parsing
* 2026-05-19 (tue)
    * Aalto 1.4.0 release: https://github.com/FasterXML/aalto-xml/wiki#140
    * Fix https://github.com/FasterXML/jackson-dataformat-xml/pull/863 -- Woodstox 7.2 compatibility
    * Merged fix for https://github.com/FasterXML/woodstox/issues/162 -- Add support for XMLConstants.ACCESS_EXTERNAL_DTD
    * Woodstox 7.2.0 release: https://github.com/FasterXML/woodstox/wiki/Woodstox-Release-7.2
* 2026-05-20 (wed)
    * Merged https://github.com/FasterXML/jackson-core/pull/1611 -- async, Number limit
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/5993 -- Turkish I, property name mangling
* 2026-05-21 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6003 -- @JsonView filtering w/ Creators (2.18)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6004 -- @JsonView filtering w/ Creators (3.1)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6006 -- test refactoring
* 2026-05-22 (fri)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6001 -- Custom `@JsonUnwrapped` deserializer
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/675 -- Fixes 2 TOML issues
* 2026-05-24 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/667 -- TOML parser: out-of-range datetime/date/time field values not rejected
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/669 -- TOML issue wrt invalid tables
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6011 -- Add `MapperFeature.FIX_FIELD_NAME_UPPER_CASE_PREFIX` in `MapperBuilder.configureForJackson2()`
* 2026-05-25 (mon) -- Memorial Day / Leia's Birthday
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/679 -- TOML Number length constraints checkin fix for 2.18+
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/680 -- YAML Number length constraints checkin fix for 3.x
* 2026-05-26 (tue): Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/693 -- Avro, BigDecimal length check
* 2026-05-27 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/707 -- allow hexadecimal numbers for JSON5 compatibility
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/696 -- Ion, BigNumber constraints validation
* 2026-05-28 (thu)
    * Created https://github.com/FasterXML/jackson-databind/security/advisories/GHSA-3wrr-7qpf-2prh
        * for https://github.com/FasterXML/jackson-databind/issues/3447
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5980 -- `JsonParser.currentValue()` overridden 
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6017 -- Make `@JsonUnwrapped` compatible with `@JsonDeserialize(converter = )`
    * Jackson 2.18.8 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.8
    * Jackson 2.21.4 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.4
* 2026-05-29 (fri): Jackson 3.1.4 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.4
* 2026-05-31 (sun): Jackson 2.22.0 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22.0
    * Problem with `jackson-core` publishing

### June

* 2026-06-01 (mon): Fixed https://github.com/FasterXML/jackson-core/issues/1616 -- `JsonParserSequence`
* 2026-06-02 (tue)
    * Merged fix for https://github.com/FasterXML/woodstox/issues/290 -- Revert "`writeBinary` should not close open START_ELEMENT` from 7.2.0
    * Merged https://github.com/FasterXML/woodstox/pull/291 -- UTF8Reader, reject overlong encodings
    * Merged fix for https://github.com/FasterXML/woodstox/issues/292 -- Invalid char entity refs
    * Merged https://github.com/FasterXML/woodstox/pull/293 -- UTF32Reader reject invalid
* 2026-06-03 (wed)
    * Jackson 2.22.0 release, Take 2
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/684 -- TOML compliancy test suite as part of regular Maven workflow.
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/685 -- TOML 1.1 compatibility
* 2026-06-04 (thu): Test coverage improvements with Claude from CSV, YAML (very significant increase for both)
* 2026-06-07 (sun)
    * Merged https://github.com/FasterXML/woodstox/pull/297 -- NMTOKEN validation fix
    * Merged https://github.com/FasterXML/woodstox/pull/299 -- Another NMTOKEN validation fix
    * Woodstox 7.2.1 release: https://github.com/FasterXML/woodstox/wiki/Woodstox-Release-7.2
        * and `jackson-bom` 3.x update etc
* 2026-06-08 (mon)
    * Rewrote https://github.com/FasterXML/jackson/blob/main/VERSIONING.md, https://github.com/FasterXML/jackson#jackson-versions-releases
    * Jackson 3.2.0 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.2
* 2026-06-09 (tue): Fixed https://github.com/FasterXML/jackson-databind/issues/6028 -- Unwrapped, error message
* 2026-06-10 (wed): Merged https://github.com/FasterXML/jackson-databind/pull/6022 -- fix for apply content @JsonInclude in StringCollectionSerializer.serializeWithType
* 2026-06-11 (thu):
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/700 -- bad CBOR/SmileMapper SPI
    * Merged https://github.com/FasterXML/woodstox/pull/301/ -- fix for Xml11 name char validation
* 2026-06-12 - 2026-06-14 (fri-sun): Trip to Las Vegas!
* 2026-06-15 (mon): 7 CVE assignments
* 2026-06-16 (tue):
    * Fix `jackson-integration-tests` / 3.3.0-SNAPSHOT
    * Fix https://github.com/FasterXML/jackson-databind/issues/6031 -- `@JsonAlias` / `@JsonIgnore`
    * Merged https://github.com/FasterXML/woodstox/pull/300 -- Surrogate pair writes
    * Merged https://github.com/FasterXML/woodstox/pull/303 -- Fix for "split ]]>"
* 2026-06-18 (thu):
    * Merge https://github.com/FasterXML/jackson-databind/pull/6039 -- Backport [databind#5962] fix into 2.18
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6040 -- wrong token on error message
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/871 -- Incorrect deserialization of unwrapped `List`s from "null" input (regression due to #627)
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/pull/873 -- `@JsonApplyView` support
* 2026-06-19 (fri): Fixed https://github.com/FasterXML/jackson-databind/issues/1127 -- Container types, `EXTERNAL_PROPERTY` usage
* 2026-06-21 (sun): Merged fix https://github.com/FasterXML/jackson-databind/pull/6048 -- StringCollectionDeserializer, contentConverter
* --- New job starts at Apple!!! ---
* 2026-06-22 (mon): Merged fix https://github.com/FasterXML/woodstox/pull/306/ -- TextEscaper, writeEscapedAttrValue()
* 2026-06-23 (tue)
    * Fixed https://github.com/FasterXML/woodstox/issues/308 -- Non-ns stream writer, validator, attributes
    * Merged https://github.com/FasterXML/jackson-databind/pull/6049 -- prep for linking NodeCursor, TreeTraversingParser
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6043 -- POJO-as-Array, unknown property
* 2026-06-25 (thu)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/1803 -- `TreeTraversingParser`, parent context
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1622 -- Base64 buffer size allocations
* 2026-06-26 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6060 -- `@JsonView` vs `@JsonUnwrapped`, Setter/Field properties
    * Merged https://github.com/FasterXML/jackson-core/pull/1626 -- force use of JDK21 for jackson-core release, for Javadoc publishing
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6059 -- `byte[]` with `valueToTree()`

### July

* 2026-07-02 (thu): Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/696 -- TOML NaN generation
* 2026-07-03 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6068 -- ObjectMapper.convertValue() throws IAE
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/705 -- Backport protobuf fix [#73]
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/134 -- Proto3 fix wrt repeated fields
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/706 -- Backport protobuf fix [#598]
* 2026-07-05 (sun)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6054 -- 2.18 variant of EXTERNAL_PROPERTY, `@JsonView` filtering
    * Merged https://github.com/FasterXML/jackson-databind/pull/6055 -- 3.1 variant of EXTERNAL_PROPERTY, `@JsonView` filtering
    * Merged https://github.com/FasterXML/jackson-databind/pull/6058 -- Do not allow DNS resolution when deserializing `InetAddress`
    * Merged https://github.com/FasterXML/woodstox/pull/310 -- XML encoding name validation
    * Merged https://github.com/FasterXML/woodstox/pull/311 -- Comments ending with "-"
* 2026-07-06 (mon): Jackson 2.21.5 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.5
* 2026-07-07 (tue)
    * Jackson 2.18.9 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.9
    * Jackson 2.22.1 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22.1
    * Jackson 3.1.5 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.5
* 2026-07-08 (wed): Fixed https://github.com/FasterXML/jackson-core/issues/1630: `UTF8StreamJsonParser.nextName()` ignores `JsonReadFeature.ALLOW_LEADING_DECIMAL_POINT_FOR_NUMBERS`
* 2026-07-09 (thu)
    * Implemented https://github.com/FasterXML/jackson-core/issues/1633 -- `CLAUDE.md` for `jackson-core`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6077 -- `FAIL_ON_UNEXPECTED_VIEW_PROPERTIES` not being respected with constructor-backed properties
    * Implemented https://github.com/FasterXML/jackson-databind/issues/6085 -- `CLAUDE.md` for `jackson-databind`
* 2026-07-10 (fri)
    * Jackson 3.2.1 release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.2.1
    * Merged fix for: `SerializationFeature.APPLY_JSON_INCLUDE_FOR_CONTAINERS` does not fully remove empty collection during serialization
* 2026-07-11 (sat): Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/708 -- Proto3 "label-less" fields; recognize (but reject) "map"-valued fields
* 2026-07-17 (fri):
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6101 -- `@JsonInclude(NON_EMPTY, content=CUSTOM)` does not omit a Map property after all entries are filtered
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/4762 -- `@JsonValue` ignores annotations on annotated field (particularly `@JsonInclude`)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/720 -- Long Smile string writes
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/702 -- fix for TOML GHSA https://github.com/FasterXML/jackson-dataformats-text/security/advisories/GHSA-7vh9-hpf2-3qw2
    * Merged https://github.com/FasterXML/jackson-datatype-hibernate/pull/205/ -- Hibernate dep update
* 2026-07-20 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6096 -- BeanAsArray, Views
    * Merged https://github.com/FasterXML/jackson-databind/pull/6099 -- TypeFactory.loadClass(), no init
    * Merged https://github.com/FasterXML/jackson-databind/pull/6109 -- Mark built-in JDK 8 handlers as Jackson standard implementations
        * and https://github.com/FasterXML/jackson-databind/pull/6111 (follow-up)
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/355 -- Blackbird, std-impl overrides 
* 2026-07-21 (tue): Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/879 -- Case-insensitive, lower-casing
* 2026-07-22 (wed)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/878 -- Re-apply entity/DTD hardening after JDK deserialization of XmlFactory
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/882 -- Base64-for-Name handling
* 2026-07-23 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6113 -- Fix `DOMSerializer` wrt Polymorphic serialization
    * Merged https://github.com/FasterXML/jackson-databind/pull/6115 -- Honor @JsonIgnoreProperties before any-setter on more deser paths
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/701 -- YAML number quoting
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/699 -- Allow CsvBuilder column changes by name
* 2026-07-24 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1637 -- `JsonPointer.startsWith()`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6116 -- InetAddress number check
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6120 -- DOM, Polymorphic deser
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/725 -- CBOR, maxNameLen, incremental
    * https://github.com/FasterXML/jackson-dataformats-binary/issues/726 -- Smile, maxNameLen, incremental
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/727 -- CBOR, nextFieldName()
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/728 -- CBOR, nextFieldName(), part 2
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/733 -- CBOR long StringRef
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/735 -- CBOR, nameLen for StringRefs
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/883 -- Handle SJSXP AIOOBE from parser creation
    * Fixed https://github.com/FasterXML/jackson-dataformat-xml/issues/884 -- java.lang.NullPointerException: Cannot invoke "tools.jackson.databind.introspect.Annotated.getAnnotation(java.lang.Class)" because "ann" is null
* 2026-07-25 (sat): Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/736 -- CBOR, StringRef
* 2026-07-28 (tue)
    * Merged github.com/FasterXML/jackson-core/pull/1642 -- Async max doc length validation
    * Merged https://github.com/FasterXML/jackson-core/pull/1643 -- Reader-based parser, eager name length
    * Merged https://github.com/FasterXML/jackson-databind/pull/6114 -- QName deserialization
    * Merged https://github.com/FasterXML/jackson-databind/pull/6126 -- POJO-as-Array, `@JsonFilter`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6127 -- Duration/GregorianCalendar length checks
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/742 -- CBOR, Stack to ArrayDeque
* 2026-07-29 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6135 -- POJO-as-Array fail on Serialize
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/707 -- YAML, SOE for AnchorReplayingYAMLParser; add nesting depth constraints checking
* 2026-07-30 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6137 -- DefaultCacheProvider defaults

### August

* 2026-08-02 (sun)
    * Merged https://github.com/ning/compress/pull/85 -- Invalid back ref validation
        * also: CompressLZF 1.2.1 release
    * Finished writing https://cowtowncoder.medium.com/jackson-3-2-0-released-a-while-ago-025eca61a266
    * Merged https://github.com/FasterXML/jackson-annotations/pull/346/ -- `@JsonWrapped`
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/886 -- Base64NameProcessor fix
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/887 -- Apply `XmlNameProcessor` to unwrapped `ObjectNode` root element name
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/888 -- Honor `xsi:nil` in any attribute position and `xs:boolean` form
* 2026-08-03 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6142 -- Serializer cache invalidation
    * Merged https://github.com/FasterXML/woodstox/pull/316 -- XML 1.1 write validation
    * Merged https://github.com/FasterXML/woodstox/pull/318 -- Validate XML root name on writing
    * Merged https://github.com/FasterXML/woodstox/pull/321 -- Honour `external-parameter-entities` feature in SAX layer
    * Released Woodstox 7.2.2 -- see https://github.com/FasterXML/woodstox/wiki/Woodstox-Release-7.2
* 2026-08-04 (tue): Merged fix for https://github.com/FasterXML/jackson-databind/issues/3947 -- Multiple suitable annotated Creator factory methods to be used as the Key deserializer when using record as key in Map
* 2026-08-05 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6129 -- Limit `java.nio.file.Path` schemes allowed
    * Merged https://github.com/FasterXML/jackson-core/pull/1647 -- fix for ByteBuffer-backed releaseBuffered()
* 2026-08-06 (thu)
    * Updated CVE ids
    * Reworked https://github.com/FasterXML/jackson-databind/pull/6127
* 2026-08-07 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6133 -- `java.time.Instant` length validation
    * Merged https://github.com/FasterXML/jackson-databind/pull/6148 -- `java.time.Year` deserialization improvements
* 2026-08-09 (sun)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1649 -- `NumberInput.looksValidNumber()` optimization
    * Merged https://github.com/FasterXML/jackson-modules-java8/pull/387 -- Java 8 `Instant` length checks
* 2026-08-10 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6151 -- Add `DateTimeFeature.ALWAYS_WRITE_SUBSECOND_DIGITS`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6155 -- Add `java.lang.Comparable` as unsafe polymorphic base type
    * Merged https://github.com/FasterXML/jackson-modules-java8/pull/386 -- Add `JavaTimeFeature.ALWAYS_WRITE_SUBSECOND_DIGITS` (#76)
* 2026-08-11 (tue)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3182 -- add `StringCanonicalizingConverter`
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/712: Support protobuf `map` type idiomatically
* 2026-08-12 (wed): Merged https://github.com/FasterXML/jackson-core/pull/1653 -- Additional BufferRecycler tests
* 2026-08-13 (thu)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/890 -- token count consistency fix
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/891 -- XML nesting validation
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/893 -- wrapper name, Base64 decode
    * Work on https://github.com/FasterXML/jackson-claude-skills
* 2026-08-14 (fri)
    * Merged https://github.com/FasterXML/jackson-core/pull/1651 -- ObjectContext, NON_NULL inclusion
    * Merged https://github.com/FasterXML/jackson-core/pull/1657 -- WriteDouble, no String alloc
    * Merged https://github.com/FasterXML/jackson-databind/pull/6165 -- BigDecimal as Map key, length constraints
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.6
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.6
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.2.2
* 2026-08-15 (sat): https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.10
* 2026-08-16 (sun)
    * https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22.2
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/745 -- Fix Avro (schema) bugs
* 2026-08-17 (mon)
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/755 -- test cleanup
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/897 -- test cleanup
* 2026-08-19 (wed): Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/750 -- Smile perf improvement
* 2026-08-21 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1664 -- UTF-8 byte error reporting
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1668 -- flushBuffer AIIOBE
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6149 -- Document non-shareability of caches
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/624 -- Optimize CBOR String construction
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/752 -- Use varhandle for array access in `CBORGenerator`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/757 -- Smile, SWAR optimization on reading
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/759 -- Optimize Smile ASCII String construction
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/895 -- XML, Fix leading digit in `AlwaysOnBase64NameProcessor` encoded names
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/899 -- XML, nextStringValue(), null
* 2026-08-22 - 29 (sat - sat): Vacation in Kauai!!!
* 2026-08-30 (sun)
    * Merged https://github.com/FasterXML/jackson-core/pull/1673 -- fix for AIOOBE for `readString(Writer)`
    * Merged https://github.com/FasterXML/jackson-core/pull/1676 -- test improvements
    * Merged Doc fix -- https://github.com/FasterXML/jackson-databind/pull/6172
* 2026-08-31 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6176 -- QName deser improvement
    * Merged https://github.com/FasterXML/jackson-databind/pull/6179 -- Validate Double-from-String length
    * Merged fix for https://github.com/FasterXML/jackson-datatype-hibernate/issues/204 -- Hibernate 7 cycles
    * Merged https://github.com/FasterXML/jackson-datatype-hibernate/issues/208 -- Unnecessary session creation
    * Merged https://github.com/FasterXML/jackson-datatype-hibernate/pull/209 -- Fix Hibernate7ProxySerializer.findSerializer() cache bypass and related perf issues

### September

* 2026-09-02 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6182 -- `StdDateFormat.<clinit>` degrades JIT compilation of `UTF8JsonGenerator._writeStringSegment`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6185 -- Unresolved IPv6 InetSocketAddress serialized without brackets, losing port on round-trip
* 2026-09-03 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1654 -- SymbolTable handling
    * Merged https://github.com/FasterXML/jackson-databind/pull/6174 -- `ThrowableDeserializer`, `@JsonView` handling
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6178 -- `JsonFormat.Feature.ACCEPT_CASE_INSENSITIVE_VALUES` does not work for `java.time.Month`
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/761 -- Smile, async-parser, null-padding
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/894 -- Streaming `writeBinary()` implemented
* 2026-09-04 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6157 -- `ThrowableDeserializer`, any-property filtering
    * Merged https://github.com/FasterXML/jackson-databind/pull/6168 -- Cache raw parameter types in `AnnotatedConstructor`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/758 -- CBOR parsing perf optimization
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/762 -- Avro parsing perf optimization
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/767 -- Smile async parse optimization
* 2026-09-05 (sat): Fixed https://github.com/FasterXML/jackson-databind/issues/6188 -- ThrowableDeserializer, views, NamingStrategies
* 2026-09-06 (sun): Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/763 -- Protobuf VarHandle perf improvements
* 2026-09-07 (mon) -- Labor day
    * Merged https://github.com/FasterXML/jackson-core/pull/1674 -- Base64 encoding improvement
    * Merged https://github.com/FasterXML/jackson-core/pull/1675 -- lazy init of ByteArrayBuilder pastBlocks
    * Fixed https://github.com/FasterXML/jackson-core/issues/1685 -- Revisit `BigDecimalParser`'s 500-character 
FastDoubleParser threshold (lower to 200)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1686 -- Validate oversized decimal numbers before full buffering
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6190 -- ThrowableDeserializer, Views
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/713 -- Minor TOML, YAML  perf fixes
* 2026-09-08 (tue)
    * Merged https://github.com/FasterXML/jackson-core/pull/1688 -- JsonParser.nextNameMatchAndToken()
    * Merged https://github.com/FasterXML/jackson-core/pull/1696 -- Avoid String alloc on delegate
    * Merged https://github.com/FasterXML/jackson-core/pull/1697 -- `ByteArrayUtil`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6197 -- `ClassCastException` for `AutoCloseable`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/771 -- Constants swap-up
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/773 -- EnumLookup map size
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/774 -- Smile, SWAR, 7-bit binary
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/775 -- Apache Avro 1.12.2
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/776 -- Protobuf, enum write fix
* 2026-09-09 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6187 -- Make `InvokerHolder` access in `AnnotatedConstructor` lazy, to reduce unnecessary eager processing
    * Merged https://github.com/FasterXML/jackson-databind/pull/6207 -- ErrorProne indicated problem fixes
    * Merged https://github.com/FasterXML/jackson-databind/pull/6208 -- Last two ErrorProne indicated problem fixes
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/97 -- Re-enable JSR-353 tests
* 2026-09-10 (thu)
    * Backported https://github.com/FasterXML/jackson-core/issues/1649 fix in 2.18
    * Merged https://github.com/FasterXML/jackson-databind/pull/6196 -- JsonGenerator.close() on ObjectWriter()
    * Merged https://github.com/FasterXML/jackson-databind/pull/6213 -- Defer unnecessary work
* 2026-09-11 (fri)
    * Merged https://github.com/FasterXML/jackson-core/pull/1692 -- Fix lost output for non-UTF-8 generators 
    * Merged https://github.com/FasterXML/jackson-core/pull/1693 -- Close streams opened for File/Path sources when parser construction fails
    * Merged https://github.com/FasterXML/jackson-core/pull/1694 -- Recycle buffers
    * Merged https://github.com/FasterXML/jackson-core/pull/1695 -- UTF8Writer, closing
    * Merged https://github.com/FasterXML/jackson-core/pull/1698 -- Honor maxErrorTokenLength in UTF8DataInputJsonParser [GHSA-7hhh-6rmp-j9qf]
    * Merged https://github.com/FasterXML/jackson-core/pull/1700 -- Minor test add
    * Merged https://github.com/FasterXML/jackson-core/pull/1704 -- Faster float/double writes
* 2026-09-13 (sun)
    * Merged https://github.com/FasterXML/jackson-core/pull/1710 -- JsonParser.nextNameMatchAndToken() fixes
    * Merged https://github.com/FasterXML/jackson-databind/pull/6195 -- ReadValues(), closing
    * Merged https://github.com/FasterXML/jackson-databind/pull/6216 -- TreeTraversinParser, passing constraints
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/901 -- Better handling of ENTITY_REFERENCE
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/903 -- Improved CDATA write handling
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/905 -- Cast for type id writes
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/907 -- Wrong XML metadata copied
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/911 -- StaxFactory type/impl check
* 2026-09-14 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1706 -- Minor BigDecimal write improvement
    * Merged https://github.com/FasterXML/jackson-databind/pull/6193 -- Use `nextNameMatchAndToken()` in vanilla BeanDeserializer
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6198 -- Avoid AnnotatedMethod holders, eager lookups
    * Merged https://github.com/FasterXML/jackson-databind/pull/6203 -- Unbounded Typeid caching
    * Merged https://github.com/FasterXML/jackson-databind/pull/6204 -- Avoid quadratic performance for ObjectIds in Collections, Maps
    * Merged https://github.com/FasterXML/jackson-databind/pull/6205 -- Avoid quadratic performance for ObjectIds in `Object[]`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6220 -- Retain `@JsonDeserialize(contentAs=)`
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/90 -- Org.json deser fix
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/91 -- javax.money, NPE
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/93 -- wrong module id for Moneta
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/95 -- javax-money, uncaught exceptions
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/96 -- Support embedded binary in Arrays, as already done for Objects
    * Merged https://github.com/FasterXML/jackson-datatypes-misc/pull/99 -- Port `JsonPatch` START_ARRAY check from jsr-353 module
* 2026-09-15 (tue): Merged https://github.com/FasterXML/jackson-core/pull/1715/ -- Add `StreamReadConstraints.getMaxBigIntegerScale()`
* 2026-09-16 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1711 -- File/Path, JsonGenerator closing
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1713 -- UTF-32, surrogates
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6214 -- BigIntegerNode, max scale guard (3.1)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6223/ -- Fix quadratic processing of ObjectId some more
* 2026-09-17 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1718 -- Source opened for `File`/`Path` parser leaks if decorated stream `close()` fails on failed construction
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/780 -- Ion parser/generator construction, resource leaking.
* 2026-09-18 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/781 -- `SmileGenerator.writeNumber(String)` validates number length against default `StreamReadConstraints` instead of configured ones
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/783 -- ProtobufParser, maxDocumentLength constraints
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/718 -- various Stream/Context close fixes to csv, props, toml, yaml
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/785 -- Avro, maxDocumentLength checks
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/719 -- CSV flush/close fixes
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/721 -- CSV number-write optimization
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/722 -- Props, Toml, YAML number-write optimizations
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/723 -- TOML writeNumber() double linefeed
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/736 -- TOML, maxDocumentLength enforcement
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/737 -- Support `StreamReadConstraints.maxDocumentLength()` in YAML parser
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/738 -- Support `StreamReadConstraints.maxDocumentLength()` in Properties parser
* 2026-09-19 (sat)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/800 -- Upgrade `ion-java` dependency to 1.12.1
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/803 -- Implement `maxNestingDepth` for Ion
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/805 -- Support `StreamReadConstraints.maxDocumentLength` in Ion parser
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/724 -- CSV write optimizations
* 2026-09-20 (sun)
    * Jackson 2.18.11 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.11
    * Merged https://github.com/FasterXML/jackson-modules-java8/pull/390 -- Doc updates
* 2026-09-21 (mon)
    * Jackson 2.21.7 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.7
    * Jackson 2.22.3 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22.3
    * Jackson 3.1.7 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.7
    * Jackson 3.2.3 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.2.3
* 2026-09-22 (tue)
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/909 -- Clear forced `xsi:type` attribute state in `ToXmlGenerator.writeName`
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/913 -- Keep `Builder.defaultUseWrapper()` from modifying shared introspector
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/76/ -- Widen jakarta.ws.rs import range for Jakarta EE 11
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/77 -- minor test dep updates
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/78 -- Upgrade Jersey used for tests from 3.0 to 3.1; remove unused RESTeasy test dependency
    * Merged https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/79 -- Maven wrapper update
* 2026-09-23 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6233 -- `MonthSerializer` with `shape = String`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6236 -- Date/Time serializers, shape (3.1)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6239 -- Date/Time serializers, shape (3.x)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/797 -- Avro, direct buffering
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/810 -- Avro, Interop tests to JUnit5
* 2026-09-24 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1724 -- Exception handling improvements
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6227 -- BasicBeanDescription, concurrent access
    * Merged https://github.com/FasterXML/jackson-databind/pull/6232 -- StringNode to number constraints checks
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/229 -- PCollections deserializers
* 2026-09-25 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6229 -- `MapperFeature.DETECT_PARAMETER_NAMES`=false silently disables `@ConstructorProperties`-based Creator detection too
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6240 -- `@JsonKey` + `@JsonValue`
    * Fixed https://github.com/FasterXML/woodstox/pull/305 -- Woodstox, XML 1.1 validation
* 2026-09-26 (sat): No work, Hiking Day!
* 2026-09-27 (sun)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6146 -- Fix Creator props filtering
    * Merged https://github.com/FasterXML/jackson-databind/pull/6173 -- allow `BeanPropertyWriter.assignSerializer()` override of non-null serializer.
    * Stax2-API
         * Merged fix for https://github.com/FasterXML/stax2-api/issues/41 -- `ValueEncoderFactory.getScalarEncoder()` fails for values longer than 64 chars -- 
         * Merged https://github.com/FasterXML/stax2-api/pull/43 -- Remove ArrayList copying
         * Merged https://github.com/FasterXML/stax2-api/pull/44 -- aggregateAll nulling
         * Merged fix for https://github.com/FasterXML/stax2-api/issues/45 -- incorrect argument order for Attribute write
         * Merged fix for https://github.com/FasterXML/stax2-api/issues/47 -- getNamespaces() `null` iterator
         * Merged fix for https://github.com/FasterXML/stax2-api/issues/49 -- AIOOBE for Base64 with non-ASCII character
         * Released 4.3.1 !!!
    * Merged fix for https://github.com/FasterXML/woodstox/issues/327 -- SymbolTable merging
* 2026-09-28 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6136 -- `@JsonAnyGetter` with `@JsonFilter`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6170 -- `@JsonAnySetter`, Null handling
    * Merged https://github.com/FasterXML/jackson-databind/pull/6246 -- retain case-insensitivity
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/920 -- XML changes wrt ^^^
    * Woodstox
         * Merged fix for https://github.com/FasterXML/woodstox/issues/330 -- Safe SAX factories
         * Merged https://github.com/FasterXML/woodstox/pull/333 -- lazy URL construction in WstxInputFactory - #333
         * Merged fix for https://github.com/FasterXML/woodstox/issues/334 -- Offset for writeCData
         * Merged fix for https://github.com/FasterXML/woodstox/issues/336 -- `MergedReader`: single char `read()` truncates chars above U+00FF
         * Merged fix for https://github.com/FasterXML/woodstox/issues/341 -- Major performance improvement for `BasicStreamReader`
* 2026-09-29 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1728 -- Unicode surrogate, error reporting
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6091 -- Type id, wrong token if error
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6225 -- ArrayStoreException for Builder-based type with Object Id
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6243 -- Filter ignored Creator properties at build time instead of per-loop read-time checks
    * Merged https://github.com/FasterXML/jackson-databind/pull/6249 -- `JsonParser.getText()` returning `null`
* 2026-09-30 (wed)
    * Merged https://github.com/FasterXML/jackson-core/pull/1730 -- Make `FilteringGeneratorDelegate` handle embedded objects, typed arrays and raw/binary values consistently
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1731 -- writeRawUTF8String(), filtering
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6252 -- `EnumMap`, inclusion/ignoral
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6255 -- `@JsonAnyGetter`, inclusion
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6257 -- MapDeserializer, inclusion check ordering

### October

* 2026-10-01 (thu): Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/819 -- Avro, eager reads
* 2026-10-02 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1683 -- ReaderBasedJsonParser, surrogate validation
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/823 -- CBOR, chunked text reads
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/825 -- Smile, non-blocking parser, eager reads
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/830 -- Smile, async, eof in token
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/831 -- Smile, async, Location
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/833 -- Smile, async, `_decodeShortUnicodeText()` reads past declared String length on truncated UTF-8 sequence
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/834 -- SmileGenerator silently writes wrong BigDecimal scale
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/835 -- Smile, async, parser.getText(Writer) gets stale results
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/838 -- Smile, Async, root scalar values
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/842 -- `CBORGenerator` writes wrong exponent for `BigDecimal` with scale `Integer.MIN_VALUE`
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/844 -- CBORParser.getText(Writer)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/845 -- AvroParser.getText(Writer)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/846 -- ProtobufParser.getText(Writer)
* 2026-10-03 (sat)
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/816 -- Fix Avro enum/union id validation
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/818 -- Ion, null String validation
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/823 -- CBOR Parser chunk length validation
    * Merge https://github.com/FasterXML/jackson-dataformats-binary/pull/851 -- apply 823 (^^^) to Avro, Smile, Protobuf parsers
* 2026-10-04 (sun)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/812 -- Avro: deserializing as `Object` fails with `InvalidTypeIdException`
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/852 -- Avro Multi-block Map skipping
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/855 -- Yet more Avro fixing
* 2026-10-05 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1739 -- Add GuardedOutputStream for textual format backends
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/398 -- Protobuf default Enum for "non-standard" Enums
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/821 -- CBOR, Tags, linear growth
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/725 -- TOML 3.x optimizations
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/726 -- TOML, writeString() index bug
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/727 -- CSV optimizations
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/720 -- TOML, Properties, File/Path double close
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/734 -- Properties output, fix flush loss
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/735 -- TOML OutputStream, flushing
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/746 -- more TOML fixes
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/748 -- Properties, TOML, generator creation fixes
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/749 -- YAMLGenerator closing
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/750/ -- TomlGenerator, flushing, closing
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/751/ -- PropertiesGenerator, flushing, closing
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/752/ -- YAMLGenerator, flushing, closing
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/190 -- PeriodDeserializer fix
* 2026-10-07 (wed)
    * Merged fix for https://github.com/FasterXML/java-classmate/issues/125 -- Array type equality wrt Generic elements
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/191 -- Reject malformed zone id suffix in `DateTimeDeserializer`
* 2026-10-08 (thu)
    * Merged https://github.com/FasterXML/stax2-api/pull/52 -- BigInteger decoding optimization
    * Merged https://github.com/FasterXML/stax2-api/pull/54 -- BigDecimal decoding optimization
* 2026-10-09 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1652 -- XJB, fast float/double writes
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1742 -- Non-blocking parser returns `NOT_AVAILABLE` with `needMoreInput()` false when a feed ends inside an escaped surrogate pair in a property name
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1744 -- `UTF8DataInputJsonParser` fails on JSON-escaped surrogate pairs in property names
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1746 -- Non-blocking parser rejects leading-decimal-point numbers after `,` or `:` with `ALLOW_LEADING_DECIMAL_POINT_FOR_NUMBERS`
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1748 -- Unquoted non-ASCII property names fail in UTF-8 byte parsers with `ALLOW_UNQUOTED_FIELD_NAMES`
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1750 -- `ALLOW_UNESCAPED_CONTROL_CHARS` ignored for single-quoted string values in UTF-8 byte parsers
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1753 -- Reject 4-byte UTF-8 sequences exceeding U+10FFFF
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/739 -- TOML, StreamReadConstraints application
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/747 -- TOML, writeValueEnd() unification
    * Fixed for https://github.com/FasterXML/jackson-dataformats-text/issues/755 -- TOML, StreamReadConstraints unification
    * Fixed https://github.com/FasterXML/java-classmate/issues/127 -- `resolveSubtype()` does not verify or resolve array element types
    * Fixed https://github.com/FasterXML/java-classmate/issues/128 -- Inconsistent handling of self-references (`ResolvedRecursiveType`) in caching and equality
    * Fixed https://github.com/FasterXML/java-classmate/issues/130 -- `resolveSubtype()` treats wildcard and raw type parameters as exact types instead of upper bounds
    * Merged https://github.com/FasterXML/stax2-api/pull/57 -- fix length check in `DOMWrappingReader.getTextCharacters(int, char[], int, int)`
    * Released `stax2-api` 4.3.2; upgraded Aalto and Woodstox latest to that
* 2026-10-10 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1752 -- DataInputParser, EOF handling
    * Merged https://github.com/FasterXML/jackson-core/pull/1760 -- Async, UTF-8 range validation
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/231 -- Guava error reporting fixes
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/233 -- `Nulls.SKIP` on immutable collection contents drops `null`s returned by value deserializer
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/240 -- Most types fail to round-trip with default typing enabled; primitive maps silently lose data
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/251 --  `Pair` / `Triple` deserialization fails for raw types and implementation classes (default typing); `Triplet` read as `TripleImpl`
    * Fixed https://github.com/FasterXML/java-classmate/issues/132 -- `MemberResolver` misses members inherited via self-referential interface (`ResolvedRecursiveType`)
    * Fixed https://github.com/FasterXML/java-classmate/issues/133 -- Member type of bare type variable bound to self-reference isResolvedRecursiveType
    * Fixed https://github.com/FasterXML/java-classmate/issues/137 -- Supertype lookups (`findSupertype()`) on a self-reference (`ResolvedRecursiveType`) return `null`
    * Released ClassMate 1.8.0 !!!
* 2026-10-11 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/253 -- Avoid unnecessary copy for Guava types
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/256 -- Avoid boxing every element when deserializing `Ints.asList` (etc) primitive lists
* 2026-10-12 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/258 -- HPPC BitSet serialization
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/260 -- Specialized `IntIndexedContainer` serializer never used (checks `JavaType.getClass()` instead of raw class)
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/262 -- Avoid copying `ByteArrayList` / `CharArrayList` contents on serialization
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/264 -- (eclipse-collections) Avoid allocating a `char[]` per entry when serializing `char`-valued primitive maps
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/270 -- Use `NumberInput` to parse numeric map keys, as `jackson-databind` does
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/273 -- Report nulls rejected by Multimaps and Tables as input mismatch
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/274 -- Report current token to problem handler when value deserializer returns `null` for structured value
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/192 -- Resolve `LocalTime` timestamps with the configured time zone
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/193 -- Reject partial `LocalDateTime` array instead of returning null
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/194 -- Fix timestamp time zone resolution
    * Merged fix for https://github.com/FasterXML/jackson-datatype-joda/issues/195 -- Invalid String values for `LocalDate`/`LocalDateTime`/`LocalTime`/`DateTime` fail with raw Joda `IllegalArgumentException`
* 2026-10-13 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1765 -- Async parser, hex, number length
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1766 -- ReaderBasedJsonParser undercounts number length
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1768 -- `MergedStream` edge cases: negative `skip()`, empty pushback range
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1771 -- ByteArrayBuilder, bounds checks
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6273 -- `Locale` deser from empty String
    * Merged fix for https://github.com/FasterXML/jackson-datatype-joda/issues/197 -- `DateTimeZoneDeserializer` leaks raw `NumberFormatException` for out-of-`int`-range timestamp String
* 2026-10-14 (wed): Merged fix for https://github.com/FasterXML/jackson-databind/issues/6261 -- support `@JsonView` for Enum, Map, EnumMap props-based creators
* 2026-10-16 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6287 -- Polymorphic type validation
    * Merged https://github.com/FasterXML/jackson-databind/pull/6289 -- fix to ^^^
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/199 -- Reject timestamp that overflows zone offset in Local* deserializers
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/200 -- Reject overflowing period in `IntervalDeserializer` instead of leaking `ArithmeticException`
* 2026-10-17 (sat)
    * Jackson 2.18.12 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.12
    * Jackson 2.21.8 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.8
    * Jackson 2.22.4 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.22.4
    * Jackson 3.1.8 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.8
* 2026-10-18 (sun): Jackson 3.2.4 Release: https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.2.4
* 2026-10-19 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1786 -- Test fixes
fraction and long-name loops
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1787 -- `CharTypes#charToHex` handles non-ASCII incorrectly
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/201 -- Backport 8 Joda fixes from 3.x to 2.x
* 2026-10-20 (tue)
    * Merged https://github.com/FasterXML/jackson-core/pull/1778 -- minor perf optimization for long names
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1782 -- Reject overlong UTF-8 in String values, comments
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1784 -- 0xFF masking, name quads
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6296 -- Duplicate properties merged under the wrong key in non-vanilla UntypedObjectDeserializer
    * Merged https://github.com/FasterXML/jackson-databind/pull/6297 -- Array comparator, nulls
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6305 -- `InetSocketAddress` deserialization ignores text after the closing bracket of an IPv6 address
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6306 -- Null ObjectId for "alwaysAsId"
* 2026-10-21 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6283 -- `JsonInclude.NON_DEFAULT` on class, 3.2
    * Merged https://github.com/FasterXML/jackson-databind/pull/6318 -- Follow-up to ^^^
* 2026-10-22 (thu)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6263 -- backport of [databind#6077]
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6300 -- NullPointerException when a DeserializationProblemHandler returns null for byte[] elements
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6319 -- NON_DEFAULT, global default, non-insantiable POJOs
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6320 -- `Locale` as Map key serialization
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/279 -- PCollections, PStack deser fix
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/243 -- Guava, HashCode deser
* 2026-10-23 (fri)
    * Fixed https://github.com/FasterXML/jackson-bom/issues/137 -- add version for `jackson-datatype-fastutil` for 3.3.0
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1680 -- Avoid per-character escape-table load in _writeStringSegment ASCII loop
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1795 -- `UTF8DataInputJsonParser` accepts any control character as white space between tokens
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5380 -- `@JsonValue` ignores propertyInclusion rules for config overide
    * Merged https://github.com/FasterXML/jackson-databind/pull/6130 -- allow limiting max Pattern length on deser
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/242 -- Guava `ImmutableIntArray` / `ImmutableLongArray` / `ImmutableDoubleArray` serializers do not implement `serializeWithType()`
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/244 -- Guava `Multimap` / `RangeMap` / `Cache` with `Object` values serialize each value as `{}` even when root type is given
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/249 -- Add `jackson-datatype-fastutil` module (#38)
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/277 -- Guava, RangeSets, default typing 
* 2026-10-24 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6315 -- Map key deserializers should apply same type checks as bean deserializers
    * Merged https://github.com/FasterXML/jackson-databind/pull/6329 -- minor gadged block-list update
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/766 -- TOML Location tracking fixes
* 2026-10-25 (sun)
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/767 -- CSV, UTF-8 overlong catching
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/768 -- YAML, UTF-8 overlong catching
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/918 -- Apply `XmlNameProcessor` consistently to all written element/attribute names
    * Merged fix for https://github.com/FasterXML/jackson-jakarta-rs-providers/issues/69 -- Jakarta-RS-providers, `MappingIterator`
* 2026-10-26 (mon)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1798 -- `BinaryNameMatcher` does not pad partial quads: binary parsers match NUL-containing names to known properties
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/870 -- CBOR, 0xFF masking
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/871 -- Smile, 0xFF masking
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/873 -- SmileParser.nextFieldName()
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/874 -- Protobuf: `nextName()` / `nextNameMatch()` do not skip an unread string value, decode its bytes as the next tag
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/876 -- CBOR, nextNameMatch(), NULs
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/879 -- Protobuf: `nextName()` / `nextNameMatch()` fast paths skip per-token state reset done by `nextToken()` (stale number, wrong token location)
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/881 -- Protobuf: known field after a skipped unknown field gets wrong wire type / state / location, differently per `nextToken()` / `nextName*()`
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/882 -- CBOR: `nextNameMatch()` does not pop stringref nesting on `END_OBJECT`, resolves later stringrefs against wrong namespace 
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/921/ -- Escape colon in XML names written by escaping `XmlNameProcessors`
    * Fixed https://github.com/FasterXML/jackson-jaxrs-providers/issues/234 -- JAX-RS-provider equivalent for `MappingIterator` fix for Jakarta-RS-provider issue [\#69] (see above) 
* 2026-10-27 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/860 -- Overlong UTF-8 in CBOR text values
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/861 -- Overlong UTF-8 in Smile text values
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/862 -- Overlong UTF-8 in Avro text values
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/863 -- Overlong UTF-8 in Protobuf text values
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/885 -- Cheap validation of short Smile ASCII property names, to prevent symbol table by-pass
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/887 -- CBOR, Smile, fix padding
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/888 -- `nextFieldName(SerializableString)` matches against JSON-escaped name bytes (`asQuotedUTF8()`) (CBOR, Smile)
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/892 -- CBOR UTF-8 validation speed improvement
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/203 -- Joda `DateTime`/`Instant` textual version, overflows.
* 2026-10-28 (wed)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6342 -- BooleanSerializer$AsNumber not Std Impl
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/issues/889 -- Speed up UTF-8 validation in Smile: check 3- and 4-byte sequences with a second-byte range lookup keyed on lead byte
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/204 -- Reject out-of-range year for `LocalDate`/`LocalDateTime` String, Array and key values
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/2 -- Guava Multiset ser, deser
* 2026-10-29 (thu)
    * Merged https://github.com/FasterXML/jackson-core/pull/1687 -- Add `StripedArrayPool` and virtual-thread-aware `HybridPool` recycler pools
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6350 -- `allowSubTypesWithExplicitDeserializer()` denies `java.sql.Date` and `java.sql.Timestamp`: `hasExplicitDeserializerFor()` returns `false` for them
* 2026-10-30 (fri)
    * Merged https://github.com/FasterXML/jackson-core/pull/1792 -- Validate maxStringLength for string values in `getString(Writer)`
    * Merged https://github.com/FasterXML/jackson-core/pull/1802 -- BufferRecyclers, padding
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6324 -- ObjectId, Alias fix
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6325 -- `NullPointerException` when a `@JsonCreator` returns `null` and the input has an Object Id forward reference
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6338 -- readerForUpdating() ignores @JsonSetter(nulls = Nulls.SKIP) for creator properties
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6210 -- `@JsonAlias` ignored in enum if `@JsonValue` is present
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6339 -- Enum, Aliases, merging
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6352 -- BeanPropertyMap.withProperty() modifies shared map when Object Id property name matches existing property
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/363 -- BlackBird, null skipping
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/364 -- BlackBird, generated setters for Builders
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/367 -- Blackbird: avoid retrying failed bean setters
* 2026-10-31 (sat)
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/359 -- BlackBird rewrite for Jackson 3.3 / JDK 25

### November

* 2026-11-01 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6219 -- Vanilla `BeanDeserializer` fast path never used with default settings in 3.x (due to `MapperFeature.DEFAULT_VIEW_INCLUSION` default change)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6357 -- Property-based creator loop (and vanilla loop after unknown property) silently stop on unexpected token within Object, leaving parser mid-Object
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6363 -- `@JsonFormat(shape = ARRAY)` Builder loses property values when not using vanilla processing (e.g. with active View): `deserializeSetAndReturn()` result ignored
    * Merged https://github.com/FasterXML/jackson-databind/pull/6364 -- report "input name" for property exceptions (instead of "canonical" property name)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6365 -- `JsonMapper.builder().filterProvider(...).build()` throws NPE when a `SimpleFilterProvider` has a `null` filter
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6366 -- `NullPointerException` ("Null 'propertyType' passed") deserializing raw `Map.Entry` with a `Shape.POJO` config override
    * Merged https://github.com/FasterXML/jackson-databind/pull/6376 -- Report end of input after property name as `MismatchedInputException`
    * Merged fix for https://github.com/FasterXML/jackson-jr/issues/223 -- Reading `List<List<X>>` or `List<String[]>` never returns when an element isn't an array
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/368 -- Report property name as found in input in deserialization error paths
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/371 -- sync with databind's "vanilla" check wrt Afterburner
* 2026-11-02 (mon)
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/773 -- minor YAML fixes
    * Merged https://github.com/FasterXML/jackson-databind/pull/6391 -- Fix [\#6374]: skip structured extra values in array-shaped builders
* 2026-11-03 (tue)
    * Merged https://github.com/FasterXML/jackson-core/pull/1804 -- Validate Async numbers on buffer boundary
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1813 -- getFloatValue(), loss of Double
    * Fixed https://github.com/FasterXML/jackson-core/issues/1814 -- `getBigIntegerValue()` fails after `getNumberType()`, `getDoubleValue()`/`getFloatValue()` for `BigInteger`
    * Fixed https://github.com/FasterXML/jackson-core/issues/1815 -- Stale BigDecimal from JsonParser
    * Merged https://github.com/FasterXML/jackson-databind/pull/6372 -- Preserve immutable builder updates for unwrapped properties
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6385 -- Record, update, non-public accessors
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6399 -- No `@JacksonStdImpl` on `NullSerializer`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6401 -- Raw IllegalArgumentException escapes polymorphic type-id resolution
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/375 -- BlackBird, optimized "double" accessors
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/376 -- update test corpus readme, ignore bnd multi-release warning
    * Fixed https://github.com/FasterXML/jackson-modules-base/pull/377 -- Don't generate getters for inaccessible getters made accessible
* 2026-11-04 (wed)
    * Merged https://github.com/FasterXML/jackson-core/pull/1775 -- UTF-8 JsonGenerator, scan + bulk-copy fast path for longer String values
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1794 -- Limits for Base64 reading
    * Merged https://github.com/FasterXML/jackson-core/pull/1800 -- Don't read past end of `byte[]` slice for UTF-16 input in `ByteSourceJsonBootstrapper`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6394 -- `@JsonFormat(shape = ARRAY)` deserialization hangs when input ends before `END_ARRAY` while skipping extra values
* 2026-11-05 (thu)
    * Merged https://github.com/FasterXML/jackson-core/pull/1801/ -- UTF-32, block surrogates
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/895 -- Max nesting depth, async Smile parser
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/770 -- TOML parsing improvements
* 2026-11-06 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6332 -- `@JsonUnwrapped` drops/rejects the type id property of a polymorphic unwrapped value
    * Merged fix for github.com/FasterXML/jackson-databind/issues/6375 -- Wrap non-Jackson exceptions from `BeanDeserializerBase.handleUnknownProperty()`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6398 -- `@JsonFormat(shape = ARRAY)` builder: `null` from `DeserializationProblemHandler` causes `NullPointerException`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/896 -- Avro, skip-with-negative
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/781 -- TOM name-write error handling
    * Backported https://github.com/FasterXML/jackson-dataformats-text/issues/663 in 2.23 -- TOML long64 decoding
* 2026-11-07 (sat)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6310 -- coerce a `null` Enum `toString()` into "" for Map keys
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6410 -- Object Ids should NOT be affected by JSON Views or `@JsonFilter`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/901 -- Avro, eager String alloc for Apache Avro
    * Released:
         * https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.23
         * https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.3
* 2026-11-08 (sun): Fixing 3.3/3.x builds; jackson-integration-tests; ran `jackson-benchmarks`
* 2026-11-09 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6407 -- Immutable builders dropping properties
    * Fixed https://github.com/FasterXML/jackson-datatypes-misc/issues/105 -- Bump `org.json:json` dependency to latest, `20260814`
* 2026-11-10 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6264 -- `@JsonIgnoreProperties` / `@JsonIncludeProperties` not honored on `@JsonAnySetter` properties
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6303 -- `IllegalArgumentException` thrown by a setter is reported as a type mismatch
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6413 -- Consolidate "effective input names" for `@JsonUnwrapped` properties (include polymorphic type id) instead of special-casing in `UnwrappedPropertyHandler`
    * Fixed/merged https://github.com/FasterXML/jackson-databind/pull/6422 -- Make `MapperFeature.BLOCK_UNSAFE_POLYMORPHIC_BASE_TYPES` apply to Default Typing
    * Merged https://github.com/FasterXML/jackson-databind/pull/6423 -- IgnoreProperties, Any-setters refactoring
* 2026-11-11 (wed)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6276 -- `@JsonApplyView` with unwrapped, any-setters
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6326 -- NPE in `SerializationContext.findKeySerializer()` when `SerializerFactory.createKeySerializer()` returns `null`, which its Javadoc allows
    * Merged https://github.com/FasterXML/jackson-databind/pull/6430 -- Null `AnnotationIntrospector` handling
    * Merged https://github.com/FasterXML/jackson-databind/pull/6431 -- Remove unnecessary null checks
* 2026-11-12 (thu)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6426 -- 3.1 regression with MethodHandles, arity
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/935 -- sync XML module with latest databind
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/378 -- Generic Types, Record codegen gated off for generic record components
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/382 -- sync Blackbird tests with latest databind
* 2026-11-13 (fri)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6437 -- `OptionalInt`/`OptionalLong`/`OptionalDouble` deserializers report `AccessPattern.ALWAYS_NULL` but return an empty Optional
* 2026-11-14 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6164 -- Enum, Scalar-vs-Object
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6392 -- `JsonValueSerializer` re-resolves serializer for every dynamically typed `@JsonValue` result, filling its cache with duplicates
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6443 -- JsonNode, JDK Serialization error handling
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6447 -- `EnumSet` serializers re-resolved for every value: dynamic serializer maps never hit for `EnumSet` subclasses
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/380 -- Blackbird 3.3.0: record codegen falls back to stock creator when a component is absent
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/383 -- Blackbird optimization
* 2026-11-15 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1827 -- Custom `CharacterEscapes` drop escaping of non-default `quoteChar`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6299 -- Malformed JSON (or failure) for a single-element container whose only element is filtered with `APPLY_JSON_INCLUDE_FOR_CONTAINERS` + `WRITE_SINGLE_ELEM_ARRAYS_UNWRAPPED`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6395 -- `StdConvertingSerializer` looks up and contextualizes delegate serializer for every value when converter output type is dynamic
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6449 -- Add lookup-then-resolve helper for dynamic serializers in `StdDynamicSerializer`/`StdContainerSerializer`
    * Merged https://github.com/FasterXML/jackson-databind/pull/6455 -- `@JsonSerialize(contentUsing)` on `Collection<String>` drops content `@JsonInclude` and `@JsonFormat` settings
* 2026-11-16 (mon)
    * Fixed https://github.com/FasterXML/jackson-core/issues/1828 -- `JsonParser.getDecimalValue()` throws raw `NumberFormatException` for out-of-range exponent (instead of `StreamReadException`)
    * Filed and fixed https://github.com/FasterXML/jackson-databind/issues/6457 -- Allow Module to indicate opt-out of auto-registration
* 2026-11-17 (tue): Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/906 -- Do not initialize class named by Avro schema when resolving its full name
* 2026-11-18 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6463 -- `TypeFactory.constructSpecializedType()` throws `IndexOutOfBoundsException` for a raw nested type argument in the subtype's supertype
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/908 -- Avro, Type/Class caching wrt ClassLoaders
* 2026-11-20 (fri)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6460 -- Added Test Coverage for `Optional` Inclusion rules on serialization
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6461 -- ReferenceTypeDeserializer, NPE
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6469 -- POJONode, numeric conversions
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6474 -- `POJONode.asBigInteger()` returns wrong values for wrapped NaN, infinities and out-of-`long`-range doubles
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6475 -- `POJONode.asDouble()` fails for a wrapped `Float.NaN` (but not `Double.NaN`)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6476 -- `POJONode.asDecimal()` loses precision for wrapped `AtomicLong` (and other integral `Number`s that are not boxed primitives)
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/907 -- Ion, slow BigDecimal decoding
* 2026-11-21 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6445 -- `@JsonMerge` does not work properly for `EnumMap`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/911 -- Enforce maxNestingDepth when reading IonValue
* 2026-11-22 (sun)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1158 -- Allow suppresion of source information in exception messages
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1824 -- Concurrent `BufferRecycler.releaseToPool()` calls can return the same recycler more than once
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/912 -- Do not read CBOR 32-bit lengths >= 2^31 as indefinite length
* 2026-11-23 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1835 -- Fix for symbol table fill-over
    * Merged https://github.com/FasterXML/jackson-core/pull/1837 -- getTextCharacters(), constraints check
    * Merged https://github.com/FasterXML/jackson-core/pull/1838 -- Escape custom quote char in `SerializableString` name and value writes
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/1591 -- `ObjectReader.convertValue()`
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/915 -- Skipping of zero-bytes Array elements
* 2026-11-24 (tue)
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.9
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.9
* 2026-11-25 (wed)
    * Merged https://github.com/FasterXML/java-classmate/pull/143 -- LRUMap access order fix
    * Merged https://github.com/FasterXML/java-classmate/pull/144 -- Code Coverage diff/delta for CI
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1833 -- ContentReference binary vs textual
    * Fixed https://github.com/FasterXML/jackson-databind/issues/5742 -- `JsonSetter.contentNulls` propagates unexpectedly into nested structures
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6490 -- `@JsonAnySetter` on a method creates and adapts a new `MethodHandle` per call (`AnnotatedMethod.callOnWith`)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6496 -- Polymorphic type validation should use resolved content types if possible (not raw)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6498 -- Clean up after [#6490] (see above), for 3.x (3.4.0)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6499 -- `@JsonSetter(contentNulls)` on `Map.Entry` property not applied to entry value, but propagates into nested container value
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/792 -- Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for CSV, YAML, TOML locations
    * Merged https://github.com/FasterXML/jackson-dataformat-xml/pull/938 -- Honor `StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` for XML locations
* 2026-11-26 (thu)
    * Merged https://github.com/FasterXML/jackson-core/pull/1831 -- Non-blocking parser accepts `}` after `:` or `,` at a feed boundary
    * Merged https://github.com/FasterXML/jackson-core/pull/1839 -- Skip Objects in excluded Array elements in FilteringGeneratorDelegate
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6484 -- `configureForJackson2()` is missing `MapperFeature.DEFAULT_VIEW_INCLUSION` setting
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/793 -- CSV tests, error message improvements
* 2026-11-28 (sat): Merged https://github.com/FasterXML/jackson-dataformats-text/pull/794 -- backport of TOML fix from earlier
* 2026-11-29 (sun)
    * Merged https://github.com/FasterXML/jackson/pull/381 -- Add reusable CLA nudge workflow
    * Fixed https://github.com/FasterXML/jackson-core/issues/1761 -- `UTF8DataInputJsonParser` reports end-of-input as `JacksonIOException` instead of `UnexpectedEndOfInputException`
    * Merged https://github.com/FasterXML/jackson-core/pull/1840 -- Improve `ByteQuadsCanonicalizer` hash mixing for long property names [GHSA-qfgh-52x5-cx93]
    * Merged https://github.com/FasterXML/jackson-core/pull/1841 -- BinaryNameMatcher, improved hashing
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1844 -- Reduce initial buffer allocation for small Base64 inputs
    * Merged https://github.com/FasterXML/jackson-core/pull/1846 -- `FilteringParserDelegate` drops property name with `INCLUDE_NON_NULL`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6482 -- Avoid re-buffering content read from `TokenBuffer` into another `TokenBuffer` [GHSA-wvjw-39xc-4jxc]
    * Merged https://github.com/FasterXML/jackson-databind/pull/6509 -- additional tests wrt [#6482] ^^^
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-binary/issues/343 -- Avro "single-object encoding" decoding fail
    * Merged fix for https://github.com/FasterXML/jackson-jr/issues/229 -- `JSON.beanFrom(Map.class, ...)` fails with `IndexOutOfBoundsException`
* 2026-11-30 (mon)
    * Merged https://github.com/FasterXML/jackson-databind/pull/6513/ -- Javadoc fixes on creator visibility
    * Merged fix for https://github.com/FasterXML/jackson-jr/issues/226 -- Reading `List<int[]>` or `int[][]` fails on `null` elements, misleading error for scalar elements
    * Merged https://github.com/FasterXML/jackson-jr/pull/237 -- Number accessors, nulls
    * Merged https://github.com/FasterXML/oss-parent/pull/273 -- animal-sniffer bump

### December

* 2026-12-01 (tue)
    * Merged https://github.com/FasterXML/jackson-annotations/pull/371 -- Javadoc fix
    * Merged https://github.com/FasterXML/jackson-core/pull/1851 -- `BinaryNameMatcher` unification
    * Merged https://github.com/FasterXML/jackson-databind/pull/6515 -- SOE for deep `JsonNode.at()`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6517 -- `@JsonFormat` on `@JsonValue` accessor ignored when accessor has explicit serializer (`@JsonSerialize(using=...)`)
    * Merged https://github.com/FasterXML/jackson-databind/issues/6519 -- Fix to `@JsonValue`, accessors
* 2026-12-02 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1849-- Non-blocking parser rejects keyword literal immediately followed by `[` or `{`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6260 -- Support `@JsonView` for `@JsonAnySetter` deserialization
* 2026-12-05 (sat)
    * Merged https://github.com/FasterXML/jackson-core/pull/1857 -- XJB fast-float writing optimizations
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1861 -- Non-blocking parser returns NOT_AVAILABLE after endOfInput() for content ending mid-token
    * Merged https://github.com/FasterXML/jackson-core/pull/1862 -- Optional RS skipping fixes
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6520 -- `SequenceWriter.close()` skips closing its owned generator if `writeEndArray()` fails
    * Merged https://github.com/FasterXML/jackson-databind/pull/6526 -- UUID deser perf improvement
    * Merged https://github.com/FasterXML/jackson-databind/pull/6527 -- java.util.Date etc perf improvements
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6529 -- `List<String>` silently flattens nested arrays
* 2026-12-06 (sun): Merged https://github.com/FasterXML/jackson-databind/pull/6540 -- Make `DefaultBaseTypeLimitingValidator.UnsafeBaseTypes` public (was private)
* 2026-12-07 (mon)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6247 -- `ACCEPT_CASE_INSENSITIVE_PROPERTIES` not applied to `@JsonUnwrapped` properties
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6537 -- `StackOverflowError` during `createContextual` for cyclic `@JsonValue` types
    * Merged https://github.com/FasterXML/jackson-databind/pull/6541 -- Add `PolymorphicTypeValidator.isKnownSafeType()` and `BasicPolymorphicTypeValidator.Builder.allowIfSubTypeIsKnownSafe()`
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6542 -- ThrowableDeserializer dropping properties
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6544 -- Make `BasicPolymorphicTypeValidator` serializable with all default matchers
    * Merged https://github.com/FasterXML/jackson-databind/pull/6545 -- Add `PolymorphicTypeValidator.isKnownSafeType()`, `BasicPolymorphicTypeValidator.Builder.allowIfSubTypeIsKnownSafe()`; make `DefaultBaseTypeLimitingValidator.UnsafeBaseTypes` public
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6553 -- Mapper, propertyNameLocale
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/920 -- Avro schema type ids can make `AvroMapper` instantiate any class on classpath for "untyped" (`java.lang.Object`) values
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/922 -- Dup Avro Type id calls
* 2026-12-08 (tue)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1866 -- Non-blocking `nextNameMatch()` returns `MATCH_END_OBJECT` on `NOT_AVAILABLE` after nested Object end
    * Merged https://github.com/FasterXML/jackson-databind/pull/6555 -- Prefer more specific return type in `AnnotatedMethodCollector`
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6557 -- Speed up databind unit tests
    * Fixed https://github.com/FasterXML/jackson-dataformats-binary/issues/923 -- Non-blocking `nextNameMatch()` returns `MATCH_END_OBJECT` on `NOT_AVAILABLE` after nested Object end
    * Merged https://github.com/FasterXML/jackson-dataformats-binary/pull/925 -- Speed up CI/test suite
    * Merged https://github.com/FasterXML/jackson-datatypes-collections/pull/283 -- Speed up CI/test suite
    * Merged https://github.com/FasterXML/jackson-jaxrs-providers/pull/241 -- Speed up CI/test suite
    * Merged https://github.com/FasterXML/jackson-modules-base/pull/385 -- Speed up CI/test suite
* 2026-12-09 (wed)
    * Merged https://github.com/FasterXML/jackson-core/pull/1865 -- `JsonGeneratorDelegate.setCharacterEscapes()`
    * Fixed https://github.com/FasterXML/jackson-core/issues/1867 -- More `JsonGeneratorDelegate` delegation coverage
    * Fixed https://github.com/FasterXML/jackson-core/issues/1869 -- JsonParserDelegate does not delegate releaseBuffered()
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/795 -- CSV Max Columns config option
    * https://github.com/FasterXML/jackson-jakarta-rs-providers/pull/90 -- Further CI speed up w/ caching changes
        * and many more in this area
* 2026-12-10 (thu): TONS of CI, Unit test improvement PRs; not listed here
* 2026-12-11 (fri)
    * MANY more `jackson-databind` unit test and CI refactoring prs
    * Merged https://github.com/FasterXML/jackson-core/pull/1905 -- Stale `currentToken()` in `FilteringParserDelegate` for empty Array/Object
    * Merged https://github.com/FasterXML/jackson-databind/pull/6563 -- Fix for GHSA/CVE for `Id.DEDUCTION`, Type Id in JSON Array
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/390 -- Property inlined as scalar when its serializer or deserializer is the stock one of a different scalar type
* 2026-12-12 (sat)
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.18.13
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.21.10
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-2.23.1
* 2026-12-13 (sun)
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.1.10
    * Released https://github.com/FasterXML/jackson/wiki/Jackson-Release-3.3.1
    * Merged https://github.com/FasterXML/jackson-databind/pull/6643 -- `BeanPropertyWriter` accessors
* 2026-12-14 (mon)
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1911 -- ByteArrayBuilder, buffer recycling
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1914 -- Trimmed `TextBuffer` recycling
    * Merged https://github.com/FasterXML/jackson-core/pull/1916 -- Javadoc improvement for maxNestingDepth, streamRead/WriteConstraints
    * Merged https://github.com/FasterXML/jackson-databind/pull/6644 -- Reduce Stack Frames by databind recursion
    * Merged https://github.com/FasterXML/jackson-databind/pull/6645 -- Reduce Stack Frames by databind recursion
    * Merged https://github.com/FasterXML/jackson-databind/pull/6646 -- Reduce Stack Frames by databind recursion
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/814 -- CSV, context closing
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/820 -- CsvParser.close(), isClosed() fix
* 2026-12-15 (tue)
    * Merged https://github.com/FasterXML/jackson-core/pull/1925 -- Fix `long` range check for floating-point values at 2^63
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6558 -- Inconsistent `get{Byte,Short,Int,Long,BigInteger}Value()` behavior on fractional `VALUE_NUMBER_FLOAT` between `TreeTraversingParser`, other `JsonParser` implementations, and `JsonParser` Javadoc
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6632 -- Double/Float to Int/Long failing in edges
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6652 -- Integral input uses the delegating creator even when a `long` creator exists
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6654 -- ClassUtil.getRootCause(), cycles
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6656 -- NamedType, hashCode()
    * Merged https://github.com/FasterXML/jackson-databind/pull/6677 -- TokenBuffer, Float/Long edge cases
* 2026-12-16 (wed)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6516 -- speed up `java.time` reading/writing
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6655 -- TokenBuffer.writeBinary() bounds checks
* 2026-12-17 (thu)
    * Fixed https://github.com/FasterXML/jackson-databind/issues/3288 -- Inner classes that get their generic information from an outer class lose type information
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6493 -- `FloatNode.canConvertToExactIntegral()` returns `false` for integral values outside of `int` range
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6534 -- `DateTimeFeature.WRITE_UTC_AS_OFFSET` is ignored by `DateTimeSerializerBase.createContextual` when `@JsonFormat(shape = STRING)` / `locale` / `timezone` is set
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6648 -- `RawValue` wrapping a `String` writes nothing under polymorphic typing, producing invalid JSON
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6650 -- `LocalDateTime` array with a negative fraction wraps to a large positive nanosecond value
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6651 -- Merging duplicate properties into a `List` loses an earlier `null` value (`UntypedObjectDeserializerNR`)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6653 -- `ORDER_MAP_ENTRIES_BY_KEYS` fails with NPE for a `null` key in a non-`HashMap` map
    * Merged https://github.com/FasterXML/jackson-databind/pull/6682 -- Apply type ids, filters and inclusion to `null`-keyed Map entry with `ORDER_MAP_ENTRIES_BY_KEYS`
* 2026-12-18 (fri)
    * Merged https://github.com/FasterXML/jackson-annotations/pull/378 -- Add `JsonFormat.Feature.FAIL_ON_DUPLICATE_SET_ELEMENTS`
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6177 -- Add opt-in failure for duplicate elements when deserializing JSON arrays into Set types
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6361 -- `@JsonIgnoreType` not honored for Creator properties (including Record components)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6535 -- `JsonValueSerializer.serializeWithType` degrades `@JsonTypeInfo(include = As.PROPERTY)` to `As.WRAPPER_ARRAY` for non-final `@JsonValue` types since 3.0.0
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6638 -- `Locale` deserializer does not read `Locale.toString()` form with script or extensions (`"zh_TW_#Hant"`), as written by 2.x (3.x regression)
    * Merged fix for https://github.com/FasterXML/jackson-datatype-joda/issues/220 -- `@JsonFormat(pattern)` drops format time zone, making `DateTime`/`Instant` (de)serialization depend on JVM default zone
    * Merged fix for https://github.com/FasterXML/jackson-datatypes-collections/issues/246 -- Guava `RangeMap` cannot be deserialized as `Object` with default typing (no key deserializer for `Comparable`)
    * Merged fix for https://github.com/FasterXML/jackson-modules-base/issues/412 -- Blackbird, multiple absent-value reads
* 2026-12-19 (sat)
    * Merged fix for https://github.com/FasterXML/jackson-databind/issues/6201 -- `@JacksonInject(useInput = OptBoolean.FALSE)` ignored for Field and Setter properties
    * Fixed https://github.com/FasterXML/jackson-databind/issues/6695 -- Simplify/unify @JacksonInject/props handling
    * Merged https://github.com/FasterXML/jackson-databind/pull/6698 -- `AnnotatedClass`, fields caching
    * Merged https://github.com/FasterXML/jackson-databind/pull/6702 -- Inject value for Field/Setter with `@JacksonInject(useInput=TRUE)` if no input; use property definition for Creator injection
    * Merged fix for https://github.com/FasterXML/jackson-datatype-joda/issues/223 -- `@JsonFormat(locale)` equal to JVM default locale is not treated as explicit, gets replaced by context locale
* 2026-12-20 (sun)
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/778 -- CSV, comment encoding
    * Merged https://github.com/FasterXML/jackson-dataformats-text/issues/798 -- `JavaPropsGenerator` does not escape path separator in property names, so output with `pathSeparatorEscapeChar` does not read back
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/813 -- `JPropPathSplitter`: honor schema prefix for all splitter types
    * Merged fix for https://github.com/FasterXML/jackson-dataformats-text/issues/823 -- Duplicate CSV header columns not detected when `CASE_INSENSITIVE_HEADERS` resolves them to the same schema column
* 2026-12-21 (mon)
    * Merged https://github.com/FasterXML/jackson-core/pull/1931 -- Enforce `maxDocumentLength` on every byte read for `DataInput` parser
    * Merged https://github.com/FasterXML/jackson-core/pull/1933 -- Remove Boost LICENSE note for FastDoubleParser
    * Merged fix for https://github.com/FasterXML/jackson-core/issues/1934 -- `JsonParser.getDecimalValue()` fails for hex integer after `getDoubleValue()`/`getFloatValue()`
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/828 -- Properties/TOML, generator.writeNumber(String), escaping
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/829 -- `YAMLAnchorReplayingParser` resolves aliases against anchors of earlier documents
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/833 -- Limit total events replayed for aliases in `YAMLAnchorReplayingParser` [GHSA-69r6-pqjf-63xx]
    * Merged https://github.com/FasterXML/jackson-dataformats-text/pull/834 -- Make `YAMLAnchorReplayingParser` limits configurable
    * Merged https://github.com/FasterXML/jackson-integration-tests/pull/57 -- Improve GradleTest caching
* 2026-12-22 (tue)
    * Merged https://github.com/FasterXML/jackson-annotations/pull/380 -- Make `ObjectIdGenerator.IdKey` implement `Comparable`
    * Fixed https://github.com/FasterXML/jackson-dataformats-text/issues/836 -- `YAMLFactory` constructed with builder is not JDK serializable (since 3.2)
* 2026-12-23 (wed)
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6712 -- StdDeserializer etc refactoring
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6713 -- Reuse `StdSerializer` helper methods from sub-classes; unify content inclusion handling
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6714 -- NON_ABSENT handling
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6715 -- Fix serialization of `EnumSet` with unknown element type, content inclusion `NON_DEFAULT`
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6716 -- `InetAddress`, `@JsonFormat(shape=NUMBER)` Javadoc, tests
    * Fixed https://github.com/FasterXML/jackson-databind/pull/6717 -- Partial fix for #6689: apply `@JsonUnwrapped(prefix/suffix)` to `@JsonAnyGetter` keys (minimal)
    * Merged https://github.com/FasterXML/jackson-datatype-joda/pull/225 -- Reject empty Map key instead of deserializing it as a null key
    * Merged fix for https://github.com/cowtowncoder/java-uuid-generator/issues/149 -- EthernetAddress(long) retains bits outside the documented address range
    * Merged https://github.com/cowtowncoder/java-uuid-generator/pull/153 -- Seed clock sequence and Jug dummy node id from SecureRandom
    * Merged https://github.com/cowtowncoder/java-uuid-generator/pull/154 -- Reduced random-ness due to indexing bug
    * Merged https://github.com/cowtowncoder/java-uuid-generator/pull/155 -- Reject trailing groups in EthernetAddress string parsing
    * Merged https://github.com/cowtowncoder/java-uuid-generator/pull/156 -- Reject unpaired surrogates in `NameBasedGenerator.generate(String)`
    * Fixed https://github.com/cowtowncoder/java-uuid-generator/pull/157 -- CodeCoverage diffs for prs
    * Fixed https://github.com/cowtowncoder/java-uuid-generator/pull/158 -- Fragile CI wrt Maven
    * Merged fix for https://github.com/FasterXML/woodstox/issues/313 -- Improve performance of `BasicStreamReader.readTextSecondary()` by using bulk-copy
    * Merged fix for https://github.com/FasterXML/woodstox/issues/339 -- Performance: add fast path to `BasicStreamReader.readEndElem()`
    * Merged fix for https://github.com/FasterXML/woodstox/issues/344 -- Avoid double copy of attribute values and namespace URIs in `AttributeCollector`
* 2026-12-24 (thu)
    * Merged https://github.com/FasterXML/jackson-core/pull/1936 -- Improve `ByteQuadsCanonicalizer` hash mixing for 2-quad property names
    * Merged https://github.com/FasterXML/jackson-core/pull/1938 -- Improve `ByteQuadsCanonicalizer` hash mixing for names of 3 or more quads
