# Swag Labs Cart Page - Test Cases

## Test Overview
**Application:** Swag Labs (Sauce Demo)  
**Page:** Shopping Cart Page  
**Test Type:** Functional & UI Testing  
**Tester:** Myat Thin Khaing  
**Date:** 25 Apr 2026  
**Precondition:** User must be logged in and have items in cart

---

## Test Environment
- **URL:** https://www.saucedemo.com/cart.html
- **Browser:** Chrome/Firefox/Safari
- **Valid Login Credentials:** 
  - Username: standard_user
  - Password: secret_sauce

---

## Test Cases

### A. PAGE LOAD & NAVIGATION TEST CASES

#### TC_CART_001: Verify navigation to Cart page
| **Test Case ID** | TC_CART_001 |
|------------------|-------------|
| **Description** | Verify user can navigate to Cart page from Products page |
| **Preconditions** | User is logged in and on Products page<br>At least 1 item in cart |
| **Test Data** | Add Sauce Labs Backpack to cart |
| **Test Steps** | 1. Add item to cart from Products page<br>2. Click shopping cart icon in header<br>3. Verify URL and page content |
| **Expected Result** | - User is redirected to Cart page<br>- URL contains "cart.html"<br>- Page title shows "Your Cart"<br>- Cart items are displayed |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_002: Verify Cart page header and title
| **Test Case ID** | TC_CART_002 |
|------------------|-------------|
| **Description** | Verify page displays correct header and section title |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Verify "Swag Labs" header is displayed<br>2. Verify "Your Cart" section title is shown<br>3. Verify shopping cart icon shows correct badge count |
| **Expected Result** | - Header: "Swag Labs"<br>- Section Title: "Your Cart"<br>- Cart icon badge shows correct item count |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_003: Verify hamburger menu is accessible from Cart page
| **Test Case ID** | TC_CART_003 |
|------------------|-------------|
| **Description** | Verify hamburger menu icon is present and functional |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Verify hamburger menu icon (☰) is visible in top-left<br>2. Click hamburger menu<br>3. Verify sidebar opens with menu options |
| **Expected Result** | - Hamburger menu should be visible<br>- Clicking should open sidebar with options:<br>  • All Items<br>  • About<br>  • Logout<br>  • Reset App State |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### B. CART ITEM DISPLAY TEST CASES

#### TC_CART_004: Verify cart item information display
| **Test Case ID** | TC_CART_004 |
|------------------|-------------|
| **Description** | Verify all item information is displayed correctly in cart |
| **Preconditions** | User has items in cart |
| **Test Data** | Sauce Labs Backpack in cart |
| **Test Steps** | 1. Verify each cart item displays:<br>   - Quantity (QTY)<br>   - Product name<br>   - Product description<br>   - Price<br>   - Remove button |
| **Expected Result** | For Sauce Labs Backpack:<br>- QTY: 1<br>- Name: "Sauce Labs Backpack"<br>- Description: Full product description visible<br>- Price: $29.99<br>- Remove button visible |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_005: Verify multiple items display in cart
| **Test Case ID** | TC_CART_005 |
|------------------|-------------|
| **Description** | Verify multiple items are displayed correctly in cart |
| **Preconditions** | User is on Products page |
| **Test Data** | Add 3 different products to cart |
| **Test Steps** | 1. Add Sauce Labs Backpack<br>2. Add Sauce Labs Bike Light<br>3. Add Sauce Labs Bolt T-Shirt<br>4. Navigate to Cart page<br>5. Verify all items are displayed |
| **Expected Result** | - All 3 items should be visible in cart<br>- Each item shows correct name, description, price<br>- Cart badge shows "3"<br>- Each item has its own Remove button |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_006: Verify product description text
| **Test Case ID** | TC_CART_006 |
|------------------|-------------|
| **Description** | Verify product description matches the one on Products page |
| **Preconditions** | User has items in cart |
| **Test Data** | Sauce Labs Backpack |
| **Test Steps** | 1. Note description on Products page<br>2. Add item to cart<br>3. Navigate to Cart page<br>4. Compare descriptions |
| **Expected Result** | Description in cart should match exactly:<br>"carry.allTheThings() with the sleek, streamlined Sly Pack that melds uncompromising style with unequaled laptop and tablet protection." |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_CART_007: Verify price format and accuracy
| **Test Case ID** | TC_CART_007 |
|------------------|-------------|
| **Description** | Verify prices are displayed correctly with proper format |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. For each item in cart, verify price<br>2. Check price format includes $ symbol<br>3. Verify 2 decimal places<br>4. Compare with price on Products page |
| **Expected Result** | - All prices in format: $XX.XX<br>- Prices match those on Products page<br>- No calculation errors<br>- Examples:<br>  • Sauce Labs Backpack: $29.99<br>  • Sauce Labs Bike Light: $9.99<br>  • Sauce Labs Bolt T-Shirt: $15.99 |
| **Priority** | High |
| **Status** | Pass/Fail |

