# uipath-dev

🇬🇧 [English version](README.md)

Kompletne automatyzacje UiPath codziennych zadań back-office w polskiej firmie: weryfikacja kontrahentów, sortowanie skrzynki pocztowej z agentem AI, obsługa faktur (KSeF) i rozliczanie delegacji. Każda automatyzacja to osobny projekt UiPath oparty na rzeczywistej regule biznesowej, wdrożony w Orchestratorze i uruchamiany przez robota unattended.

Wszystkie projekty korzystają z jednej biblioteki UiPath (`UipathDev.Shared`) oraz z Google Workspace (Sheets, Docs, Drive, Gmail, Forms) zamiast Excela i Outlooka. Klasyczne RPA (Studio) łączy się tam, gdzie ma to sens, z agentową częścią platformy: agentami AI (Agent Builder), orkiestracją procesów (Maestro, BPMN) i zadaniami dla człowieka (Action Center).

## Projekty

| # | Projekt | Co automatyzuje | Status |
|---|---|---|---|
| 00 | [shared-library](00-shared-library/) | Biblioteka `UipathDev.Shared`: walidacja NIP / IBAN, sprawdzenie na białej liście VAT, aktywności Google Sheets / Docs / Gmail, logowanie zdarzeń biznesowych | ✅ v1.0.0 |
| 01 | [vendor-verification](01-vendor-verification/) | Weryfikuje kontrahentów przed dodaniem do kartoteki i codziennie sprawdza ich ponownie: biała lista VAT, GUS REGON, VIES, porównanie nazwy → OK / WARNING / BLOCK, raport PDF, e-mail, rejestr | ✅ v1.0.0 |
| 02 | [agentic-mailbox-triage](02-agentic-mailbox-triage/) | Sortuje skrzynkę działu zobowiązań: agent AI klasyfikuje każdy e-mail, Maestro kieruje go dalej; każda zmiana rachunku bankowego trafia do człowieka w Action Center z kontrolą białej listy, zatwierdzone zmiany idą do weryfikacji kontrahenta (01), faktury są zapisywane dla 03, wszystko trafia do rejestru | ✅ v1.0.0 |
| 03 | invoice-processing-ksef | Faktury zakupowe z KSeF (XML) i PDF (Document Understanding), kontrola przed płatnością, mechanizm podzielonej płatności (MPP), weryfikacja przez człowieka w Action Center | 🔜 planowany |
| 04 | travel-expenses | Rozliczenie delegacji: paragony (Document Understanding), diety, kursy NBP, akceptacja | 🔜 planowany |

W folderze każdego projektu znajduje się osobny README z kontekstem biznesowym, przebiegiem procesu, konfiguracją i ograniczeniami.

## Struktura repozytorium

```
uipath-dev/
├── README.md / README_PL.md        # ten plik
├── 00-shared-library/              # biblioteka UiPath (UipathDev.Shared)
├── 01-vendor-verification/         # Dispatcher (Process) + Performer (REFramework)
├── 02-agentic-mailbox-triage/      # Robot (workflow RPA) + Solution (Studio Web: agent, proces Maestro, aplikacja Action)
├── 03-invoice-processing-ksef/     # planowany
└── 04-travel-expenses/             # planowany
```

Katalog główny repozytorium nie jest projektem UiPath. Każdy numerowany folder zawiera jeden lub kilka niezależnych projektów UiPath z własnym `project.json`, pakietem i README. Rozwiązania Studio Web (agenci, procesy Maestro, aplikacje) są przechowywane jako rozpakowany eksport rozwiązania (`.uis`) w folderze `Solution/`.

## Wspólna biblioteka

`00-shared-library` jest publikowana w feedzie Tenant Libraries Orchestratora i instalowana w każdym procesie jak zwykła zależność. Wersje zgodne z semver (minor — nowe aktywności, major — zmiana sygnatur); każdy proces aktualizuje bibliotekę we własnym tempie. Tagi wydań: `lib-vX.Y.Z`.

| Obszar | Aktywności (1.0.0) |
|---|---|
| Validation | `ValidateNip`, `ValidateIban` |
| Finance | `CheckVatWhiteList` (API białej listy podatników VAT: status i rachunek bankowy) |
| Google | `SheetsReadTable`, `SheetsAppendRows`, `SheetsUpsertByKey`, `DocsRenderTemplate` (szablon Docs → PDF) |
| Notify | `SendGmail` (szablon HTML, załączniki z Drive) |
| Common | `LogBusinessEvent` |

## Wspólne zasady

- **Platforma**: UiPath Studio 2026.x (Windows, C#) dla RPA, Studio Web dla agentów, procesów Maestro i aplikacji, Orchestrator (Automation Cloud, plan Community), jeden robot unattended.
- **Zasoby Orchestratora**: jeden folder `uipath-dev`; kolejki, Assety i połączenia Integration Service są zasobami projektu (bindings), nigdy nie są wpisane na sztywno. Nazwy Assetów mają prefiks projektu (`SH_`, `VV_`, `MT_`, …). Rozwiązanie Studio Web jest wdrażane do własnego podfolderu (`uipath-dev/MailboxTriage`) i łączy się z procesami RPA, które działają w `uipath-dev`.
- **Agenci**: agent AI czyta i wyciąga dane; decyzje, które muszą zapaść zawsze (człowiek przy każdej zmianie rachunku, rejestr), podejmuje proces — bramki BPMN i kroki RPA — a nie prompt. Agenci nie mają narzędzi, jeśli nie są one potrzebne.
- **Procesy oparte na kolejce**: podział Dispatcher / Performer, REFramework w Performerze, deterministyczne referencje elementów kolejki (ponowne uruchomienie Dispatchera nie tworzy duplikatów).
- **Obsługa błędów**: wyjątki reguł biznesowych nie są ponawiane; wyjątki systemowe ponawia kolejka; znane przejściowe niedostępności (okna serwisowe API, limity dzienne) odraczają element zamiast oznaczać go jako błąd.
- **Nazewnictwo**: tylko angielski w nazwach folderów, pakietów, workflow, argumentów, Assetów, arkuszy i kolumn (jedyny wyjątek to KSeF). Argumenty `in_` / `out_` / `io_`, DataTable `dt_`.
- **Dane**: syntetyczne dane testowe i publiczne dane znanych polskich i unijnych firm; bez danych osobowych. Adresy e-mail to aliasy skrzynki robota lub osobnej skrzynki nadawcy demonstracyjnego.
- **Tagi**: `lib-vX.Y.Z` dla biblioteki, `NN-vX.Y.Z` dla projektu (na przykład `01-v1.0.0`).

## Uruchomienie projektu

README każdego projektu dokładnie opisuje, czego potrzebuje. Ogólnie:

1. UiPath Studio 2026.x i tenant Orchestratora z folderem `uipath-dev`.
2. Biblioteka `UipathDev.Shared` opublikowana w feedzie tenanta (zob. [00-shared-library](00-shared-library/)).
3. Konto Google robota i połączenia Integration Service (Sheets, Docs, Drive, Gmail) w folderze.
4. Zasoby Google, kolejki i Assety opisane w README projektu.
5. Publikacja projektu, utworzenie procesu i triggerów w Orchestratorze.
6. Dla rozwiązania Studio Web (02): import `Solution/` do Studio Web i wdrożenie z połączeniem istniejących procesów RPA i połączeń.


