# El Roi Maternal

A patient-facing SMART on FHIR application that brings selected maternal-health and general health information into one readable view and supports sharing a portable summary with another care team. It runs as static files on GitHub Pages and connects to the SMART Health IT FHIR R4 sandbox, which is intended for synthetic patients only.

- **App:** https://rarrin24.github.io/Smart-App/launch.html
- **Repository:** https://github.com/Rarrin24/Smart-App
- **Brand:** Seen. Heard. Supported. — *Your Voice. Your Health. Your Follow-Up.*

Maternal mortality and racial disparities remain significant public health concerns in the United States. According to the CDC's National Center for Health Statistics, 649 maternal deaths occurred in 2024. The maternal mortality rate among non-Hispanic Black women was 44.8 deaths per 100,000 live births, compared with 14.2 among non-Hispanic White women (Hoyert, 2026). El Roi Maternal was developed to demonstrate how health information interoperability can help patients access and share available maternal health information across healthcare settings.

> **Demonstration only:** Use synthetic/test patients. This application is not a medical device, does not provide diagnoses or risk assessments, and is not approved for production use or real patient information. The generated document is IPS-inspired; formal HL7 IPS profile conformance has not been validated.

## Launch instructions

| Item | Value |
|---|---|
| First URL to open | `https://rarrin24.github.io/Smart-App/launch.html` |
| Sandbox / launcher | SMART Health IT Patient Browser and SMART Health IT R4 sandbox. The app supplies the launcher configuration. |
| Patient browser configuration | `config=r4` |
| Launch mode | Standalone patient launch (launch type, 3); select a patient in the Patient Browser, then complete SMART authorization. |
| Client ID | `my_web_app` (public client ID configured in `launch.html`) |
| Redirect URI | `https://rarrin24.github.io/Smart-App/index.html` |
| FHIR version | R4 |
| Requested scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |
| Settings to enter | None. The app constructs the sandbox issuer and supplies the authorization settings. |

Steps:

1. Open the first URL above in a modern browser with JavaScript enabled.
2. Select **Browse patients**. If the patient picker does not open, allow pop-ups for `rarrin24.github.io` and select the option again.
3. In the SMART Health IT Patient Browser, confirm the R4 configuration, choose a synthetic patient, and submit the selection.
4. The app receives the selected patient context and starts SMART authorization against the SMART Health IT R4 sandbox. Complete the authorization flow if prompted.
5. The browser returns to `index.html`. The app retrieves the authorized Patient record and the requested patient-specific resources.
6. Wait for the dashboard to finish loading. Review demographics, maternal vital signs, pregnancy information when available, and the health-summary sections.
7. To demonstrate portability, scroll to **Share My Summary**, review the disclosure, select the consent checkbox, and choose **Create SMART Health Link**. A viewer URL and QR code appear if the external demonstration service responds successfully.

**Success:** the El Roi Maternal dashboard displays the selected patient's demographics and the available summary sections. Pregnancy information appears only when relevant observations are returned. Empty or unavailable sections are identified as data not returned; they are not presented as proof that a condition or history is absent.

If authorization or loading fails, restart from the launch URL and select a patient again. The sandbox and the external Health Link service are dependencies and may occasionally be unavailable.

---

## Requirement 1: Working app and clear purpose

El Roi Maternal is a patient-facing maternal-health information and portability demonstration. Its intended user is a patient who wants a clearer view of selected health information documented in a connected electronic health record, particularly information that may help support maternal-care conversations and transitions between care settings.

The application builds on a basic SMART on FHIR patient-launch pattern by adding:

- A patient-selection workflow using the SMART Health IT Patient Browser.
- A maternal-health dashboard with patient demographics and selected vital signs.
- A pregnancy-information section based only on pregnancy-related observations actually returned by the record.
- A consolidated health summary covering conditions, allergies/intolerances, medication requests, immunizations, and observations.
- An IPS-inspired FHIR document Bundle and a consent-gated SMART Health Link demonstration.
- Patient-facing explanations for missing, unavailable, or incomplete data.

The application is hosted as static files on GitHub Pages. It uses browser-side JavaScript and does not require an application server or build step.

## Requirement 2: FHIR data retrieval and use

