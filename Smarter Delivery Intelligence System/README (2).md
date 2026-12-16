# Smart Delivery Partner Order Intelligence System

An AI-enabled Microsoft Power Platform application that captures order information from delivery screenshots, extracts predefined business fields with a **custom AI Builder Document Processing model**, validates the extracted values, and stores verified order records in SharePoint Online.

The application is designed to help delivery partners maintain a consolidated and reliable view of the order information they collect across different delivery and commerce platforms. It focuses on post-delivery order information management rather than replicating operational features of the source delivery application, such as barcode scanning, QR scanning, OTP verification, or route tracking.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Solution Overview](#solution-overview)
- [Technology Stack](#technology-stack)
- [Solution Architecture](#solution-architecture)
- [End-to-End Workflow](#end-to-end-workflow)
- [AI Builder Document Processing Model](#ai-builder-document-processing-model)
- [Extracted Order Information](#extracted-order-information)
- [Data Validation and Confidence Checks](#data-validation-and-confidence-checks)
- [SharePoint Data Structure](#sharepoint-data-structure)
- [Exception Handling](#exception-handling)
- [Power Automate Flow Design](#power-automate-flow-design)
- [Security and Data Considerations](#security-and-data-considerations)
- [Possible Enhancements](#possible-enhancements)
- [Setup Overview](#setup-overview)
- [Microsoft Learn References](#microsoft-learn-references)

---

## Business Problem

Delivery partners can complete orders across multiple e-commerce or delivery platforms. The information associated with those orders—such as customer name, delivery address, platform name, product price, and package contents—is displayed in the source applications and may need to be captured from screenshots.

Manually entering every order into a centralized application is repetitive and can introduce data-entry errors. A simple text-recognition step is also insufficient on its own: identifying words in a screenshot is different from understanding which words represent the customer, address, platform, price, or package items.

The project addresses this problem by using a trained AI Builder Document Processing model to extract the application's required fields from uploaded screenshots. Power Automate then validates the model output before creating a structured SharePoint record.

## Solution Overview

The delivery partner uploads an order screenshot through a Power Apps canvas application. Power Automate receives the image and passes it to a published **AI Builder Document Processing model** using the **Process documents** action.

The model has been configured to extract the order fields required by the application. Its output includes extracted field values and confidence scores. Power Automate maps and normalizes those values, applies validation rules, and creates a SharePoint item when the record meets the configured checks. Records that fail validation are routed for review rather than being treated as verified data.

### Main information captured

| Field | Description |
|---|---|
| Customer Name | Customer name displayed in the order screenshot |
| Customer Address | Delivery address displayed in the screenshot |
| Platform Name | E-commerce or delivery platform associated with the order |
| Product Price | Product/order price extracted from the screenshot |
| Package Items | Product or item descriptions associated with the package |

The solution can also retain operational metadata such as upload time, uploaded-by user, validation status, confidence values, and a reference to the original image.

## Technology Stack

| Component | Purpose |
|---|---|
| **Power Apps (Canvas App)** | Provides the delivery partner interface to upload screenshots, view processing results, review extracted values, and access saved orders. |
| **Power Automate** | Orchestrates file handling, AI Builder model execution, field mapping, normalization, validation, exception handling, and SharePoint record creation. |
| **AI Builder – Document Processing model** | Uses a trained custom model to identify and extract the predefined order fields from uploaded screenshots/documents. |
| **OCR / text recognition within document processing** | Enables the model to read text in the input image as part of the document extraction process. It is not configured as a separate Text Recognition action in this solution. |
| **SharePoint Online** | Stores the structured order information and its validation status. |
| **Power Fx** | Supports the app's upload experience, form behaviour, validation messages, and refresh of order data. |

---

## Solution Architecture

```mermaid
flowchart TD
    A[Delivery partner selects screenshot in Power Apps] --> B[Power Apps passes image to Power Automate]
    B --> C[Process documents - AI Builder]
    C --> D[Trained Document Processing model]
    D --> E[Extracted field values and confidence scores]
    E --> F[Power Automate mapping and normalization]
    F --> G[Business validation and confidence checks]
    G --> H{Validation passed?}
    H -->|Yes| I[Create verified item in SharePoint]
    H -->|No| J[Return Needs Review result]
    I --> K[Return processing result to Power Apps]
    J --> K
    K --> L[Show saved order or request correction]
```

## End-to-End Workflow

### 1. Screenshot upload in Power Apps

1. The delivery partner selects or uploads a screenshot containing the order details.
2. Power Apps passes the image file or file content to a Power Automate cloud flow.
3. The application displays a processing state while the flow processes the uploaded image.

### 2. Invoke the AI Builder Document Processing model

1. The cloud flow receives the image content from Power Apps.
2. The flow invokes the AI Builder **Process documents** action.
3. The published custom Document Processing model is selected in the action.
4. The input file content and corresponding document type (for example, JPEG or PNG) are provided to the model.
5. AI Builder analyzes the image and returns the fields configured in the trained model, together with confidence scores for the extracted values.

> Microsoft renamed the Power Automate action previously called **Extract information from documents** to **Process documents** in May 2025. The action uses a trained and published AI Builder Document Processing model.

### 3. Map and normalize the extracted data

Power Automate uses the model's dynamic outputs to map the extracted values to the application's order fields. The flow can normalize the values before validation, for example:

- Trim leading/trailing spaces from customer and platform names.
- Clean unwanted line breaks in address and item descriptions.
- Convert the extracted price string into a numeric value suitable for a SharePoint Currency column.
- Standardize platform labels against the values accepted by the application.

The model's **field value** output is used as the extracted data. Its associated **confidence score** can be used by subsequent conditions to determine whether a value should be accepted automatically or reviewed.

### 4. Validate the extracted fields

Power Automate checks the extracted values against the application's business rules. Examples include checking that required fields are populated, that the price can be converted into a number, and that the model's confidence scores satisfy the configured acceptance criteria.

### 5. Save the validated record to SharePoint

- If the record passes the configured checks, Power Automate creates an item in the SharePoint Orders list.
- If required values are missing, invalid, or below the configured confidence criteria, the flow returns a review status to Power Apps so the delivery partner can correct the information.
- The app displays the processing result so the partner can distinguish a successfully saved record from one requiring attention.

---

## AI Builder Document Processing Model

### Why a Document Processing model is used

The application needs more than raw text recognition. It needs specific values from an order screenshot, mapped to known business fields. A custom AI Builder Document Processing model is configured for those fields so the flow can consume structured extraction outputs rather than manually searching one large block of OCR text for every value.

The model is trained and published in AI Builder before it is selected in Power Automate. During model creation, the required information to extract is defined—for example, text fields, number fields, dates, checkboxes, or tables as appropriate to the source document.

### Model configuration for this application

The model's extraction schema is aligned with the order information required by the SharePoint list:

| Model field | Intended extracted information | Destination in SharePoint |
|---|---|---|
| `CustomerName` | Customer's name | Customer Name |
| `CustomerAddress` | Customer's delivery address | Customer Address |
| `PlatformName` | Platform shown in the order screenshot | Platform Name |
| `ProductPrice` | Order/product amount | Product Price |
| `PackageItems` | Item or product descriptions | Package Items |

The field names above describe a suggested naming convention for the model. Use the exact field names configured in your own published AI Builder model when selecting dynamic content in Power Automate.

### Training the model

A typical model preparation process is:

1. Open AI Builder and choose **Extract custom information from documents**.
2. Create a custom Document Processing model.
3. Define the fields that the model must extract, matching the order schema.
4. Upload representative order screenshots/documents and tag the corresponding values in the samples.
5. Train the model, review its extraction results, make corrections to the training labels if needed, and retrain when appropriate.
6. Publish the model so it can be selected in Power Automate.

The training examples should represent the screenshots the application is expected to process. When source platforms use substantially different layouts, assess whether separate document collections or model configurations are needed. Microsoft's documentation describes collections for grouping documents that share a layout and specifies sample-document requirements for training.

### How the model is used in Power Automate

The cloud flow uses the AI Builder **Process documents** action:

| Action input/output | Usage in this application |
|---|---|
| AI Model | Select the published custom Document Processing model. |
| Document type | Specify the input file type supported by the action, such as JPEG Image, PNG Image, or PDF Document. |
| Form | Pass the image/file content received from Power Apps. |
| `<field> value` | Use the extracted value for the relevant order field. |
| `<field> confidence score` | Use the confidence score to help decide whether the extracted value can pass validation. |

Confidence scores are numeric values between `0` and `1`. A value closer to `1` indicates higher model confidence in that prediction. The application can apply field-specific thresholds based on testing with representative screenshots; thresholds should be configured and validated rather than assumed to be universally correct.

### Document Processing model vs. standalone Text Recognition

| Standalone Text Recognition | Custom Document Processing model |
|---|---|
| Recognizes text contained in an image or document. | Extracts the specific fields defined and trained for the document type. |
| Primarily returns recognized text. | Returns structured field values and confidence scores for configured fields (and table values when a table is configured). |
| Additional parsing is needed to map raw text to business fields. | The model is trained to identify the business fields required by the application. |

**This project uses the custom Document Processing model.** The flow consumes its structured field outputs; it does not describe the implementation as a separate standalone Text Recognition action followed by manual parsing of a full OCR text block.

---

## Extracted Order Information

The model is configured around the information needed to create an order record.

| Extracted information | Example value (illustrative only) | Validation/use |
|---|---|---|
| Customer Name | Rahul Sharma | Check that the value is present. |
| Customer Address | 24 Example Road, Pune | Check that the value is present and readable. |
| Platform Name | Example Marketplace | Check against supported platform values, if a controlled list is used. |
| Product Price | 1299.00 | Convert to a numeric/currency value and apply price rules. |
| Package Items | Sports Shoes, Size 9 | Check that item information is present where required. |

The model can be configured to extract package contents as a text field. If the source document presents line items in a consistent tabular structure and item-level processing is required, a table can be defined in the model and its rows processed in Power Automate.

Example of the structured record after extraction and mapping:

```json
{
  "CustomerName": "Rahul Sharma",
  "CustomerAddress": "24 Example Road, Pune",
  "PlatformName": "Example Marketplace",
  "ProductPrice": 1299.00,
  "PackageItems": "Sports Shoes, Size 9"
}
```

*The example values are fictional and are included only to illustrate the field mapping.*

---

## Data Validation and Confidence Checks

AI Builder provides extracted values and confidence scores. Power Automate applies the business validation rules before saving a record as verified. Confidence is one input to validation; it does not replace business rules or user review.

| Validation | Example rule | Outcome when it fails |
|---|---|---|
| Customer name | Customer name must not be blank. | Needs Review |
| Customer address | Address must not be blank. | Needs Review |
| Platform name | Platform must be recognized or manually confirmed. | Needs Review |
| Product price | Price must be convertible to a numeric/currency value and must satisfy the configured range. | Needs Review |
| Package items | Item details must be present where required. | Needs Review |
| Field confidence | Each required field must meet its configured confidence threshold. | Needs Review |
| Duplicate check (optional rule) | Compare a source order reference or a normalized combination of fields with existing records. | Possible Duplicate |

### Example validation logic

The following is illustrative flow logic. Replace the field references and threshold values with the dynamic content names and rules configured in the actual solution.

```text
IF
    CustomerName is not empty
    AND CustomerAddress is not empty
    AND PlatformName is recognized
    AND ProductPrice can be converted to a number
    AND ProductPrice is greater than 0
    AND PackageItems is present (when required)
    AND required field confidence scores meet configured thresholds
THEN
    Create the order as Verified in SharePoint
ELSE
    Return Needs Review to Power Apps
```

AI Builder document-processing outputs for extracted fields are returned as strings. Convert a price to a numeric value before writing it to a SharePoint Currency column. For example, Power Automate's `float()` expression can be used for a decimal price after confirming that the extracted string is in a compatible format:

```text
float(<ProductPrice value>)
```

The validation thresholds and price limits should be selected using real test screenshots and adjusted to balance automatic processing with the risk of accepting incorrect values.

## SharePoint Data Structure

The main SharePoint list can be named **Delivery Orders**.

| Column | Suggested SharePoint type | Purpose |
|---|---|---|
| Title / Order Reference | Single line of text | Internal order reference or source order reference, where available |
| Customer Name | Single line of text | Customer name extracted by AI Builder |
| Customer Address | Multiple lines of text | Customer address extracted by AI Builder |
| Platform Name | Choice or single line of text | E-commerce/delivery platform |
| Product Price | Currency | Validated numeric product/order amount |
| Package Items | Multiple lines of text | Extracted package contents |
| Validation Status | Choice | Verified, Needs Review, Possible Duplicate |
| Validation Notes | Multiple lines of text | Reason for manual review or validation result |
| Customer Name Confidence | Number | AI Builder confidence score, if retained |
| Address Confidence | Number | AI Builder confidence score, if retained |
| Platform Confidence | Number | AI Builder confidence score, if retained |
| Price Confidence | Number | AI Builder confidence score, if retained |
| Items Confidence | Number | AI Builder confidence score, if retained |
| Source Image Link | Hyperlink | Reference to the uploaded screenshot, if retained |
| Uploaded By | Person | Delivery partner who uploaded the image |
| Uploaded On | Date and time | Upload timestamp |
| Batch ID | Single line of text | Optional grouping of records from a delivery session/day |

The five business fields remain the core order data. The additional columns support traceability and review. The confidence columns are optional: store them if the application needs to audit or analyze the model's extraction quality.

## Exception Handling

The application should make records requiring attention visible to the delivery partner instead of silently saving uncertain values as verified data.

Examples include:

- A required field is missing from the model output.
- The address or item description is incomplete.
- The extracted price cannot be converted into a numeric value.
- One or more required fields do not meet the configured confidence threshold.
- The uploaded screenshot is unsupported, unreadable, or cannot be processed.
- A possible duplicate is detected by an optional duplicate-checking rule.

A review path can display the extracted values in Power Apps, allow the delivery partner to correct them, and submit the corrected record for validation and SharePoint creation. A separate SharePoint exceptions list can be added if review records need their own ownership and lifecycle.

## Power Automate Flow Design

A representative cloud-flow sequence is:

1. **Trigger – Power Apps (V2):** Receive the image/file content and any required context from the canvas app.
2. **AI Builder – Process documents:** Select the published Document Processing model, set the document type, and pass the uploaded file content.
3. **Map model outputs:** Select the dynamic content for each configured field's value and confidence score.
4. **Normalize values:** Trim text, standardize supported platform labels, and convert the price to a numeric value.
5. **Validate fields:** Check required values, formats, allowed values, configured confidence thresholds, and any other business rules.
6. **Condition:** Route the record based on the validation result.
7. **SharePoint – Create item:** Create the structured order item when validation succeeds.
8. **Review branch:** Return a review status and reason to Power Apps when validation fails.
9. **Respond to Power Apps:** Return the result so the app can show confirmation or request corrections.

The exact action names for the trigger, SharePoint operations, and response depend on the flow design. The AI Builder action used for the model inference is **Process documents**.

## Security and Data Considerations

- Restrict access to the Power Apps application and SharePoint lists to authorized delivery partners and administrators.
- Apply appropriate SharePoint permissions to customer names and delivery addresses, which are personal information.
- Store screenshot files only where required and apply suitable retention and access controls.
- Avoid placing customer information in diagnostic messages or unnecessary flow notifications.
- Provide a manual review path for low-confidence or incomplete extractions.
- Test the model with representative screenshots from each supported platform and review its field-level accuracy before relying on automated validation.

## Possible Enhancements

These are extension ideas and should be treated as future enhancements unless they have been implemented in the application:

- **Duplicate order detection:** Use a source order ID where available, or compare normalized field combinations and flag potential matches for review.
- **Customer order grouping:** Group multiple orders associated with the same customer/address while retaining each order as an individual record.
- **Daily delivery batch summary:** Summarize the number of uploaded, verified, and review-required records for a delivery session.
- **Order exception queue:** Provide a focused list of records that need correction or confirmation.
- **Extraction quality monitoring:** Report recurring low-confidence fields and model correction rates to help identify screenshots or layouts that need better training examples.

## Setup Overview

The following is a high-level deployment checklist. Environment-specific connection references, permissions, and field names must be configured for the target tenant.

1. Create the SharePoint **Delivery Orders** list with the required columns.
2. Create and train the AI Builder custom Document Processing model using representative order screenshots/documents.
3. Define the fields to extract and publish the model.
4. Create a Power Automate cloud flow with a Power Apps trigger and the AI Builder **Process documents** action.
5. Map the model output values and confidence scores to the flow's validation logic.
6. Configure the SharePoint Create item action for validated records.
7. Configure the review response for records that fail validation.
8. Connect the flow to the Power Apps upload interface and test end-to-end with sample screenshots from every supported platform/layout.

---

## Microsoft Learn References

- [Document processing model overview – AI Builder](https://learn.microsoft.com/en-us/ai-builder/form-processing-model-overview)
- [Create a document processing custom model in AI Builder](https://learn.microsoft.com/en-us/ai-builder/create-form-processing-model)
- [Use the document processing model in Power Automate](https://learn.microsoft.com/en-us/ai-builder/form-processing-model-in-flow)
- [FAQ for document processing – AI Builder](https://learn.microsoft.com/en-us/ai-builder/form-processing-faq)

---

**Project focus:** Use AI Builder's trained Document Processing model to convert order screenshots into structured business data, apply validation to the extracted fields, and store reliable order records in SharePoint for delivery-partner productivity and order intelligence.
