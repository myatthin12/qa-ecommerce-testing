# Swag Labs Login Page - Test Cases

## Test Overview
**Application:** Swag Labs (Sauce Demo)  
**Page:** Login Page  
**Test Type:** Functional Testing  
**Tester:** Myat Thin Khaing
**Date:** 25 Apr 2026  

---

## Test Environment
- **URL:** https://www.saucedemo.com/
- **Browser:** Chrome/Firefox/Safari
- **Test Data Provided by Application:**
  - Valid Usernames: standard_user, locked_out_user, problem_user, performance_glitch_user, error_user, visual_user
  - Common Password: secret_sauce

---

## Test Cases

### A. POSITIVE TEST CASES (Valid Scenarios)

#### TC_LOGIN_001: Verify successful login with valid credentials
| **Test Case ID** | TC_LOGIN_001 |
|------------------|--------------|
| **Description** | Verify user can successfully login with valid username and password |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: standard_user<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Enter valid username in Username field<br>3. Enter valid password in Password field<br>4. Click LOGIN button |
| **Expected Result** | User should be successfully logged in and redirected to the inventory/products page |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_002: Verify login with different valid user accounts
| **Test Case ID** | TC_LOGIN_002 |
|------------------|--------------|
| **Description** | Verify all provided user accounts can login successfully |
| **Preconditions** | User is on the login page |
| **Test Data** | Usernames: standard_user, problem_user, performance_glitch_user, error_user, visual_user<br>Password: secret_sauce for all |
| **Test Steps** | 1. Navigate to login page<br>2. Enter each valid username one by one<br>3. Enter password: secret_sauce<br>4. Click LOGIN button<br>5. Logout and repeat for next user |
| **Expected Result** | All valid users should be able to login successfully |
| **Priority** | High |
| **Status** | Pass/Fail |

---

### B. NEGATIVE TEST CASES (Invalid Scenarios)

#### TC_LOGIN_003: Verify login with invalid username
| **Test Case ID** | TC_LOGIN_003 |
|------------------|--------------|
| **Description** | Verify system displays error message for invalid username |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: invalid_user<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Enter invalid username<br>3. Enter valid password<br>4. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Username and password do not match any user in this service" |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_004: Verify login with valid username and invalid password
| **Test Case ID** | TC_LOGIN_004 |
|------------------|--------------|
| **Description** | Verify system displays error message for invalid password |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: standard_user<br>Password: wrong_password |
| **Test Steps** | 1. Navigate to login page<br>2. Enter valid username<br>3. Enter invalid password<br>4. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Username and password do not match any user in this service" |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_005: Verify login with locked out user
| **Test Case ID** | TC_LOGIN_005 |
|------------------|--------------|
| **Description** | Verify locked_out_user cannot access the application |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: locked_out_user<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Enter username: locked_out_user<br>3. Enter password: secret_sauce<br>4. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Sorry, this user has been locked out." |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_006: Verify login with empty username field
| **Test Case ID** | TC_LOGIN_006 |
|------------------|--------------|
| **Description** | Verify system displays error when username is empty |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: [Empty]<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Leave username field empty<br>3. Enter password<br>4. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Username is required" |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_007: Verify login with empty password field
| **Test Case ID** | TC_LOGIN_007 |
|------------------|--------------|
| **Description** | Verify system displays error when password is empty |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: standard_user<br>Password: [Empty] |
| **Test Steps** | 1. Navigate to login page<br>2. Enter username<br>3. Leave password field empty<br>4. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Password is required" |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_008: Verify login with both fields empty
| **Test Case ID** | TC_LOGIN_008 |
|------------------|--------------|
| **Description** | Verify system displays error when both fields are empty |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: [Empty]<br>Password: [Empty] |
| **Test Steps** | 1. Navigate to login page<br>2. Leave both fields empty<br>3. Click LOGIN button |
| **Expected Result** | Error message should be displayed: "Epic sadface: Username is required" |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### C. UI/UX TEST CASES

