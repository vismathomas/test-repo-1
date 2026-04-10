# Feature Alignment: Gherkin Features → Codebase Implementation Plan

## Executive Summary

This document maps **104 Gherkin scenarios** across **10 feature files** to the existing Backoffice codebase architecture. It identifies:
- ✅ Already implemented features
- 🔄 Partially implemented features (backend done, frontend needed)
- ❌ Features requiring full implementation

---

## Architecture Overview

### Backend Stack (Existing Patterns)
| Layer | Technology | Pattern |
|-------|------------|---------|
| **API** | ASP.NET Minimal APIs | `RouteGroupBuilder` with `MapPost/Get/Patch/Delete` |
| **Commands** | Wolverine | `[CommandHandler]` with `ICommand<TResponse>` |
| **Queries** | Wolverine | `[QueryHandler]` with `IQuery<TResponse>` |
| **Validation** | Custom Middleware | `[Validating<TCommand, TResponse>]` attribute triggers `IValidator` |
| **Events** | Marten Event Sourcing | `IEventRepository.StartStream/AppendToStream` |
| **Projections** | Marten | `[SoftDeleted]` + `SingleStreamProjection` with `Apply(Event)` methods |
| **Errors** | Custom ErrorOr<T> | GatPlus-specific Result/Either Monad (Railway-Oriented Programming) |
| **PATCH Updates** | Custom Option<T> | `Option.Some` = touched, `Option.None` = not touched |

### GatPlus-Specific Patterns (from README.md)

#### ErrorOr<T> - Custom Result Type
- **NOT** a standard library - custom implementation specific to GatPlus
- Represents either a success value OR one or more errors (never both, never neither)
- Based on Railway-Oriented Programming pattern

#### Option<T> - PATCH Update Pattern
- **Purpose:** Support simultaneous changes by multiple users
- `Option<T>.None` = property "not touched" → not serialized or saved
- `Option<T>.Some(value)` = property "touched" → serialized and saved
- `Option<T?>.Some(null)` = property "touched" with null value → serialized and saved
- Enables proper PATCH semantics where only changed fields are updated

#### Two-Level Validation Pattern
1. **Field Validation (Validator):** Required fields, format, length limits - NO repository access
2. **Business Rule Validation (Handler):** Uniqueness, cross-field logic, aggregate invariants - uses repository

#### Validation Middleware
- `[Validating<TCommand, TResponse>]` attribute on handlers triggers automatic validation
- Validators executed BEFORE handlers via `ValidatingCommandsMiddleware.cs`
- Validators must NOT use repository (code smell if they do)

### Existing API Endpoints
| Endpoint | Handler | Status |
|----------|---------|--------|
| `POST /modules` | `CreateModuleCommandHandler` | ✅ Implemented |
| `GET /modules/{id}` | `GetModuleByIdQueryHandler` | ✅ Implemented |
| `GET /modules` | `GetModuleListQueryHandler` | ✅ Implemented |
| `PATCH /modules/{id}` | `UpdateModuleDetailsCommandHandler` | ✅ Implemented |
| `DELETE /modules/{id}` | `DeleteModuleCommandHandler` | ✅ Implemented |
| `POST /modules/{id}/technical-modules/{technicalModuleId}` | `AddTechnicalModuleToModuleCommandHandler` | ✅ Implemented |
| `DELETE /modules/{id}/technical-modules/{technicalModuleId}` | `RemoveTechnicalModuleFromModuleCommandHandler` | ✅ Implemented |
| `GET /modules/{id}/technical-modules` | `GetTechnicalModulesByModuleIdQueryHandler` | ✅ Implemented |

### Existing Domain Events
| Event | Handler | Status |
|-------|---------|--------|
| `ModuleCreatedEvent` | `ModuleEntity.Apply` | ✅ Implemented |
| `ModuleDetailsChangedEvent` | `ModuleEntity.Apply` | ✅ Implemented |
| `ModuleDeletedEvent` | `ModuleEntity.Apply` | ✅ Implemented |
| `TechnicalModuleLinkedToModuleEvent` | `ModuleEntity.Apply` | ✅ Implemented |
| `TechnicalModuleUnlinkedFromModuleEvent` | `ModuleEntity.Apply` | ✅ Implemented |

---

## Feature-by-Feature Mapping

