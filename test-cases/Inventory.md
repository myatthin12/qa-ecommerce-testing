# Swag Labs Products Page - Test Cases

## Test Overview
**Application:** Swag Labs (Sauce Demo)  
**Page:** Products/Inventory Page  
**Test Type:** Functional & UI Testing  
**Tester:** Myat Thin Khaing 
**Date:** 25 Apr 2026  
**Precondition:** User must be logged in successfully

---

## Test Environment
- **URL:** https://www.saucedemo.com/inventory.html
- **Browser:** Chrome/Firefox/Safari
- **Valid Login Credentials:** 
  - Username: standard_user
  - Password: secret_sauce

---

## Test Cases

### A. PAGE LOAD & NAVIGATION TEST CASES

#### TC_PROD_001: Verify successful navigation to Products page after login
| **Test Case ID** | TC_PROD_001 |
|------------------|-------------|
| **Description** | Verify user is redirected to Products page after successful login |
| **Preconditions** | User is on login page with valid credentials |
| **Test Data** | Username: standard_user<br>Password: secret_sauce |
| **Test Steps** | 1. Enter valid username<br>2. Enter valid password<br>3. Click LOGIN button |
| **Expected Result** | User should be redirected to Products/Inventory page with URL containing "inventory.html" |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_002: Verify Products page header and title
| **Test Case ID** | TC_PROD_002 |
|------------------|-------------|
| **Description** | Verify page header displays "Swag Labs" and section title "Products" |
| **Preconditions** | User is logged in and on Products page |
| **Test Steps** | 1. Navigate to Products page<br>2. Verify header text<br>3. Verify section title |
| **Expected Result** | - Header should display "Swag Labs"<br>- Section title should display "Products" |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_003: Verify hamburger menu icon is present and functional
| **Test Case ID** | TC_PROD_003 |
|------------------|-------------|
| **Description** | Verify hamburger menu icon is displayed in top-left corner |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Verify hamburger menu icon (☰) is visible in top-left<br>2. Click on hamburger menu<br>3. Verify sidebar menu opens |
| **Expected Result** | - Hamburger menu icon should be visible<br>- Clicking should open navigation sidebar with options (All Items, About, Logout, Reset App State) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_004: Verify shopping cart icon is displayed
| **Test Case ID** | TC_PROD_004 |
|------------------|-------------|
| **Description** | Verify shopping cart icon is present in top-right corner |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Verify shopping cart icon is visible in top-right corner<br>2. Verify cart badge shows "0" initially |
| **Expected Result** | - Shopping cart icon should be visible<br>- Cart badge should display "0" when no items added |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### B. PRODUCT DISPLAY TEST CASES

#### TC_PROD_005: Verify all products are displayed correctly
| **Test Case ID** | TC_PROD_005 |
|------------------|-------------|
| **Description** | Verify all 6 products are displayed on the page |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Count total number of products displayed<br>2. Verify each product card contains:<br>   - Product image<br>   - Product name<br>   - Product description<br>   - Price<br>   - "Add to cart" button |
| **Expected Result** | - Total 6 products should be displayed:<br>  1. Sauce Labs Backpack<br>  2. Sauce Labs Bike Light<br>  3. Sauce Labs Bolt T-Shirt<br>  4. Sauce Labs Fleece Jacket<br>  5. Sauce Labs Onesie<br>  6. Test.allTheThings() T-Shirt |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_006: Verify product information accuracy
| **Test Case ID** | TC_PROD_006 |
|------------------|-------------|
| **Description** | Verify each product displays correct name, description, and price |
| **Preconditions** | User is on Products page |
| **Test Data** | Expected Products:<br>- Sauce Labs Backpack - $29.99<br>- Sauce Labs Bike Light - $9.99<br>- Sauce Labs Bolt T-Shirt - $15.99<br>- Sauce Labs Fleece Jacket - $49.99<br>- Sauce Labs Onesie - $7.99<br>- Test.allTheThings() T-Shirt - $15.99 |
| **Test Steps** | 1. For each product, verify:<br>   - Product name matches expected<br>   - Price matches expected<br>   - Description is not empty |
| **Expected Result** | All product information should match the expected data |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_007: Verify product images are displayed
| **Test Case ID** | TC_PROD_007 |
|------------------|-------------|
| **Description** | Verify all product images load correctly without broken links |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Verify each product has an image<br>2. Check for broken image icons<br>3. Verify images are properly sized and aligned |
| **Expected Result** | - All 6 products should display images<br>- No broken image icons<br>- Images should be clear and properly formatted |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_008: Verify product layout and grid structure
| **Test Case ID** | TC_PROD_008 |
|------------------|-------------|
| **Description** | Verify products are displayed in a proper grid layout |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Verify products are arranged in grid format<br>2. Check alignment of product cards<br>3. Verify consistent spacing between products<br>4. Verify responsive design on different screen sizes |
| **Expected Result** | - Products should be in 2-3 column grid<br>- Cards should be evenly spaced<br>- Layout should be responsive |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

