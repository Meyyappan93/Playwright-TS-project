# Test Case Requirements

## Overview
This document contains the detailed test case requirements for the Playwright automated testing framework for the healthcare application at https://healthapp.yaksha.com.

---

## Test Case 1: Verify Dispensary Tooltip Text

### Test Case Details
- **Test Case No:** 1
- **Test Case Name:** Verify the Dispensary Signout Button Tooltip
- **Module:** Dispensary
- **Priority:** High
- **Test Type:** UI Validation

### Test Objective
To verify that the tooltip displays the correct message when hovering over the right-pointing icon (signout button) in the Active Dispensary section after selecting Main Dispensary.

### Pre-conditions
1. The application should be accessible at https://healthapp.yaksha.com
2. User should have valid login credentials
3. User should be successfully logged into the application

### Test Steps to be Performed
1. **Navigate to Dispensary Module**
   - The application should load the data from the login.json file
   - Fetch the user's name and password
   - Perform authentication with the fetched credentials

2. **Verify Login**
   - It should call the method `performLogin()`
   - The login method will perform authentication with the username and password
   - Verify admin name is visible on the home page

3. **Navigate to Dispensary**
   - Navigate to the Dispensary module
   - Select the Main Dispensary
   - Move your mouse cursor over the right-pointing icon (tooltip trigger)
   - The tooltip message should appear
   - Capture the tooltip text
   - Return the actual tooltip text

### Path & Method Used
- **Reference Path:** `\src\Pages\DispensaryPage`
- **Methods:**
  - `verifyAndReturnDispensaryTooltipText()`

### Expected Result
The tooltip should display the following message: **"You are currently in Main Dispensary dispensary. To change, you can always click here."**

---

## Test Case 2: Verify Navigation to Patient Overview

### Test Case Details
- **Test Case No:** 2
- **Test Case Name:** Verify Navigation to Patient Overview from Past Days Records
- **Module:** Nursing
- **Priority:** Medium
- **Test Type:** Navigation Validation

### Test Objective
To verify that clicking on Overview button from Past Days Records navigates the user to the Patient Overview page successfully.

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/Nursing/OutPatient
2. Click on the Past Days tab
3. Enter the From Date as 01-01-2020 and click the OK button
4. Search for the patient "Deepika Rani" in the list
5. Locate the patient's record and click on "Overview" from the Actions column

### Path & Method Used
- **Reference Path:** `\src\Pages\NursingPage`
- **Methods:**
  - `verifyPatientOverviewFromPastDaysRecords()`

### Expected Result
Clicking on Overview should navigate the user to the Patient Overview page successfully.

---

## Test Case 3: Verify File Upload for Past Patient Record

### Test Case Details
- **Test Case No:** 3
- **Test Case Name:** Verify File Upload for Past Patient Record
- **Module:** Nursing
- **Priority:** Medium
- **Test Type:** File Upload Validation

### Test Steps to be Performed
1. From Past Days Records, get data from 01-01-2020 and click the OK button
2. Search for the patient "Deepika Rani" in the list
3. Locate the patient's record and click on "Overview" from the Actions column
4. Navigate to https://healthapp.yaksha.com/Home/Index#/Nursing/OutPatient
5. Click on the Past Days tab
6. Enter the From Date as 01-01-2020 and click the OK button
7. Search for the patient "Deepika Rani" in the list
8. Locate the patient's record and click on "Upload Files" from the Actions column
9. Verify that the Upload Files modal opens
10. Select the Department as "Pathology"
11. Upload an image file
12. Click on the Submit button

### Path & Method Used
- **Reference Path:** `\src\Pages\NursingPage`
- **Methods:**
  - `verifyFileUpload()`

### Expected Result
A success confirmation popup with the message: **"File Uploaded"** should appear.

---

## Test Case 4: Verify Activation of BANK A/C # Ledger

### Test Case Details
- **Test Case No:** 4
- **Test Case Name:** Verify Activation of BANK A/C # Ledger
- **Module:** Accounting
- **Priority:** Medium
- **Test Type:** Activation Validation

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/Accounting/Transaction/VoucherEntry
2. Click on the Settings tab
3. Select Ledger from the available options
4. Search for "BANK A/C #" in the ledger list
5. Locate the ledger and click on Activate from the Actions column
6. Accept the confirmation alert "Are you Sure want to Activate BANK A/C # ?"

### Path & Method Used
- **Reference Path:** `\src\Pages\AccountingPage`
- **Methods:**
  - `verifyActivationLedger()`