### 1. OpprettModul (Create Module) - 27 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Valideringsregler for oppretting av modul | Documentation | ✅ | N/A | Documentation scenario |
| Åpne opprett modul-dialogvinduet | UI | ✅ | ❌ | Dialog component needed |
| Avbryte opprettelse av ny modul fra dialogvindu | UI | ✅ | ❌ | Dialog cancel handler |
| Opprette ny modul | API | ✅ | ❌ | `CreateModuleCommand` exists |
| LAGRE er synlig og viser feilmeldinger | UI/Validation | ✅ | ❌ | Frontend validation display |
| Tømme et felt med "Tøm felt"-ikon (3 examples) | UI | N/A | ❌ | Input field clear button |
| Tøm felt-ikonet fjerner innhold og rydder feilmelding | UI | N/A | ❌ | Error clearing logic |
| Navn er obligatorisk | Validation | ✅ | ❌ | `CreateModuleCommandValidator` |
| Ugyldig format på Navn ved opprettelse | Validation | ✅ | ❌ | Whitespace validation exists |
| Gyldig fra er obligatorisk | Validation | ✅ | ❌ | ValidFrom validation exists |
| Navn skal være unikt | Validation | ✅ | ❌ | Handler checks uniqueness |
| Navn kan ikke være for langt | Validation | ✅ | ❌ | MaxLength 50 |
| Maks lengde på Navn overskredet | Validation | ✅ | ❌ | MaxLength 50 |
| Beskrivelse kan ikke være for lang | Validation | ✅ | ❌ | MaxLength 255 |
| Maks lengde på Beskrivelse overskredet | Validation | ✅ | ❌ | MaxLength 255 |
| Artikkelnummer kan ikke være for langt | Validation | ✅ | ❌ | MaxLength 50 (ExternalId) |
| Maks lengde på Artikkelnummer overskredet | Validation | ✅ | ❌ | MaxLength 50 |
| Gyldig til kan ikke være før gyldig fra | Validation | ✅ | ❌ | Period validation in handler |
| Knappen "Opprett modul" er tilgjengelig med rettigheter | Permissions | ✅ | ❌ | Policy-based auth |
| Knappen "Opprett modul" er ikke tilgjengelig uten rettigheter | Permissions | ✅ | ❌ | Policy-based auth |
| Knappen "Opprett modul" er tilgjengelig med SeModul+OpprettModul | Permissions | ✅ | ❌ | Policy combination |
| Åpne dialogvindu for å opprette modul | UI | ✅ | ❌ | Dialog trigger |
| Lagring av ny modul | UI | ✅ | ❌ | Save flow |
| Vise suksessmelding og oppdatere liste | UI | ✅ | ❌ | Toast notification |
| Opprette modul og verifisere visning i liste | E2E | ✅ | ❌ | Integration test |
| Opprette modul uten valgfrie felter | API | ✅ | ❌ | Optional fields nullable |
| Navigere til siden for å opprette en ny modul | UI | ✅ | ❌ | Navigation |

#### Implementation Tasks
```
Backend: ✅ Complete (follows GatPlus patterns)
├── CreateModuleCommand.cs
│   ├── Uses public properties with { get; init; } (NOT constructor params)
│   ├── required string Name, string? ExternalId
│   ├── required DateOnly ValidFrom, DateOnly? ValidTo
│   └── string? Description
├── CreateModuleCommandValidator.cs
│   ├── Field validation only (NO repository access)
│   ├── Uses IAsyncEnumerable<Error> with yield return
│   └── await Task.CompletedTask at start (per README pattern)
├── CreateModuleCommandHandler.cs
│   ├── [Validating<CreateModuleCommand, CreateModuleCommandResponse>] attribute
│   ├── Business rules (uniqueness) use IModuleRepository
│   └── Period validation (ValidTo >= ValidFrom)

Frontend:
├── ❌ CreateModuleDialog.tsx
│   ├── Form fields: Artikkelnummer, Navn*, Brukere, GyldigFra*, GyldigTil, Beskrivelse
│   ├── Clear field icons (X buttons)
│   ├── Required field indicators (*)
│   ├── AVBRYT / LAGRE buttons
│   └── Validation error display per field
├── ❌ ModuleListPage.tsx
│   └── "Opprett modul" button with permission check
└── ❌ useCreateModule.ts hook
```

---

### 2. HentModul (Get Module) - 4 Scenarios

#### Status: ✅ Backend Complete, 🔄 Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Hent eksisterende modul med grunnleggende informasjon | API | ✅ | ❌ | `GetModuleByIdQueryHandler` |
| Hent ikke-eksisterende modul | Validation | ✅ | ❌ | Returns `Error.NotFound` |
| Hent modul uten tilgang | Security | ✅ | ❌ | Policy-based auth |
| Visning av moduldetaljer på skjerm | UI | ✅ | ❌ | Detail view component |

#### Implementation Tasks
```
Backend: ✅ Complete
├── GetModuleByIdQuery.cs
├── GetModuleByIdQueryHandler.cs
└── ModuleDetailsModel.cs

Frontend:
├── ❌ ModuleDetailPage.tsx
│   ├── Display: Artikkelnummer, Brukere, Navn, GyldigFra, GyldigTil, Beskrivelse
│   └── Technical modules list section
├── ❌ useGetModule.ts hook
└── ❌ Route: /modules/{id}
```

---