### C. SORT FUNCTIONALITY TEST CASES

#### TC_PROD_009: Verify sort dropdown is present and functional
| **Test Case ID** | TC_PROD_009 |
|------------------|-------------|
| **Description** | Verify sort dropdown exists and displays sorting options |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Locate sort dropdown in top-right<br>2. Verify default value is "Name (A to Z)"<br>3. Click dropdown to view options |
| **Expected Result** | - Sort dropdown should be visible<br>- Default should be "Name (A to Z)"<br>- Options should include:<br>  • Name (A to Z)<br>  • Name (Z to A)<br>  • Price (low to high)<br>  • Price (high to low) |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_010: Verify sort by Name (A to Z)
| **Test Case ID** | TC_PROD_010 |
|------------------|-------------|
| **Description** | Verify products are sorted alphabetically A to Z |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Select "Name (A to Z)" from dropdown<br>2. Verify product order |
| **Expected Result** | Products should be sorted alphabetically:<br>1. Sauce Labs Backpack<br>2. Sauce Labs Bike Light<br>3. Sauce Labs Bolt T-Shirt<br>4. Sauce Labs Fleece Jacket<br>5. Sauce Labs Onesie<br>6. Test.allTheThings() T-Shirt |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_011: Verify sort by Name (Z to A)
| **Test Case ID** | TC_PROD_011 |
|------------------|-------------|
| **Description** | Verify products are sorted in reverse alphabetical order |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Select "Name (Z to A)" from dropdown<br>2. Verify product order |
| **Expected Result** | Products should be sorted in reverse alphabetical order:<br>1. Test.allTheThings() T-Shirt<br>2. Sauce Labs Onesie<br>3. Sauce Labs Fleece Jacket<br>4. Sauce Labs Bolt T-Shirt<br>5. Sauce Labs Bike Light<br>6. Sauce Labs Backpack |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_012: Verify sort by Price (low to high)
| **Test Case ID** | TC_PROD_012 |
|------------------|-------------|
| **Description** | Verify products are sorted by price ascending |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Select "Price (low to high)" from dropdown<br>2. Verify product order and prices |
| **Expected Result** | Products should be sorted by price (lowest first):<br>1. Sauce Labs Onesie - $7.99<br>2. Sauce Labs Bike Light - $9.99<br>3. Sauce Labs Bolt T-Shirt - $15.99<br>4. Test.allTheThings() T-Shirt - $15.99<br>5. Sauce Labs Backpack - $29.99<br>6. Sauce Labs Fleece Jacket - $49.99 |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_013: Verify sort by Price (high to low)
| **Test Case ID** | TC_PROD_013 |
|------------------|-------------|
| **Description** | Verify products are sorted by price descending |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Select "Price (high to low)" from dropdown<br>2. Verify product order and prices |
| **Expected Result** | Products should be sorted by price (highest first):<br>1. Sauce Labs Fleece Jacket - $49.99<br>2. Sauce Labs Backpack - $29.99<br>3. Sauce Labs Bolt T-Shirt - $15.99<br>4. Test.allTheThings() T-Shirt - $15.99<br>5. Sauce Labs Bike Light - $9.99<br>6. Sauce Labs Onesie - $7.99 |
| **Priority** | High |
| **Status** | Pass/Fail |

---

### D. ADD TO CART FUNCTIONALITY TEST CASES