---

### C. QUANTITY MANAGEMENT TEST CASES

#### TC_CART_008: Verify default quantity is 1
| **Test Case ID** | TC_CART_008 |
|------------------|-------------|
| **Description** | Verify item quantity defaults to 1 when added to cart |
| **Preconditions** | User is on Products page with empty cart |
| **Test Data** | Sauce Labs Backpack |
| **Test Steps** | 1. Add product to cart<br>2. Navigate to Cart page<br>3. Verify quantity displayed |
| **Expected Result** | Quantity (QTY) should display "1" for newly added item |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_009: Verify quantity updates when adding same item multiple times
| **Test Case ID** | TC_CART_009 |
|------------------|-------------|
| **Description** | Verify quantity increments when same item is added multiple times |
| **Preconditions** | User is on Products page |
| **Test Data** | Sauce Labs Backpack |
| **Test Steps** | 1. Add Sauce Labs Backpack to cart<br>2. Navigate back to Products page<br>3. Add same item again<br>4. Navigate to Cart page<br>5. Verify quantity |
| **Expected Result** | Quantity should show "2" for the item |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_010: Verify quantity field display format
| **Test Case ID** | TC_CART_010 |
|------------------|-------------|
| **Description** | Verify quantity is displayed in proper format |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Navigate to Cart page<br>2. Verify QTY column exists<br>3. Verify quantity is displayed as number<br>4. Check if quantity is editable or read-only |
| **Expected Result** | - QTY column header visible<br>- Quantity displayed as numeric value<br>- Field may be read-only (based on design)<br>- No negative or zero quantities |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

### D. REMOVE FUNCTIONALITY TEST CASES