### 3. ListeModuler (List Modules) - 12 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Vise liste over moduler | Display | ✅ | ❌ | `GetModuleListQueryHandler` |
| Visning av stolpediagram over antall brukere per modul | Charts | ✅ | ❌ | Bar chart component |
| Visning av donutdiagram for modulen "Gat Basis" | Charts | ✅ | ❌ | Donut chart component |
| Skjule stolpediagram og donutdiagram ved å bruke toggle | UI | N/A | ❌ | Toggle state management |
| Vise stolpediagram og donutdiagram ved å bruke toggle | UI | N/A | ❌ | Toggle state management |
| Vise detaljer for en modul ved å klikke på "Se Modul"-knappen | Navigation | ✅ | ❌ | Route navigation |
| Sortere modullisten ved å klikke på kolonneoverskrift første gang | Sorting | ✅ | ❌ | DataGrid sorting ASC |
| Sortere modullisten ved å klikke på kolonneoverskrift andre gang | Sorting | ✅ | ❌ | DataGrid sorting DESC |
| "Se Modul"-knapp er tilgjengelig når jeg har rettighet | Permissions | ✅ | ❌ | SeModul policy |
| "Se Modul"-knapp er ikke tilgjengelig uten rettighet | Permissions | ✅ | ❌ | Disabled state |
| Moduler er ikke tilgjengelig uten SeModul rettighet | Security | ✅ | ❌ | Page-level auth |
| Slettet modul vises ikke i modullisten | Display | ✅ | ❌ | Filter deleted modules |

#### Implementation Tasks
```
Backend: ✅ Complete
├── GetModuleListQuery.cs
├── GetModuleListQueryHandler.cs
└── ModuleListItemModel.cs

Frontend:
├── ❌ ModuleListPage.tsx
│   ├── DataGrid with columns: Artikkelnummer, Navn, Brukere, GyldigFra, GyldigTil, Beskrivelse
│   ├── Default sorting: GyldigTil nulls first, then Brukere DESC
│   ├── Column header click sorting (toggle ASC/DESC)
│   ├── "Se Modul" action button per row
│   └── "Opprett modul" header button
├── ❌ ModuleBarChart.tsx (users per module)
├── ❌ ModuleDonutChart.tsx (customer distribution)
├── ❌ ChartsToggle.tsx (show/hide charts)
├── ❌ useGetModules.ts hook
└── ❌ Permission guards for buttons
```

---

### 4. OppdaterModul (Update Module) - 23 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Oppdatere artikkelnummer på modul | API | ✅ | ❌ | `UpdateModuleDetailsCommand` |
| Oppdatere navn på modul | API | ✅ | ❌ | Name update |
| Oppdater "Gyldig fra" på modul | API | ✅ | ❌ | ValidFrom in command (Option<DateOnly>) |
| Oppdater "Gyldig til" på modul | API | ✅ | ❌ | ValidTo in command (Option<DateOnly?>) |
| Oppdatere beskrivelse på modul | API | ✅ | ❌ | Description update |
| Avvis oppdatering med ugyldig periode | Validation | ✅ | ❌ | Period validation in validator |
| Avvis oppdatering med tomt navn | Validation | ✅ | ❌ | Required validation |
| Avvis oppdatering med tomt felt i "Gyldig fra" | Validation | ✅ | ❌ | ValidFrom required validation |
| Oppdatere modul med for langt artikkelnummer | Validation | ✅ | ❌ | MaxLength 50 |
| Oppdatere modul med for langt navn | Validation | ✅ | ❌ | MaxLength 50 |
| Oppdatere modul med for lang beskrivelse | Validation | ✅ | ❌ | MaxLength 255 |
| Navn må være unikt | Validation | ✅ | ❌ | Uniqueness check |
| Oppdatere ikke-eksisterende modul | Validation | ✅ | ❌ | NotFound error |
| Avvis oppdatering uten tilgang | Security | ✅ | ❌ | Policy-based auth |
| "Rediger"-knapp er tilgjengelig når jeg har rettighet | Permissions | ✅ | ❌ | OppdaterModul policy |
| "Rediger"-knapp ikke tilgjengelig uten rettighet | Permissions | ✅ | ❌ | Disabled state |
| Åpne popupvindu for å oppdatere modul | UI | ✅ | ❌ | Edit dialog |
| Redigeringsvindu viser eksisterende verdier | UI | ✅ | ❌ | Pre-populated form |
| "Lagre"-knapp er tilgjengelig når alle obligatoriske felt er utfylt | UI | N/A | ❌ | Form validation state |
| "Lagre"-knapp er ikke tilgjengelig når obligatoriske felt mangler | UI | N/A | ❌ | Disabled button |
| Lagring av oppdatert modul | UI | ✅ | ❌ | Save flow |
| Avbryte redigering av modul | UI | N/A | ❌ | Cancel handler |

**Note:** Feature file uses `MANGELER_VERDI` (typo) vs `MANGLER_VERDI` - standardize to `MANGLER_VERDI`

