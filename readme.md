 Clinic Appointment & Diagnostics Platform (ER Diagram)
 Overview

This project represents a database design for a clinic management system that handles:

Appointments
Doctor consultations
Diagnostic tests
Reports
Payments

The ER diagram models the complete patient journey from booking → consultation → diagnostics → reporting → payment.

 System Workflow (Real-Life Mapping)
A User (Patient) registers in the system
Patient books an Appointment with a Doctor
Appointment has a status (scheduled, completed, cancelled)
If completed → leads to a Consultation
Doctor may prescribe Diagnostic Tests
Tests are recorded via Consultation Tests (junction table)
Reports are generated after tests
Payments are linked to appointments
 Entities Used
 Users
Stores patient details
One user can have multiple appointments
 Doctors
Contains doctor information
Linked with Doctor Specialties
 Doctor Specialties
Defines specialization (e.g., Cardiologist, Dentist)
One specialty → many doctors
 Appointments
Connects User + Doctor
Tracks booking and status
May or may not lead to consultation
 Consultations
Represents actual visit
Linked to appointment
Only created when appointment is completed
 Diagnostic Tests
Master table for available tests
 Consultation Tests
Junction table (IMPORTANT)
Handles many-to-many relation between:
Consultation ↔ Diagnostic Tests
Reports
Generated after tests
Linked to consultation and test
 Payments
Linked to appointments
Stores payment status, method, and amount
 Relationships (Key Logic)
One User → Many Appointments
One Doctor → Many Appointments
One Appointment → One Consultation (optional)
One Consultation → Many Tests (via Consultation Tests)
One Test → Many Reports
One Appointment → Payments
 Important Design Decisions
1. Appointment vs Consultation 
Appointment ≠ Consultation
Not all appointments result in visits
2. Tests linked to Consultation 
Because tests are prescribed after doctor interaction
3. Many-to-Many Handling 
Consultation ↔ Tests handled using Consultation Tests
4. Specialty as Separate Entity 
Improves scalability and normalization
5. Payments linked to Appointment 
Keeps billing simple and trackable
 Keys Structure
All tables use Primary Keys (PK)
Relationships maintained using Foreign Keys (FK)
Junction table ensures normalized design
🧩 ER Diagram
 ![alt text](<Screenshot 2026-04-08 210106-1.png>)

 Author

 Sarika Malhotra