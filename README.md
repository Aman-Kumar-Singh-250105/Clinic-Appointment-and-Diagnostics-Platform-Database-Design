# Clinic-Appointment-and-Diagnostics-Platform-Database-Design

This repository contains the Database Design for a Clinic Appointment and Diagnostics Platform. This system is designed for healthcare facilities to streamline the management of medical staff, patient records, scheduling, and diagnostic workflows.

The entities in the database design are as follows:

1. Doctors: Medical professionals categorized by specialty and department, with shift-based scheduling.
2. Nurses: Healthcare staff assigned to specific departments and shifts to support patient care.
3. Patients: The central entity representing individuals, including their contact details and assigned primary medical staff.
4. Shifts: A configuration table defining time slots (Morning, Afternoon, Night, Evening) for staff management.
5. Departments: Organizational units within the clinic (e.g., Cardiology, Pediatrics) that group medical staff.
6. Appointments: Scheduled visits between patients and doctors, tracking statuses like Pending, Ongoing, or Completed.
7. Consultations: Records of the actual medical encounter, linked to appointments and used to document the purpose and duration.
8. Tests: Diagnostic procedures (e.g., Blood Test, X-Ray) ordered during a consultation.
9. Reports: Detailed medical results and findings linked to specific diagnostic tests.
10. Payments: A unified financial log for tracking transactions related to both appointments and diagnostic tests.

The functionalities depicted in the database design are:

1. Resource & Staff Management: Doctors and Nurses are mapped to specific departments and shifts, allowing the clinic to manage workforce availability and departmental capacity effectively.

2. Patient-Staff Assignment: The design allows for a "Primary Care" model where patients are assigned a specific doctor and nurse, ensuring continuity of care.

3. Appointment Lifecycle Tracking: Manages the entire patient journey from scheduling an initial appointment to the actual consultation, with real-time status updates (e.g., Cancelled, Completed).

4. Diagnostic Workflow Integration: Features a direct link from a Consultation to a Test and then to a Report, ensuring that medical results are always traceable back to the prescribing physician and the specific visit.

5. Multi-Purpose Billing System: The payments entity uses an ENUM for purpose to distinguish between appointment fees and diagnostic charges, supporting various payment modes like Card, UPI, and Net Banking.

6. Shift & Time Tracking: Includes startedAt and endedAt timestamps for shifts and consultations to monitor operational efficiency and professional hours.

7. Data Integrity & Relations: Employs a relational structure with Foreign Keys to ensure that every report belongs to a test, every test belongs to a consultation, and every transaction is linked to a patient.

The exported diagram image is included in the root of this repository.
