```
rmig v0.1.0 (D:\rust\rmig)
├── anyhow v1.0.40
├── async-trait v0.1.48 (proc-macro)
│   ├── proc-macro2 v1.0.24
│   │   └── unicode-xid v0.2.1
│   ├── quote v1.0.9
│   │   └── proc-macro2 v1.0.24 (*)
│   └── syn v1.0.64
│       ├── proc-macro2 v1.0.24 (*)
│       ├── quote v1.0.9 (*)
│       └── unicode-xid v0.2.1
├── clap v3.0.0-beta.2
│   ├── atty v0.2.14
│   │   └── winapi v0.3.9
│   ├── bitflags v1.2.1
│   ├── clap_derive v3.0.0-beta.2 (proc-macro)
│   │   ├── heck v0.3.2
│   │   │   └── unicode-segmentation v1.7.1
│   │   ├── proc-macro-error v1.0.4
│   │   │   ├── proc-macro-error-attr v1.0.4 (proc-macro)
│   │   │   │   ├── proc-macro2 v1.0.24 (*)
│   │   │   │   └── quote v1.0.9 (*)
│   │   │   │   [build-dependencies]
│   │   │   │   └── version_check v0.9.3
│   │   │   ├── proc-macro2 v1.0.24 (*)
│   │   │   ├── quote v1.0.9 (*)
│   │   │   └── syn v1.0.64 (*)
│   │   │   [build-dependencies]
│   │   │   └── version_check v0.9.3
│   │   ├── proc-macro2 v1.0.24 (*)
│   │   ├── quote v1.0.9 (*)
│   │   └── syn v1.0.64 (*)
│   ├── indexmap v1.6.2
│   │   └── hashbrown v0.9.1
│   │       └── ahash v0.4.7
│   │   [build-dependencies]
│   │   └── autocfg v1.0.1
│   ├── lazy_static v1.4.0
│   ├── os_str_bytes v2.4.0
│   ├── strsim v0.10.0
│   ├── termcolor v1.1.2
│   │   └── winapi-util v0.1.5
│   │       └── winapi v0.3.9
│   ├── textwrap v0.12.1
│   │   └── unicode-width v0.1.8
│   ├── unicode-width v0.1.8
│   ├── vec_map v0.8.2
│   └── yaml-rust v0.4.5
│       └── linked-hash-map v0.5.4
├── crc32fast v1.2.1
│   └── cfg-if v1.0.0
├── futures v0.3.13
│   ├── futures-channel v0.3.13
│   │   ├── futures-core v0.3.13
│   │   └── futures-sink v0.3.13
│   ├── futures-core v0.3.13
│   ├── futures-executor v0.3.13
│   │   ├── futures-core v0.3.13
│   │   ├── futures-task v0.3.13
│   │   └── futures-util v0.3.13
│   │       ├── futures-channel v0.3.13 (*)
│   │       ├── futures-core v0.3.13
│   │       ├── futures-io v0.3.13
│   │       ├── futures-macro v0.3.13 (proc-macro)
│   │       │   ├── proc-macro-hack v0.5.19 (proc-macro)
│   │       │   ├── proc-macro2 v1.0.24 (*)
│   │       │   ├── quote v1.0.9 (*)
│   │       │   └── syn v1.0.64 (*)
│   │       ├── futures-sink v0.3.13
│   │       ├── futures-task v0.3.13
│   │       ├── memchr v2.3.4
│   │       ├── pin-project-lite v0.2.6
│   │       ├── pin-utils v0.1.0
│   │       ├── proc-macro-hack v0.5.19 (proc-macro)
│   │       ├── proc-macro-nested v0.1.7
│   │       └── slab v0.4.2
│   ├── futures-io v0.3.13
│   ├── futures-sink v0.3.13
│   ├── futures-task v0.3.13
│   └── futures-util v0.3.13 (*)
├── gethostname v0.2.1
│   └── winapi v0.3.9
├── glob v0.3.0
├── lazy_static v1.4.0
├── log v0.4.14
│   ├── cfg-if v1.0.0
│   ├── serde v1.0.125
│   │   └── serde_derive v1.0.125 (proc-macro)
│   │       ├── proc-macro2 v1.0.24 (*)
│   │       ├── quote v1.0.9 (*)
│   │       └── syn v1.0.64 (*)
│   └── value-bag v1.0.0-alpha.6
│       └── ctor v0.1.20 (proc-macro)
│           ├── quote v1.0.9 (*)
│           └── syn v1.0.64 (*)
├── log4rs v1.0.0
│   ├── anyhow v1.0.40
│   ├── arc-swap v0.4.8
│   ├── chrono v0.4.19
│   │   ├── libc v0.2.91
│   │   ├── num-integer v0.1.44
│   │   │   └── num-traits v0.2.14
│   │   │       [build-dependencies]
│   │   │       └── autocfg v1.0.1
│   │   │   [build-dependencies]
│   │   │   └── autocfg v1.0.1
│   │   ├── num-traits v0.2.14 (*)
│   │   ├── time v0.1.43
│   │   │   ├── libc v0.2.91
│   │   │   └── winapi v0.3.9
│   │   └── winapi v0.3.9
│   ├── derivative v2.2.0 (proc-macro)
│   │   ├── proc-macro2 v1.0.24 (*)
│   │   ├── quote v1.0.9 (*)
│   │   └── syn v1.0.64 (*)
│   ├── fnv v1.0.7
│   ├── humantime v2.1.0
│   ├── log v0.4.14 (*)
│   ├── log-mdc v0.1.0
│   ├── parking_lot v0.11.1
│   │   ├── instant v0.1.9
│   │   │   └── cfg-if v1.0.0
│   │   ├── lock_api v0.4.2
│   │   │   └── scopeguard v1.1.0
│   │   └── parking_lot_core v0.8.3
│   │       ├── cfg-if v1.0.0
│   │       ├── instant v0.1.9 (*)
│   │       ├── smallvec v1.6.1
│   │       └── winapi v0.3.9
│   ├── regex v1.4.5
│   │   ├── aho-corasick v0.7.15
│   │   │   └── memchr v2.3.4
│   │   ├── memchr v2.3.4
│   │   └── regex-syntax v0.6.23
│   ├── serde v1.0.125 (*)
│   ├── serde-value v0.7.0
│   │   ├── ordered-float v2.1.1
│   │   │   └── num-traits v0.2.14 (*)
│   │   └── serde v1.0.125 (*)
│   ├── serde_json v1.0.64
│   │   ├── itoa v0.4.7
│   │   ├── ryu v1.0.5
│   │   └── serde v1.0.125 (*)
│   ├── serde_yaml v0.8.17
│   │   ├── dtoa v0.4.7
│   │   ├── linked-hash-map v0.5.4
│   │   ├── serde v1.0.125 (*)
│   │   └── yaml-rust v0.4.5 (*)
│   ├── thiserror v1.0.24
│   │   └── thiserror-impl v1.0.24 (proc-macro)
│   │       ├── proc-macro2 v1.0.24 (*)
│   │       ├── quote v1.0.9 (*)
│   │       └── syn v1.0.64 (*)
│   ├── thread-id v3.3.0
│   │   └── winapi v0.3.9
│   ├── typemap v0.3.3
│   │   └── unsafe-any v0.4.2
│   │       └── traitobject v0.1.0
│   └── winapi v0.3.9
├── md5 v0.7.0
├── serde v1.0.125 (*)
├── serde_json v1.0.64 (*)
├── serde_yaml v0.8.17 (*)
├── sqlx v0.5.1
│   ├── sqlx-core v0.5.1
│   │   ├── ahash v0.6.3
│   │   │   ├── getrandom v0.2.2
│   │   │   │   └── cfg-if v1.0.0
│   │   │   └── once_cell v1.7.2
│   │   │   [build-dependencies]
│   │   │   └── version_check v0.9.3
│   │   ├── atoi v0.4.0
│   │   │   └── num-traits v0.2.14 (*)
│   │   ├── base64 v0.13.0
│   │   ├── bitflags v1.2.1
│   │   ├── byteorder v1.4.3
│   │   ├── bytes v1.0.1
│   │   ├── chrono v0.4.19 (*)
│   │   ├── crc v1.8.1
│   │   │   [build-dependencies]
│   │   │   └── build_const v0.2.1
│   │   ├── crossbeam-channel v0.5.0
│   │   │   ├── cfg-if v1.0.0
│   │   │   └── crossbeam-utils v0.8.3
│   │   │       ├── cfg-if v1.0.0
│   │   │       └── lazy_static v1.4.0
│   │   │       [build-dependencies]
│   │   │       └── autocfg v1.0.1
│   │   ├── crossbeam-queue v0.3.1
│   │   │   ├── cfg-if v1.0.0
│   │   │   └── crossbeam-utils v0.8.3 (*)
│   │   ├── crossbeam-utils v0.8.3 (*)
│   │   ├── either v1.6.1
│   │   ├── futures-channel v0.3.13 (*)
│   │   ├── futures-core v0.3.13
│   │   ├── futures-util v0.3.13 (*)
│   │   ├── hashlink v0.6.0
│   │   │   └── hashbrown v0.9.1 (*)
│   │   ├── hex v0.4.3
│   │   ├── hmac v0.10.1
│   │   │   ├── crypto-mac v0.10.0
│   │   │   │   ├── generic-array v0.14.4
│   │   │   │   │   └── typenum v1.13.0
│   │   │   │   │   [build-dependencies]
│   │   │   │   │   └── version_check v0.9.3
│   │   │   │   └── subtle v2.4.0
│   │   │   └── digest v0.9.0
│   │   │       └── generic-array v0.14.4 (*)
│   │   ├── itoa v0.4.7
│   │   ├── libc v0.2.91
│   │   ├── log v0.4.14 (*)
│   │   ├── md-5 v0.9.1
│   │   │   ├── block-buffer v0.9.0
│   │   │   │   └── generic-array v0.14.4 (*)
│   │   │   ├── digest v0.9.0 (*)
│   │   │   └── opaque-debug v0.3.0
│   │   ├── memchr v2.3.4
│   │   ├── once_cell v1.7.2
│   │   ├── parking_lot v0.11.1 (*)
│   │   ├── percent-encoding v2.1.0
│   │   ├── rand v0.7.3
│   │   │   ├── getrandom v0.1.16
│   │   │   │   └── cfg-if v1.0.0
│   │   │   ├── rand_chacha v0.2.2
│   │   │   │   ├── ppv-lite86 v0.2.10
│   │   │   │   └── rand_core v0.5.1
│   │   │   │       └── getrandom v0.1.16 (*)
│   │   │   └── rand_core v0.5.1 (*)
│   │   ├── serde v1.0.125 (*)
│   │   ├── serde_json v1.0.64 (*)
│   │   ├── sha-1 v0.9.4
│   │   │   ├── block-buffer v0.9.0 (*)
│   │   │   ├── cfg-if v1.0.0
│   │   │   ├── cpuid-bool v0.1.2
│   │   │   ├── digest v0.9.0 (*)
│   │   │   └── opaque-debug v0.3.0
│   │   ├── sha2 v0.9.3
│   │   │   ├── block-buffer v0.9.0 (*)
│   │   │   ├── cfg-if v1.0.0
│   │   │   ├── cpuid-bool v0.1.2
│   │   │   ├── digest v0.9.0 (*)
│   │   │   └── opaque-debug v0.3.0
│   │   ├── smallvec v1.6.1
│   │   ├── sqlformat v0.1.6
│   │   │   ├── lazy_static v1.4.0
│   │   │   ├── maplit v1.0.2
│   │   │   ├── nom v6.1.2
│   │   │   │   ├── bitvec v0.19.5
│   │   │   │   │   ├── funty v1.1.0
│   │   │   │   │   ├── radium v0.5.3
│   │   │   │   │   ├── tap v1.0.1
│   │   │   │   │   └── wyz v0.2.0
│   │   │   │   ├── funty v1.1.0
│   │   │   │   ├── lexical-core v0.7.5
│   │   │   │   │   ├── arrayvec v0.5.2
│   │   │   │   │   ├── bitflags v1.2.1
│   │   │   │   │   ├── cfg-if v1.0.0
│   │   │   │   │   ├── ryu v1.0.5
│   │   │   │   │   └── static_assertions v1.1.0
│   │   │   │   └── memchr v2.3.4
│   │   │   │   [build-dependencies]
│   │   │   │   └── version_check v0.9.3
│   │   │   ├── regex v1.4.5 (*)
│   │   │   └── unicode_categories v0.1.1
│   │   ├── sqlx-rt v0.3.0
│   │   │   ├── async-native-tls v0.3.3
│   │   │   │   ├── async-std v1.9.0
│   │   │   │   │   ├── async-channel v1.6.1
│   │   │   │   │   │   ├── concurrent-queue v1.2.2
│   │   │   │   │   │   │   └── cache-padded v1.1.1
│   │   │   │   │   │   ├── event-listener v2.5.1
│   │   │   │   │   │   └── futures-core v0.3.13
│   │   │   │   │   ├── async-global-executor v2.0.2
│   │   │   │   │   │   ├── async-channel v1.6.1 (*)
│   │   │   │   │   │   ├── async-executor v1.4.0
│   │   │   │   │   │   │   ├── async-task v4.0.3
│   │   │   │   │   │   │   ├── concurrent-queue v1.2.2 (*)
│   │   │   │   │   │   │   ├── fastrand v1.4.0
│   │   │   │   │   │   │   ├── futures-lite v1.11.3
│   │   │   │   │   │   │   │   ├── fastrand v1.4.0
│   │   │   │   │   │   │   │   ├── futures-core v0.3.13
│   │   │   │   │   │   │   │   ├── futures-io v0.3.13
│   │   │   │   │   │   │   │   ├── memchr v2.3.4
│   │   │   │   │   │   │   │   ├── parking v2.0.0
│   │   │   │   │   │   │   │   ├── pin-project-lite v0.2.6
│   │   │   │   │   │   │   │   └── waker-fn v1.1.0
│   │   │   │   │   │   │   ├── once_cell v1.7.2
│   │   │   │   │   │   │   └── vec-arena v1.1.0
│   │   │   │   │   │   ├── async-io v1.3.1
│   │   │   │   │   │   │   ├── concurrent-queue v1.2.2 (*)
│   │   │   │   │   │   │   ├── fastrand v1.4.0
│   │   │   │   │   │   │   ├── futures-lite v1.11.3 (*)
│   │   │   │   │   │   │   ├── log v0.4.14 (*)
│   │   │   │   │   │   │   ├── nb-connect v1.1.0
│   │   │   │   │   │   │   │   └── socket2 v0.4.0
│   │   │   │   │   │   │   │       └── winapi v0.3.9
│   │   │   │   │   │   │   ├── once_cell v1.7.2
│   │   │   │   │   │   │   ├── parking v2.0.0
│   │   │   │   │   │   │   ├── polling v2.0.3
│   │   │   │   │   │   │   │   ├── cfg-if v1.0.0
│   │   │   │   │   │   │   │   ├── log v0.4.14 (*)
│   │   │   │   │   │   │   │   ├── wepoll-sys v3.0.1
│   │   │   │   │   │   │   │   │   [build-dependencies]
│   │   │   │   │   │   │   │   │   └── cc v1.0.67
│   │   │   │   │   │   │   │   └── winapi v0.3.9
│   │   │   │   │   │   │   ├── vec-arena v1.1.0
│   │   │   │   │   │   │   ├── waker-fn v1.1.0
│   │   │   │   │   │   │   └── winapi v0.3.9
│   │   │   │   │   │   ├── async-mutex v1.4.0
│   │   │   │   │   │   │   └── event-listener v2.5.1
│   │   │   │   │   │   ├── blocking v1.0.2
│   │   │   │   │   │   │   ├── async-channel v1.6.1 (*)
│   │   │   │   │   │   │   ├── async-task v4.0.3
│   │   │   │   │   │   │   ├── atomic-waker v1.0.0
│   │   │   │   │   │   │   ├── fastrand v1.4.0
│   │   │   │   │   │   │   ├── futures-lite v1.11.3 (*)
│   │   │   │   │   │   │   └── once_cell v1.7.2
│   │   │   │   │   │   ├── futures-lite v1.11.3 (*)
│   │   │   │   │   │   ├── num_cpus v1.13.0
│   │   │   │   │   │   │   └── libc v0.2.91
│   │   │   │   │   │   └── once_cell v1.7.2
│   │   │   │   │   ├── async-io v1.3.1 (*)
│   │   │   │   │   ├── async-lock v2.3.0
│   │   │   │   │   │   └── event-listener v2.5.1
│   │   │   │   │   ├── async-process v1.0.2
│   │   │   │   │   │   ├── blocking v1.0.2 (*)
│   │   │   │   │   │   ├── cfg-if v1.0.0
│   │   │   │   │   │   ├── event-listener v2.5.1
│   │   │   │   │   │   ├── futures-lite v1.11.3 (*)
│   │   │   │   │   │   ├── once_cell v1.7.2
│   │   │   │   │   │   └── winapi v0.3.9
│   │   │   │   │   ├── crossbeam-utils v0.8.3 (*)
│   │   │   │   │   ├── futures-core v0.3.13
│   │   │   │   │   ├── futures-io v0.3.13
│   │   │   │   │   ├── futures-lite v1.11.3 (*)
│   │   │   │   │   ├── kv-log-macro v1.0.7
│   │   │   │   │   │   └── log v0.4.14 (*)
│   │   │   │   │   ├── log v0.4.14 (*)
│   │   │   │   │   ├── memchr v2.3.4
│   │   │   │   │   ├── num_cpus v1.13.0 (*)
│   │   │   │   │   ├── once_cell v1.7.2
│   │   │   │   │   ├── pin-project-lite v0.2.6
│   │   │   │   │   ├── pin-utils v0.1.0
│   │   │   │   │   └── slab v0.4.2
│   │   │   │   ├── native-tls v0.2.7
│   │   │   │   │   └── schannel v0.1.19
│   │   │   │   │       ├── lazy_static v1.4.0
│   │   │   │   │       └── winapi v0.3.9
│   │   │   │   ├── thiserror v1.0.24 (*)
│   │   │   │   └── url v2.2.1
│   │   │   │       ├── form_urlencoded v1.0.1
│   │   │   │       │   ├── matches v0.1.8
│   │   │   │       │   └── percent-encoding v2.1.0
│   │   │   │       ├── idna v0.2.2
│   │   │   │       │   ├── matches v0.1.8
│   │   │   │       │   ├── unicode-bidi v0.3.4
│   │   │   │       │   │   └── matches v0.1.8
│   │   │   │       │   └── unicode-normalization v0.1.17
│   │   │   │       │       └── tinyvec v1.1.1
│   │   │   │       │           └── tinyvec_macros v0.1.0
│   │   │   │       ├── matches v0.1.8
│   │   │   │       └── percent-encoding v2.1.0
│   │   │   ├── async-std v1.9.0 (*)
│   │   │   └── native-tls v0.2.7 (*)
│   │   ├── stringprep v0.1.2
│   │   │   ├── unicode-bidi v0.3.4 (*)
│   │   │   └── unicode-normalization v0.1.17 (*)
│   │   ├── thiserror v1.0.24 (*)
│   │   ├── url v2.2.1 (*)
│   │   ├── uuid v0.8.2
│   │   └── whoami v1.1.1
│   └── sqlx-macros v0.5.1 (proc-macro)
│       ├── dotenv v0.15.0
│       ├── either v1.6.1
│       ├── futures v0.3.13 (*)
│       ├── heck v0.3.2 (*)
│       ├── proc-macro2 v1.0.24 (*)
│       ├── quote v1.0.9 (*)
│       ├── sha2 v0.9.3 (*)
│       ├── sqlx-core v0.5.1 (*)
│       ├── sqlx-rt v0.3.0 (*)
│       ├── syn v1.0.64 (*)
│       └── url v2.2.1 (*)
├── tera v1.7.0
│   ├── chrono v0.4.19 (*)
│   ├── chrono-tz v0.5.3
│   │   └── chrono v0.4.19 (*)
│   │   [build-dependencies]
│   │   └── parse-zoneinfo v0.3.0
│   │       └── regex v1.4.5 (*)
│   ├── globwalk v0.8.1
│   │   ├── bitflags v1.2.1
│   │   ├── ignore v0.4.17
│   │   │   ├── crossbeam-utils v0.8.3 (*)
│   │   │   ├── globset v0.4.6
│   │   │   │   ├── aho-corasick v0.7.15 (*)
│   │   │   │   ├── bstr v0.2.15
│   │   │   │   │   └── memchr v2.3.4
│   │   │   │   ├── fnv v1.0.7
│   │   │   │   ├── log v0.4.14 (*)
│   │   │   │   └── regex v1.4.5 (*)
│   │   │   ├── lazy_static v1.4.0
│   │   │   ├── log v0.4.14 (*)
│   │   │   ├── memchr v2.3.4
│   │   │   ├── regex v1.4.5 (*)
│   │   │   ├── same-file v1.0.6
│   │   │   │   └── winapi-util v0.1.5 (*)
│   │   │   ├── thread_local v1.1.3
│   │   │   │   └── once_cell v1.7.2
│   │   │   ├── walkdir v2.3.2
│   │   │   │   ├── same-file v1.0.6 (*)
│   │   │   │   ├── winapi v0.3.9
│   │   │   │   └── winapi-util v0.1.5 (*)
│   │   │   └── winapi-util v0.1.5 (*)
│   │   └── walkdir v2.3.2 (*)
│   ├── humansize v1.1.0
│   ├── lazy_static v1.4.0
│   ├── percent-encoding v2.1.0
│   ├── pest v2.1.3
│   │   └── ucd-trie v0.1.3
│   ├── pest_derive v2.1.0 (proc-macro)
│   │   ├── pest v2.1.3 (*)
│   │   └── pest_generator v2.1.3
│   │       ├── pest v2.1.3 (*)
│   │       ├── pest_meta v2.1.3
│   │       │   ├── maplit v1.0.2
│   │       │   └── pest v2.1.3 (*)
│   │       │   [build-dependencies]
│   │       │   └── sha-1 v0.8.2
│   │       │       ├── block-buffer v0.7.3
│   │       │       │   ├── block-padding v0.1.5
│   │       │       │   │   └── byte-tools v0.3.1
│   │       │       │   ├── byte-tools v0.3.1
│   │       │       │   ├── byteorder v1.4.3
│   │       │       │   └── generic-array v0.12.4
│   │       │       │       └── typenum v1.13.0
│   │       │       ├── digest v0.8.1
│   │       │       │   └── generic-array v0.12.4 (*)
│   │       │       ├── fake-simd v0.1.2
│   │       │       └── opaque-debug v0.2.3
│   │       ├── proc-macro2 v1.0.24 (*)
│   │       ├── quote v1.0.9 (*)
│   │       └── syn v1.0.64 (*)
│   ├── rand v0.8.3
│   │   ├── rand_chacha v0.3.0
│   │   │   ├── ppv-lite86 v0.2.10
│   │   │   └── rand_core v0.6.2
│   │   │       └── getrandom v0.2.2 (*)
│   │   └── rand_core v0.6.2 (*)
│   ├── regex v1.4.5 (*)
│   ├── serde v1.0.125 (*)
│   ├── serde_json v1.0.64 (*)
│   ├── slug v0.1.4
│   │   └── deunicode v0.4.3
│   └── unic-segment v0.9.0
│       └── unic-ucd-segment v0.9.0
│           ├── unic-char-property v0.9.0
│           │   └── unic-char-range v0.9.0
│           ├── unic-char-range v0.9.0
│           └── unic-ucd-version v0.9.0
│               └── unic-common v0.9.0
├── thiserror v1.0.24 (*)
├── tokio v0.2.25
│   ├── bytes v0.5.6
│   ├── pin-project-lite v0.1.12
│   └── tokio-macros v0.2.6 (proc-macro)
│       ├── proc-macro2 v1.0.24 (*)
│       ├── quote v1.0.9 (*)
│       └── syn v1.0.64 (*)
└── url v2.2.1 (*)
```