#### TC_PROD_014: Verify "Add to cart" button is present for all products
| **Test Case ID** | TC_PROD_014 |
|------------------|-------------|
| **Description** | Verify each product has an "Add to cart" button |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. For each product card, verify "Add to cart" button exists<br>2. Verify button is enabled and clickable |
| **Expected Result** | All 6 products should have visible, enabled "Add to cart" buttons |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_015: Verify adding single product to cart
| **Test Case ID** | TC_PROD_015 |
|------------------|-------------|
| **Description** | Verify user can add a product to cart successfully |
| **Preconditions** | User is on Products page with empty cart |
| **Test Data** | Product: Sauce Labs Backpack |
| **Test Steps** | 1. Click "Add to cart" button for Sauce Labs Backpack<br>2. Verify cart badge updates<br>3. Verify button text changes to "Remove" |
| **Expected Result** | - Cart badge should update from "0" to "1"<br>- Button text should change from "Add to cart" to "Remove"<br>- Button style may change (typically to red/darker color) |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_016: Verify adding multiple products to cart
| **Test Case ID** | TC_PROD_016 |
|------------------|-------------|
| **Description** | Verify user can add multiple products to cart |
| **Preconditions** | User is on Products page with empty cart |
| **Test Steps** | 1. Add Sauce Labs Backpack to cart<br>2. Add Sauce Labs Bike Light to cart<br>3. Add Sauce Labs Bolt T-Shirt to cart<br>4. Verify cart badge count |
| **Expected Result** | - Cart badge should show "3"<br>- All three products should show "Remove" button<br>- Each product's button should update independently |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_017: Verify removing product from cart
| **Test Case ID** | TC_PROD_017 |
|------------------|-------------|
| **Description** | Verify user can remove product from cart using Remove button |
| **Preconditions** | User has added at least one product to cart |
| **Test Data** | Product: Sauce Labs Backpack (already in cart) |
| **Test Steps** | 1. Click "Remove" button for Sauce Labs Backpack<br>2. Verify cart badge updates<br>3. Verify button text changes back to "Add to cart" |
| **Expected Result** | - Cart badge should decrease by 1<br>- Button text should change from "Remove" back to "Add to cart"<br>- Product is removed from cart |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_018: Verify add/remove toggles cart count correctly
| **Test Case ID** | TC_PROD_018 |
|------------------|-------------|
| **Description** | Verify cart count updates correctly when adding and removing same product multiple times |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Add product to cart (count: 1)<br>2. Remove product (count: 0)<br>3. Add same product again (count: 1)<br>4. Add another product (count: 2)<br>5. Remove first product (count: 1) |
| **Expected Result** | Cart badge should accurately reflect the number of items in cart at each step |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_019: Verify cart badge displays correct count
| **Test Case ID** | TC_PROD_019 |
|------------------|-------------|
| **Description** | Verify shopping cart badge shows accurate item count |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Verify initial cart count is 0<br>2. Add 1 product, verify count is 1<br>3. Add 2 more products, verify count is 3<br>4. Remove 1 product, verify count is 2<br>5. Remove all products, verify count is 0 or badge disappears |
| **Expected Result** | Cart badge should always show the exact number of items in cart |
| **Priority** | High |
| **Status** | Pass/Fail |

---

### E. NAVIGATION & SIDEBAR TEST CASES

