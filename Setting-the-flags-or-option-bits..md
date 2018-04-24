These flags are all 64-bit constants in PHP. The lease significant 32 bits are internally passed to the PCRE2 engine. The PCRE2 bits are displayed here as 32-bits.

The following option bits can be passed to ::compile() or ::match().

| Diskerror\Pcre2\Flags\FlagsAbstract ||
| --- | --- |
| ::ANCHORED | 0x80000000 |
| ::NO_UTF_CHECK | 0x40000000 |
| ::ENDANCHORED | 0x20000000 |

The following option bits can be passed only to ::compile(). However, some may only affect matching (as part of the compiled REGEX data), or JIT compilation, when set.

| Diskerror\Pcre2\Flags\Compile || match & JIT |
| --- | ---: | :---: |
| Compile::ALLOW_EMPTY_CLASS | 0x00000001 |  |
| Compile::ALT_BSUX | 0x00000002 |  |
| Compile::AUTO_CALLOUT | 0x00000004 |  |
| Compile::CASELESS | 0x00000008 |  |
| Compile::DOLLAR_ENDONLY | 0x00000010 | • |
| Compile::DOTALL | 0x00000020 |  |
| Compile::DUPNAMES | 0x00000040 |  |
| Compile::EXTENDED | 0x00000080 |  |
| Compile::FIRSTLINE | 0x00000100 | • |
| Compile::MATCH_UNSET_BACKREF | 0x00000200 |  |
| Compile::MULTILINE | 0x00000400 |  |
| Compile::NEVER_UCP | 0x00000800 |  |
| Compile::NEVER_UTF | 0x00001000 |  |
| Compile::NO_AUTO_CAPTURE | 0x00002000 |  |
| Compile::NO_AUTO_POSSESS | 0x00004000 |  |
| Compile::NO_DOTSTAR_ANCHOR | 0x00008000 |  |
| Compile::NO_START_OPTIMIZE | 0x00010000 | • |
| Compile::UCP | 0x00020000 |  |
| Compile::UNGREEDY | 0x00040000 |  |
| Compile::UTF | 0x00080000 |  |
| Compile::NEVER_BACKSLASH_C | 0x00100000 |  |
| Compile::ALT_CIRCUMFLEX | 0x00200000 | • |
| Compile::ALT_VERBNAMES | 0x00400000 |  |
| Compile::USE_OFFSET_LIMIT | 0x00800000 | • |
| Compile::EXTENDED_MORE | 0x01000000 |  |
| Compile::LITERAL | 0x02000000 |  |
| Compile::JIT | 0x0000000100000000 | • |

These are for Matcher class methods. Note that ::ANCHORED and ::NO_UTF_CHECK can also be passed to these functions.

| Diskerror\Pcre2\Flags\Match ||
| --- | --- |
| Match::NOTBOL | 0x00000001 |
| Match::NOTEOL | 0x00000002 |
| Match::NOTEMPTY | 0x00000004 |
| Match::NOTEMPTY_ATSTART | 0x00000008 |

These are additional options for ::replace().

| Diskerror\Pcre2\Flags\Replace ||
| --- | --- |
| Replace::GLOBAL | 0x00000100 |
| Replace::EXTENDED | 0x00000200 |
| Replace::UNSET_EMPTY | 0x00000400 |
| Replace::UNKNOWN_UNSET | 0x00000800 |