The application uses the SMART authorization context to identify the patient. It calls `client.patient.read()` to retrieve the authorized Patient resource, then searches the following resource types:

| FHIR resource | Search / relationship | How the app uses it |
|---|---|---|
| `Patient` | `client.patient.read()` using the SMART patient context | Displays name, date of birth, administrative gender, and calculated age when possible |
| `Condition` | `Condition?patient={id}&_count=100`; returned `subject` must reference the authorized Patient | Lists recorded medical conditions/problems |
| `AllergyIntolerance` | `AllergyIntolerance?patient={id}&_count=100`; returned `patient` must reference the authorized Patient | Lists recorded allergies and intolerances |
| `MedicationRequest` | `MedicationRequest?patient={id}&_count=100`; returned `subject` must reference the authorized Patient | Displays medication descriptions from the medication code or reference |
| `Immunization` | `Immunization?patient={id}&_count=100`; returned `patient` must reference the authorized Patient | Lists recorded immunizations |
| `Observation` | `Observation?patient={id}&_count=100`; returned `subject` must reference the authorized Patient | Displays selected vital signs, pregnancy-related observations, and other observations |

The app checks the returned resource type and patient reference before including a resource in the dashboard. It follows FHIR Bundle `next` links only when the next URL remains on the authenticated FHIR server. It deduplicates resources and limits pagination to 20 pages per resource search; if that limit or a pagination problem is reached, the summary is marked potentially incomplete.

### Observation handling

The dashboard recognizes selected LOINC codes for blood pressure, systolic and diastolic blood pressure, heart rate, weight, oxygen saturation, and body temperature. It uses the latest available coded observation for each displayed measurement. Blood pressure can be assembled from a panel's systolic/diastolic components or from separate systolic and diastolic observations.

A limited set of pregnancy-related observations is identified using selected LOINC codes and documented descriptions. The app does not infer pregnancy status from demographics or from the absence of observations.

### Relationships and document assembly

The authorized Patient is the subject of the displayed summary. Patient-linked clinical resources are checked against that Patient ID before display or inclusion in the generated document. For the shareable document, the app creates a FHIR `Bundle` of type `document` with a `Composition`, a Patient entry, and sections populated from the available source resources. Empty clinical sections are omitted.

The sandbox does not provide the app with a `Patient/$summary` workflow; the browser assembles the summary from the individual FHIR resource searches.

## Requirement 3: SMART workflow and settings

The app uses the JavaScript SMART on FHIR client library **fhirclient 3.0.1**, loaded from jsDelivr:

`https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js`

The root `launch.html` file:

1. Opens the SMART Health IT Patient Browser with the R4 configuration.
2. Receives the selected patient ID through a `postMessage` event and checks that the message came from the expected patient-browser origin.
3. Constructs a SMART Health IT R4 simulator issuer for the selected patient.
4. Calls `FHIR.oauth2.authorize()` with the configured client ID, requested read scopes, and GitHub Pages redirect URI.

The `index.html` file calls `FHIR.oauth2.ready()` after the authorization redirect, obtains the authorized patient context, and loads the Patient and summary resources. The app requests read-only scopes for the resources it uses. It does not request create, update, or delete permissions.

The patient selection is a standalone patient launch. The patient picker and SMART sandbox are external services; the application itself is hosted on GitHub Pages.

**Important file note:** The reviewer-facing entry point is the root-level `launch.html` linked from the application. The repository also contains `launch/launch.html`; use the root launch URL documented above for this demo.

### SMART launch flow

```mermaid
flowchart TD
  A[Open launch.html] --> B[Browse synthetic patients]
  B --> C[Select and submit patient]
  C --> D[launch.html starts SMART authorization]
  D --> E[SMART Health IT R4 authorization]
  E --> F[Redirect to index.html]
  F --> G[FHIR.oauth2.ready obtains authorized client]
  G --> H[Read Patient and patient-linked resources]
  H --> I[Render El Roi Maternal dashboard]
  I --> J[Optional consent-gated SMART Health Link]
```

## Requirement 4: Accurate and understandable information

The interface groups returned information into patient demographics, maternal vital signs, pregnancy information, and a general health summary. Measurements include available units and dates. The app presents recorded values without interpreting them as diagnoses or risk scores.

