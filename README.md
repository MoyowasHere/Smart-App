# SMART Patient App

## Project Overview

This patient-facing SMART on FHIR application was developed as part of the HL7 Break the Code Fall 2026 program.

The application allows patients to access their health information from the SMART Health IT R4 sandbox, view clinical observations, and share an encrypted International Patient Summary (IPS) through a SMART Health Link and QR code.

## Application Links

- Live application: https://moyowashere.github.io/Smart-App/
- Patient sign-in: https://moyowashere.github.io/Smart-App/launch.html
- Health check: https://moyowashere.github.io/Smart-App/health.html
- Source repository: https://github.com/MoyowasHere/Smart-App
- Final submission branch: `credential-final-from-main`

## Clinical Purpose

As a bedside nurse and graduate student in Health Informatics, I recognize the importance of accurate patient identification, understandable clinical information, and efficient health information exchange.

This application demonstrates how interoperability can support patient engagement, medication reconciliation, and continuity of care while potentially reducing repetitive manual data entry.

## Application Features

- SMART on FHIR patient authorization
- Patient demographic information
- Medical problems, allergies, medications, and immunizations
- Clinical observations
- International Patient Summary generation
- Encrypted SMART Health Link creation
- QR code-based health information sharing

## My Contributions

Building upon the original HL7 starter application, I used AI-assisted development to implement and test the following improvements.

### Patient Identification and Readability

- Made the patient's full name more prominent.
- Organized demographic information into clearly labeled rows.
- Capitalized gender information for readability.
- Displayed birth dates and observation dates using written-out months to reduce ambiguity between international date formats.

### Clinical Data Presentation

- Created a dedicated Latest available results section.
- Organized height, blood pressure, HDL, and LDL into clearly labeled rows.
- Displayed height, HDL, and LDL to one decimal place.
- Displayed blood pressure units as mmHg.
- Preserved original FHIR values and units in the generated IPS.
- Retained additional observations in a separate section.

### Clinical Terminology Improvements

During live testing, LDL and blood pressure initially appeared as Not recorded even though relevant observations were available.

The application was updated to recognize additional LOINC codes:

| Observation | Supported LOINC codes |
| --- | --- |
| Height | 8302-2 |
| Blood pressure panel | 85354-9, 55284-4 |
| Systolic blood pressure | 8480-6 |
| Diastolic blood pressure | 8462-4 |
| HDL cholesterol | 2085-9 |
| LDL cholesterol | 13457-7, 18262-6, 2089-1 |

These improvements demonstrate the importance of clinical terminology in accurately interpreting exchanged healthcare information.

### Clinical Safety Improvements

- Distinguished missing information from failed data retrieval.
- Displayed Not recorded when a relevant observation was unavailable.
- Displayed Unable to retrieve information when retrieval failed.
- Prevented IPS generation and sharing when required retrieval operations failed.
- Avoided combining independently recorded systolic and diastolic observations into an unsupported blood pressure pair.

## FHIR Resources

The application uses the following FHIR R4 resources:

| Resource | Purpose |
| --- | --- |
| Patient | Patient identity and demographics |
| Condition | Medical problems |
| AllergyIntolerance | Allergy information |
| MedicationRequest | Medication orders |
| Immunization | Vaccination records |
| Observation | Clinical measurements and laboratory results |
| Composition | Organization of the patient summary document |
| Bundle | Collection of resources within the IPS document |

Patient, Condition, AllergyIntolerance, MedicationRequest, Immunization, and Observation are retrieved from the FHIR server. Composition and Bundle are assembled by the application to create the patient summary.

## SMART on FHIR Authorization Workflow

The application uses a patient standalone SMART on FHIR launch.

1. The patient opens `launch.html`.
2. `FHIR.oauth2.authorize()` initiates the authorization process.
3. The issuer identifies the FHIR server and supports discovery of its authorization endpoints.
4. The client ID identifies the application to the authorization server.
5. Requested scopes define the patient context and requested read permissions.
6. The patient completes the sandbox authorization process.
7. The browser returns to the configured redirect URI.
8. `FHIR.oauth2.ready()` completes the authorization flow and provides an authorized FHIR client.
9. The application retrieves information for the authorized patient and displays the results.

The client ID identifies the application. It is not a client secret or an access token.

The access token authorizes permitted FHIR requests. Requested permissions remain subject to the authorization server's granted scopes.

## International Patient Summary and SMART Health Link

