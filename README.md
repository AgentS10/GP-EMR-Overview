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
  record with its documents and photos), with SNOMED CT and LOINC codes
- Live updates between the clinic's computers (server-sent events), with
  protection against two computers saving over each other's changes
- An optional diabetic foot ulcer image classifier served by a small FastAPI
  service (research use only)
- A Windows installer that sets up PostgreSQL, the backend and the web app as
  services
- Tests: 433 backend tests, and over 6,000 automated checks of the clinical
  scores against the expected answers, run in GitHub Actions

The code base is about 62,000 lines of Java and 60,000 lines of TypeScript.

## Main features

**Patients and the clinic day**
- Registration with NIC, allergies, past illnesses, operations and medicines
  from other doctors
- Appointments with each doctor's free times, a token queue and a
  waiting-room display that calls tokens aloud
- Doctor timetables, visiting consultants and their fee shares
- Each patient's appointment history: how every visit ended, the next one
  booked from there, printed
- A check-in at reception appears on the doctor's screen in about half a
  second; a record changed on two computers at once is caught, not overwritten
- Tasks for the team: a job for one staff login or anyone ("phone the lab about
  the FBC report by Friday"), about a patient if needed, with a date or marked
  urgent; each login sees what is due for them, and done tasks keep who did
  them, when and what was done

**Clinical records**
- SOAP notes with vitals, grouped investigations, templates and dictation
- Scores worked out from the note: BMI, eGFR (CKD-EPI), NEWS2 and 10-year
  heart risk (WHO 2019 chart and ACC/AHA ASCVD)
- Diabetes review with a recall list of patients due for checks
- Patient lists by condition or medicine ("hypertension" and "HTN" find the
  same patients), narrowed by age, sex and last visit, each patient shown with
  why they are on the list; printed, saved as Excel or given one reminder
- Blood tests due for medicines: kidney function for metformin, potassium for
  an ACE inhibitor, INR for warfarin and others for twelve medicine groups, at
  the NHS Specialist Pharmacy Service intervals, with a list of everyone due
- Vaccinations with batch, site and the next dose due
- Clinical tools: dengue (Sri Lankan 2024 guideline), CURB-65, Centor,
  FeverPAIN, PHQ-9, GAD-7 and others

**Diabetic foot and wound care**
- Foot examination on a 3D foot: monofilament sites, pulses, ABI and TBI,
  deformity, skin and nails
- Ulcers marked on the model with Wagner and University of Texas grades,
  IWGDF/IDSA infection grade, WIfI and SINBAD scores
- IWGDF risk category and NICE NG19 referral advice shown as the exam is filled in
- Wounds painted on the 3D foot: the wound's area and its tissue (black,
  slough, granulation, new skin, pus), measured along the skin in cm² and
  length x width
- Wound photos measured and compared visit to visit, with a healing chart for
  each wound that flags one not halved in four weeks
- Dressing visits: the dressings used, what came from stock goes onto the
  patient's next bill, and a reminder for the next dressing

**Prescribing, pharmacy and billing**
- Prescriptions from stock with allergy, drug interaction and drug-condition
  warnings
- Pharmacy stock by batch and expiry, counter sales and supplier purchases
- Lab orders with results and normal ranges, referral letters
- Bills from everything unbilled in the visit, part payments, daily cash
  summary and monthly reports
- Reports, bills, stock and the patient list saved as Excel files

**Security and records**
- Role-based access for doctors, nurses, reception, billing and pharmacy, and
  each staff login limited action by action if needed (for example, book but
  not delete appointments); the server refuses whatever was taken away
- Two-factor sign-in, screen lock, sign-in that ends after a set number of
  hours, and the long-lived sign-in token kept out of reach of page scripts
- A sealed audit trail of who opened, printed or changed which record, which
  shows if an entry was altered or removed, and a security page for the owner
- Automatic backups with documents and photos, and one-click restore
- Privacy notice and patient record export under Sri Lanka's Personal Data
  Protection Act No. 9 of 2022

**Day to day**
- Each staff member arranges their own dashboard
- Every list's columns can be moved, widened, hidden and reset, and each
  computer keeps its own layout
- Dates written the clinic's way, and Sinhala and Tamil letters that look the
  same on every computer (the fonts come with the system)

## Screenshots

### Dashboard and patients

| Doctor's dashboard | Patient list |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) | ![Patients](screenshots/02-patients.png) |

| Patient record | Appointments |
|---|---|
| ![Patient record](screenshots/03-patient-record.png) | ![Appointments](screenshots/04-appointments.png) |

| One patient's appointment history | Arranging your own dashboard |
|---|---|
| ![Appointment history](screenshots/22-appointment-history.png) | ![Dashboard arrange](screenshots/21-dashboard-arrange.png) |