#### TC_PROD_020: Verify sidebar menu options
| **Test Case ID** | TC_PROD_020 |
|------------------|-------------|
| **Description** | Verify all sidebar menu options are available |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Click hamburger menu icon<br>2. Verify all menu options are displayed |
| **Expected Result** | Sidebar should display:<br>- All Items<br>- About<br>- Logout<br>- Reset App State |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_021: Verify "All Items" menu option
| **Test Case ID** | TC_PROD_021 |
|------------------|-------------|
| **Description** | Verify "All Items" navigates back to Products page |
| **Preconditions** | User is on Products page with sidebar open |
| **Test Steps** | 1. Click hamburger menu<br>2. Click "All Items" option |
| **Expected Result** | User should remain on or be redirected to Products/Inventory page |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_PROD_022: Verify "Logout" functionality
| **Test Case ID** | TC_PROD_022 |
|------------------|-------------|
| **Description** | Verify user can logout using sidebar menu |
| **Preconditions** | User is logged in and on Products page |
| **Test Steps** | 1. Click hamburger menu<br>2. Click "Logout" option |
| **Expected Result** | - User should be logged out<br>- Redirected to login page<br>- URL should change to login page<br>- Cart should be cleared |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_023: Verify "About" menu option
| **Test Case ID** | TC_PROD_023 |
|------------------|-------------|
| **Description** | Verify "About" link navigates to Sauce Labs website |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Click hamburger menu<br>2. Click "About" option |
| **Expected Result** | Should navigate to Sauce Labs external website (https://saucelabs.com) in new tab or same window |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_PROD_024: Verify "Reset App State" functionality
| **Test Case ID** | TC_PROD_024 |
|------------------|-------------|
| **Description** | Verify reset app state clears cart and returns to default state |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Add 2-3 products to cart<br>2. Click hamburger menu<br>3. Click "Reset App State"<br>4. Verify cart count<br>5. Verify product buttons |
| **Expected Result** | - Cart should be emptied (count: 0)<br>- All product buttons should show "Add to cart"<br>- User remains on Products page |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### F. EDGE CASES & VALIDATION TEST CASES

#### TC_PROD_025: Verify page reload maintains cart state
| **Test Case ID** | TC_PROD_025 |
|------------------|-------------|
| **Description** | Verify cart items persist after page refresh |
| **Preconditions** | User has added items to cart |
| **Test Steps** | 1. Add 2 products to cart<br>2. Refresh the page (F5 or Ctrl+R)<br>3. Verify cart count<br>4. Verify product buttons show "Remove" |
| **Expected Result** | - Cart items should persist after refresh<br>- Cart badge should show correct count<br>- Buttons for added items should show "Remove" |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_PROD_026: Verify direct URL access to Products page without login
| **Test Case ID** | TC_PROD_026 |
|------------------|-------------|
| **Description** | Verify user cannot access Products page without login |
| **Preconditions** | User is logged out |
| **Test Steps** | 1. Logout from application<br>2. Try to access inventory.html directly via URL |
| **Expected Result** | User should be redirected to login page |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_PROD_027: Verify product price format
| **Test Case ID** | TC_PROD_027 |
|------------------|-------------|
| **Description** | Verify all prices are displayed in correct currency format |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Check each product price<br>2. Verify format includes $ symbol<br>3. Verify 2 decimal places |
| **Expected Result** | All prices should be in format: $XX.XX (e.g., $29.99, $9.99) |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_PROD_028: Verify product description text
| **Test Case ID** | TC_PROD_028 |
|------------------|-------------|
| **Description** | Verify all products have non-empty descriptions |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. For each product, verify description exists<br>2. Verify description is not blank or placeholder text |
| **Expected Result** | All 6 products should have meaningful, non-empty descriptions |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_PROD_029: Verify button hover effects
| **Test Case ID** | TC_PROD_029 |
|------------------|-------------|
| **Description** | Verify buttons have visual feedback on hover |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Hover over "Add to cart" button<br>2. Observe visual changes<br>3. Hover over cart icon<br>4. Observe visual changes |
| **Expected Result** | - Buttons should show hover effect (color change, cursor change)<br>- Cart icon should show hover effect<br>- Cursor should change to pointer |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_PROD_030: Verify sorting persists after adding to cart
| **Test Case ID** | TC_PROD_030 |
|------------------|-------------|
| **Description** | Verify selected sort order is maintained after cart operations |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Select "Price (low to high)" sort<br>2. Add a product to cart<br>3. Verify sort order is maintained<br>4. Remove product<br>5. Verify sort order is still maintained |
| **Expected Result** | Selected sort order should persist after add/remove operations |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

## Test Summary

| **Total Test Cases** | 30 |
|---------------------|----|
| **Page Load & Navigation** | 4 |
| **Product Display** | 4 |
| **Sort Functionality** | 5 |
| **Add to Cart** | 6 |
| **Navigation & Sidebar** | 5 |
| **Edge Cases & Validation** | 6 |
| **High Priority** | 13 |
| **Medium Priority** | 11 |
| **Low Priority** | 6 |

---

## Defect Summary (If applicable)
| **Severity** | **Count** | **Defect IDs** |
|--------------|-----------|----------------|
| Critical | 0 | - |
| High | 0 | - |
| Medium | 0 | - |
| Low | 0 | - |

---

## Test Execution Notes
- Execute test cases in logical order (navigation → display → functionality)
- Clear browser cache between test sessions if needed
- Use different user accounts to test concurrent sessions
- Capture screenshots for failed test cases
- Verify console logs for JavaScript errors

---

## Revision History
| **Version** | **Date** | **Author** | **Changes** |
|-------------|----------|------------|-------------|
| 1.0 | 25 Apr 2026 | Myat Thin Khaing | Initial version |
