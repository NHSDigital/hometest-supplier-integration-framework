# PSA (Prostate-Specific Antigen) — Supplier Guidance

> **Status: Work in progress.** This guidance describes the PSA integration between
> the requesting clinician, HomeTest, and the supplier. Sections marked **[TBD]**
> require further clinical and operational input before supplier onboarding for
> PSA tests.

## Overview

| | |
|---|---|
| **Test name** | Measurement of prostate-specific antigen |
| **SNOMED CT code** | `63476009` — Measurement of prostate specific antigen |
| **Order path** | Clinician-initiated (acute/EPR via HomeTest acute consumer API) |
| **Clinical management** | Requesting clinician's responsibility — **not the supplier** |

---

## Key difference from consumer-initiated tests

PSA orders originate from a clinician in an acute or primary care setting via their EPR system. The requesting clinician retains full clinical management responsibility, including result interpretation, patient notification, and onward referral.

**Suppliers do not contact the patient.** Suppliers dispatch the kit, process the sample, and submit results. All clinical interaction is handled outside of the supplier's scope.

---

## Mandatory fields (beyond base spec)

The general supplier API schema requirements still apply. The following
additional requirements apply specifically to PSA orders and do not make these
fields mandatory for other test types.

### `Patient.gender`

`gender` **must** be present on PSA orders and is sourced from the requesting
clinician's EPR. In a transaction Bundle, it belongs on the separate `Patient`
entry; in a standalone ServiceRequest, it belongs on the contained Patient.

### `Patient.birthDate`

`birthDate` **must** be present for PSA orders and is sourced from the requesting
clinician's EPR. In a transaction Bundle, it belongs on the separate `Patient`
entry.

### `ServiceRequest.orderDetail` — specimen collection method

For PSA orders sent as a transaction Bundle, the collection method **must** be
present in `ServiceRequest.orderDetail`. Suppliers must use it to determine the
kit variant.

The coding system is
`https://hometest.service.nhs.uk/fhir/CodeSystem/specimen-collection-method`.
These are HomeTest code values, not SNOMED CT codes.

| Code | Display |
|---|---|
| `fingerprick` | Fingerprick capillary blood collection |
| `transdermal` | Transdermal capillary blood collection |

```json
"orderDetail": [
  {
    "coding": [
      {
        "system": "https://hometest.service.nhs.uk/fhir/CodeSystem/specimen-collection-method",
        "code": "fingerprick",
        "display": "Fingerprick capillary blood collection"
      }
    ]
  }
]
```

---

## Supplier responsibilities

| Responsibility | Supplier | HomeTest platform | Requesting clinician |
|---|---|---|---|
| Kit dispatch | ✅ | | |
| Sample receipt and processing | ✅ | | |
| Result submission (`/results`) | ✅ | | |
| Patient notification of result | | | ✅ |
| Clinical advice and onward referral | | | ✅ |
| Eligibility / quota checking | **[TBD]** | | |

---

## Order flow

The main integration flow is clinician/EPR to HomeTest to supplier, with
results routed back to the requesting clinician. Detailed status update
expectations remain **[TBD]**.

1. The clinician submits a PSA order from their EPR to the HomeTest acute consumer API.
2. HomeTest validates the order, schedules dispatch, and sends `POST /order` to the supplier.
3. The supplier dispatches the kit to the address in the separate `Patient` entry in the
   transaction Bundle, referenced by `ServiceRequest.subject`.
4. The supplier posts status updates via the task endpoint as the order progresses.
5. When the result is available, the supplier submits an `Observation` via `POST /results`.
6. HomeTest routes the result back to the requesting clinician's EPR. **The supplier does not contact the patient.**

---

## Order status updates

For an acute status update, include a Patient in `Task.contained` and refer to
it in `Task.for.reference` using `#` followed by the Patient's `id`. Include
the NHS number and date of birth; both must match the patient on the order.
The supplier does not need HomeTest's patient GUID for this representation.

See the [acute dispatched Task example](../../examples/fhir/psa/reference/task_update_dispatched.example.json).
Existing HIV status updates can continue to use a `Patient/<guid>` reference.

---

## Result requirements

PSA is a **quantitative** test — the result is a numeric concentration value, not a coded qualitative finding. Suppliers must use `valueQuantity`, not `valueCodeableConcept`.

Results must be submitted as a `FHIRObservation` and must include:

- `basedOn` referencing the originating `ServiceRequest`
- `status: "final"` for confirmed results
- `code` using SNOMED CT (`63476009` — Measurement of prostate specific antigen)
- `valueQuantity` with the measured PSA concentration in ng/mL (see below)
- `referenceRange` (see below)
- `interpretation` indicating whether the value is within or outside the normal range

### `valueQuantity`

```json
"valueQuantity": {
  "value": 4.2,
  "unit": "ng/mL",
  "system": "http://unitsofmeasure.org",
  "code": "ng/mL"
}
```

- `system` must be `http://unitsofmeasure.org` (UCUM)
- `code` must be `ng/mL`

### `referenceRange`

PSA reference ranges are age-dependent. Suppliers must provide at least one `referenceRange` entry. Where age-adjusted ranges are applied, each band should be a separate entry with the applicable age described in the `text` field.

```json
"referenceRange": [
  {
    "low":  { "value": 0,   "unit": "ng/mL", "system": "http://unitsofmeasure.org", "code": "ng/mL" },
    "high": { "value": 4.0, "unit": "ng/mL", "system": "http://unitsofmeasure.org", "code": "ng/mL" },
    "type": {
      "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/referencerange-meaning", "code": "normal", "display": "Normal Range" }]
    },
    "text": "Normal range for adult males (age-adjusted ranges may apply)"
  }
]
```

**[TBD: confirm whether a standard NHS age-adjusted PSA reference range table should be mandated, or whether suppliers use their own laboratory reference ranges.]**

### `interpretation`

Use codes from `http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation`:

| Code | Display | Meaning |
|---|---|---|
| `N` | Normal | Value within reference range |
| `H` | High | Value above upper reference range |
| `HH` | Critical high | Value significantly above upper reference range — urgent clinical review required |

---

## Business rule errors (409 responses)

**[TBD: confirm which 409 business rule conditions apply to clinician-initiated PSA orders. Individual quota and local quota rules may not apply in the same way as consumer-initiated tests.]**

See [supplier-api-spec-v2.yaml](../../schemas/supplier-api-spec-v2.yaml) for the full `409` response schema and examples.