### Expected Result
A success confirmation popup with the message: **"BANK A/C # is now activated."** should appear.

---

## Test Case 5: Verify Deactivation of BANK A/C # Ledger

### Test Case Details
- **Test Case No:** 5
- **Test Case Name:** Verify Deactivation of BANK A/C # Ledger
- **Module:** Accounting
- **Priority:** Medium
- **Test Type:** Deactivation Validation

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/Accounting/Transaction/VoucherEntry
2. Click on the Settings tab
3. Select Ledger from the available options
4. Search for "BANK A/C #" in the ledger list
5. Locate the ledger and click on Activate from the Actions column
6. Accept the confirmation alert "Are you sure want to Deactivate BANK A/C #?"

### Path & Method Used
- **Reference Path:** `\src\Pages\AccountingPage`
- **Methods:**
  - `verifyDeactivationLedger()`

### Expected Result
A success confirmation popup with the message: **"BANK A/C # is now Deactivated."** should appear.

---

## Test Case 6: Verify all sub-modules are displayed correctly after clicking on the "SubStore" Module

### Test Case Details
- **Test Case No:** 6
- **Test Case Name:** Verify all sub-modules are displayed correctly after clicking on the "SubStore" Module
- **Module:** SubStore
- **Priority:** Medium
- **Test Type:** Module Navigation

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/WardSupply
2. Click your Substore pop up
3. Click on "Account" sub-modal
4. Click on the "Inventory" sub-modal
5. Click on "Pharmacy" sub-modal

### Path & Method Used
- **Reference Path:** `\src\Pages\SubStorePage`
- **Methods:**
  - `verifySubModulesDisplay()`

### Expected Result
All sub-modules should be displayed correctly. Expected Sub modules are: **Pharmacy, Inventory**

---

## Test Case 7: Verify the tooltip and it's text present on hover the mouse on "Star"

### Test Case Details
- **Test Case No:** 7
- **Test Case Name:** Verify the tooltip and it's text present on hover the mouse on "Star"
- **Module:** Maternity
- **Priority:** Low
- **Test Type:** Tooltip Validation

### Pre-condition
User should be logged in and it is on Maternity module.

### Test Steps to be Performed
1. Navigate to "Maternity list" sub-module
2. Hover the mouse on star

### Path & Method Used
- **Reference Path:** `\src\Pages\MaternityPage`
- **Methods:**
  - `getTooltipTextFromStar()`

### Expected Result
Tooltip should be present when hover the mouse on star with text **"Remember this date"**

---

## Test Case 8: Verify Request For Quotation Generation

### Test Case Details
- **Test Case No:** 8
- **Test Case Name:** Verify Request For Quotation Generation
- **Module:** Procurement
- **Priority:** Medium
- **Test Type:** Quotation Generation

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/ProcurementMain/PurchaseRequest/PurchaseRequestList
2. Click on the Quotation tab
3. Click on the Request for Quotation button
4. Enter the following data in the respective fields:
   - Subject: test subject
   - Description: test description
   - Select Vendor: Ashar & Company
   - Item Name: Soap
   - Quantity: 2
5. Click on the Request button

### Path & Method Used
- **Reference Path:** `\src\Pages\ProcurementPage`
- **Methods:**
  - `verifyRequestForQuotationGeneration()`

### Expected Result
A success confirmation popup with the message: **"Request For Quotation is Generated and Saved"** should appear.

---

## Test Case 9: Verify table filtering for "Male Ward"

### Test Case Details
- **Test Case No:** 9
- **Test Case Name:** Verify table filtering for "Male Ward"
- **Module:** Laboratory
- **Priority:** Low
- **Test Type:** Table Filtering

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/Lab/Dashboard
2. Select the Sample Collections tab
3. Select a date range
4. Enter From Date as 01-01-2020 and click OK
5. Hover over the Requesting Department column and click Hamburger Menu
6. Select Starts with from the dropdown
7. Enter Male Ward in the text field

### Path & Method Used
- **Reference Path:** `\src\Pages\LaboratoryPage`
- **Methods:**
  - `verifyTableFiltering()`

### Expected Result
Table should display only rows with **"Male Ward"** in the Item column.

---

## Test Case 10: Verify to export the order section data

### Test Case Details
- **Test Case No:** 10
- **Test Case Name:** Verify to export the order section data
- **Module:** Pharmacy
- **Priority:** Medium
- **Test Type:** Data Export

