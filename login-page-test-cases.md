# Login Page Test Cases

## Overview
This document outlines test cases for validating the functionality, usability, and security of the Login Page.

---

## 1. Functional Test Cases

### TC-01: Valid Login
- **Description:** Verify login with valid credentials
- **Steps:**
  1. Enter valid username/email
  2. Enter valid password
  3. Click "Login"
- **Expected Result:** User is redirected to dashboard/home page

---

### TC-02: Invalid Password
- **Description:** Verify login with incorrect password
- **Steps:**
  1. Enter valid username/email
  2. Enter incorrect password
  3. Click "Login"
- **Expected Result:** Error message displayed ("Invalid credentials")

---

### TC-03: Invalid Username
- **Description:** Verify login with non-existent username/email
- **Steps:**
  1. Enter invalid username/email
  2. Enter password
  3. Click "Login"
- **Expected Result:** Error message displayed

---

### TC-04: Empty Fields
- **Description:** Verify login with empty inputs
- **Steps:**
  1. Leave username/email blank
  2. Leave password blank
  3. Click "Login"
- **Expected Result:** Validation messages appear

---

### TC-05: Empty Password Only
- **Expected Result:** Prompt to enter password

---

### TC-06: Empty Username Only
- **Expected Result:** Prompt to enter username/email

---

## 2. UI/UX Test Cases

### TC-07: Password Masking
- **Description:** Ensure password is hidden
- **Expected Result:** Password appears as dots/asterisks

---

### TC-08: Show/Hide Password
- **Description:** Toggle password visibility
- **Expected Result:** Password shows/hides correctly

---

### TC-09: Button State
- **Description:** Check login button behavior
- **Expected Result:** Disabled when fields are empty (if applicable)

---

### TC-10: Responsive Design
- **Description:** Test on different screen sizes
- **Expected Result:** Layout adapts properly

---

## 3. Security Test Cases

### TC-11: SQL Injection
- **Input:** `' OR '1'='1`
- **Expected Result:** Login should fail

---

### TC-12: XSS Attack
- **Input:** `<script>alert('XSS')</script>`
- **Expected Result:** Script should not execute

---

### TC-13: Password Encryption
- **Description:** Verify password is not sent as plain text
- **Expected Result:** Password is encrypted (HTTPS)

---

## 4. Performance Test Cases

### TC-14: Login Response Time
- **Expected Result:** Login completes within acceptable time (e.g., <2 seconds)

---

### TC-15: Multiple Login Attempts
- **Description:** Attempt multiple logins quickly
- **Expected Result:** System handles requests without crashing

---

## 5. Negative Test Cases

### TC-16: Special Characters
- **Input:** `@#$%^&*`
- **Expected Result:** Proper validation message

---

### TC-17: Very Long Input
- **Description:** Enter extremely long username/password
- **Expected Result:** Input is handled gracefully

---

## 6. Additional Test Cases

### TC-18: Forgot Password Link
- **Expected Result:** Redirects to password reset page

---

### TC-19: Remember Me Option
- **Expected Result:** User stays logged in when checked

---

### TC-20: Logout and Re-login
- **Expected Result:** User can log out and log in again successfully

---

## Notes
- Ensure all error messages are user-friendly
- Test across different browsers (Chrome, Firefox, Edge)
- Verify accessibility (keyboard navigation, screen readers)

---