#### TC_CART_011: Verify Remove button is visible for each item
| **Test Case ID** | TC_CART_011 |
|------------------|-------------|
| **Description** | Verify Remove button is present for each cart item |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Navigate to Cart page<br>2. For each item, verify Remove button exists<br>3. Verify button is enabled and clickable |
| **Expected Result** | - Each item has a "Remove" button<br>- Button is red/outlined style<br>- Button is enabled and clickable |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_012: Verify removing single item from cart
| **Test Case ID** | TC_CART_012 |
|------------------|-------------|
| **Description** | Verify user can remove an item from cart |
| **Preconditions** | User has items in cart |
| **Test Data** | Sauce Labs Backpack in cart |
| **Test Steps** | 1. Navigate to Cart page<br>2. Click "Remove" button for an item<br>3. Verify item is removed<br>4. Verify cart badge updates |
| **Expected Result** | - Item is removed from cart<br>- Cart badge count decreases<br>- If last item removed, cart becomes empty<br>- Page may redirect to Products or show empty cart |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_013: Verify removing one item doesn't affect others
| **Test Case ID** | TC_CART_013 |
|------------------|-------------|
| **Description** | Verify removing one item doesn't remove other items |
| **Preconditions** | User has multiple items in cart |
| **Test Data** | 3 items in cart |
| **Test Steps** | 1. Add 3 different products to cart<br>2. Navigate to Cart page<br>3. Remove middle item<br>4. Verify remaining items |
| **Expected Result** | - Only selected item is removed<br>- Other 2 items remain in cart<br>- Cart badge shows "2"<br>- Remaining items retain their details |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_014: Verify cart after removing all items
| **Test Case ID** | TC_CART_014 |
|------------------|-------------|
| **Description** | Verify cart state when all items are removed |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Add items to cart<br>2. Navigate to Cart page<br>3. Remove all items one by one<br>4. Verify cart state |
| **Expected Result** | - Cart shows empty state or message<br>- Cart badge shows "0" or disappears<br>- "Continue Shopping" button visible<br>- "Checkout" button may be hidden or disabled |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_015: Verify Remove button hover effect
| **Test Case ID** | TC_CART_015 |
|------------------|-------------|
| **Description** | Verify Remove button has visual feedback on hover |
| **Preconditions** | User is on Cart page with items |
| **Test Steps** | 1. Hover over Remove button<br>2. Observe visual changes<br>3. Verify cursor changes to pointer |
| **Expected Result** | - Button shows hover effect (background color change)<br>- Cursor changes to pointer<br>- Button may become more prominent |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

### E. CONTINUE SHOPPING FUNCTIONALITY

#### TC_CART_016: Verify Continue Shopping button navigation
| **Test Case ID** | TC_CART_016 |
|------------------|-------------|
| **Description** | Verify Continue Shopping button redirects to Products page |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Click "Continue Shopping" button<br>2. Verify navigation<br>3. Verify cart items are preserved |
| **Expected Result** | - User is redirected to Products/Inventory page<br>- URL contains "inventory.html"<br>- Cart items are preserved (badge count maintained)<br>- Cart icon still shows item count |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_017: Verify Continue Shopping button appearance
| **Test Case ID** | TC_CART_017 |
|------------------|-------------|
| **Description** | Verify Continue Shopping button is properly styled |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Verify "Continue Shopping" button exists<br>2. Verify button has left arrow icon<br>3. Verify button text<br>4. Check button styling |
| **Expected Result** | - Button displays: "← Continue Shopping"<br>- Button has outline/border style<br>- Located on left side of page<br>- Button is enabled and clickable |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_018: Verify adding more items after Continue Shopping
| **Test Case ID** | TC_CART_018 |
|------------------|-------------|
| **Description** | Verify user can add more items after clicking Continue Shopping |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Add 1 item to cart<br>2. Navigate to Cart page<br>3. Click "Continue Shopping"<br>4. Add another item<br>5. Return to Cart |
| **Expected Result** | - Both items are in cart<br>- Cart badge shows "2"<br>- Original item is preserved<br>- New item is added successfully |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### F. CHECKOUT FUNCTIONALITY

#### TC_CART_019: Verify Checkout button is visible and enabled
| **Test Case ID** | TC_CART_019 |
|------------------|-------------|
| **Description** | Verify Checkout button is present and clickable |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Navigate to Cart page with items<br>2. Verify Checkout button exists<br>3. Verify button is enabled<br>4. Check button styling |
| **Expected Result** | - "Checkout" button is visible<br>- Button is green/solid style<br>- Button is enabled and clickable<br>- Located on right side of page |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_020: Verify Checkout button navigation
| **Test Case ID** | TC_CART_020 |
|------------------|-------------|
| **Description** | Verify Checkout button redirects to checkout page |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Click "Checkout" button<br>2. Verify navigation<br>3. Verify URL |
| **Expected Result** | - User is redirected to Checkout page<br>- URL contains "checkout-step-one.html"<br>- Cart items are preserved<br>- User information form is displayed |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_021: Verify Checkout button with empty cart
| **Test Case ID** | TC_CART_021 |
|------------------|-------------|
| **Description** | Verify Checkout button behavior with empty cart |
| **Preconditions** | User has empty cart |
| **Test Steps** | 1. Remove all items from cart<br>2. Verify Checkout button state<br>3. Try to click if enabled |
| **Expected Result** | Either:<br>- Checkout button is hidden/disabled<br>OR<br>- Clicking shows error or redirects with empty cart<br>(Depends on implementation) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_022: Verify Checkout button hover effect
| **Test Case ID** | TC_CART_022 |
|------------------|-------------|
| **Description** | Verify Checkout button has visual feedback on hover |
| **Preconditions** | User is on Cart page with items |
| **Test Steps** | 1. Hover over Checkout button<br>2. Observe visual changes<br>3. Verify cursor changes to pointer |
| **Expected Result** | - Button shows hover effect (color change, shadow)<br>- Cursor changes to pointer<br>- Button remains green or becomes darker |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