### Test Steps to be Performed
1. Navigate to https://healthapp.yaksha.com/Home/Index#/Pharmacy/Dashboard
2. Click on order section
3. Click on "Export" button

### Path & Method Used
- **Reference Path:** `\src\Pages\PharmacyPage`
- **Methods:**
  - `verifyExportOrderSectionData()`

### Expected Result
User should able to export the order section data.

---

## Test Case 11: Verify Warning Popup for Mandatory Fields in Scheme Refund

### Test Case Details
- **Test Case No:** 11
- **Test Case Name:** Verify Warning Popup for Mandatory Fields in Scheme Refund
- **Module:** Utilities
- **Priority:** Medium
- **Test Type:** Validation Testing

### Test Steps to be Performed
1. Navigate to the Utilities module and select the "Scheme Refund" tab
2. If required, please select any counter value and then click on the "Scheme Refund" tab
3. Click on the "New scheme Refund Entry" button
4. Now click on save without entering value in any field.

### Path & Method Used
- **Reference Path:** `\src\Pages\UtilitiesPage`
- **Methods:**
  - `verifyWarningPopupForMandatoryFields()`

### Expected Result
A warning popup should appear with the message: **"Please fill all the mandatory fields."**

---

## Test Case 12: Verify Price Category Enable/Disable

### Test Case Details
- **Test Case No:** 12
- **Test Case Name:** Verify Price Category Enable/Disable
- **Module:** Settings
- **Priority:** Medium
- **Test Type:** Enable/Disable Validation

### Test Steps to be Performed
1. Navigate to the "Settings" module
2. Click on more... and select the "Price Category" tab
3. Click on the "Disable" button to disable any Code in the table
4. Verify a success message appears with the message "Deactivated."
5. Activate the same code by clicking the "Activate" button and verify the success message as "Activated"

### Path & Method Used
- **Reference Path:** `\src\Pages\SettingsPage`
- **Methods:**
  - `verifyDisablePriceCategory()`
  - `verifyEnablePriceCategory()`

### Expected Result
A success message is displayed for both actions: **"Deactivated."** for disabling and **"Activated"** for enabling.

---

## Test Case 13: Verify Navigation Between Different Tabs

### Test Case Details
- **Test Case No:** 13
- **Test Case Name:** Verify Navigation Between Different Tabs
- **Module:** SubStore
- **Priority:** Medium
- **Test Type:** Tab Navigation

### Test Steps to be Performed
1. Navigate to the "SubStore" module
2. Click on the "Accounts" button
3. Select the "Inventory" tab
4. Click and navigate between different tabs like "Stock", "Inventory Requisition", "Consumption", "Reports", "Patient Consumption" and "Return"

### Path & Method Used
- **Reference Path:** `\src\Pages\SubStorePage`
- **Methods:**
  - `verifyNavigationBetweenTabs()`

### Expected Result
Ensure that it should navigate to each sub tab of the "Inventory" tab.

---

## Test Case 14: Capture screenshot of Inventory Requisition section

### Test Case Details
- **Test Case No:** 14
- **Test Case Name:** Capture screenshot of Inventory Requisition section
- **Module:** SubStore
- **Priority:** Low
- **Test Type:** Screenshot Capture

### Test Steps to be Performed
1. Navigate to "SubStore" module
2. Click on "Accounts" button
3. Select "Inventory" tab and then "Inventory Requisition" sub tab
4. Capture a screenshot of the page and save it in the screenshots folder

### Path & Method Used
- **Reference Path:** `\src\Pages\SubStorePage`
- **Methods:**
  - `captureScreenshotOfInventoryRequisitionSection()`

### Expected Result
Screenshot of the page is captured and saved successfully.

---

## Test Case 15: Verify to navigate to each sub section which are present in the "Inventory" sub-module

### Test Case Details
- **Test Case No:** 15
- **Test Case Name:** Verify to navigate to each sub section which are present in the "Inventory" sub-module
- **Module:** ADT
- **Priority:** Medium
- **Test Type:** Sub-module Navigation

### Test Steps to be Performed
1. Navigate to ADT module
2. Click on "Admitted Patients"
3. Search for any patient name which data to be read from PatientName.json file
4. Click on "..." button from table and select "Change Doctor"
5. Change doctor modal will open and then click on update button without filling any value

### Path & Method Used
- **Reference Path:** `\src\Pages\ADTPage`
- **Methods:**
  - `verifyInventorySubModuleNavigation()`

### Expected Result
Verify a field level error message appears **"Select doctor from the list."**

---