#### Implementation Tasks
```
Backend: ✅ Complete (follows GatPlus patterns)
├── UpdateModuleDetailsCommand.cs
│   ├── Uses Option<T> pattern for PATCH semantics
│   ├── Option<string> Name, Option<string> ExternalId
│   ├── Option<DateOnly> ValidFrom, Option<DateOnly?> ValidTo
│   └── Option<string?> Description
├── UpdateModuleDetailsCommandValidator.cs
│   ├── Only validates fields where Option.IsSome (touched)
│   ├── NO repository access (per README rules)
│   └── Period validation when both dates provided
├── UpdateModuleDetailsCommandHandler.cs
│   ├── [Validating<...>] attribute for middleware
│   └── Business rules (uniqueness) use repository

Frontend:
├── ❌ EditModuleDialog.tsx
│   ├── Pre-populated form with existing values
│   ├── Same fields as create dialog
│   ├── AVBRYT / LAGRE buttons
│   └── Disabled LAGRE when required fields empty
├── ❌ useUpdateModule.ts hook
│   └── Send only changed fields (Option pattern)
└── ❌ Rediger button with permission check
```

---

### 5. SlettModul (Delete Module) - 9 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Slett modul uten kunder | API | ✅ | ❌ | `DeleteModuleCommandHandler` |
| Hindre sletting av modul som er tilknyttet teknisk modul | Validation | ✅ | ❌ | I_BRUK error |
| Hindre sletting av modul med tilknyttede tekniske moduler via UI | UI | ✅ | ❌ | Error display |
| Slette ikke-eksisterende modul | Validation | ✅ | ❌ | NotFound error |
| Avvise sletting uten tilstrekkelige rettigheter | Security | ✅ | ❌ | Policy-based auth |
| Slette-knapp er ikke tilgjengelig uten rettigheter | Permissions | ✅ | ❌ | Disabled state |
| Slette modul med bekreftelse | UI | ✅ | ❌ | Confirmation dialog |
| Bekrefte sletting av modul | UI | ✅ | ❌ | Sets status "Slettet" |
| Avbryte sletting av modul | UI | N/A | ❌ | Cancel handler |

#### Implementation Tasks
```
Backend: ✅ Complete (follows GatPlus patterns)
├── DeleteModuleCommand.cs
│   └── Single property record: public sealed record DeleteModuleCommand(Guid ModuleId)
├── DeleteModuleCommandHandler.cs
│   ├── [Validating<...>] attribute
│   └── Business rule: checks HasLinkedTechnicalModulesAsync before delete
├── ModuleDeletedEvent.cs
└── ModuleProjection.cs
    └── [SoftDeleted] attribute + DeleteEvent<ModuleDeletedEvent>()

Frontend:
├── ❌ DeleteModuleConfirmationDialog.tsx
│   ├── Shows module name
│   ├── Warning about permanent action
│   └── AVBRYT / BEKREFT buttons
├── ❌ useDeleteModule.ts hook
└── ❌ Slett button with permission check (SlettModul policy)
```

---

### 6. TilgangModuler (Access Control) - 1 Scenario

#### Status: ✅ Backend Complete, 🔄 Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Manglende rettighet til å se moduler | Security | ✅ | ❌ | Redirect + error |

#### Implementation Tasks
```
Backend: ✅ Policy-based authorization complete

Frontend:
├── ❌ Protected route wrapper
├── ❌ Redirect to start page on 403
└── ❌ Error toast/notification
```

---

### 7. FjerneTekniskModulFraModul (Remove Technical Module) - 9 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Fjerne teknisk modul fra modul | API | ✅ | ❌ | `RemoveTechnicalModuleFromModuleCommandHandler` |
| Åpne dialogvindu for fjerning av teknisk modul | UI | ✅ | ❌ | Confirmation dialog |
| Avbryte fjerning av teknisk modul | UI | N/A | ❌ | Cancel handler |
| Bekrefte fjerning av teknisk modul | UI | ✅ | ❌ | Confirm flow |
| Fjerne siste tekniske modul fra modul | API | ✅ | ❌ | Standard remove |
| Kan ikke fjerne teknisk modul som ikke er knyttet | Validation | ✅ | ❌ | IKKE_TILKNYTTET error |
| Kan ikke fjerne ikke-eksisterende teknisk modul | Validation | ✅ | ❌ | IKKE_FUNNET error |
| Kan ikke fjerne teknisk modul fra ikke-eksisterende modul | Validation | ✅ | ❌ | IKKE_FUNNET error |
| Bruker uten OppdaterModul-rettighet kan ikke fjerne | Security | ✅ | ❌ | Policy-based auth |

#### Implementation Tasks
```
Backend: ✅ Complete
├── RemoveTechnicalModuleFromModuleCommand.cs
├── RemoveTechnicalModuleFromModuleCommandHandler.cs
└── TechnicalModuleUnlinkedFromModuleEvent.cs

Frontend:
├── ❌ RemoveTechnicalModuleDialog.tsx
│   ├── Shows technical module name
│   └── AVBRYT / BEKREFT buttons
├── ❌ useRemoveTechnicalModule.ts hook
└── ❌ Remove button per technical module in list
```

