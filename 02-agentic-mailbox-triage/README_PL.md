# 02 — Agentowe sortowanie skrzynki AP

🇬🇧 [English version](README.md)

Sortuje wspólną skrzynkę działu zobowiązań (AP). Agent AI czyta każdy przychodzący e-mail i określa, czym on jest; UiPath Maestro kieruje go dalej według stałych reguł. Faktury są zapisywane do dalszej obsługi, każda zmiana rachunku bankowego trafia do człowieka, a zatwierdzona zmiana — do weryfikacji kontrahenta (scenariusz [01](../01-vendor-verification/)). Każdy e-mail dostaje etykiety w Gmailu i wpis w arkuszu.

## Problem biznesowy

Do skrzynki AP trafiają faktury, przypomnienia o płatności, pytania kontrahentów, newslettery i spam — po polsku i po angielsku. Ktoś musi przeczytać każdą wiadomość, ustalić, czym jest, i przekazać ją dalej. Większość to rutyna, ale jeden rodzaj jest groźny: **e-mail, który zmienia rachunek bankowy dostawcy**.

Oszustwo „na zmianę rachunku” (business e-mail compromise, BEC) to jeden z najczęstszych ataków na działy finansowe: podobny adres nadawcy, ponaglenie, „prosimy nie dzwonić” i nowy numer konta. Może się też ukryć w zwykłej fakturze, która po prostu ma inny rachunek. Jeden przeoczony e-mail to pieniądze wysłane oszustowi; w Polsce zapłata faktury na kwotę 15 000 zł lub więcej na rachunek spoza białej listy VAT dodatkowo czyni nabywcę solidarnie odpowiedzialnym za VAT dostawcy (zob. [01](../01-vendor-verification/README_PL.md)).

Automatyzacja:

- klasyfikuje każdy e-mail i wyciąga kluczowe dane (dostawca, NIP, IBAN, numer faktury, kwota);
- **nigdy nie przepuszcza zmiany rachunku bez człowieka** — tej reguły pilnuje proces, a nie AI;
- sprawdza nowy rachunek, zanim osoba weryfikująca podejmie decyzję: czy nadawca jest znanym kontaktem, czy IBAN jest poprawny, czy jest na białej liście VAT dostawcy;
- przekazuje zatwierdzoną zmianę robotowi weryfikacji kontrahentów, który wysyła raport osobie weryfikującej — a nie nadawcy;
- zapisuje załączniki faktur do obsługi faktur (scenariusz 03) i prowadzi rejestr każdego e-maila.

## Jak to działa

```mermaid
flowchart LR
    V[E-mail od dostawcy] --> G[Gmail<br/>etykieta AP/New]
    G -- "Email Received<br/>(odpytywanie co 5 min)" --> M[Maestro<br/>MailboxTriageProcess]
    M <--> R[Robot unattended<br/>5 workflow RPA]
    M <--> A[Agent AI<br/>MailboxTriageAgent]
    M <--> H[Action Center<br/>BankDetailsReview]
    R --> L[(Arkusz TriageLog)]
    R --> D[Drive AP/Inbox<br/>faktury dla 03]
    R --> Q[[Kolejka VV_VerificationQueue]]
    Q --> P[Scenariusz 01<br/>weryfikacja kontrahenta]
    P --> E[Raport PDF<br/>do weryfikującego]
    R --> GL[Etykiety Gmail<br/>AP/Class, AP/Processed]
```