## Implementation Details & Test Summary

### Page Object Model Structure
All test cases follow the Page Object Model pattern with dedicated page classes for each module:

```typescript
// Main Page Objects
DispensaryPage, NursingPage, AccountingPage, SubStorePage, 
MaternityPage, ProcurementPage, LaboratoryPage, PharmacyPage, 
UtilitiesPage, SettingsPage, ADTPage
```

### Test Execution Summary

| Test Case | Module | Type | Priority | Expected Result |
|-----------|--------|------|----------|----------------|
| TC-1 | Dispensary | Tooltip Validation | High | ✅ "You are currently in Main Dispensary..." |
| TC-2 | Nursing | Navigation | Medium | Navigate to Patient Overview |
| TC-3 | Nursing | File Upload | Medium | "File Uploaded" popup |
| TC-4 | Accounting | Activation | Medium | "BANK A/C # is now activated." |
| TC-5 | Accounting | Deactivation | Medium | "BANK A/C # is now Deactivated." |
| TC-6 | SubStore | Module Navigation | Medium | Display Pharmacy, Inventory modules |
| TC-7 | Maternity | Tooltip Validation | Low | "Remember this date" tooltip |
| TC-8 | Procurement | Quotation Generation | Medium | "Request For Quotation is Generated and Saved" |
| TC-9 | Laboratory | Table Filtering | Low | Filter Male Ward items |
| TC-10 | Pharmacy | Data Export | Medium | Export order section data |
| TC-11 | Utilities | Validation Testing | Medium | "Please fill all the mandatory fields." |
| TC-12 | Settings | Enable/Disable | Medium | "Deactivated."/"Activated" messages |
| TC-13 | SubStore | Tab Navigation | Medium | Navigate between Inventory tabs |
| TC-14 | SubStore | Screenshot Capture | Low | Screenshot saved successfully |
| TC-15 | ADT | Sub-module Navigation | Medium | "Select doctor from the list." error |

### Test Data Requirements
- **Login:** admin/admin123
- **Patient Data:** Deepika Rani (from PatientName.json)
- **Date Ranges:** 01-01-2020 for historical data
- **Test Items:** Soap, BANK A/C #, Male Ward

### Browser & Environment Support
- **Browsers:** Chromium, Firefox, WebKit  
- **Framework:** Playwright with TypeScript
- **Pattern:** Page Object Model
- **Status:** TC-1 Implemented ✅, TC-2-15 Pending 📋

### Validation Points
- User is successfully logged in with provided credentials
- User is logged in the admin page
- Dispensary module navigation is successful
- Main Dispensary selection is successful
- Tooltip appears when hovering over the right-pointing icon
- Tooltip text matches the expected message exactly

---

## Implementation Details

### Page Object Model Structure
```typescript
// DispensaryPage.ts
class DispensaryPage {
  public dispensary: {
    dispensaryLink: Locator;
    counterSelection: Locator;
    rightPointIcon: Locator;
    tooltipText: Locator;
  };
  
  async verifyAndReturnDispensaryTooltipText(): Promise<string>
}
```

### Test Execution Flow
1. **Setup:** Initialize page objects and perform login
2. **Navigation:** Click dispensary link → Select Main Dispensary
3. **Interaction:** Hover over signout icon with `{ force: true }`
4. **Validation:** Capture and verify tooltip text
5. **Assertion:** Compare actual vs expected tooltip text

### Technical Notes
- Use `hover({ force: true })` for reliable tooltip triggering
- Wait 2-3 seconds after hover for tooltip to appear
- Handle tooltip detection with multiple selector fallbacks
- Tooltip element uses heading role with specific text content

---

## Test Data Requirements

### Login Credentials
```json
{
  "validLogin": {
    "validUserName": "admin",
    "validPassword": "admin123"
  }
}
```

### Expected Tooltip Text
```
"You are currently in Main Dispensary dispensary. To change, you can always click here."
```

---

## Browser & Environment Support
- **Browsers:** Chromium, Firefox, WebKit
- **Test Mode:** Headed/Headless
- **Platform:** Windows, macOS, Linux
- **Application URL:** https://healthapp.yaksha.com

---

## Success Criteria
✅ Test passes when:
- Login is successful
- Dispensary navigation works
- Main Dispensary selection is successful  
- Tooltip appears on hover
- Tooltip text matches expected content exactly

❌ Test fails when:
- Login credentials are invalid
- Navigation elements are not found
- Tooltip doesn't appear within timeout
- Tooltip text doesn't match expected content