The sandbox does not implement `Patient/$summary`, so the application assembles an International Patient Summary in the browser.

When the patient selects Create health link:

1. The application uses clinical information retrieved from the FHIR server.
2. The information is organized into an IPS document Bundle.
3. The summary is encrypted.
4. The encrypted document is uploaded to the public SHL demonstration hosting service.
5. A SMART Health Link and QR code are generated.
6. A compatible viewer uses the link information to retrieve and decrypt the summary.

This demonstrates patient-mediated health information sharing and aligns with the Kill the Clipboard concept of reducing repetitive collection of patient information.

## Project Files

| File | Purpose |
| --- | --- |
| `index.html` | Application interface, OAuth redirect target, FHIR retrieval, clinical presentation, IPS generation, and SMART Health Link creation |
| `launch.html` | Patient standalone SMART authorization |
| `health.html` | Static hosting health check |
| `.nojekyll` | Allows GitHub Pages to serve files as-is |
| `README.md` | Project documentation and launch instructions |

## Deployment Instructions

The application is hosted using GitHub Pages.

1. Open the GitHub repository.
2. Navigate to Settings > Pages.
3. Under Build and deployment, select Deploy from a branch.
4. Select `credential-final-from-main`.
5. Select `/ (root)` as the publishing directory.
6. Save the settings.
7. Wait for GitHub Pages deployment to complete.
8. Open the published application.

## How to Test the Application

1. Open https://moyowashere.github.io/Smart-App/
2. Select Sign in.
3. Complete the SMART Health IT sandbox authorization process.
4. Select a synthetic patient, such as Abdul Koepp, if available.
5. Review patient demographics and clinical information.
6. Review the Latest available results section.
7. Select Create health link.
8. Scan the generated QR code using a compatible device.
9. Verify that the patient summary can be retrieved and viewed.
10. Sign out when finished.

Sandbox records and available observations may change over time.

## Testing and Validation

The final application was manually tested using synthetic patient information.

Successful live tests included:

- SMART patient authorization
- FHIR data retrieval
- Patient identity and date formatting
- Height, blood pressure, HDL, and LDL presentation
- SMART Health Link generation
- QR code scanning and summary retrieval on a separate mobile device

AI-assisted synthetic tests also covered:

- Missing and zero observation values
- Date formatting across time zones
- Blood pressure panel recognition
- Additional LDL terminology codes
- Retrieval failure handling
- Blocking sharing after retrieval failures
- Preservation of original FHIR observation values in the IPS

Hosting and QR generation were mocked during synthetic regression testing. Retrieval failure safeguards have not been independently validated through live failure testing.

## Responsible Data Handling and Limitations

This application is an educational prototype and is not intended for production clinical use.

- Only synthetic sandbox patient information should be used.
- Real patient information must not be submitted to the public demonstration hosting service.
- SMART Health Links and QR codes contain information needed to retrieve and decrypt the shared summary and should be protected from unauthorized access.
- Missing allergy information does not establish that a patient has no known allergies.
- FHIR searches currently retrieve only the first response page. Additional or newer records may exist on subsequent pages.
- Latest available results refers to the latest matching observations within the retrieved data.
- Medication and condition lists should not be interpreted as verified active clinical lists.
- The application has not undergone formal clinical validation, security certification, or IPS conformance testing.

## What I Learned

Through this project, I developed practical experience with:

- FHIR resources and clinical data relationships
- SMART on FHIR authorization
- FHIR API requests and JSON responses
- LOINC terminology and semantic interoperability
- Patient-centered clinical application design
- GitHub branching and deployment
- AI-assisted software development
- Application troubleshooting and functional testing
- International Patient Summary generation
- Encrypted health information sharing

This experience demonstrated that interoperability involves more than exchanging data. Information must also be accurately interpreted, meaningfully presented, and responsibly shared.

## Acknowledgments

This project builds upon the SMART Patient App starter repository provided through the HL7 Break the Code Fall 2026 program.

Original repository:
https://github.com/samoanGuy7/Smart-App

AI-assisted development was used to implement, troubleshoot, and test application improvements. The modifications were reviewed and manually tested as part of my learning experience.

## References

- [HL7 FHIR](https://hl7.org/fhir/)
- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [SHL Demo API](https://api.vaxx.link)
- [SMART Health Link Viewer](https://viewer.tcpdev.org/)
- [LOINC](https://loinc.org/)
