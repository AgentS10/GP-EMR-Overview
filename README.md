# GP EMR

GP EMR is a web-based electronic medical record and clinic management system
for small clinics, general practices and outpatient departments in Sri Lanka.
I designed and built it on my own. It covers the same clinical work as my
[GP Desktop](https://github.com/AgentS10/GP-Desktop-Overview) system, but runs
in the browser so that several staff can work at the same time on different
computers.

This repository is a showcase. It holds screenshots and a description of the
software. The source code is in a private repository, and I can give reviewers
read access on request.

All patient data in the screenshots is fictional. "Demo Sample Patient" was
entered for these screenshots, and the other names come from the system's
built-in demo data set.

## How it is used

The system runs on one computer at the clinic, and every other computer opens
it in a web browser over the clinic network. No internet connection is needed
for daily work. Reception registers the patient and gives a token number. A
nurse can record vital signs in the waiting room, and the NEWS2 score moves a
sick patient up the queue. The doctor writes the note, prescribes from the
pharmacy's stock and orders tests. The bill is then made from everything done
in the visit.

## Tech stack

- Backend: Java 17, Spring Boot 3.5, Spring Security with JWT and optional
  two-factor sign-in, Hibernate 6.6, Flyway database migrations, PostgreSQL 17
- Frontend: Next.js 15, React 19, TypeScript, React Query, Zustand, Tailwind CSS
- 3D foot and body diagrams in three.js, with models prepared in Blender
- HL7 FHIR R4 export (Patient, Observation, Condition and a full patient
  record), with SNOMED CT and LOINC codes
- An optional diabetic foot ulcer image classifier served by a small FastAPI
  service (research use only)
- A Windows installer that sets up PostgreSQL, the backend and the web app as
  services
- Tests: 376 backend tests, and over 6,000 automated checks of the clinical
  scores against the expected answers, run in GitHub Actions

The code base is about 48,000 lines of Java and 53,000 lines of TypeScript.

## Main features

**Patients and the clinic day**
- Registration with NIC, allergies, past illnesses, operations and medicines
  from other doctors
- Appointments with each doctor's free times, a token queue and a
  waiting-room display that calls tokens aloud
- Doctor timetables, visiting consultants and their fee shares

**Clinical records**
- SOAP notes with vitals, grouped investigations, templates and dictation
- Scores worked out from the note: BMI, eGFR (CKD-EPI), NEWS2 and 10-year
  heart risk (WHO 2019 chart and ACC/AHA ASCVD)
- Diabetes review with a recall list of patients due for checks
- Vaccinations with batch, site and the next dose due
- Clinical tools: dengue (Sri Lankan 2024 guideline), CURB-65, Centor,
  FeverPAIN, PHQ-9, GAD-7 and others

**Diabetic foot and wound care**
- Foot examination on a 3D foot: monofilament sites, pulses, ABI and TBI,
  deformity, skin and nails
- Ulcers marked on the model with Wagner and University of Texas grades,
  IWGDF/IDSA infection grade, WIfI and SINBAD scores
- IWGDF risk category and NICE NG19 referral advice shown as the exam is filled in
- Wound photos measured and compared visit to visit

**Prescribing, pharmacy and billing**
- Prescriptions from stock with allergy, drug interaction and drug-condition
  warnings
- Pharmacy stock by batch and expiry, counter sales and supplier purchases
- Lab orders with results and normal ranges, referral letters
- Bills from everything unbilled in the visit, part payments, daily cash
  summary and monthly reports

**Security and records**
- Role-based access for doctors, nurses, reception, billing and pharmacy
- Two-factor sign-in, screen lock and an audit trail of who opened which record
- Automatic backups with documents and photos, and one-click restore
- Privacy notice and patient record export under Sri Lanka's Personal Data
  Protection Act No. 9 of 2022

## Screenshots

### Dashboard and patients

| Doctor's dashboard | Patient list |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) | ![Patients](screenshots/02-patients.png) |

| Patient record | Appointments |
|---|---|
| ![Patient record](screenshots/03-patient-record.png) | ![Appointments](screenshots/04-appointments.png) |

### Consultation

| Clinical note | Prescriptions |
|---|---|
| ![Clinical notes](screenshots/06-clinical-notes.png) | ![Prescriptions](screenshots/07-prescriptions.png) |

| Lab orders | Referrals |
|---|---|
| ![Lab orders](screenshots/08-lab-orders.png) | ![Referrals](screenshots/09-referrals.png) |

### Diabetic foot examination

| Risk grade and NICE referral advice | Right foot ulcer and monofilament sites |
|---|---|
| ![Foot examination](screenshots/11-foot-examination.png) | ![Right foot ulcer](screenshots/11b-foot-right-ulcer.png) |

### Long-term care

| Vaccinations due | Diabetes recall list |
|---|---|
| ![Vaccinations](screenshots/10-vaccinations.png) | ![Diabetes recall](screenshots/12-diabetes-recall.png) |

### Billing, pharmacy and reports

| Billing (billing staff view) | Drug inventory |
|---|---|
| ![Billing](screenshots/13-billing.png) | ![Inventory](screenshots/14-inventory.png) |

| Reports | Clinical tools |
|---|---|
| ![Reports](screenshots/15-reports.png) | ![Clinical tools](screenshots/16-clinical-tools.png) |

## Author

M.S.M. Sajidh, BSc (Hons) Software Engineering
GitHub: [AgentS10](https://github.com/AgentS10)