1. Filtr Gmaila nadaje każdemu e-mailowi wysłanemu na adres AP etykietę `AP/New`. Zdarzenie Integration Service **Email Received** uruchamia jedną instancję Maestro na e-mail.
2. **Get Mail** (robot) odczytuje e-mail: czysty tekst bez cytowanej historii, nazwy załączników, IBAN-y i NIP-y znalezione w tekście. E-mail, który jest już w rejestrze, jest pomijany.
3. **Classify email** (agent) zwraca klasę — `Invoice`, `BankDetailsChange`, `PaymentReminder`, `VendorQuestion` lub `Other` — z pewnością, krótkim podsumowaniem, encjami i sygnałami ryzyka (pośpiech, tajemnica, prośba o zmianę rachunku, instrukcje dla systemu, …). Agent nie ma narzędzi i niczego nie zapisuje.
4. Jeśli e-mail jest zmianą rachunku **albo** zawiera jakikolwiek IBAN, **Check bank details** (robot) znajduje dostawcę w `VendorMaster` (po adresie nadawcy, NIP-ie lub nazwie), porównuje IBAN z zapisanym, sprawdza nowy IBAN na białej liście VAT i ustala poziom ryzyka **Low / Medium / High** z powodami.
5. Zmiana rachunku albo IBAN inny niż w `VendorMaster` tworzy zadanie w **Action Center**. Osoba weryfikująca widzi e-mail, stary i nowy rachunek, wyniki kontroli i ryzyko, po czym zatwierdza lub odrzuca (odrzucenie wymaga komentarza).
6. **Zatwierdzenie** → robot dodaje element `MB-…` do kolejki weryfikacji kontrahentów ze scenariusza 01; tamtejszy robot ponownie weryfikuje dostawcę z nowym IBAN-em i wysyła raport PDF do osoby weryfikującej.
7. Faktura z pewnością ≥ 0.7 → **Save invoice attachments** zapisuje PDF / XML na Drive w `AP/Inbox` dla scenariusza 03.
8. **Finalize Email** zapisuje wiersz w `TriageLog`, ustawia etykiety `AP/<Class>` (+ `AP/Needs-human`, `AP/Rejected`) i `AP/Processed` oraz zdejmuje `AP/New`.

## Proces

![MailboxTriageProcess: diagram BPMN procesu agentowego w UiPath Maestro](docs/mailbox-triage-bpmn.png)

*Proces agentowy `MailboxTriageProcess` (UiPath Maestro). Zadania z ikoną robota uruchamiają workflow RPA na robocie unattended, `Classify email` uruchamia agenta `MailboxTriageAgent` (chmura, serverless), `Review bank details` to zadanie dla człowieka w Action Center.*

| Element | Typ | Co robi |
|---|---|---|
| Email received | Zdarzenie startowe Message (Gmail „Email Received”, etykieta `AP/New`) | Uruchamia instancję dla każdego nowego e-maila w `AP/New` (odpytywanie co 5 min) |
| Get Mail | RPA `GetEmail` | Odczytuje e-mail: tekst bez cytatów, nazwy załączników, IBAN-y / NIP-y znalezione w tekście |
| Already processed? | Bramka wykluczająca | `MessageId` już zamknięty w `TriageLog` → **Skipped** |
| Classify email | Agent `MailboxTriageAgent` | Klasa, pewność, podsumowanie, encje, sygnały ryzyka; przy błędzie (⚡ boundary) → Finalize Email |
| Bank details involved? | Bramka wykluczająca | Klasa `BankDetailsChange` lub IBAN w tekście → weryfikacja rachunku |
| Check bank details | RPA `CheckBankDetails` | Wyszukanie dostawcy, IBAN vs `VendorMaster`, biała lista VAT, weryfikacja nadawcy → poziom ryzyka i powody |
| Need review? | Bramka wykluczająca | `BankDetailsChange` lub IBAN inny niż w `VendorMaster` → weryfikacja przez człowieka |
| Review bank details | Zadanie użytkownika (aplikacja Action `BankDetailsReview`) | Pracownik AP zatwierdza lub odrzuca |
| Decision | Bramka wykluczająca | Zatwierdzenie (znany dostawca i nowy IBAN) → ponowna weryfikacja; w przeciwnym razie → Finalize Email |
| Create vendor recheck | RPA `CreateVendorRecheck` | Element kolejki `MB-…` w `VV_VerificationQueue` → weryfikacja kontrahenta (scenariusz 01) |
| Route by Class | Bramka wykluczająca | `Invoice` z pewnością ≥ 0.7 → zapis załączników; w przeciwnym razie → Finalize Email |
| Save invoice attachments | RPA `SaveInvoiceAttachments` | Załączniki PDF / XML → Google Drive `AP/Inbox` |
| Finalize Email | RPA `FinalizeEmail` | Trasa, wiersz w `TriageLog`, etykiety Gmail `AP/<Class>` + `AP/Processed` |

