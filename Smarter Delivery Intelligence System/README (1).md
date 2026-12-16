# Smart Delivery Partner Order Intelligence System

An AI-assisted Power Platform application that converts delivery screenshots into structured order records, validates the extracted information, and stores the results in SharePoint. It gives delivery partners a consolidated view of the order information they have collected across different commerce platforms.

The application focuses on **post-delivery order information management**. It complements the delivery platform rather than duplicating its operational features such as barcode scanning, QR scanning, OTP verification, or route tracking.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Solution Overview](#solution-overview)
- [Technology Stack](#technology-stack)
- [Solution Architecture](#solution-architecture)
- [End-to-End Workflow](#end-to-end-workflow)
- [How AI Builder and OCR Are Used](#how-ai-builder-and-ocr-are-used)
- [Data Validation](#data-validation)
- [SharePoint Data Structure](#sharepoint-data-structure)
- [Exception Handling](#exception-handling)
- [Power Apps Experience](#power-apps-experience)
- [Power Automate Flow Outline](#power-automate-flow-outline)
- [Security and Data Considerations](#security-and-data-considerations)
- [Possible Enhancements](#possible-enhancements)
- [Setup Overview](#setup-overview)
- [References](#references)

---

## Business Problem

Delivery partners may complete orders across multiple e-commerce or delivery platforms. The order information they need to retain—such as customer name, address, platform, product price, and package contents—can be spread across screenshots and different applications.

Manually entering this information into a central list is repetitive and can introduce errors. Uploading screenshots without checking the extracted values can also create incomplete or duplicate records.

The project addresses these problems by automating the conversion of screenshot content into structured data and validating the information before it is stored.

## Solution Overview

The delivery partner uploads a screenshot from the Power Apps application. A Power Automate cloud flow sends the image to the **AI Builder Text Recognition prebuilt model**, which uses optical character recognition (OCR) to detect printed or handwritten text.

The recognized text is then processed by an extraction and normalization step to map the relevant values to the application's order fields. Validation rules check the extracted data. Valid records are saved to a SharePoint list, while incomplete or suspicious records are flagged for review instead of being treated as verified orders.

### Information captured

| Field | Description |
|---|---|
| Customer Name | Name of the customer shown in the source screenshot |
| Customer Address | Delivery address shown in the source screenshot |
| Platform Name | E-commerce or delivery platform associated with the order |
| Product Price | Order/product amount extracted from the screenshot |
| Package Items | Product or item descriptions shown in the package/order details |

The solution can also store operational metadata such as upload time, uploaded-by user, validation status, review notes, and a reference to the source screenshot.

## Technology Stack

| Component | Purpose |
|---|---|
| **Power Apps (Canvas App)** | Provides the delivery partner interface to upload screenshots, review extracted information, correct values, and view saved orders. |
| **Power Automate** | Orchestrates image processing, OCR, field mapping, validation, duplicate checks, and SharePoint record creation. |
| **AI Builder – Text Recognition** | Performs OCR on the uploaded screenshot and returns machine-readable text. |
| **SharePoint Online** | Stores the structured order records and, optionally, exception/review records. |
| **Power Fx** | Controls the app experience, form behaviour, validation messages, and refresh of order data. |

> **OCR vs. field extraction:** OCR detects the text that appears in an image. A separate parsing/mapping step is responsible for identifying which detected text represents the customer name, address, platform, price, or package items. Keeping these steps separate makes the process easier to maintain when screenshot layouts change.

## Solution Architecture

```mermaid
flowchart TD
    A[Delivery partner uploads screenshot in Power Apps] --> B[Power Apps calls Power Automate]
    B --> C[AI Builder Text Recognition]
    C --> D[OCR output: recognized text and lines]
    D --> E[Field extraction and normalization]
    E --> F[Business validation rules]
    F --> G{Validation result}
    G -->|Valid| H[Check for possible duplicate]
    H --> I{Duplicate found?}
    I -->|No| J[Create verified order in SharePoint]
    I -->|Yes| K[Flag record for duplicate review]
    G -->|Incomplete or invalid| L[Create review item / return review status]
    J --> M[Return processing result to Power Apps]
    K --> M
    L --> M
    M --> N[Show saved order or attention required]
```

## End-to-End Workflow

### 1. Screenshot upload from Power Apps

- The delivery partner selects or captures a screenshot containing the order information.
- Power Apps passes the image file and its content to a Power Automate flow.
- The app can show a processing state while the flow handles the image.

### 2. OCR with AI Builder

- Power Automate invokes the AI Builder **Recognize text in an image or a PDF document** action.
- The uploaded image is provided as the action's file/image input.
- AI Builder detects text and returns the recognized content, including full-text and line-level output.

### 3. Extract and normalize the order fields

The flow processes the OCR output and maps the detected text to the application's fields:

- Customer name
- Customer address
- Platform name
- Product price
- Package items

The extraction logic should account for the screenshot formats used by the supported platforms. Normalization can include trimming whitespace, removing unwanted line breaks, standardizing platform labels, and converting the price into a numeric/currency value.

For example, OCR may return a block of text such as:

```text
Customer: Rahul Sharma
Address: 24 Example Road, Pune
Platform: Example Marketplace
Order Amount: Rs. 1,299.00
Items: Sports Shoes, Size 9
```

The extraction step maps that text to a structured record:

```json
{
  "CustomerName": "Rahul Sharma",
  "CustomerAddress": "24 Example Road, Pune",
  "PlatformName": "Example Marketplace",
  "ProductPrice": 1299.00,
  "PackageItems": "Sports Shoes, Size 9"
}
```

*The values above are illustrative sample data, not records from a real customer.*

### 4. Validate the extracted values

Before creating an order record, the flow checks whether the required fields are present and whether the values are usable. See [Data Validation](#data-validation).

### 5. Check for possible duplicates

The flow can compare the extracted order with existing SharePoint records. Where the source screenshot contains a platform order/reference number, that identifier should be the preferred duplicate key. If no source order number is available, the flow can use a combination of normalized fields—such as customer, platform, amount, items, and a suitable date or upload window—to flag a **possible** duplicate for review.

A matching customer name alone should not be treated as proof of a duplicate because one customer can legitimately place multiple orders.

### 6. Save the result to SharePoint

- Valid, non-duplicate records are created in the SharePoint Orders list with a `Verified` status.
- Incomplete or suspicious records are flagged with a review status and a reason.
- The flow returns the processing result to Power Apps so the delivery partner knows whether the order was saved or needs attention.

## How AI Builder and OCR Are Used

This solution uses the **AI Builder Text Recognition prebuilt model**. The model applies OCR to identify printed or handwritten text in an uploaded image and converts that text into machine-readable output.

### OCR processing in Power Automate

A typical cloud flow contains these steps:

1. **Trigger – Power Apps (V2):** Receive the uploaded image file from the canvas app.
2. **AI Builder – Recognize text in an image or a PDF document:** Pass the file content to the Text Recognition model.
3. **Read the OCR output:** Use the full-document/full-page text or process the returned text lines.
4. **Parse the text:** Map the recognized content to the order fields expected by the SharePoint list.
5. **Normalize and validate:** Clean values, apply field checks, and classify the record.
6. **SharePoint – Create item:** Save the verified order, or create/update a review item when the record needs manual attention.
7. **Respond to Power Apps:** Return a processing status and a useful message to the user.

### What AI Builder does—and what the flow does

| Responsibility | Component |
|---|---|
| Detect characters and words in the screenshot | AI Builder Text Recognition (OCR) |
| Return recognized text and text lines | AI Builder output |
| Identify which text is the customer, address, platform, price, or items | Field extraction/parsing logic in the flow (or a separately configured extraction model/prompt) |
| Clean and standardize values | Power Automate expressions/business logic |
| Check required fields and business rules | Power Automate validation logic |
| Compare with existing order records | Power Automate + SharePoint queries |
| Persist structured order data | SharePoint connector |

This separation is important: **OCR recognizes text; it does not automatically understand every business field in every possible screenshot layout.** If source layouts vary significantly, the field extraction stage should be adapted—for example, by using a suitable AI prompt or a trained AI Builder document-processing model where the documents have a repeatable structure. The extraction method should be tested against real, representative screenshots before production use.

## Data Validation

Validation is performed after OCR and field mapping, but before an order is marked as verified.

| Validation | Example rule | Result when rule fails |
|---|---|---|
| Required customer name | Customer name must not be blank | Needs Review |
| Required address | Address must not be blank | Needs Review |
| Platform check | Platform must match a supported platform value or be reviewed | Needs Review |
| Price format | Price must be parseable as a number/currency value | Needs Review |
| Price sanity check | Price must be greater than zero and within configured business limits | Needs Review |
| Package items | Item description must be present where required | Needs Review |
| Duplicate check | Source order reference or duplicate fingerprint must not match an existing order | Possible Duplicate |

### Example validation outcomes

- **Verified:** Required values are present and pass the configured checks.
- **Needs Review:** A required value is missing, unclear, or cannot be parsed reliably.
- **Possible Duplicate:** The record appears to match an existing order and needs confirmation.
- **Rejected:** The image cannot be processed or the record is not suitable for saving.

The flow should not silently discard an order when validation fails. It should return a clear reason and provide a review path in the app.

## SharePoint Data Structure

The main SharePoint list can be named **Delivery Orders**.

| Column | Suggested SharePoint type | Purpose |
|---|---|---|
| Title / Order Reference | Single line of text | Internal order reference generated by the application, unless a source reference is available |
| Customer Name | Single line of text | Extracted customer name |
| Customer Address | Multiple lines of text | Extracted address |
| Platform Name | Choice or single line of text | Source commerce/delivery platform |
| Product Price | Currency | Parsed order/product price |
| Package Items | Multiple lines of text | Extracted package contents |
| Validation Status | Choice | Verified, Needs Review, Possible Duplicate, Rejected |
| Validation Notes | Multiple lines of text | Explanation of validation or review outcome |
| Source Order ID | Single line of text | Original order reference, when visible in the screenshot |
| Source Image Link | Hyperlink | Link to the uploaded source image, if retained |
| Uploaded By | Person | Delivery partner who submitted the screenshot |
| Uploaded On | Date and time | Submission timestamp |
| Batch ID | Single line of text | Optional grouping of orders uploaded during a work session/day |
| Duplicate Key | Single line of text | Optional normalized key used for duplicate comparison |

The original five business fields remain the core order data. The additional columns provide traceability, validation, and operational management. A separate **Order Exceptions** list can be introduced if review items need their own lifecycle and ownership.

## Exception Handling

The application uses an exception-first approach so the delivery partner does not need to inspect every successfully processed order.

Examples of exceptions include:

- Customer name or address could not be identified.
- The product price could not be converted into a valid number.
- Package item text is missing or unclear.
- The screenshot is unreadable or unsupported.
- A possible duplicate order is detected.

The Power Apps review experience can show the extracted values alongside the validation message. The delivery partner can correct the relevant fields and submit the record again. The corrected record should retain an appropriate status and, where required, a note that it was manually corrected.

## Power Apps Experience

The canvas app is designed around a small number of delivery-partner tasks:

1. **Upload screenshot:** Select or capture the image to be processed.
2. **Review extraction:** Check the values returned by the OCR and extraction process.
3. **Resolve exceptions:** Correct missing or inaccurate values and confirm possible duplicates.
4. **View orders:** Browse the partner's consolidated order records, with filters for validation status, platform, or upload date.
5. **Review daily activity:** See counts of submitted orders, verified records, and records that still need attention.

The app is intended to organize and validate order information. It is not intended to replace the source delivery application.

## Power Automate Flow Outline

A practical cloud flow can be organized into the following logical stages:

```text
Power Apps (V2) trigger
    |
    v
Receive image file and metadata
    |
    v
AI Builder: Recognize text in an image or PDF
    |
    v
Read full text / OCR text lines
    |
    v
Parse fields into order values
    |
    v
Normalize text and numeric values
    |
    v
Validate required fields and business rules
    |
    v
Query SharePoint for an existing source order / possible duplicate
    |
    +---- Valid and unique --------> Create item: Delivery Orders (Verified)
    |
    +---- Missing/unclear values --> Create or flag review item (Needs Review)
    |
    +---- Possible duplicate ------> Flag for duplicate review
    |
    v
Return result to Power Apps
```

Recommended flow practices:

- Use clear scopes or child flows to separate OCR, extraction, validation, and persistence.
- Add error handling for unsupported files, empty OCR output, AI Builder failures, and SharePoint failures.
- Keep the raw OCR text only when there is a business need to troubleshoot or audit extraction. Apply appropriate access and retention controls if it is stored.
- Return a structured response to Power Apps, such as processing status, order reference, and review message.
- Avoid creating a verified record until validation has completed successfully.

## Security and Data Considerations

Customer names and delivery addresses are personal information. The implementation should:

- Restrict the SharePoint list and uploaded-image library to authorized users.
- Apply least-privilege permissions to delivery partners and administrators.
- Avoid exposing one partner's records to another partner unless the business process explicitly requires it.
- Define retention rules for uploaded screenshots and raw OCR text.
- Review Power Platform environment and data-loss-prevention policies before deployment.
- Avoid using real customer data in development screenshots, demos, or source-control examples.

## Possible Enhancements

The following can be added as later iterations once the core OCR-to-SharePoint process is stable:

- **Delivery batches:** Group orders uploaded during a defined work session or day and show batch-level processing progress.
- **Customer order grouping:** Identify multiple orders associated with the same customer without incorrectly merging separate purchases.
- **Daily intelligence summary:** Summarize order volume, platform distribution, verified records, and pending exceptions.
- **Exception trends:** Track recurring extraction issues by platform or field to identify where the process needs improvement.
- **Improved duplicate detection:** Prefer a source order ID and use a carefully designed fallback matching rule only when that ID is unavailable.

These enhancements should be treated as separate capabilities; they are not prerequisites for the core OCR and SharePoint workflow.

## Setup Overview

The following is a high-level deployment checklist. Exact configuration depends on the Power Platform environment and the screenshot formats supported by the solution.

1. Create or select a Power Platform environment with the required Power Apps, Power Automate, and AI Builder entitlements/capacity.
2. Create the SharePoint **Delivery Orders** list using the columns described above.
3. Create a canvas app with an image upload/capture experience and a review screen.
4. Create a Power Automate cloud flow using the **Power Apps (V2)** trigger and a file input.
5. Add the AI Builder **Recognize text in an image or a PDF document** action and pass the uploaded file content to it.
6. Add the field extraction, normalization, validation, and duplicate-checking stages.
7. Add SharePoint create/update actions for verified and review records.
8. Return the processing outcome to Power Apps and test with representative screenshots from every supported platform.
9. Configure permissions, error handling, monitoring, and retention before production deployment.

## References

- [Microsoft Learn – Use the text recognition prebuilt model in Power Automate](https://learn.microsoft.com/en-us/ai-builder/flow-text-recognition)
- [Microsoft Learn – Text recognition prebuilt AI model](https://learn.microsoft.com/en-us/ai-builder/prebuilt-text-recognition)
- [Microsoft Learn – Use the text recognizer component in Power Apps](https://learn.microsoft.com/en-us/ai-builder/prebuilt-text-recognizer-component-in-powerapps)
- [Microsoft Learn – AI Builder in Power Automate overview](https://learn.microsoft.com/en-us/ai-builder/use-in-flow-overview)

---

## Project Outcome

The application transforms screenshots into structured, reviewable order data through an AI-assisted OCR and validation pipeline. By reducing manual entry, checking data quality before storage, and consolidating order information in SharePoint, it helps delivery partners maintain a more reliable view of the orders they have collected throughout the day.