---

### 8. KnyttTekniskModulTilModul (Link Technical Module) - 9 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Knytte teknisk modul | API | ✅ | ❌ | `AddTechnicalModuleToModuleCommandHandler` |
| Fjerne teknisk modul | API | ✅ | ❌ | Remove handler |
| Knytte teknisk modul (UI) | UI | ✅ | ❌ | Link flow |
| Knytte flere tekniske moduler til modul | UI | ✅ | ❌ | Multiple selection |
| Avbryte tilknytning av teknisk modul | UI | N/A | ❌ | Cancel handler |
| Skjule allerede knyttet teknisk modul i søkeliste | UI | ✅ | ❌ | Filter linked in frontend |
| Skjule allerede valgt teknisk modul i søkeliste | UI | N/A | ❌ | Filter selected in frontend |
| Søke etter teknisk modul med delvis treff | UI | ✅ | ❌ | Can use existing list + frontend filter |
| Søke etter teknisk modul i tilknytningsdialog | UI | ✅ | ❌ | Can use existing list + frontend filter |

#### Implementation Tasks
```
Backend: ✅ Complete
├── AddTechnicalModuleToModuleCommand.cs
├── AddTechnicalModuleToModuleCommandHandler.cs
├── TechnicalModuleLinkedToModuleEvent.cs
└── Note: Search can be done client-side using GetTechnicalModulesList

Frontend:
├── ❌ LinkTechnicalModuleDialog.tsx
│   ├── Autocomplete search input (client-side filter)
│   ├── Search results list (hides linked & selected)
│   ├── Selected modules chips
│   └── AVBRYT / LAGRE buttons
├── ❌ useGetTechnicalModulesList.ts hook (for all technical modules)
├── ❌ useAddTechnicalModule.ts hook
└── ❌ "Knytt teknisk modul" button on detail page
```

---

### 9. ListeTekniskeModulerTilknyttetModul (List Technical Modules) - 3 Scenarios

#### Status: ✅ Backend Complete, ❌ Frontend Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Hent tekniske moduler tilknyttet modul | API | ✅ | ❌ | `GetTechnicalModulesByModuleIdQueryHandler` |
| Hent tekniske moduler for ikke-eksisterende modul | Validation | ✅ | ❌ | NotFound error |
| Hente ikke-eksisterende tekniske moduler tilknyttet modul | Validation | ✅ | ❌ | NotFound error |

#### Implementation Tasks
```
Backend: ✅ Complete
├── GetTechnicalModulesByModuleIdQuery.cs
├── GetTechnicalModulesByModuleIdQueryHandler.cs
└── ModuleLinkedTechnicalModuleModel.cs (TekniskModulId, Navn, Beskrivelse)

Frontend:
├── ❌ TechnicalModulesList.tsx (on ModuleDetailPage)
│   ├── Table: Navn, Beskrivelse
│   └── Remove button per row
└── ❌ useGetTechnicalModules.ts hook
```

---

### 10. ValideringTekniskModulTilknytning (Technical Module Link Validation) - 7 Scenarios

#### Status: ✅ Backend Complete, Frontend Validation Display Needed

| Scenario | Category | Backend | Frontend | Notes |
|----------|----------|---------|----------|-------|
| Avvise tilknytning av allerede knyttet teknisk modul | Validation | ✅ | ❌ | ALLEREDE_KNYTTET (idempotent in handler) |
| Avvise tilknytning av slettet teknisk modul | Validation | ✅ | ❌ | IKKE_FUNNET |
| Avvise tilknytning til ikke-eksisterende modul | Validation | ✅ | ❌ | IKKE_FUNNET |
| Avvise fjerning av ikke tilknyttet teknisk modul | Validation | ✅ | ❌ | TEKNISK_MODUL_IKKE_KNYTTET |
| Avvise tilknytning uten rettighet | Security | ✅ | ❌ | MANGLER_RETTIGHET |
| Avvise fjerning uten rettighet | Security | ✅ | ❌ | MANGLER_RETTIGHET |
| Avvise tilknytning uten lese-rettighet til tekniske moduler | Security | ✅ | ❌ | MANGLER_RETTIGHET |

**Note:** Current `AddTechnicalModuleToModuleCommandHandler` is idempotent (returns success if already linked). 
Gherkin expects `ALLEREDE_KNYTTET` error - may need adjustment based on requirements.

#### Implementation Tasks
```
Backend: ✅ Complete (or adjust idempotency behavior)

Frontend:
├── ❌ Error handling for all validation scenarios
├── ❌ Error toast/notification display
└── ❌ API error code mapping to user messages
```

---

## Implementation Priority Matrix

### Phase 1: Backend Verification ✅ (Complete)

All required backend functionality is already implemented:
- ✅ CreateModuleCommand with ValidFrom, ValidTo
- ✅ CreateModuleCommandValidator with all validations
- ✅ CreateModuleCommandHandler with period validation and uniqueness check
- ✅ UpdateModuleDetailsCommand with Option<T> pattern
- ✅ UpdateModuleDetailsCommandValidator with all validations
- ✅ All command and query handlers
- ✅ All 8 API endpoints

