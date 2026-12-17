# CoreSTI (Sexual Health Panel) — Supplier Guidance

> **Status: Work in progress.** This guidance describes the CoreSTI integration between
> HomeTest and the supplier. Sections marked **[TBD]**
> require further clinical and operational input before supplier onboarding for
> CoreSTI tests.

## Overview

| | |
|---|---|
| **Test name** | CoreSTI (a sexual health panel consisting of HIV, Syphilis, Gonorrhoea and Chlamydia) |
| **SNOMED CT codes** | See SNOMED Codes section below, each component of the test has it's own SNOMED code |
| **Order path** | Consumer-initiated (patient self-order via HomeTest platform) |
| **Clinical management** | Supplier responsibility |

---

## SNOMED Codes

CoreSTI orders are formed of a 'Bundle' of ServiceRequests and Specimens, with a ServiceRequest for each test, and then additionally a Specimen to identify which body site swabs should be included in the kit.

### HIV

The HIV test component of the CoreSTI kit is identified using the code _`31676001` — HIV antigen test_, which is the same as for the 'standalone' HIV test.

HIV testing uses a blood sample, and so a reference to the 'Capillary Blood' Specimen is also included within the ServiceRequest.

The blood sample is identified using _`122554006` - Capillary blood specimen_ within the Specimen object.

### Syphilis

The Syphilis test component can be identified using two different SNOMED codes, depending on whether the patient tells HomeTest that they have had Syphilis before.

An EIA (enzyme immunoassays) test is used for patients who haven't previous had a Syphilis infection. _`374971000119102` - Syphilis antibody screen EIA_ is used for this.

An RPR (rapid plasma reagin) test is used where patients inform HomeTest that they have previously had a Syphilis infection. _`19869000` - Rapid plasma reagin test_ is used for this.

Like HIV, Spyhilis is also tested using a blood sample, and so a reference to the 'Capillary Blood' Specimen is included in the Syphilis ServiceRequest, with the code _`122554006` - Capillary blood specimen_.

### Gonorrhoea

The Gonorrhoea test component of the CoreSTI kit is identified using the code _`398381009` — Neisseria gonorrhoeae nucleic acid assay_.

Gonorrhoea can be tested for a number of different locations (sites) on the body, and these are identified using the 'Specimen' references within the ServiceRequest.

For patients with a vagina, a vaginal swab will be requested using the code _`258520000` - Vaginal swab_.

For patients with a penis, a urine sample is requested using the code _`122575003` - Urine specimen_.

Some patients will also be sent swabs for additional sites, depending on the answers they give during the HomeTest ordering journey. These additional swabs are for a throat swab and an anal swap.

Throat swabs are identified using the code _`258529004` - Throat swab_.

Anal swaps are identified using the code _`258527002` - Anal swab_.

### Chlamydia

The Chlamydia component of the CoreSTI kit is identified using the code _`442487003` - Screening for Chlamydia trachomatis_.

As for Gonorrhoea, Chlamydia can be tested at a number of different sites.
These are identified using `Specimen` references in the `ServiceRequest`.

For patients with a vagina, a vaginal swab will be requested using the code _`258520000` - Vaginal swab_.

For patients with a penis, a urine sample is requested using the code _`122575003` - Urine specimen_.

Some patients will also be sent swabs for additional sites, depending on the answers they give during the HomeTest ordering journey. These additional swabs are for a throat swab and an anal swap.

Throat swabs are identified using the code _`258529004` - Throat swab_.

Anal swaps are identified using the code _`258527002` - Anal swab_.

### Summary

| Test Component| ServiceRequest SNOMED Code | Related Specimen Code(s) |
|---|---|---|
| HIV| `31676001` — HIV antigen test | `122554006` - Capillary blood specimen |
| Syphilis | `374971000119102` - Syphilis antibody screen EIA <br> **OR** <br> `19869000` - Rapid plasma reagin test | `122554006` - Capillary blood specimen |
| Gonorrhoea | `398381009` -  Neisseria gonorrhoeae nucleic acid assay| `258520000` - Vaginal swab<br>`122575003` - Urine specimen<br>`258529004` - Throat swab<br>`258527002` - Anal swab |
| Chlamydia  | `442487003` - Screening for Chlamydia trachomatis | `258520000` - Vaginal swab<br>`122575003` - Urine specimen<br>`258529004` - Throat swab<br>`258527002` - Anal swab |