### G. EMPTY CART TEST CASES

#### TC_CART_023: Verify empty cart display
| **Test Case ID** | TC_CART_023 |
|------------------|-------------|
| **Description** | Verify cart displays appropriate message when empty |
| **Preconditions** | User has empty cart or removes all items |
| **Test Steps** | 1. Navigate to Cart page with no items<br>2. Or remove all items from cart<br>3. Verify display |
| **Expected Result** | - Empty cart message displayed<br>- "Continue Shopping" button visible<br>- No item listings<br>- Cart badge shows "0" or hidden |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_024: Verify accessing cart with no items
| **Test Case ID** | TC_CART_024 |
|------------------|-------------|
| **Description** | Verify user can access Cart page with empty cart |
| **Preconditions** | User is logged in with empty cart |
| **Test Steps** | 1. Ensure cart is empty<br>2. Click shopping cart icon<br>3. Verify page loads |
| **Expected Result** | - Cart page loads successfully<br>- Shows empty state<br>- No errors displayed |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### H. SHOPPING CART ICON & BADGE TEST CASES

#### TC_CART_025: Verify cart badge updates in real-time
| **Test Case ID** | TC_CART_025 |
|------------------|-------------|
| **Description** | Verify cart icon badge updates when items are added/removed |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Note current cart badge count<br>2. Add item from Products page<br>3. Return to Cart page<br>4. Verify badge updated<br>5. Remove item<br>6. Verify badge updated |
| **Expected Result** | - Badge count increases when item added<br>- Badge count decreases when item removed<br>- Updates happen in real-time<br>- Badge shows accurate count |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_026: Verify cart icon badge visibility
| **Test Case ID** | TC_CART_026 |
|------------------|-------------|
| **Description** | Verify cart badge is visible in header |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Verify shopping cart icon in top-right<br>2. Verify badge is visible when items in cart<br>3. Verify badge position and styling |
| **Expected Result** | - Cart icon visible in header<br>- Red badge with white number<br>- Badge positioned on top-right of icon<br>- Number is legible |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

### I. PRICE CALCULATION TEST CASES

#### TC_CART_027: Verify individual item price accuracy
| **Test Case ID** | TC_CART_027 |
|------------------|-------------|
| **Description** | Verify each item's price matches the Products page |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Note prices on Products page<br>2. Add items to cart<br>3. Navigate to Cart page<br>4. Compare prices |
| **Expected Result** | - Prices in cart match Products page exactly<br>- No price discrepancies<br>- Format consistent ($XX.XX) |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_028: Verify total price calculation (if displayed)
| **Test Case ID** | TC_CART_028 |
|------------------|-------------|
| **Description** | Verify total price is calculated correctly |
| **Preconditions** | User has multiple items in cart |
| **Test Data** | 3 items with different prices |
| **Test Steps** | 1. Add multiple items to cart<br>2. Navigate to Cart page<br>3. If total displayed, verify calculation<br>4. Calculate expected total manually |
| **Expected Result** | If total is displayed:<br>- Total = sum of all item prices<br>- Quantity × price calculated correctly<br>- No rounding errors<br>- Format: $XX.XX |
| **Priority** | High |
| **Status** | Pass/Fail |