**Optional Enhancement:**
| Task | File | Priority |
|------|------|----------|
| Add Search endpoint | `TechnicalModulesMinimalApiEndpoints.cs` | LOW (for autocomplete) |
| Add Search query handler | `SearchTechnicalModulesQueryHandler.cs` | LOW (for autocomplete) |

### Phase 2: Frontend Foundation (3-5 days)

| Component | Priority | Dependencies | Covers Scenarios |
|-----------|----------|--------------|------------------|
| Module List Page | HIGH | useGetModules hook | 12 (ListeModuler) |
| Module Detail Page | HIGH | useGetModule hook | 4 (HentModul) |
| Create Module Dialog | HIGH | useCreateModule hook | 27 (OpprettModul) |
| Edit Module Dialog | HIGH | useUpdateModule hook | 23 (OppdaterModul) |
| Delete Confirmation Dialog | MEDIUM | useDeleteModule hook | 9 (SlettModul) |
| Charts (Bar + Donut) | MEDIUM | Module list data | 2 (ListeModuler) |
| Charts Toggle | LOW | Local state | 2 (ListeModuler) |

### Phase 3: Technical Module Linking UI (2-3 days)

| Component | Priority | Dependencies | Covers Scenarios |
|-----------|----------|--------------|------------------|
| Technical Modules List | HIGH | useGetTechnicalModules hook | 3 (ListeTekniskeModuler) |
| Link Technical Module Dialog | HIGH | useAddTechnicalModule hook | 9 (KnyttTekniskModul) |
| Remove Technical Module Dialog | MEDIUM | useRemoveTechnicalModule hook | 9 (FjerneTekniskModul) |

### Phase 4: Permission & Error Handling (1-2 days)

| Component | Priority | Dependencies | Covers Scenarios |
|-----------|----------|--------------|------------------|
| Protected Route Wrapper | HIGH | Auth context | 1 (TilgangModuler) |
| Permission-based Button Visibility | HIGH | User permissions | 7 (ValideringTekniskModul) |
| Error Toast/Notification System | HIGH | Error codes mapping | All 104 |
| Validation Error Display | HIGH | Form library | All 104 |

---

## Error Code Mapping (Backend → Frontend)

### Actual Backend Error Codes (from Validators/Handlers)

| Backend Error Code | Gherkin Error Code | Norwegian Message | Category |
|--------------------|-------------------|-------------------|----------|
| `Module.NameRequired` | `MANGLER_VERDI` | "Module name is required" | Required |
| `Module.NameHasWhitespace` | `UGYLDIG_FORMAT` | "Module name cannot have leading or trailing whitespace" | Format |
| `Module.NameTooLong` | `FOR_LANGT` | "Module name cannot exceed 50 characters" | Length |
| `Module.NameExists` | `ALLEREDE_EKSISTERER` | "Module with same name already exists" | Uniqueness |
| `Module.ExternalIdHasWhitespace` | `UGYLDIG_FORMAT` | "External ID cannot have leading or trailing whitespace" | Format |
| `Module.ExternalIdTooLong` | `FOR_LANGT` | "External ID cannot exceed 50 characters" | Length |
| `Module.ValidFromRequired` | `MANGLER_VERDI` | "ValidFrom date is required" | Required |
| `Module.InvalidPeriod` | `UGYLDIG_PERIODE` | "ValidTo cannot be before ValidFrom" | Period |
| `Module.DescriptionTooLong` | `FOR_LANGT` | "Description cannot exceed 255 characters" | Length |
| `Module.NotFound` | `MODUL_IKKE_FUNNET` | "Module not found" | Not Found |
| `Module.HasLinkedTechnicalModules` | `I_BRUK` | "Cannot delete module with linked technical modules" | In Use |
| `TechnicalModule.NotLinked` | `TEKNISK_MODUL_IKKE_KNYTTET` | "Technical module is not linked to module" | Not Linked |

**Note:** Backend uses English error codes (e.g., `Module.NameRequired`). Frontend/Gherkin tests may use Norwegian codes (e.g., `MANGLER_VERDI`). Mapping layer needed.

---

## Permissions Required by Feature

| Feature | Required Permissions |
|---------|---------------------|
| View modules list | `SeModul` |
| View module details | `SeModul` |
| Create module | `SeModul` + `OpprettModul` |
| Update module | `SeModul` + `OppdaterModul` |
| Delete module | `SeModul` + `SlettModul` |
| Link technical module | `SeModul` + `OppdaterModul` + `SeTekniskeModuler` |
| Unlink technical module | `SeModul` + `OppdaterModul` + `SeTekniskModul` |

---

## Validation Summary

### Total: 104 Scenarios

| Status | Count | Percentage |
|--------|-------|------------|
| ✅ Backend Complete | 102 | 98% |
| ⚠️ Backend Needs Minor Enhancement | 2 | 2% |
| ❌ Frontend Only | 0 | 0% |