---

## Mandatory fields (beyond base spec)

The general supplier API schema requirements still apply. The following
additional requirements apply specifically to PSA orders and do not make these
fields mandatory for other test types.

### `Patient.telecom`

Suppliers are responsible for all clinical management of CoreSTI test orders. This includes contacting the patient to deliver results, providing appropriate clinical advice, and referring where required. Patient contact details are therefore essential.

**Requirements:**

- `telecom` **must** be present with a minimum of one entry
- One entry **must** have `system: "phone"` with a valid UK phone number
- One entry **may** have `system: "email"` with a valid email address (optional)

```json
"telecom": [
  {
    "system": "phone",
    "value": "+447700900123",
    "use": "mobile"
  }
]
```

### `Specimen` — specimen collection method

For CoreSTI orders sent as a transaction Bundle, the `Specimen` types that are expected to be used **must** be
present in `ServiceRequest.specimen`. Suppliers must use it to determine the kit variant.

Specimens are referred to by references within the `ServiceRequest` for each test.
The 'Specimen' is primarily identified using the `Specimen.code` field within the Specimen object. The `Specimen.bodySite` field is also included to give additional confirmation.

```json
"collection": {
          "bodySite": {
            "coding": [
              {
                "code": "368209003",
                "display": "Capillary",
                "system": "http://snomed.info/sct"
              }
            ]
          }
        },
        "type": {
          "coding": [
            {
              "code": "122554006",
              "display": "Capillary blood specimen",
              "system": "http://snomed.info/sct"
            }
          ],
          "text": "Capillary blood specimen"
        },
```

---

## Supplier responsibilities

| Responsibility | Supplier | HomeTest platform | Requesting clinician |
|---|---|---|---|
| Eligibility / quota checking | ✅ (via 409 response) | | |
| Kit configuration | | ✅ | |
| Kit dispatch | ✅ | | |
| Sample receipt and processing | ✅ | | |
| Patient notification of result | ✅ | | |
| Clinical advice and onward referral | ✅ | | |
| Result submission (`/results`) | ✅ | | |

---

## Order flow

1. HomeTest platform sends a pre-submission eligibility check with a transaction `Bundle` containing four `draft` `FHIRServiceRequest` objects, appropriate `Specimen`, and `Patient` and `Organisation` objects ; supplier validates eligibility and quota rules and returns `409` with an appropriate `OperationOutcome` if the order cannot proceed
2. HomeTest platform sends `POST /order` with the same transaction `Bundle`; if a pre-submission check was performed and the order matches, the supplier must accept it — `400`/`409` responses are not expected at this stage unless no pre-submission check was performed or a technical error occurs
3. On acceptance, supplier dispatches the kit to the address in `Patient.address`
4. Supplier posts status updates via the task endpoint as the order progresses
5. Supplier contacts the patient directly to deliver results and provide clinical support
6. After notifying the patient, supplier submits a `Bundle` containing `Observation` objects for all of the requested tests and specimens via `POST /results` to make results available to HomeTest. Results are made available in a single Bundle, known as an 'episode'.

---

## Result requirements

**TBD** - The initial prposal is to submit a `Bundle` containing `Observation` results for all tests and specimens, and using `Commuinication` in the same way as for HIV.

## Business rule errors (409 responses)

Suppliers must return a `409 Conflict` with a `FHIROperationOutcome` for the following conditions:

| `details.text` | Condition |
|---|---|
| `individual_quota_used` | Patient has already used their test allocation for this period |
| `local_quota_exceeded` | Local authority quota has been exhausted |
| `out_of_stock` | Kit variant required is not currently available |
| `not_eligible` | Patient does not meet local eligibility criteria |
| `test_not_available` | Test type not available from this supplier |
| `suspected_fraud` | Order flagged for manual review |

See [supplier-api-spec-v2.yaml](../../schemas/supplier-api-spec-v2.yaml) for the full `409` response schema and examples.
