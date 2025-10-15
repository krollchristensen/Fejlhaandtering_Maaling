# Uddrag: Måling (fejlhåndtering)

**Tema:** Result/Option og robust fejlhåndtering

**Indikator:** antal `panic`/runtime-fejl og antal eksplicitte `Result/?`-stier

**Før:** kør tests på baseline; noter `panic`/fejl

**Ændring:** refaktorér `unwrap/expect` → `Result/?`; design fejltyper

**Efter:** gentag på samme tests; noter indikator igen

**Aflever:** Målenote + Ændringslog + README-fejlstrategi

*(Uddrag fra: [Undervisningsgang 4 …]/Feedback Byg en musikstreaming-app med fejlhåndtering.docx)* # Uddrag: Måling (concurrency)

**Tema:** parallelisering og trådsikkerhed

**Indikator:** latency/lock-tid **eller** antal “blocked ops” (samme før/efter)

**Før:** mål baseline (single-thread/låsestrategi)

**Ændring:** reducer lock-scope, brug kanaler/`Arc<Mutex<_>>`

**Efter:** gentag målingen på samme indikator

**Aflever:** Målenote + Ændringslog + README-notits om valgt model

*(Uddrag fra: [UG 5&6 …]/Feedback Flaskeautomaten i Rust.docx)* 

 