| Tasks for the team | Patient list by condition |
|---|---|
| ![Tasks](screenshots/23-tasks.png) | ![Patient lists](screenshots/24-patient-lists.png) |

Any list's columns can be rearranged; right-click the headings to hide, fit or
reset them.

![Arranging a list's columns](screenshots/26-arrange-columns.png)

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

A wound painted on the foot: the wound area first, then the tissue inside it,
measured as it is painted.

![Wound painted on the 3D foot](screenshots/17-painted-wound.png)

### Wound care

| Healing chart for each wound | Dressing visit |
|---|---|
| ![Healing charts](screenshots/18-healing-charts.png) | ![Dressing visit](screenshots/19-dressing-visit.png) |

### Long-term care

| Vaccinations due | Diabetes recall list |
|---|---|
| ![Vaccinations](screenshots/10-vaccinations.png) | ![Diabetes recall](screenshots/12-diabetes-recall.png) |

Blood tests a patient's medicines need: what for, how often, when last done,
the result and when next due.

![Medicine monitoring](screenshots/25-medicine-monitoring.png)

### Billing, pharmacy and reports

| Billing (billing staff view) | Drug inventory |
|---|---|
| ![Billing](screenshots/13-billing.png) | ![Inventory](screenshots/14-inventory.png) |

| Reports | Clinical tools |
|---|---|
| ![Reports](screenshots/15-reports.png) | ![Clinical tools](screenshots/16-clinical-tools.png) |

### Staff permissions

What one staff login can do, action by action, starting from a ready-made set
such as Receptionist, Nurse or Cashier.

![Staff permissions](screenshots/20-staff-permissions.png)

## Interactive 3D diagrams

The doctor can mark findings straight onto 3D models during the examination.
Clicking a part (or choosing it from the list) opens a short list of findings
for that part, such as tenderness or guarding for an abdominal region, or
decay or a filling for a tooth. Marked findings are saved to the patient's
record. The models can be turned and zoomed, and
each has fixed views (front, back, sides).

| Abdomen, nine regions | Teeth, FDI dental chart |
|---|---|
| ![Abdomen](screenshots/diagrams/d01-abdomen.png) | ![Teeth](screenshots/diagrams/d07-teeth.png) |

| Skeleton, every bone by name | Hand, each finger segment |
|---|---|
| ![Skeleton](screenshots/diagrams/d08-skeleton.png) | ![Right hand](screenshots/diagrams/d06-right-hand.png) |

| Eyes | Breasts and armpits |
|---|---|
| ![Eyes](screenshots/diagrams/d02-eyes.png) | ![Breasts](screenshots/diagrams/d05-breasts.png) |

| Outer ear | Eardrums, as seen through an otoscope |
|---|---|
| ![Ears](screenshots/diagrams/d03-ears.png) | ![Eardrums](screenshots/diagrams/d04-eardrums.png) |

The Assessments page adds a pain map (front and back, 2D or 3D, with a pain
scale for each area) and a range-of-motion tool for measuring joint angles.

| Pain map | Range of motion |
|---|---|
| ![Pain map](screenshots/diagrams/a01-pain-map.png) | ![Range of motion](screenshots/diagrams/a02-goniometer.png) |

## Guideline-based clinical tools

Each tool follows a published guideline, and its result is saved to the
patient's record. The guideline is named on the tool so the doctor can see
where the advice comes from.

| Dengue, Sri Lanka Ministry of Health adult guideline (2024) | Growth, WHO child growth standards |
|---|---|
| ![Dengue](screenshots/diagrams/t01-dengue.png) | ![Growth chart](screenshots/diagrams/t02-growth.png) |

![CHA2DS2-VASc stroke risk in AF](screenshots/diagrams/t04-heart-risk-af.png)

Guidelines and standards used across the system:

- Sri Lanka Ministry of Health: management of dengue in adults (2024)
- NICE NG19 (diabetic foot problems) and IWGDF 2023 (diabetes-related foot disease)
- NICE NG250 (pneumonia, CURB-65), NICE NG84 (sore throat, Centor and FeverPAIN)
  and NICE NG158 (venous thromboembolism, Wells score)
- Royal College of Physicians NEWS2
- WHO 2019 cardiovascular risk charts and the ACC/AHA ASCVD score
- NHS Specialist Pharmacy Service medicines monitoring, the BNF and NICE NG28
  (blood tests for medicines)
- Sri Lanka Medical Council guidance on medical certificates
- Ministry of Health National Digital Health Guidelines and Standards (NDHGS 2.0)
- Personal Data Protection Act No. 9 of 2022 and its 2025 amendment

## Author

M.S.M. Sajidh, BSc (Hons) Software Engineering
GitHub: [AgentS10](https://github.com/AgentS10)