---

### J. UI/UX & RESPONSIVE DESIGN TEST CASES

#### TC_CART_029: Verify cart page layout and alignment
| **Test Case ID** | TC_CART_029 |
|------------------|-------------|
| **Description** | Verify cart page elements are properly aligned |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Verify QTY and Description column headers<br>2. Check item alignment<br>3. Verify button positioning<br>4. Check spacing and padding |
| **Expected Result** | - Column headers aligned<br>- Items properly formatted<br>- Buttons positioned correctly (Continue Shopping left, Checkout right)<br>- Consistent spacing |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_030: Verify responsive design on different screen sizes
| **Test Case ID** | TC_CART_030 |
|------------------|-------------|
| **Description** | Verify cart page is responsive on mobile/tablet |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Resize browser to tablet size (768px)<br>2. Verify layout adapts<br>3. Resize to mobile size (375px)<br>4. Verify layout adapts<br>5. Check button visibility and accessibility |
| **Expected Result** | - Layout adapts to screen size<br>- All elements visible<br>- Buttons remain clickable<br>- Text remains readable<br>- No horizontal scroll (ideal) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_031: Verify footer display on Cart page
| **Test Case ID** | TC_CART_031 |
|------------------|-------------|
| **Description** | Verify footer with social media links is displayed |
| **Preconditions** | User is on Cart page |
| **Test Steps** | 1. Scroll to bottom of page<br>2. Verify footer is visible<br>3. Check social media icons (Twitter, Facebook, LinkedIn)<br>4. Verify copyright text |
| **Expected Result** | - Footer visible at bottom<br>- Social media icons present<br>- Copyright: "© 2026 Sauce Labs. All Rights Reserved."<br>- Links to Terms of Service and Privacy Policy |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

### K. EDGE CASES & VALIDATION TEST CASES

#### TC_CART_032: Verify cart persistence after page refresh
| **Test Case ID** | TC_CART_032 |
|------------------|-------------|
| **Description** | Verify cart items persist after page refresh |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Add items to cart<br>2. Navigate to Cart page<br>3. Refresh page (F5)<br>4. Verify items still in cart |
| **Expected Result** | - Cart items persist after refresh<br>- Quantity maintained<br>- Cart badge count correct<br>- No data loss |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_033: Verify cart persistence after logout and login
| **Test Case ID** | TC_CART_033 |
|------------------|-------------|
| **Description** | Verify if cart items persist after logout and re-login |
| **Preconditions** | User has items in cart |
| **Test Steps** | 1. Add items to cart<br>2. Logout using sidebar menu<br>3. Login again<br>4. Navigate to Cart page |
| **Expected Result** | Either:<br>- Cart is cleared after logout (common)<br>OR<br>- Cart items persist (if session-based)<br>(Document actual behavior) |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_034: Verify direct URL access to Cart page
| **Test Case ID** | TC_CART_034 |
|------------------|-------------|
| **Description** | Verify accessing Cart page directly via URL |
| **Preconditions** | User is logged in |
| **Test Steps** | 1. From any page, type cart.html in URL<br>2. Press Enter<br>3. Verify page loads |
| **Expected Result** | - Cart page loads successfully<br>- Shows current cart state<br>- No errors |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_035: Verify cart access without login
| **Test Case ID** | TC_CART_035 |
|------------------|-------------|
| **Description** | Verify user cannot access Cart page without login |
| **Preconditions** | User is logged out |
| **Test Steps** | 1. Logout from application<br>2. Try to access cart.html directly<br>3. Verify behavior |
| **Expected Result** | - User redirected to login page<br>- Cart page not accessible<br>- Session validation enforced |
| **Priority** | High |
| **Status** | Pass/Fail |

---

