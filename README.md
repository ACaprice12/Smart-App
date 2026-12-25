# HeartWise — SMART on FHIR Heart Health App

**Live app:** (https://acaprice12.github.io/Smart-App/launch.html)  
**Repository:** https://github.com/ACaprice12/Smart-App)

HeartWise is a patient-facing SMART on FHIR application that helps patients review heart-health information already recorded in their electronic health record, understand selected measurements, and prepare to discuss prevention with a healthcare professional.

## 1. Purpose and intended users

HeartWise is intended for patients who want a more understandable view of selected heart-health information in their record.

**Problem addressed:** Relevant information—such as heart-related conditions, family history, medications, blood pressure, and cholesterol results—can be spread across different parts of a health record. HeartWise brings selected information together in one patient-centered view and provides plain-language education.

**What a patient can do:**

- Sign in through a SMART-enabled sandbox and view the patient record associated with that launch.
- Review patient demographics and active heart-related conditions.
- Review recorded family history of heart disease.
- Review active medication requests.
- See recent measurements and results, including height, weight, blood pressure, HDL, LDL, triglycerides, total cholesterol, diabetes diagnosis status, and smoking status.
- Complete an educational heart-health self-assessment.
- Read general information about blood pressure and cholesterol and practical prevention guidance.
- Create an encrypted International Patient Summary (IPS) SMART Health Link and QR code for sharing.

**What is beyond the starter app:** HeartWise adds a consolidated heart-health record view, filters for active heart-related conditions and active medication requests, recent-result selection and unit display, family-history presentation, an educational self-assessment, prevention content, and an IPS/SMART Health Link QR-sharing workflow.

The self-assessment is an educational checklist, not a validated clinical risk calculator or diagnosis.

### Launch instructions

Use the following steps to launch and demonstrate HeartWise.

1. **First URL to open:** Open the published HeartWise launch page: [https://acaprice12.github.io/Smart-App/launch.html](https://acaprice12.github.io/Smart-App/launch.html). This is the starting URL; do not open `index.html` directly because the app needs to complete SMART authorization first.
2. **Sandbox/launcher:** HeartWise automatically redirects to the **SMART Health IT FHIR R4 sandbox** at [https://launch.smarthealthit.org/](https://launch.smarthealthit.org/). Use the sandbox screen that opens from the HeartWise launch page and select a synthetic patient.
3. **Launch mode:** The app is configured for a **standalone patient launch**. The patient starts HeartWise independently, selects a patient in the sandbox, and authorizes the app. This is not an EHR-embedded launch.
4. **Public configuration values/settings:** No values need to be entered manually by the reviewer. They are configured in the public `launch.html` file:
   - FHIR version/server: SMART Health IT **R4**; the `iss` value (`sandboxIss`) is generated from the simulator launch options.
   - Client ID: `my_web_app`.
   - Redirect URI: `index.html` (the browser returns to the app's published GitHub Pages URL).
   - Requested scopes: `launch/patient`, `openid`, `fhirUser`, and patient read scopes for `Patient`, `AllergyIntolerance`, `Condition`, `MedicationRequest`, `Immunization`, `Observation`, and `FamilyMemberHistory`.
   - The app requests read access only; there are no write scopes or client secret to enter.
5. **Follow these steps in order:**
   1. Open the HeartWise launch URL in step 1.
   2. Wait for the redirect to the SMART Health IT R4 sandbox.
   3. Select a synthetic patient in the sandbox.
   4. Continue through the sandbox authorization screen and authorize the requested access.
   5. Wait for the sandbox to redirect back to HeartWise at `index.html`.
   6. Review the patient summary, including demographics, recorded heart-related conditions, family history, active medication requests, recent measurements/results, and educational content.
   7. Optionally select **Create health link** to generate the encrypted IPS SMART Health Link and QR code.
   8. When finished, select **Sign out** at the bottom of the HeartWise page. This clears the app's session storage and returns to the start page.
6. **What a successful launch should show:** The HeartWise page should load without an authorization error and display the selected patient's name and demographic information. The page should then show the available heart-health sections and recent results for that patient. Some sections may say that information is not recorded if the synthetic patient does not have those resources; this is not necessarily a launch failure. The **Create health link** feature should be available after the patient summary has loaded.

**Important:** Use synthetic sandbox patients only. The information shown depends on the patient selected and the permissions granted by the sandbox. A missing or unavailable record does not establish that the patient has no such history.


## 2. Application files and technology

| File | Purpose |
| --- | --- |
| `launch.html` | Starts the patient standalone SMART launch using `FHIR.oauth2.authorize()`. |
| `index.html` | OAuth redirect target and main HeartWise page. Completes SMART setup with `FHIR.oauth2.ready()`, reads FHIR data, renders the patient view, and creates the IPS/SMART Health Link. |
| `styles.css` | Shared page styling. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Tells GitHub Pages to serve the repository files as-is. |
| `README.md` | Project purpose, implementation, workflow, and demonstration notes. |

The app is built with HTML, CSS, and browser JavaScript. It uses the SMART on FHIR JavaScript client `fhirclient@3.0.1` from jsDelivr and QRCode.js for the QR code. It is hosted as static files on GitHub Pages; it does not use React, a build step, or an application backend.

## 3. FHIR sandbox and data retrieval

**Sandbox:** [SMART Health IT](https://launch.smarthealthit.org/)  
**FHIR version:** FHIR R4  
**FHIR server base URL (`iss`):** The app builds the simulator's R4 base URL in `launch.html` using the sandbox launch configuration and passes it to the SMART client as `iss`. The resulting URL has the form:

```text
https://launch.smarthealthit.org/v/r4/sim/<encoded-launch-options>/fhir
```

The app uses the sandbox's synthetic patient records. The patient context is obtained after authorization; the app does not choose a patient by hard-coding a Patient ID in its data queries.

### FHIR resources requested

| FHIR resource | How HeartWise uses it |
| --- | --- |
| `Patient` | Reads the launched patient and displays name, gender, birth date, and calculated age. |
| `Condition` | Finds active heart-related conditions for the problem list and active diabetes diagnoses for the diabetes status shown with recent results. |
| `FamilyMemberHistory` | Finds recorded family-member conditions related to heart disease and displays the relationship and condition. |
| `MedicationRequest` | Retrieves medication requests and displays those whose status is `active`. |
| `Observation` | Retrieves selected measurements and laboratory/social-history observations for the recent-results view and IPS. |
| `AllergyIntolerance` | Retrieves allergy/intolerance records for inclusion in the IPS. They are not currently displayed as a separate on-screen section. |
| `Immunization` | Retrieves immunization records for inclusion in the IPS. They are not currently displayed as a separate on-screen section. |

### How the resources are related and processed

The SMART launch supplies the patient context. HeartWise reads that Patient resource and uses its patient ID in patient-scoped FHIR searches. For example, the search helper requests resources using a query of this form:

```javascript
client.request(
  type + "?patient=" + encodeURIComponent(patientId) + "&_count=" + pageSize
);
```

The app also calls `client.patient.read()` to retrieve the Patient resource associated with the authorized launch. Observation results are checked against the launched patient and selected LOINC codes before they are displayed. The app selects the latest available observation for each supported measurement.

The observation codes currently used include:

- Height: `8302-2`
- Weight: `29463-7`
- Blood pressure panel: `85354-9`
- Systolic blood pressure: `8480-6`
- Diastolic blood pressure: `8462-4`
- HDL cholesterol: `2085-9`
- LDL cholesterol: `13457-7`
- Triglycerides: `2571-8`
- Total cholesterol: `2093-3`
- Smoking status: `72166-2`

Height and weight are converted to familiar display units when the source unit is supported. The IPS retains the original FHIR resources and measurement values.

### Code locations to show in the recording

- In `index.html`, show the `FHIR.oauth2.ready()` call and the `client.patient.read()` call near the start of the script.
- Show `loadSummary()`, which requests Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, Observation, and FamilyMemberHistory data.
- Show `search()` and `searchPatientObservations()`, which build patient-scoped queries and process the returned Bundle entries.
- Show `showResults()`, `renderHeartProblems()`, `renderFamilyHistory()`, and `renderMedications()`, which select and display the relevant information.
- Show `ipsBundle()` and `createHealthLink()` to explain the optional sharing workflow.

## 4. SMART on FHIR authorization workflow and settings

HeartWise uses a **patient standalone launch**. The user opens `launch.html`, which sends the browser to the SMART Health IT sandbox for authorization. After authorization, the sandbox redirects the browser to `index.html`. The SMART JavaScript client completes the authorization-code flow and makes an access token available for authorized FHIR requests.

### Launch type

This is a standalone patient launch, not an EHR-embedded launch. The user starts at `launch.html`. The app supplies the sandbox's FHIR server URL as `iss`; after the patient authorizes the app, the SMART launch response provides the patient context used by `client.patient.read()`.

### FHIR server base URL (`iss`) and SMART configuration discovery

The `iss` value identifies the FHIR R4 server. In `launch.html`, `sandboxIss` is constructed from the SMART Health IT simulator's R4 endpoint and encoded launch options. The SMART client uses the issuer/server URL to discover the server's SMART authorization endpoints and capabilities from its SMART configuration, rather than the app hard-coding authorization and token endpoint URLs.

### Client ID

The configured client ID is `my_web_app`. It identifies the registered/public client application to the authorization server. It is not a client secret and is not an access token. A client ID is visible in browser code for a public client; private credentials and access tokens must not be committed to the repository.

### Scopes

The `launch.html` scope string currently requests:

| Scope | Meaning and reason |
| --- | --- |
| `launch/patient` | Requests patient context for the standalone patient launch. |
| `openid` | Requests OpenID Connect authentication/identity information. |
| `fhirUser` | Requests the FHIR identity associated with the authenticated user. |
| `patient/Patient.read` | Allows the app to read the launched patient's demographics. |
| `patient/AllergyIntolerance.read` | Allows the app to retrieve allergy and intolerance records for the IPS. |
| `patient/Condition.read` | Allows the app to retrieve conditions for the heart-problem and diabetes displays and IPS. |
| `patient/MedicationRequest.read` | Allows the app to retrieve medication requests for the active-medication view and IPS. |
| `patient/Immunization.read` | Allows the app to retrieve immunization records for the IPS. |
| `patient/Observation.read` | Allows the app to retrieve measurements and results for the recent-results view and IPS. |
| `patient/FamilyMemberHistory.read` | Allows the app to retrieve family history for the heart-disease family-history view and IPS. |

These are the scopes the app requests. The authorization server determines which scopes are actually granted; granted access may be narrower than requested. The app must handle unavailable or denied data without presenting it as confirmed negative history.

### Redirect URI

The configured redirect is `index.html`. Because the launch page is hosted at the GitHub Pages project site, the browser returns to the app's `index.html` after authorization. The redirect URI must match the redirect URI allowed by the SMART client/sandbox configuration; a mismatch prevents the authorization flow from completing.

### Starting authorization: `FHIR.oauth2.authorize()`

The following is the authorization setup in `launch.html` (the scope list is shown in full):

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/FamilyMemberHistory.read",
  redirectUri: "index.html",
  iss: sandboxIss
});
```

This tells the SMART client which application is requesting access, which permissions it needs, where to return the browser, and which FHIR server is being used. The SDK redirects the browser to the sandbox authorization endpoint.

### Completing authorization: `FHIR.oauth2.ready()`

In `index.html`, the app calls:

```javascript
FHIR.oauth2.ready()
  .then(function (client) {
    return client.patient.read().then(function (patient) {
      showPatient(patient);
      return loadSummary(client, patient.id);
    });
  });
```

After the sandbox redirects back with the authorization response, the SDK processes the response, completes the authorization-code exchange at the token endpoint when needed, and prepares the client to make authorized FHIR requests. The app then reads the patient associated with the launch and uses that patient's ID to request the related resources. The access token is used by the SMART client when it sends authorized requests to the FHIR server; the app does not ask the patient to enter a token.

**End-to-end flow:** patient opens `launch.html` → `FHIR.oauth2.authorize()` sends the browser to the sandbox → patient authorizes the app → sandbox redirects to `index.html` with the authorization response → `FHIR.oauth2.ready()` completes client setup and token handling → `client.patient.read()` identifies the patient context → HeartWise makes patient-scoped FHIR reads and displays the results.

## 5. Accurate presentation, missing data, and limitations

HeartWise distinguishes a missing value from a confirmed negative finding:

- A missing measurement is displayed as **Not recorded**; it is not estimated or invented.
- If an Observation search fails, the page displays an error message rather than treating the failed request as an empty result.
- If no active heart-related conditions are returned, the page says none are listed in that patient record; it does not claim the patient has no heart disease.
- If no family history of heart disease is recorded, the page explicitly says this does not mean there is no family history.
- If medication data cannot be loaded, the page displays an error. If the search succeeds but no active medication requests are returned, it says none are listed.
- Diabetes status is based on active diabetes diagnoses found in the retrieved Condition records. If Condition retrieval fails, the page says the diagnosis status could not be loaded.
- Allergy and immunization records are retrieved for the IPS, but they do not currently have separate display panels in the main page.

**Current limitations:**

- The app is a learning/demo application using synthetic sandbox data, not a production clinical system.
- The sandbox may contain incomplete, inconsistent, or artificial records. A missing record does not prove that a condition, allergy, medication, immunization, or measurement is absent from the patient's real-world history.
- Searches request a limited page size (generally 20 records, 100 for medication requests and selected observation searches). The current helper processes the returned Bundle page and does not implement general pagination through every possible `Bundle.link[next]`; records beyond a server's returned page limit may not appear.
- The app displays only selected heart-related conditions and selected observation codes. It is not a complete chart viewer.
- Medication display is based on `MedicationRequest.status === "active"`; this does not independently verify whether a patient is taking a medication.
- The self-assessment is a simple educational checklist, not a validated risk score, diagnosis, or substitute for medical advice.
- The app is read-only with respect to FHIR resources. It does not create, update, or delete Patient, Condition, MedicationRequest, or Observation resources.
- A configured Observation ID is excluded from the IPS share payload to avoid including a duplicate result. This filter affects the generated share document only; it does not modify or delete the source FHIR record. Review this one-off filter before using the app with other datasets.

## 6. Responsible development and privacy

### Synthetic data

HeartWise connects to the SMART Health IT R4 sandbox and uses synthetic patient records for demonstration. The records are not real patient records and must not be interpreted as clinical information about an actual person. Do not enter real patient information into this public demo.

### Protecting credentials and tokens

The GitHub Pages app is a public browser-based client. Its client ID is a public identifier, not a password. No client secret, password, or access token belongs in the repository, README, screenshots, or submitted recording. The SMART client library handles the authorization response and access-token use in the browser. Do not copy token values into source code or share them in screenshots or console output. The app does not include a private backend credential.

### Appropriate use

HeartWise is for educational demonstration only. Its information may be incomplete or outdated and should be confirmed with a qualified healthcare professional. It does not diagnose, recommend treatment, replace clinical judgment, or provide emergency monitoring.

## 7. Optional feature: “Kill the Clipboard” / IPS and SMART Health Link

This feature applies because HeartWise is patient-facing and includes an IPS/QR-based sharing workflow.

When the user selects **Create health link**, the app:

1. Builds a FHIR R4 IPS document in the browser from the retrieved Patient, Condition, FamilyMemberHistory, AllergyIntolerance, MedicationRequest, Immunization, and Observation resources.
2. Organizes the document into sections for problems, family history, allergies and intolerances, medications, immunizations, vital signs, laboratory results, social history, and other observations.
3. Encrypts the IPS content in the browser using AES-256-GCM with a randomly generated encryption key.
4. Uploads the encrypted file to the public SHL demo API at [api.vaxx.link](https://api.vaxx.link).
5. Creates a SMART Health Link and displays a QR code and copyable viewer link. The link can be opened in the [SMART Health Link viewer](https://viewer.tcpdev.org/).

The patient can share the link or QR code with a receiving healthcare professional or service. The goal is to make a structured patient summary available for review, reducing the need to manually re-enter the same information or repeatedly collect it from the patient. The receiving system must still review and reconcile the information; sharing does not automatically import it into another EHR.

**What works now:** the app assembles the IPS, encrypts it, uploads the encrypted document to the demo hosting service, and displays a SMART Health Link/QR code.

**Limitations and future improvements:** this is a demonstration workflow using a public demo API and viewer, not a production exchange integration. The app does not confirm that a receiving EHR imports or reconciles the information. The summary can only include data successfully retrieved by the app and is subject to the resource and pagination limits described above. A receiving clinician should verify the information with the patient and source record.

## 8. Publish and run the app

The project is published with GitHub Pages from the `main` branch and repository root.

1. Keep the app files at the repository root.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then choose `main` and `/(root)`.
3. Open the patient sign-in page: [https://acaprice12.github.io/Smart-App/launch.html](https://acaprice12.github.io/Smart-App/launch.html).
4. Choose a synthetic patient in the SMART Health IT sandbox and authorize the app. The sandbox redirects to HeartWise after authorization.

| Page | URL |
| --- | --- |
| Patient sign-in | [launch.html](https://acaprice12.github.io/Smart-App/launch.html) |
| App after sign-in | [index.html](https://acaprice12.github.io/Smart-App/index.html) |
| Static hosting check | [health.html](https://acaprice12.github.io/Smart-App/health.html) |

## 9. Suggested recording walkthrough

Use the live app and your actual source code in the recording:

1. Introduce HeartWise: who it is for, the problem it addresses, and the main patient tasks.
2. Show the SMART Health IT R4 sandbox and explain that the patient data is synthetic.
3. Open `launch.html` and point out `sandboxIss`, `clientId`, requested scopes, `redirectUri`, and `FHIR.oauth2.authorize()`.
4. Explain the authorization redirect, authorization code, token exchange, and return to `index.html`.
5. In `index.html`, show `FHIR.oauth2.ready()`, `client.patient.read()`, `loadSummary()`, `search()`, and `searchPatientObservations()`.
6. Show the patient view and explain how Condition, FamilyMemberHistory, MedicationRequest, and Observation data are filtered and displayed. Mention that AllergyIntolerance and Immunization data are currently included in the IPS rather than separate page panels.
7. Demonstrate missing-data and error messages, and explain why missing information is not treated as a negative finding.
8. Demonstrate the heart-health self-assessment and explain that it is educational, not a validated clinical risk score.
9. Demonstrate **Create health link**, the generated QR code, and the encrypted IPS workflow. Explain what is shared and the current limitations.
10. Close with the synthetic-data, privacy, read-only, and other limitations.

---

**Project note:** HeartWise is a student/demo application. It is not intended for diagnosis, treatment decisions, or production clinical use.