#### TC_LOGIN_009: Verify UI elements are displayed correctly
| **Test Case ID** | TC_LOGIN_009 |
|------------------|--------------|
| **Description** | Verify all UI elements are present and displayed correctly |
| **Preconditions** | User is on the login page |
| **Test Steps** | 1. Navigate to login page<br>2. Verify Swag Labs logo/header is displayed<br>3. Verify Username field is present<br>4. Verify Password field is present<br>5. Verify LOGIN button is present and green<br>6. Verify footer text with accepted usernames is displayed |
| **Expected Result** | All UI elements should be visible, properly aligned, and formatted correctly |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_010: Verify placeholder text in input fields
| **Test Case ID** | TC_LOGIN_010 |
|------------------|--------------|
| **Description** | Verify placeholder text is displayed in input fields |
| **Preconditions** | User is on the login page |
| **Test Steps** | 1. Navigate to login page<br>2. Check Username field placeholder<br>3. Check Password field placeholder |
| **Expected Result** | Username field should show "Username" placeholder<br>Password field should show "Password" placeholder |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_011: Verify password field masks input
| **Test Case ID** | TC_LOGIN_011 |
|------------------|--------------|
| **Description** | Verify password field masks entered characters |
| **Preconditions** | User is on the login page |
| **Test Steps** | 1. Navigate to login page<br>2. Enter password in password field |
| **Expected Result** | Password characters should be masked (shown as dots or asterisks) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### D. FUNCTIONAL TEST CASES

#### TC_LOGIN_012: Verify LOGIN button is clickable
| **Test Case ID** | TC_LOGIN_012 |
|------------------|--------------|
| **Description** | Verify LOGIN button is enabled and clickable |
| **Preconditions** | User is on the login page |
| **Test Steps** | 1. Navigate to login page<br>2. Check if LOGIN button is enabled<br>3. Hover over LOGIN button |
| **Expected Result** | LOGIN button should be enabled (green color) and clickable even without entering credentials |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_013: Verify error message dismissal
| **Test Case ID** | TC_LOGIN_013 |
|------------------|--------------|
| **Description** | Verify error message can be dismissed by clicking close button |
| **Preconditions** | User is on the login page and has triggered an error |
| **Test Steps** | 1. Attempt login with invalid credentials<br>2. Verify error message appears<br>3. Click the X button on error message |
| **Expected Result** | Error message should be dismissed/closed |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_014: Verify case sensitivity of username
| **Test Case ID** | TC_LOGIN_014 |
|------------------|--------------|
| **Description** | Verify username is case-sensitive |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: STANDARD_USER (uppercase)<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Enter username in uppercase: STANDARD_USER<br>3. Enter valid password<br>4. Click LOGIN button |
| **Expected Result** | Login should fail with error message (username is case-sensitive) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_LOGIN_015: Verify whitespace handling in username
| **Test Case ID** | TC_LOGIN_015 |
|------------------|--------------|
| **Description** | Verify system handles leading/trailing whitespaces in username |
| **Preconditions** | User is on the login page |
| **Test Data** | Username: " standard_user " (with spaces)<br>Password: secret_sauce |
| **Test Steps** | 1. Navigate to login page<br>2. Enter username with leading/trailing spaces<br>3. Enter valid password<br>4. Click LOGIN button |
| **Expected Result** | System should either trim whitespace and login successfully OR show error message |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

## Test Summary

| **Total Test Cases** | 15 |
|---------------------|----|
| **Positive Tests** | 2 |
| **Negative Tests** | 6 |
| **UI/UX Tests** | 3 |
| **Functional Tests** | 4 |
| **High Priority** | 7 |
| **Medium Priority** | 6 |
| **Low Priority** | 2 |

---

## Defect Summary (If applicable)
| **Severity** | **Count** | **Defect IDs** |
|--------------|-----------|----------------|
| Critical | 0 | - |
| High | 0 | - |
| Medium | 0 | - |
| Low | 0 | - |

---

## Notes
- All test cases should be executed in the order mentioned
- Test data is provided by the application on the login page itself
- Screenshots should be captured for failed test cases
- Browser console logs should be checked for any JavaScript errors

---

## Revision History
| **Version** | **Date** | **Author** | **Changes** |
|-------------|----------|------------|-------------|
| 1.0 | 25 Apr 2026 | Myat Thin Khaing | Initial version |