#### TC_CART_036: Verify special characters in product names
| **Test Case ID** | TC_CART_036 |
|------------------|-------------|
| **Description** | Verify products with special characters display correctly |
| **Preconditions** | User is on Products page |
| **Test Data** | Test.allTheThings() T-Shirt |
| **Test Steps** | 1. Add product with special characters to cart<br>2. Navigate to Cart page<br>3. Verify product name displays correctly |
| **Expected Result** | - Product name displays correctly<br>- Special characters (., (), -) render properly<br>- No encoding issues |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_CART_037: Verify long product descriptions
| **Test Case ID** | TC_CART_037 |
|------------------|-------------|
| **Description** | Verify long descriptions display properly without breaking layout |
| **Preconditions** | User has items with long descriptions in cart |
| **Test Steps** | 1. Add product with long description<br>2. Navigate to Cart page<br>3. Verify description display<br>4. Check layout integrity |
| **Expected Result** | - Description wraps properly<br>- No text overflow<br>- Layout remains intact<br>- Readable formatting |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_CART_038: Verify cart with maximum items
| **Test Case ID** | TC_CART_038 |
|------------------|-------------|
| **Description** | Verify cart handles maximum number of items |
| **Preconditions** | User is on Products page |
| **Test Steps** | 1. Add all 6 products to cart<br>2. Navigate to Cart page<br>3. Verify all items display<br>4. Check page performance |
| **Expected Result** | - All 6 items display correctly<br>- Cart badge shows "6"<br>- Page loads without performance issues<br>- Scroll works properly |
| **Priority** | Medium |
| **Status** | Pass/Fail |

---

#### TC_CART_039: Verify browser back/forward navigation
| **Test Case ID** | TC_CART_039 |
|------------------|-------------|
| **Description** | Verify browser navigation works correctly |
| **Preconditions** | User has navigated through multiple pages |
| **Test Steps** | 1. From Cart page, click browser Back button<br>2. Verify navigation<br>3. Click browser Forward button<br>4. Verify returns to Cart page<br>5. Verify cart state maintained |
| **Expected Result** | - Back/Forward navigation works<br>- Cart state maintained<br>- No data loss<br>- Page loads correctly |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

#### TC_CART_040: Verify cart in multiple browser tabs
| **Test Case ID** | TC_CART_040 |
|------------------|-------------|
| **Description** | Verify cart synchronization across multiple tabs |
| **Preconditions** | User has Cart page open in one tab |
| **Test Steps** | 1. Open Cart page in Tab 1<br>2. Open Products page in Tab 2<br>3. Add item in Tab 2<br>4. Refresh Tab 1<br>5. Verify cart updated |
| **Expected Result** | - Cart syncs across tabs<br>- Badge updates in both tabs<br>- Consistent state maintained |
| **Priority** | Low |
| **Status** | Pass/Fail |

---

## Test Summary

| **Total Test Cases** | 40 |
|---------------------|----|
| **Page Load & Navigation** | 3 |
| **Cart Item Display** | 4 |
| **Quantity Management** | 3 |
| **Remove Functionality** | 5 |
| **Continue Shopping** | 3 |
| **Checkout Functionality** | 4 |
| **Empty Cart** | 2 |
| **Cart Icon & Badge** | 2 |
| **Price Calculation** | 2 |
| **UI/UX & Responsive** | 3 |
| **Edge Cases & Validation** | 9 |
| **High Priority** | 17 |
| **Medium Priority** | 17 |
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
- Execute test cases in logical sequence
- Clear browser cache between major test scenarios
- Test with different user accounts
- Capture screenshots for failed test cases
- Verify console logs for JavaScript errors
- Test on multiple browsers (Chrome, Firefox, Safari)
- Test on different screen sizes (desktop, tablet, mobile)

---

## Revision History
| **Version** | **Date** | **Author** | **Changes** |
|-------------|----------|------------|-------------|
| 1.0 | 25 Apr 2026 | Myat Thin Khaing | Initial version |