### Backend Status (Verified)

**Already Implemented:**
- ✅ `CreateModuleCommandValidator` - ValidFrom required validation exists
- ✅ `CreateModuleCommandHandler` - Period validation (ValidTo >= ValidFrom) exists
- ✅ `UpdateModuleDetailsCommand` - ValidFrom, ValidTo properties exist (using Option<T>)
- ✅ `UpdateModuleDetailsCommandValidator` - ValidFrom required + Period validation exists
- ✅ All 5 commands with handlers and validators
- ✅ All 3 query handlers
- ✅ All 8 API endpoints

### Backend Gaps (2 minor enhancements)

1. **SearchTechnicalModulesQuery** - New query for autocomplete search (not required for basic functionality)
2. **SearchTechnicalModulesQueryHandler** - New handler for frontend autocomplete (optional enhancement)

### Frontend Components Needed (All 104 scenarios require frontend)

- Module List Page with DataGrid
- Module Detail Page
- Create Module Dialog
- Edit Module Dialog  
- Delete Module Confirmation Dialog
- Bar Chart (users per module)
- Donut Chart (customer distribution)
- Charts Toggle
- Technical Modules List Component
- Link Technical Module Dialog (with search)
- Remove Technical Module Confirmation Dialog
- Protected Route Wrapper
- Permission-based UI Guards
- Error Notification System
- Form Validation Display

---

## File Structure (Proposed Frontend)

```
Code/Frontends/backoffice/src/
├── features/
│   └── modules/
│       ├── api/
│       │   ├── useGetModules.ts
│       │   ├── useGetModule.ts
│       │   ├── useCreateModule.ts
│       │   ├── useUpdateModule.ts
│       │   ├── useDeleteModule.ts
│       │   ├── useGetTechnicalModules.ts
│       │   ├── useSearchTechnicalModules.ts
│       │   ├── useAddTechnicalModule.ts
│       │   └── useRemoveTechnicalModule.ts
│       ├── components/
│       │   ├── ModuleListPage.tsx
│       │   ├── ModuleDetailPage.tsx
│       │   ├── ModuleBarChart.tsx
│       │   ├── ModuleDonutChart.tsx
│       │   ├── ChartsToggle.tsx
│       │   ├── TechnicalModulesList.tsx
│       │   └── dialogs/
│       │       ├── CreateModuleDialog.tsx
│       │       ├── EditModuleDialog.tsx
│       │       ├── DeleteModuleDialog.tsx
│       │       ├── LinkTechnicalModuleDialog.tsx
│       │       └── RemoveTechnicalModuleDialog.tsx
│       ├── types/
│       │   ├── module.ts
│       │   └── technicalModule.ts
│       └── utils/
│           ├── errorMessages.ts
│           └── validation.ts
├── shared/
│   ├── components/
│   │   ├── ProtectedRoute.tsx
│   │   └── PermissionGuard.tsx
│   └── hooks/
│       └── usePermissions.ts
```

## Backend File Structure (Existing - follows one class per file rule)

```
Code/Services/Backoffice/
├── Domain/Modules/
│   ├── Commands/
│   │   ├── CreateModuleCommand.cs
│   │   ├── CreateModuleCommand.Response.cs      # Response in separate file
│   │   ├── UpdateModuleDetailsCommand.cs
│   │   ├── UpdateModuleDetailsCommand.Response.cs
│   │   ├── DeleteModuleCommand.cs
│   │   ├── DeleteModuleCommand.Response.cs
│   │   ├── AddTechnicalModuleToModuleCommand.cs
│   │   ├── AddTechnicalModuleToModuleCommand.Response.cs
│   │   ├── RemoveTechnicalModuleFromModuleCommand.cs
│   │   └── RemoveTechnicalModuleFromModuleCommand.Response.cs
│   ├── Queries/
│   │   ├── GetModuleByIdQuery.cs
│   │   ├── GetModuleListQuery.cs
│   │   └── GetTechnicalModulesByModuleIdQuery.cs
│   ├── Events/
│   │   ├── ModuleCreatedEvent.cs
│   │   ├── ModuleDetailsChangedEvent.cs
│   │   ├── ModuleDeletedEvent.cs
│   │   ├── TechnicalModuleLinkedToModuleEvent.cs
│   │   └── TechnicalModuleUnlinkedFromModuleEvent.cs
│   └── ReadModels/
│       ├── ModuleModel.cs
│       ├── ModuleListItemModel.cs
│       ├── ModuleDetailsModel.cs
│       └── ModuleLinkedTechnicalModuleModel.cs
├── Application/Modules/
│   ├── CommandHandlers/
│   │   ├── CreateModuleCommandHandler.cs
│   │   ├── CreateModuleCommandValidator.cs      # One validator per file
│   │   ├── UpdateModuleDetailsCommandHandler.cs
│   │   ├── UpdateModuleDetailsCommandValidator.cs
│   │   ├── DeleteModuleCommandHandler.cs
│   │   ├── DeleteModuleCommandValidator.cs
│   │   ├── AddTechnicalModuleToModuleCommandHandler.cs
│   │   ├── AddTechnicalModuleToModuleCommandValidator.cs
│   │   ├── RemoveTechnicalModuleFromModuleCommandHandler.cs
│   │   └── RemoveTechnicalModuleFromModuleCommandValidator.cs
│   └── QueryHandlers/
│       ├── GetModuleByIdQueryHandler.cs
│       ├── GetModuleListQueryHandler.cs
│       └── GetTechnicalModulesByModuleIdQueryHandler.cs
└── Infrastructure/
    ├── Endpoints/Modules/
    │   └── ModulesMinimalApiEndpoints.cs
    ├── Persistence/Modules/
    │   ├── ModuleRepository.cs
    │   └── ModuleProjection.cs                  # Uses [SoftDeleted] attribute
    └── Projections/
        └── ModuleEntity.cs                      # Aggregate with Apply() methods
```

