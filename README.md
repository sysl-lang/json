# json

JSON, read and written, for [sysl](https://github.com/sysl-lang/sysl).

A document reads into an ordinary sysl value that owns itself — an array is a `Buf[Json]` and an
object a `Buf[Member]`, with no reference anywhere — so every walk over one is a plain `match` and
nothing has to be dereferenced first. It writes as well as reads, because a program that changes one
member of a configuration file and writes it back needs both halves and neither alone.

The reading is built on [`parsing`](https://github.com/sysl-lang/parsing), which is where the cursor,
the spans, the escape decoding and the diagnostics come from. What is written here is the grammar and
the three places JSON is *narrower* than the readers underneath it.

```
sh/sysl/json/
    json.sysl       the value, its accessors, and what makes two of them equal
    decimal.sysl    the exact decimal a number with a fraction is held in
    read.sysl       a document into a value, or the first thing wrong with it
    write.sysl      a value back out, compactly or laid out for a person
    build.sysl      an array and an object assembled a piece at a time
    jsonb.sysl      what a database's jsonb does to a document, and value equality
    tests.sysl      what all of it claims, run by `sysl test .`
    jsonb_tests.sysl
    path/
        path.sysl   the SQL/JSON path language: read, and printed back canonically
        path_tests.sysl
tests/jsonpath/     PostgreSQL 17's jsonpath regression results, under its licence
sysl.hocon          who this package is, and what it needs of the machine
```

The module is **`sh.sysl.json`**, and the three directories are that name: a dotted module name
mirrors its path from the library root. The prefix is the reverse-DNS of `sysl.sh`, so that a package
claims a name nobody else will mint rather than the top-level word `json`.

## Using it

Name it in your project's `package.hocon` and `sysl build` fetches it:

```hocon
dependencies {
  json { git = "github.com/sysl-lang/json", version = "0.4.0" }
}
```

Naming this one is enough to reach `sh.sysl.parsing` and `sh.sysl.regex` as well, since imports are
transitive — which a caller needs, because `parse` takes a `Source` and answers with a `Diagnostic`.

It needs sysl 0.20.0 or newer, which `regex` 0.1.0 is built for.

## Reading

```sysl
import sh.sysl.json.*
import sh.sysl.parsing.source_of

main()
    val src = source_of("config.json", "{\"port\": 8080, \"tls\": true, \"tags\": [\"a\", \"b\"]}")

    parse(src) match
        Err(d) -> println(d.render(src))
        Ok(doc) ->
            println(doc.get("port").unwrap().as_int())     // Some(8080)
            println(doc.get("tags").unwrap().len())        // 2
            println(doc.get("missing"))                    // None
```

The caller builds the `Source` and keeps it, which is why `parse` takes one rather than a string: a
diagnostic names a place by byte offset, and turning that into `config.json:3:8` with the line quoted
underneath needs the input and its line table.

```
error: expected a value
 --> config.json:3:8
  |
3 |   "b": @
  |        ^ found `@`
  |
  = note: a value is a number, a string, `true`, `false`, `null`, an array or an object
```

## The value

```sysl
enum Json
    Null
    Bool(b: bool)
    Int(n: long)
    Big(digits: string)
    Dec(d: Decimal)
    Str(s: string)
    Arr(items: Buf[Json])
    Obj(members: Buf[Member])
```

**Numbers are three variants rather than one.** JSON's grammar has a single numeric production and
says nothing about storage, so a reader has to choose and no one choice is right for everybody:
carrying everything as a `real` loses the exact value of an integer past 2⁵³, which is where an
identifier or a millisecond timestamp lives, and carrying everything as a `long` cannot represent
`0.5` — nor `10³⁰`, which a program whose integers are arbitrary precision writes without thinking
about it and every JavaScript host reads back. A whole number that fits a `long` is an `Int`, a whole
number past a `long` in either direction is a `Big`, a number with digits after its point is a `Dec`,
and a caller that does not care asks `as_real` (or `as_decimal`, which is exact for all three).

**A `Dec` is exact and keeps its display scale** (since 0.3.0; it replaced `Real(x: real)`). `0.10` is
ten hundredths written with two fraction digits, not the nearest binary float, so money and a
database's `numeric` round-trip to the last digit and `1.0` and `1.00` stay two texts. Numbers read
the way SQL's `numeric` reads them: an exponent moves the point and the scale never drops below zero,
so `1e3` is `Int(1000)` and `1.5e-2` is `Dec(0.015)`; a number past `numeric`'s limits (131,072
digits before the point, 16,383 after) is refused rather than built digit by digit. A float goes in
through `from_real`, which takes the shortest decimal that reads back as the same float and keeps a
`.0` on a whole one; a NaN or an infinity is `Null`.

**`same` is value equality, `==` is the document's**: `doc("1").same(doc("1.00"))` while the two are
not `==`. `jsonb_of` and `jsonb_text` give PostgreSQL's `jsonb` view of a document — the last member
of a name kept, members ordered by name length then bytes, printed with `", "` and `": "` — and
`duplicate_key` and `holds_nul` find what a SQL `json` type refuses.

**A `Big` carries the digits rather than a `BigInt`**, because a document is text and what this
package owes is the text back: the digits round-trip exactly, cost one string, and ask nothing of a
consumer that is only moving a number from one document to another.

```sysl
val doc = parse(source_of("t.json", "{\"id\": 123456789012345678901234567890}")).unwrap()

println(doc.get("id").unwrap().as_big().unwrap())
println(to_string(to_bigint(doc.get("id").unwrap()).unwrap() + from_int(1)))
println(from_bigint(pow(from_int(10), 30)).to_string())
```

```
123456789012345678901234567890
123456789012345678901234567891
1000000000000000000000000000000
```

`to_bigint` takes an `Int` as readily as a `Big`, and `from_bigint` answers whichever variant the
reader would have: an `Int` where a `long` holds the value, the digits where one does not. That rule
is the reason to call it rather than to write `Big(to_string(v))` — a `Big` holding a small number
renders as that number and reads back as an `Int`, so a document built that way would not equal
itself after a round trip. The two are the only place `sysl.math.bigint` is reached, so a program
that only reads a configuration file never pays for it.

**A document keeps the order it was written in.** Members are a sequence rather than a map, so
`{"b":1,"a":2}` renders back the way it arrived, `get` is a linear scan, and a repeated name keeps
both copies with the first winning. That is the only representation that can round-trip, which is
what a reader and a writer in one package are for.

`is_null`, `is_bool`, `is_number`, `is_str`, `is_array` and `is_object` ask what a value is;
`as_bool`, `as_int`, `as_big`, `as_real` and `as_str` take it out. The `as_*` family never
converts: a string reading `"true"` is a string, and `Str("1").as_int()` is `None`. A number too
large for a `long` answers `None` from `as_int` and its digits from `as_big`, for the same reason:
what the document wrote is what it gets back. `get(name)`, `at(index)`,
`member(index)` and `len()` reach inside, and each answers `None` — or zero — for a shape that has
none, so an accessor chain is safe to write against a document nobody has checked yet.

## Writing

The compact rendering is the `Display`, so `j.to_string()`, `println(j)` and `s"$j"` all produce JSON:

```sysl
println(doc)                  // {"port":8080,"tls":true,"tags":["a","b"]}
println(pretty(doc, 2))
```

```json
{
  "port": 8080,
  "tls": true,
  "tags": [
    "a",
    "b"
  ]
}
```

**A float is written as the shortest text that reads back as the same value.** `x.to_string()` is `%g` at
six significant digits, which would write a third as `0.333333` — a different number, in a format
whose whole job is carrying the value somewhere else. A float with no fraction keeps a `.0`, so that
`from_real(1.0)` does not read back as `Int(1)`; a NaN or an infinity becomes `null`, which is what
JavaScript's own `JSON.stringify` does and the only thing JSON's grammar leaves available. A `Dec`
is written as its exact digits, so whatever was read is written back unchanged.

## Building

The variants are already constructors — `Str("sysl")`, `Int(3)`, `Null` — so nothing is needed for a
scalar. The two shapes that grow get builders:

```sysl
var o = object_builder()

o.put_str("name", "sysl")
o.put_int("port", 8080)
o.put_bool("tls", true)
o.put("tags", array_of_str(["systems", "small"]))

println(o.finish())
```

`put`/`push` take a `Json`; the `put_*`/`push_*` families take the value and leave the representation
to the builder, which is the whole ergonomic argument — `o.put_int("port", port)` says what a line is
about where `o.put("port", Int(long(port)))` says how it is stored.

## Where JSON is narrower than the readers underneath

The toolkit's readers know the C family's rules, and JSON has a subset of them. Every narrowing is
done at the call rather than by a flag on the reader, so that a second grammar can disagree:

* **Escapes.** `read_escape` knows fifteen and JSON has eight, so the byte after the backslash is
  checked first. `\u{1f600}` is sysl's spelling of a code point and JSON writes it `😀`,
  which is checked all four digits at a time so the message is about the escape.
* **Numbers.** `read_number` reads underscores, radix prefixes and leading zeros, and JSON has none
  of them, so the text it consumed is examined afterwards.
* **Whitespace.** JSON names four bytes and C's `isspace` takes six — a form feed and a vertical tab
  are not whitespace here.

## Where it runs

**A board is in scope, and it is checked by building rather than by reading.** The package holds no
module-level storage: the two byte tables the grammar narrows with are fields on the reader, built
once per `parse`, because a module-level binding is filled by an initializer and a `build-c` archive
for a freestanding target has neither an entry point nor a loader to run one. An `@export("main")`
that reached one would be refused outright.

```
sysl build-c <program dir> --target thumb-freestanding-softfp
```

What it still asks for is a heap — `requires { heap = true }` — because a document's size is not
known until it has been read. So this is JSON on a board that already links an allocator, which is
the ordinary case: the Pico SDK carries newlib, as do FreeRTOS and Zephyr applications.

## SQL/JSON path

`sh.sysl.json.path` reads the SQL/JSON path language of ISO/IEC 9075-2 (features T811–T840) as
PostgreSQL 17 implements it, and prints a path back in PostgreSQL's canonical form:

```sysl
import sh.sysl.json.path.parse_json_path

main()
    parse_json_path("$.items[*] ? (@.price > 10.50 && @.tag like_regex \"^a\" flag \"i\")") match
        Ok(p) -> println(p.to_text())   // $."items"[*]?(@."price" > 10.50 && @."tag" like_regex "^a" flag "i")
        Err(e) -> println(e.to_string())   // <message> at offset <n>
```

A path reads into a typed tree (`JsonPath`, `JpExpr`, `JpStep`), and `parse_json_path(p.to_text())`
gives back a tree equal to `p`. Number literals are exact `Decimal`s with their display scale, so
`1.0` and `1.00` are different literals; hexadecimal, octal and binary integers of any length are
exact. A `like_regex` pattern is compiled with [`regex`](https://github.com/sysl-lang/regex) when it is
read, under the options PostgreSQL derives from its flags.

A bad path is a `JsonPathError` with the byte `offset` of the token at fault and a stable `reason`:
`empty`, `syntax_error`, `trailing_junk`, `bad_number`, `number_out_of_range`, `bad_escape`,
`nul_character`, `unterminated_string`, `unterminated_comment`, `too_deep`, `level_out_of_range`,
`bad_decimal_arguments`, `current_outside_filter`, `last_outside_subscript`, `bad_regex_flag` or
`unsupported_regex_flag`. A pattern that does not compile carries the `regex` package's `RegexError`
in `regex` (`is_regex()` is true), and its reason name is the `reason`.

The tests check every case of PostgreSQL 17's `jsonpath` regression output, vendored in
`tests/jsonpath/` under the PostgreSQL licence (`tests/jsonpath/POSTGRESQL-COPYRIGHT`), and 3,000
seeded random paths that must print and read back as the same tree.

### Running a path

A path runs against a document the way PostgreSQL 17's `jsonb_path_*` functions run it:

```sysl
import sh.sysl.json.path.{json_path_args, json_path_query, parse_json_path}

val p = parse_json_path("$.items[*] ? (@.price > $min).name").unwrap()
val vars = parse(source_of("v.json", "{\"min\": 10}")).unwrap()

json_path_query(p, doc, json_path_args().with_vars(vars))   // Ok(the names), or Err(JsonPathError)
```

| Function | PostgreSQL | Answers |
|---|---|---|
| `json_path_query(path, doc, args)` | `jsonb_path_query` | `Result[Buf[Json], JsonPathError]`, every item in order |
| `json_path_query_first(path, doc, args)` | `jsonb_path_query_first` | `Result[Option[Json], JsonPathError]` |
| `json_path_exists(path, doc, args)` | `jsonb_path_exists`, `@?` | `Result[Option[bool], JsonPathError]`; `None` is unknown |
| `json_path_match(path, doc, args)` | `jsonb_path_match`, `@@` | `Result[Option[bool], JsonPathError]`; `None` is unknown |

`JsonPathArgs` carries `vars`, an object whose members are the `$name` variables, `silent`, the
datetime hook and `use_tz`; build one with `json_path_args()`, `.with_vars(v)`, `.with_silent(b)`,
`.with_datetime(hook)` and `.with_tz(b)`. The `@?` and `@@` operators are the two predicate functions
with `silent` set; the `jsonb_path_*_tz` functions are the same with `use_tz` set.

**Lax and strict are PostgreSQL's.** Lax mode unwraps an array that a member accessor, a filter or a
method is applied to, wraps a non-array that an array accessor is applied to, and turns structural
errors — a missing key, an accessor on the wrong shape, a subscript out of bounds — into no items.
Strict mode raises them. Every other error is raised in both modes unless `silent` is set; inside a
filter or a comparison an error makes the predicate unknown. A variable missing from `vars`, and
`vars` that is not an object, are raised even when silent, as PostgreSQL raises them.

The document is read through its `jsonb` view, so members are visited in `jsonb`'s order and a repeated
key keeps its last value. Arithmetic is exact on `Decimal`s with `numeric`'s scales (division keeps at
least sixteen significant digits); comparisons follow PostgreSQL's cross-type rules (two kinds compare
unknown, except that `null` is unequal to everything); strings compare by code point. Every item method
is here — `type`, `size`, `double`, `ceiling`, `floor`, `abs`, `keyvalue` (with PostgreSQL's `id`s),
`bigint`, `boolean`, `integer`, `number`, `string`, `decimal`, and the datetime methods below.

### Datetimes

`.datetime([template])`, `.date()`, `.time([p])`, `.time_tz([p])`, `.timestamp([p])` and
`.timestamp_tz([p])` hand a string to the **datetime hook** in `JsonPathArgs`, a `JsonPathDatetimeHook`:

```sysl
trait JsonPathDatetimeHook
    parse(self, text: string, target: Option[JsonPathDatetimeKind], template: Option[string],
        precision: Option[int], use_tz: bool) -> Result[JsonPathDatetime, JsonPathError]
    format(self, d: JsonPathDatetime) -> string
    compare(self, a: JsonPathDatetime, b: JsonPathDatetime, use_tz: bool) -> Result[Option[int], JsonPathError]
```

`parse` reads the text (by the template, or by the default formats) and converts it to `target` —
`DkDate`, `DkTime`, `DkTimeTz`, `DkTimestamp` or `DkTimestampTz`, PostgreSQL's five kinds, or `None` for
`.datetime()`, which keeps the kind read — rounding to `precision`. The item it returns is a
`JsonPathDatetime { kind, value, zone }`; the evaluator reads only `kind` (for `.type()`), and the rest
is the hook's. `format` is the item's text: what `.string()` gives and what output holds, as
PostgreSQL's jsonb output gives a datetime as a string. `compare` orders two datetimes, `None` when
their kinds do not compare. An error from the hook is soft, except one whose reason is
`feature_not_supported`, which ends the evaluation even when silent. A datetime is neither a string nor
a number to the other methods, `starts with` and `like_regex`, and it compares unknown with anything but
a datetime or `null`.

The hook shipped is **`pg_datetime()`**, PostgreSQL 17's rules with the **session time zone fixed at
UTC**; `pg_datetime_in(zone)` takes any `JsonPathTimeZone` (`utc_offset` and `local_offset`, in seconds
east), and `FixedTimeZone(seconds)` is one; `pg_datetime_at(zone, start)` also fixes the transaction
start (microseconds since 2000-01-01 UTC), whose date in `zone` a time converted to a timetz takes its
offset on, as PostgreSQL's `time_timetz` does with today's date. It reads, without a template, `yyyy-mm-dd`, `HH24:MI:SS`
with optional `.US` and `TZ`, and a date and such a time joined by a space or `T`; with one, the
`to_timestamp` fields in standard mode — `YYYY` `YYY` `YY` `Y` `Y,YYY` `MM` `MON` `MONTH`
`DD` `DDD` `DAY` `DY` `J` `HH` `HH12` `HH24` `AM` `PM` `A.M.` `P.M.` `AD` `BC` `A.D.` `B.C.` `MI` `SS`
`SSSS` `SSSSS` `MS` `US` `FF1`–`FF6` `TZH` `TZM` `TZ` `OF` `FX`, an `FM` prefix, the separators
`-./,':;` and space, and double-quoted text. `TZ` takes a numeric offset or a fixed-offset abbreviation
of PostgreSQL's `Default` set (`UTC`, `Z`, `EST`, `PDT`, `CET`, `JST`, ...). Offsets reach ±15:59. Its
values are PostgreSQL's: days since 2000-01-01, microseconds since midnight or since 2000-01-01.
Conversions follow PostgreSQL's casts; a timestamptz to a date, time or timestamp, a date or timestamp
to a timestamptz, a time to a timetz, and comparisons between a zoned and an unzoned value need the
session zone and are `feature_not_supported` unless `use_tz` is set. A precision above 6 is 6.
TernDB plugs in its own hook over its own datetime types.

An evaluation error is a `JsonPathError` whose `reason` is the name of PostgreSQL's error condition;
`sqlstate()` gives its code and `is_evaluation()` tells it from a reading error:

| `reason` | SQLSTATE | Raised for |
|---|---|---|
| `sql_json_member_not_found` | 2203A | a missing key, a member accessor on a non-object (strict) |
| `sql_json_array_not_found` | 22039 | an array accessor or `.size()` on a non-array (strict) |
| `sql_json_object_not_found` | 2203C | `.*` or `.keyvalue()` on a non-object |
| `sql_json_number_not_found` | 2203B | a unary `+` or `-` on a non-number |
| `non_numeric_sql_json_item` | 22036 | an item method given what it cannot convert |
| `singleton_sql_json_item_required` | 22038 | an arithmetic operand that is not one number; `json_path_match` without one boolean |
| `invalid_sql_json_subscript` | 22033 | a subscript out of bounds (strict), not one number, or past `int4` |
| `division_by_zero` | 22012 | `/` or `%` by zero |
| `numeric_value_out_of_range` | 22003 | arithmetic past `numeric`'s range |
| `undefined_object` | 42704 | a variable `vars` does not hold |
| `invalid_parameter_value` | 22023 | `vars` not an object; `.decimal()` precision or scale out of range |
| `feature_not_supported` | 0A000 | a datetime conversion or comparison that needs the session time zone without `use_tz` (raised even when silent) |
| `invalid_argument_for_sql_json_datetime_function` | 22031 | a datetime method on a non-string; a text no default format reads; a precision past `int4` |
| `invalid_datetime_format` | 22007 | a template that does not compile (raised even when silent), or a text it does not read |
| `datetime_field_overflow` | 22008 | a field out of range (month 13, February 30, 24:00), a date or timestamp out of range |
| `invalid_time_zone_displacement_value` | 22009 | an offset beyond ±15:59 |

A reading error's `sqlstate()` is `42601`, or `2201B` for a pattern that does not compile.

The evaluator's tests run PostgreSQL 17's `jsonb_jsonpath` regression output, vendored beside
`jsonpath.out`: all 804 single-call and multi-line cases (278 of them datetime ones, run with the
regression's session zones — `PST8PDT`, `+00`, `+10`, `UTC-10` — through `pg_datetime_in`) give
PostgreSQL's rows or its error message word for word, 9 paths PostgreSQL refuses are refused, and the
three table cases (`&&` and `||` over three values, and string comparison over 144 pairs) give every
row. Two queries are not run: a `to_char` call and a `count(*)` over `generate_series`, which test
PostgreSQL's template cache through SQL functions outside the path language. 3,000 seeded random lax
paths are checked against a small reference evaluator.

## What is deliberately not here

**No streaming reader.** The whole input has to be one value and trailing text is refused, which is
what makes this a reader for documents rather than for a stream of them.

**No map.** Lookup is a linear scan over the members in the order they were written. A document with
a thousand members in it wants a different structure, and building one from what this hands back is
five lines that this package should not choose for you.

**No schema, no derivation, no reflection.** A document becomes a `Json` and what it means is the
program's business.

## Nesting

A recursive-descent reader has the machine's stack for a depth limit, and hostile input knows it:
`[[[[[…` is one byte per level. So the limit is the reader's, it is a diagnostic like any other, and
`max_depth` is 128 — far past anything a document written by a person or a program has.

## Licence

ISC. `tests/jsonpath/jsonpath.out` and `tests/jsonpath/jsonb_jsonpath.out` are PostgreSQL's
(REL_17_STABLE), under the PostgreSQL licence in `tests/jsonpath/POSTGRESQL-COPYRIGHT`; they are test
data only and no part of the package.