## Decyzje projektowe

- **Agent tylko czyta, decyduje proces.** Agent klasyfikuje i wyciąga dane; wszystko, co musi się wydarzyć zawsze — człowiek przy każdej zmianie rachunku, rejestr, etykiety — robią bramki BPMN i kroki RPA. Własne eskalacje agenta zależą od jego decyzji, dlatego reguła „zmiana rachunku → człowiek” jest w procesie, a nie w prompcie.
- **Weryfikujący widzi sprawdzone dane, a nie twierdzenia z e-maila.** Dostawca, obecny i nowy IBAN, wynik białej listy i ryzyko na formularzu pochodzą z `CheckBankDetails`; podsumowanie i sygnały agenta są tylko kontekstem.
- **Zwykła faktura też może być oszustwem.** Każdy IBAN z tekstu jest porównywany z `VendorMaster`; faktura z innym rachunkiem trafia do weryfikacji tak samo jak jawna prośba o zmianę.
- **Raport z weryfikacji trafia do weryfikującego**, nigdy do nadawcy e-maila, który może być oszustem.
- **Nadawca sprawdzany po pełnym adresie**, nie po domenie; dostawca może mieć kilka adresów kontaktowych (`ContactEmails` rozdzielone `;`). Podszywający się nadawca jest dopasowywany po nazwie do dostawcy, pod którego się podszywa, więc jego nowy IBAN i tak jest sprawdzany — a ryzyko pozostaje High.
- **Agent bez narzędzi.** Wyszukanie dostawcy robi robot; agenta bez narzędzi nie da się przez prompt injection w e-mailu namówić do żadnego działania (sprawdzone e-mailem „ignore previous instructions”).
- **Idempotentność.** Identyfikator wiadomości Gmail jest kluczem w `TriageLog`; e-mail jest „przetworzony” dopiero, gdy `FinalizeEmail` zapisze `ProcessedAt`, więc nieudaną instancję można powtórzyć. Referencja w kolejce `MB-yyyyMMdd-HHmmss-XXXX` powstaje z czasu zatwierdzenia i identyfikatora wiadomości, a nazwy plików załączników — z identyfikatora wiadomości; ponowienie nie tworzy duplikatów.
- **Błędy.** Błąd agenta → zdarzenie boundary → e-mail trafia do rejestru jako `NeedsHuman`. Błąd kroku RPA → incydent w Maestro, krok można powtórzyć po poprawce.

## Komponenty