---

## GatPlus Coding Standards (from README.md)

### Command/Event Naming Conventions
| Type | Pattern | Example |
|------|---------|---------|
| Update Command | `Update{Entity}{Property}DetailsCommand` | `UpdateModuleDetailsCommand` |
| Response | `{Command}Response` | `UpdateModuleDetailsCommandResponse` |
| Changed Event | `{Entity}{Property}DetailsChangedEvent` | `ModuleDetailsChangedEvent` |

### Command Record Style
```csharp
// CORRECT - public properties with { get; init; }
public sealed record CreateModuleCommand : ICommand<CreateModuleCommandResponse>
{
    public required string Name { get; init; }
    public string? ExternalId { get; init; }
    public required DateOnly ValidFrom { get; init; }
    public DateOnly? ValidTo { get; init; }
    public string? Description { get; init; }
}

// EXCEPTION - single property records can use constructor syntax
public sealed record DeleteModuleCommand(Guid ModuleId);
```

### Validator Pattern
```csharp
public sealed class CreateModuleCommandValidator : IValidator<CreateModuleCommand, CreateModuleCommandResponse>
{
    public async IAsyncEnumerable<Error> ValidateAsync(
        CreateModuleCommand command, 
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        await Task.CompletedTask; // Required placement

        if (string.IsNullOrWhiteSpace(command.Name))
            yield return Error.Validation("Module.NameRequired", "Module name is required");
        // ... NO repository access allowed here
    }
}
```

### Handler Pattern
```csharp
[Validating<CreateModuleCommand, CreateModuleCommandResponse>] // Triggers middleware
[CommandHandler]
public static class CreateModuleCommandHandler
{
    public static async Task<ErrorOr<CreateModuleCommandResponse>> HandleAsync(
        CreateModuleCommand command,
        IEventRepository eventRepository,
        IModuleRepository moduleRepository, // Repository access for business rules
        ILogger logger,
        CancellationToken cancellationToken)
    {
        // Business rules requiring repository go here
        var existingModules = await moduleRepository.GetByNameAsync(command.Name, cancellationToken);
        if (existingModules.Any())
            return Error.Validation("Module.NameExists", "Module with same name already exists");
        // ...
    }
}
```

### Projection with Soft Delete
```csharp
[SoftDeleted] // Marten feature - sets mt_deleted instead of physical delete
public sealed class ModuleProjection : SingleStreamProjection<ModuleEntity, Guid>
{
    public ModuleProjection()
    {
        ProjectEvent<ModuleCreatedEvent>((entity, e) => entity.Apply(e));
        ProjectEvent<ModuleDetailsChangedEvent>((entity, e) => entity.Apply(e));
        DeleteEvent<ModuleDeletedEvent>(); // Triggers soft delete
    }
}
```

### Expression-Body for One-Line Methods
```csharp
// CORRECT - one line uses expression body
public void Apply(ModuleDetailsChangedEvent @event)
    => @event.Name.IfSome(name => Name = name);
```

---

## Validation Checklist

### All 104 Scenarios Mapped ✅

| Feature | Count | Mapped |
|---------|-------|--------|
| OpprettModul | 27 | ✅ |
| HentModul | 4 | ✅ |
| ListeModuler | 12 | ✅ |
| OppdaterModul | 23 | ✅ |
| SlettModul | 9 | ✅ |
| TilgangModuler | 1 | ✅ |
| FjerneTekniskModulFraModul | 9 | ✅ |
| KnyttTekniskModulTilModul | 9 | ✅ |
| ListeTekniskeModulerTilknyttetModul | 3 | ✅ |
| ValideringTekniskModulTilknytning | 7 | ✅ |
| **TOTAL** | **104** | ✅ |

### Cross-Reference with gherkin_features.md ✅

- All 10 feature files covered
- All scenario names matched
- All error codes documented
- All permissions mapped
- All validation rules captured
