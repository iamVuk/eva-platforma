# Eva: jednokratni i povremeni poslovi u Beogradu

> **English summary.** Eva is a web platform for one-off and casual jobs in Belgrade, connecting workers and employers directly, with no middleman. It covers the full flow: sign-up, profiles, job posts with filters, applications, acceptance with capacity protection, e-mail notifications and an admin panel. Built with Java 21 / Spring Boot, PostgreSQL and Next.js, with 452 backend tests and 11 end-to-end tests. Status: in development, pre-launch. The source code is private; I am happy to walk through it live.

![Početna stranica](screenshots/pocetna-racunar.jpg)

## Šta je Eva i koji problem rešava

Nekome sutra treba pomoć oko selidbe, istovara kamiona ili posluživanja na proslavi. Neko drugi želi da zaradi taj dan. Takvi poslovi se obično dogovaraju preko poznanika i poruka u grupama, gde se plata, mesto i termin saznaju usput, a adresa i telefon kruže javno.

Eva to sređuje: oglas unapred pokazuje vrstu posla, opštinu, termin i platu, radnik se prijavljuje jednim klikom, a poslodavac bira koga prima. Nema posrednika, a tačna adresa se otkriva tek prihvaćenom radniku.

## Glavne funkcije

- **Registracija i uloge:** radnik, poslodavac i admin; potvrda mejla i zaboravljena lozinka.
- **Profili:** radnik (opština, vrste poslova, kratak opis) i poslodavac (firma ili fizičko lice).
- **Oglasi sa filterima:** po vrsti posla, opštini i datumu, sa paginacijom.
- **Prijave i prihvatanje sa zaštitom kapaciteta:** broj prihvaćenih ne može da pređe traženi broj radnika, ni kad zahtevi stignu istovremeno (zaključavanje reda u bazi).
- **Privatnost:** tačna adresa i kontakt vide se tek posle prihvatanja.
- **Mejl obaveštenja:** nova prijava, prihvaćen ili odbijen radnik; slanje ide kroz red („outbox”), pa kvar mejl servera ne obara radnju korisnika.
- **Admin panel:** pregled brojki, korisnika i oglasa, blokiranje i skidanje oglasa, dnevnik admin radnji.
- **Brisanje naloga:** uz anonimizaciju ličnih podataka.

## Kako izgleda

Na snimcima su izmišljeni demo podaci.

**Na telefonu**

| Početna | Oglas | Moje prijave | Prijava na nalog |
|---|---|---|---|
| <img src="screenshots/pocetna-telefon.jpg" width="200" alt="Početna stranica na telefonu"> | <img src="screenshots/oglas-telefon.jpg" width="200" alt="Stranica oglasa na telefonu"> | <img src="screenshots/prijave-telefon.jpg" width="200" alt="Prihvaćena prijava sa adresom i kontaktom"> | <img src="screenshots/prijava-telefon.jpg" width="200" alt="Prijava na nalog na telefonu"> |

**Na računaru**

Lista poslova sa filterima:

![Lista poslova](screenshots/poslovi-racunar.jpg)

Profil radnika:

![Profil radnika](screenshots/profil-racunar.jpg)

Admin panel:

![Admin panel](screenshots/admin-racunar.jpg)

## Tehnologije

| Deo | Izbor |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, Spring Session |
| Baza | PostgreSQL, Flyway migracije |
| Frontend | Next.js (App Router), TypeScript, Tailwind CSS |
| Testovi | JUnit 5, MockMvc, Testcontainers, Playwright, axe, k6 |
| Infrastruktura i CI | Docker Compose, Caddy, GitHub Actions, Dependabot |

## Arhitektura

Modularni monolit: jedna Spring aplikacija sa paketima podeljenim po domenu. Sesije i brojači ograničenja su u bazi, pa backend ne čuva stanje u memoriji.

```mermaid
flowchart LR
    B[Browser<br/>telefon i računar] -->|HTTPS| C[Caddy<br/>reverse proxy]
    C --> N[Next.js<br/>frontend]
    N -->|/api/*| S

    subgraph S[Spring Boot backend]
        SEC[Spring Security<br/>sesija, CSRF, uloge, rate limit]
        D[Domeni: auth, profili, oglasi,<br/>prijave, obaveštenja, admin]
        SEC --> D
    end

    D --> DB[(PostgreSQL)]
    D -->|outbox| M[SMTP servis]
```

Frontend i API su za korisnika na istom domenu, pa nema CORS-a.

## Kvalitet i bezbednost

**Testovi**

- **452 backend testa**, bez ijednog pada (CI na `main` grani, 13. 12. 2026). Rade nad pravim PostgreSQL-om preko Testcontainers-a, a pokreću se na svakom PR-u.
- **11 end-to-end testova** (Playwright) kroz pravi browser: od registracije do otkrivanja adrese, povlačenje prijave, popunjen kapacitet, admin, brisanje naloga. Pokreću se lokalno.
- **Pristupačnost:** jedan od tih testova pušta axe (WCAG 2.1 A i AA) kroz stranice za sve četiri vrste posetilaca (neprijavljen, radnik, poslodavac, admin), na 375 i 1440 px, i pada na svaki ozbiljan ili kritičan nalaz.

**Bezbednost**

- CSRF zaštita, Argon2id heš lozinki, rate limit i privremeno zaključavanje naloga, Cloudflare Turnstile, stroga sigurnosna zaglavlja.
- Provera uloge i vlasništva nad resursom, uz testove tipa „korisnik B ne sme da vidi ni menja podatke korisnika A”.
- **OWASP ZAP** na lokalnom produkcijskom stack-u: pasivni sken frontenda 0 FAIL, 60 PASS, 8 upozorenja; aktivni sken za sve četiri uloge bez nalaza visokog nivoa. Preostali nalazi su pregledani i dokumentovani, a greška 500 otkrivena tokom skena je ispravljena.
- **gitleaks** nad istorijom gita: nema pravih tajni.
- **Zavisnosti:** `npm audit` i OSV provera (112 Java zavisnosti, bez poznatih ranjivosti u trenutku pregleda), ponavljaju se u CI-ju.

**Test opterećenja** (k6)

- Baza sa **5.500 korisnika, 10.000 oglasa i 50.000 prijava**, na malom serveru (GitHub Actions runner, 2 vCPU i 8 GB, na kome radi i sam alat za merenje).
- **200 istovremenih posetilaca** (klik na oko 5 sekundi): 100% uspešnih zahteva; p95 za stranice 1,5 s u prvom i 3,7–3,9 s u drugom merenju.
- Od 500 posetilaca naviše ta mašina je preopterećena. Usko grlo je iscrtavanje stranica, a ne baza.

## Moja uloga

Osnivač sam projekta. Projektujem i razvijam ga uz AI alate (Claude Code): pregledam svaki PR, ručno testiram i oslanjam se na automatske testove.

## Status

U razvoju, pred lansiranje. Izvorni kod je privatan; rado ga pokazujem uživo.

## Moji javni projekti

- [eva-data-quality](https://github.com/iamVuk/eva-data-quality)
- [kp-sifarnik-matcher](https://github.com/iamVuk/kp-sifarnik-matcher)
