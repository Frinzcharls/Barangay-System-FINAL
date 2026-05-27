# TODO: Unified Login System Fix

## Task 1: Fix Login System - Unified Admin and User Authentication

### Server Changes (routes.ts):
- [x] 1. Modify `/api/auth/login` to be a unified login endpoint that checks both admin and regular user credentials
- [x] 2. Keep the special admin credentials check (admin/admin) for backward compatibility
- [x] 3. Add proper role-based redirect support in the login response

### Client Changes (Landing.tsx):
- [x] 4. Remove separate "Admin Login" and "User Login" buttons in the header
- [x] 5. Remove the loginMode state and separate admin/user form toggles
- [x] 6. Create a single unified login form
- [x] 7. Update the form to use the unified login endpoint
- [x] 8. Handle role-based redirect after successful login

### Testing:
- [ ] 9. Test admin login (admin/admin credentials)
- [ ] 10. Test user registration and login
- [ ] 11. Verify proper redirect to /admin for admin users
- [ ] 12. Verify proper redirect to /dashboard for regular users

## Task 2: Fix Report Generation - Display Visitor Data

### Server Changes (storage.ts):
- [x] 1. Fix date filtering to include full end date (set to end of day)
- [x] 2. Ensure patient and medical records data is fetched correctly

### Client Changes (Reports.tsx):
- [x] 3. Display all patients (not just 5)
- [x] 4. Add more patient details (barangay, contact)
- [x] 5. Add display for medical records/consultations
- [x] 6. Make tables scrollable with proper headers

### Testing:
- [ ] 7. Test monthly report generation
- [ ] 8. Verify patient data displays correctly
- [ ] 9. Verify medical records display