The app communicates limitations in several ways:

- Missing demographic values are shown as not recorded.
- Empty resource searches are described as information not returned, not proof that a condition or history is absent.
- Failed or incomplete searches produce visible status messages.
- Pregnancy information is displayed only when relevant observations are returned.
- The interface explains that maternal measurements are not diagnoses or risk assessments.
- The generated document is explicitly labelled IPS-inspired and not validated against HL7 IPS profiles.

The summary is a view of the data returned by the connected server. It may not represent the patient's complete or most current health history.

## Requirement 5: Responsible development

### Synthetic data

This project is intended for demonstration and evaluation using synthetic/test patients from the SMART Health IT R4 sandbox. Do not use real patient information in the public demo. Synthetic records may be incomplete or may not contain every resource needed to populate every dashboard section.

### Privacy and security

- The app uses SMART authorization and requests read-only access to the patient resources it displays.
- The app checks patient references and rejects resources that do not explicitly belong to the authorized Patient.
- FHIR pagination is restricted to the authenticated server origin and base path before following a `next` link.
- No application-specific backend or database is deployed with the static GitHub Pages app.
- The repository's public launch configuration contains a demo client ID and public redirect URI; it must not contain client secrets or bearer tokens.

### SMART Health Link demonstration limitations

Creating a link requires explicit user consent in the interface. The app encrypts the generated FHIR document using AES-256-GCM through the `jose` library, uploads the encrypted document to the public demonstration service at `api.vaxx.link`, and creates a SMART Health Link payload with a viewer URL and QR code.

The current implementation places the decryption key in the shareable link. Therefore, anyone who obtains the complete link may be able to decrypt and view the document. The app does not set a passcode or expiration, and the external demo service's retention and default access controls have not been independently verified. Do not use this workflow to share real patient information.

### Known implementation limitations

- The generated FHIR document is IPS-inspired but has not been validated against the formal HL7 IPS profiles; do not describe it as a conformant IPS.
- `Encounter` is not currently requested or displayed.
- The application is read-only and does not write data back to the FHIR server.
- The summary depends on what the sandbox returns; missing resources and incomplete synthetic data can affect what is displayed.
- The external SMART Health Link demonstration service is a dependency and may be unavailable.
- This is an educational prototype, not a production clinical application.

## Requirement 6: “Kill the Clipboard” feature

**Applicable.** El Roi Maternal demonstrates the goals of the CMS "Kill the Clipboard" initiative by providing patients with a way to access, organize, and share available health information electronically rather than relying solely on manually completing medical history forms when transitioning between healthcare settings.

---

## Technology

- HTML, CSS, and browser-side JavaScript
- GitHub Pages static hosting
- SMART on FHIR / OAuth 2.0 patient launch
- FHIR R4
- `fhirclient` 3.0.1
- LOINC-coded Observation selection
- `jose` 4.15.5 for document encryption
- `qrcodejs` 1.0.0 for QR-code display
- SMART Health Link demonstration service

## Repository structure

| File / directory | Purpose |
|---|---|
| `index.html` | Patient dashboard, FHIR retrieval, summary rendering, document assembly, and sharing workflow |
| `launch.html` | Reviewer-facing patient selection and SMART authorization entry point |
| `launch/launch.html` | Additional nested launch file; not the documented reviewer entry point |
| `health.html` | Static hosting smoke-check page |
| `.nojekyll` | GitHub Pages publishing support |
| `README.md` | Project and reviewer launch documentation |

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4 specification](https://hl7.org/fhir/R4/)
- [HL7 International Patient Summary (IPS) Implementation Guide](https://hl7.org/fhir/uv/ips/)
- [SMART Health Cards and Links Implementation Guide](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
- [SMART Health IT App Launcher](https://launch.smarthealthit.org/)
- [SMART Health IT Patient Browser](https://patient-browser.smarthealthit.org/)
- [fhirclient JavaScript library](https://github.com/smart-on-fhir/client-js)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [Maternal Mortality Rates in the United States](https://www.cdc.gov/nchs/data/hestat/hestat113.htm)


*El Roi Maternal — Seen. Heard. Supported.*