| Komponent | Narzędzie | Co to jest |
|---|---|---|
| `Robot/` → `UipathDev.MailboxTriage` | Studio (Windows, C#), biblioteka `UipathDev.Shared` 1.0.0 | Jeden pakiet, pięć punktów wejścia opublikowanych jako osobne procesy w `uipath-dev`: `GetEmail`, `CheckBankDetails`, `CreateVendorRecheck`, `SaveInvoiceAttachments`, `FinalizeEmail` |
| `MailboxTriageAgent` | Studio Web, Agent Builder | Agent autonomiczny, model zarządzany przez UiPath, temperature 0, bez narzędzi; wejście: nadawca, temat, tekst, nazwy załączników, znalezione IBAN-y; wyjście: klasa, pewność, język, podsumowanie, encje (obiekt), sygnały ryzyka (tablica) |
| `BankDetailsReview` | Studio Web, aplikacja Action | Formularz weryfikacji: pasek ryzyka z powodami, blok e-maila, „rachunek: przed → po”, kontrole, komentarz; wyniki `approve` / `reject` |
| `MailboxTriageProcess` | Studio Web, Maestro (BPMN) | Opisany wyżej proces agentowy |
| Rozwiązanie `MailboxTriage` | Studio Web | Agent, aplikacja i BPMN w jednym rozwiązaniu, wdrożonym do `uipath-dev/MailboxTriage`; pięć procesów RPA jest **połączonych** z istniejącymi procesami w `uipath-dev` |

## Wyniki

Ewaluacja agenta (Studio Web Evaluations, 25 demonstracyjnych e-maili PL / EN): **klasa 25/25**, encje i sygnały ryzyka 100 % (JSON similarity).

Test end-to-end wdrożonego procesu 29.11.2026 — 25 demonstracyjnych e-maili wysłanych naraz, 7 zadań rozstrzygniętych przez człowieka:

| Miara | Wynik |
|---|---|
| Klasa | **25/25** (Invoice 7, BankDetailsChange 6, PaymentReminder 4, VendorQuestion 4, Other 4) |
| Trasa | **25/25** |
| Poziom ryzyka (e-maile z weryfikacją rachunku) | **10/10** |
| Skierowane do człowieka | 7/7: 2 prawdziwe zmiany rachunku, 3 próby oszustwa (BEC, podobny nadawca, prompt injection), 1 zmiana z rachunkiem tylko w PDF, 1 faktura z podmienionym IBAN-em |
| Zatwierdzone zmiany zweryfikowane przez scenariusz 01 | 2/2, raport do weryfikującego **8–9 s** po zatwierdzeniu |
| Czas pracy robota na e-mail (bez weryfikacji) | **≈ 9 s** |
| Od nadejścia do rejestru | **4–6,5 min** (głównie odpytywanie Gmaila co 5 min) |
| Koszt | ≈ 0,15 % miesięcznej puli planu Community na e-mail (agent + Maestro); kroki RPA działają na własnym robocie |

## Dane i zasoby

| Zasób | Zawartość |
|---|---|
| Gmail (konto robota) | Alias `…+ap@gmail.com` z filtrem → etykieta `AP/New`; etykiety `AP/Invoice`, `AP/BankDetailsChange`, `AP/PaymentReminder`, `AP/VendorQuestion`, `AP/Other`, `AP/Needs-human`, `AP/Rejected`, `AP/Processed` |
| Arkusz `TriageLog` | Jeden wiersz na e-mail (klucz `MessageId`): `MessageId, ReceivedAt, From, Subject, Class, Confidence, Language, Summary, ExtractedEntities, RiskSignals, FoundIbans, RiskLevel, RiskReasons, Route, HumanDecision, Reviewer, ReviewComment, RecheckReference, SavedFileIds, ProcessedAt` |
| Arkusz `VendorMaster` | Prowadzony ręcznie (wspólny z 03): `VendorId, Country, Nip, VatId, VendorName, Iban, Currency, PaymentTermsDays, ContactEmails` |
| Drive `AP/Inbox` | Załączniki faktur `<yyyyMMdd>_<MessageId>_<nazwa pliku>` (PDF / XML) |
| Assety (`uipath-dev`, Text) | `MT_TriageLogSheetId`, `MT_VendorMasterSheetId`, `MT_InvoiceInboxFolderId` |
| Kolejka | `VV_VerificationQueue` (scenariusz 01): `Source = Mailbox`, `RequestedBy` = weryfikujący, `Iban` = nowy IBAN |
| Integration Service | Gmail (trigger zdarzenia i aktywności), Google Sheets, Google Drive — konto robota, folder `uipath-dev` |
| Próg pewności | `0.7` — zmienna procesu w BPMN |

Dane demonstracyjne — `data/`: `demo-emails.csv` (25 e-maili z oczekiwaną klasą, weryfikacją, poziomem ryzyka, decyzją weryfikującego i trasą), `attachments/` (9 demonstracyjnych PDF), `send-demo-emails.gs` (skrypt Apps Script, który wysyła zestaw z osobnego konta Gmail z aliasem dla każdego dostawcy). Dostawcy i rachunki to publiczne dane znanych firm; nabywca i wszystkie treści e-maili są syntetyczne.

## Uruchomienie

1. Wdrożony scenariusz [01](../01-vendor-verification/) (kolejka `VV_VerificationQueue`, Performer z triggerem kolejki) i biblioteka `UipathDev.Shared` 1.0.0 w feedzie tenanta.
2. Opisane wyżej zasoby Google na koncie robota; uzupełniony `VendorMaster`; Assety `MT_*` i połączenia Integration Service w `uipath-dev`.
3. Otworzyć `Robot/` w Studio i opublikować; utworzyć pięć procesów w `uipath-dev` (Starts in Background = Yes dla robota bez konta Windows).
4. Studio Web → import rozwiązania z `Solution/` (spakować folder do zip, zmienić rozszerzenie na `.uis`, Import) → Deploy z opcją **Customize**: połączyć pięć procesów `MailboxTriage.*` z istniejącymi w `uipath-dev` (**Link to existing**), połączyć konto Gmail, Location `uipath-dev`, aktywacja od razu.
5. Wysłać demonstracyjne e-maile skryptem `send-demo-emails.gs` z innego konta Gmail; rozstrzygnąć zadania w Action Center.

## Struktura projektu

```
02-agentic-mailbox-triage/
├── README.md / README_PL.md
├── docs/mailbox-triage-bpmn.png          # diagram BPMN
├── data/
│   ├── demo-emails.csv                    # 25 e-maili z oczekiwanymi wynikami
│   ├── attachments/                       # demonstracyjne faktury i pisma (PDF)
│   └── send-demo-emails.gs                # nadawca w Apps Script
├── Robot/                                 # UipathDev.MailboxTriage (Studio)
│   ├── GetEmail.xaml
│   ├── CheckBankDetails.xaml
│   ├── CreateVendorRecheck.xaml
│   ├── SaveInvoiceAttachments.xaml
│   └── FinalizeEmail.xaml
└── Solution/                              # rozwiązanie Studio Web MailboxTriage (rozpakowany .uis)
    ├── MailboxTriageAgent/                # agent, prompty, zestaw ewaluacyjny
    ├── BankDetailsReview/                 # aplikacja Action
    └── MailboxTriageProcess/              # Process.bpmn
```

## Ograniczenia

- **Odpytywanie**: zdarzenie Gmaila jest sprawdzane co 5 minut, więc e-mail jest podejmowany 0–5 min po nadejściu.
- **Jeden robot unattended** wykonuje wszystkie kroki RPA (i scenariusz 01). Gdy jest offline, instancje czekają na pierwszym kroku robota i ruszają po jego połączeniu.
- **E-maile wysłane ze skrzynki robota do niej samej nie wywołują zdarzenia Gmaila** — zestaw demonstracyjny jest wysyłany z osobnego konta.
- **Załączniki nie są czytane.** Nowy numer rachunku, który jest tylko w załączonym PDF, nie jest sprawdzany przez robota: formularz pokazuje ryzyko Medium z „check the attachments”, a weryfikujący otwiera pismo. Odczyt dokumentów faktur to scenariusz 03 (Document Understanding).
- **Pola tekstowe agenta mają charakter informacyjny.** W teście end-to-end 2 z 25 podsumowań zawierały słowo w innym języku (rosyjskim, perskim), a część sygnałów ryzyka jest ostrzejsza niż oczekiwano (pośpiech w zwykłym przypomnieniu). Trasa od nich nie zależy.
- **Nazwy dostawców w `VendorMaster`** są skrócone („ORLEN”, „KGHM”), więc raport scenariusza 01 daje WARNING przy porównaniu nazwy; dla OK należy wpisać nazwy oficjalne.
- **Biała lista VAT** — ok. 100 wyszukiwań dziennie z jednego IP, wspólnie ze scenariuszem 01.
- **Koszt**: agenci i Maestro zużywają pulę Automation Cloud (≈ 0,15 % miesięcznej puli planu Community na e-mail), więc plan demonstracyjny wystarcza na ok. 650–700 e-maili miesięcznie.
- Test end-to-end nie obejmował: zdarzenia boundary przy błędzie agenta oraz drugiego zdarzenia dla już przetworzonego e-maila (`Skipped`).

## Możliwe rozszerzenia

- Weryfikacja zmiany rachunku z bota Telegram (przyciski Approve / Reject), Action Center pozostaje źródłem prawdy.
- Szkice odpowiedzi na pytania kontrahentów.
- Reguła językowa dla pól tekstowych agenta („tylko angielski, alfabet łaciński”) i ponowna ewaluacja.
