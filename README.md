# Prepare a Semantic Model for AI

## Introduction

Copilot in [Power BI](https://app.powerbi.com/) relies on semantic model metadata to generate accurate responses. Without semantic model preparation, Copilot can misinterpret business terminology, use incorrect measures, or return inconsistent answers.

Preparing the semantic layer improves data understanding and aligns AI-generated responses with business expectations.

### Objectives

This lab demonstrates how to:

- Simplify the AI data schema to focus Copilot on business-relevant fields.
- Write AI instructions that provide business context and terminology.
- Create verified answers that return predefined visuals for common questions.
- Add synonyms through Q&A linguistic modeling.
- Test AI preparation using the Copilot pane and HCAAT diagnostics.
- Mark a semantic model as **Approved for Copilot**.

### Estimated Duration

**30 minutes**

---

## General Evaluation

## Key Aspects

### Semantic Model Preparation

Preparing the semantic model improves Copilot response quality by exposing only business-relevant data.

Key practices include:

- Hiding technical and ETL-related fields.
- Providing business terminology and context.
- Creating verified answers.
- Defining synonyms.
- Validating Copilot behavior using HCAAT.

### Important Notes

> **Note**
>
> A paid Microsoft Fabric capacity is required. Fabric Trial capacity does not support Copilot capabilities.

> **Note**
>
> Power BI Desktop (November 2025 or newer) is required. User interface elements may vary by version.

> **Important**
>
> If the **"You do not have access to Copilot"** message appears, sign in to Power BI, close Power BI Desktop, and reopen it.

> **Note**
>
> If the **Prep for AI** tabs are disabled:
>
> - Open **Modeling** > **Q&A setup**.
> - Enable Q&A for the model.
> - Close the dialog and reopen **Prep data for AI**.

> **Tip**
>
> The snippets used throughout the lab can be downloaded from the provided snippets file.

---

## Architecture & Environment

### Prerequisites

- Paid Microsoft Fabric capacity (F2 or higher).
- Power BI Desktop (November 2025 or newer).
- Internet connectivity.
- Access to Power BI Service.

### Environment Components

| Component | Purpose |
|------------|-----------|
| Microsoft Fabric Workspace | Hosts the semantic model and report |
| Power BI Desktop | Authoring and AI preparation |
| Power BI Service | Validation and approval |
| Copilot | Natural language analysis |
| HCAAT | Copilot diagnostics and reasoning inspection |

---

## Workflow

# Activity 1: Environment Setup

Prepare the workspace, download lab assets, and connect Power BI Desktop to a Fabric capacity that supports Copilot.

## Sub-Activity 1.1: Create a Workspace

- [X] Open **Power BI** from the Fabric home page.
- [X] Select **Workspaces** > **New workspace**.
- [X] Create a workspace (for example, `dp_fabric`).
- [X] Select a licensing mode with a paid Fabric capacity (F2 or higher).
- [X] Select **Apply**.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/10ab2d48-6d0d-4d85-8506-604153450395" />

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/b407eed2-b804-450a-a375-b8a3d36484cb" />


## Sub-Activity 1.2: Download Lab Files

- [X] Download the [30-prepare-model-ai.zip](https://github.com/MicrosoftLearning/mslearn-fabric/raw/refs/heads/main/Allfiles/Labs/30/30-prepare-model-ai.zip) package.
- [X] Save the file to the **Downloads** folder.
- [X] Extract contents into a `30-prepare-model-ai` folder.

## Sub-Activity 1.3: Open the Starter Report

- [X] Open `30-Starter-Sales Analysis.pbix`.
- [X] Ignore warnings requesting changes to be applied.
- [X] Close warning dialogs without selecting **Discard changes**.

## Sub-Activity 1.4: Connect Copilot

- Microsoft Fabric Portal

- [X] Select **Home** > **Copilot**.
- [X] Select the created workspace.
- [X] Select **Connect**.
- [X] Verify that **Prep data for AI** is available on the ribbon.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/38beeaf0-1542-4efa-bcc8-c64dedda69fa" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/dc496370-cfe7-470f-806b-c0197a15af57" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/276b83a8-77ff-4ae0-bc18-7db7b9620ad4" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e12e4f17-2e27-4cc3-83ee-9bdf27a5cc25" />

---

# Activity 2: Simplify the Data Schema

Remove technical fields that do not contribute to business-oriented AI experiences.

## Sub-Activity 2.1: Open AI Schema Preparation

- [X] Select **Home** > **Prep data for AI**.
- [X] Open **Simplify the data schema**.

## Sub-Activity 2.2: Retain Business-Relevant Fields

### Customer Table

- [X] Keep only:
  - `City`
  - `CustomerName`

### Date Table

- [X] Keep only:
  - `Date`
  - `Day`
  - `Month`
  - `Year`

### Product Table

- [X] Keep only:
  - `Category`
  - `ListPrice`
  - `ProductName`
  - `StandardCost`
  - `Subcategory`

### Sales Table

- [X] Keep only:
  - `LineTotal`
  - `OrderDate`
  - `OrderQty`
  - `Profit`
  - `Profit Margin`
  - `SalesOrderID`
  - `Total Sales`
  - `TotalCost`
  - `UnitPrice`

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2582b751-25b8-42fd-a74e-d2f00397cc14" />

## Sub-Activity 2.3: Apply Changes

- [X] Select **Apply**.

### Expected Result

The following field types are excluded:

- Surrogate keys:
  - `CustomerKey`
  - `ProductKey`
- Sort columns:
  - `Day (Sort Order)`
  - `Month (Sort Order)`
- ETL metadata:
  - `LoadDate`
  - `SourceSystem`
- Internal identifiers:
  - `SalesOrderLineNumber`

### Validation

- [ ] Confirm the `LoadDate` hierarchy is removed.
- [ ] Confirm the dedicated `Date` table remains available for time analysis.

---

# Activity 3: Add AI Instructions

Provide business context, terminology, and AI guidance.

## Sub-Activity 3.1: Configure Instructions

- [ ] Open **Prep data for AI**.
- [ ] Select **Add AI instructions**.
- [ ] Enter the following content:

```text
This model contains retail sales data for an outdoor recreation products company.

Key business terminology:
- "Revenue" and "sales" refer to the Total Sales measure.
- Products are organized by Category and Subcategory.

Analysis guidance:
- When users ask about "top products," rank by Total Sales descending.
- When users ask about profitability, use the Profit Margin measure (percentage), not the Profit measure (absolute amount).
- Customers are identified by CustomerName, not CustomerKey.

Data scope: This model covers retail sales from January 2024 through December 2025.
```

- [ ] Select **Apply**.
- [ ] Select **Close**.

### Expected Result

Copilot uses business terminology and analysis guidance when interpreting questions.

---

# Activity 4: Create Verified Answers

Configure predefined visual responses for frequently asked business questions.

## Sub-Activity 4.1: Create a Verified Answer for Total Sales

- [ ] Select the **Total Sales** card visual.
- [ ] Open the visual menu (**...**).
- [ ] Select **Set verified answer**.
- [ ] Add the following trigger phrases:

```text
What were total sales?
Show me total revenue
How much did we sell?
```

- [ ] Select **Apply**.

## Sub-Activity 4.2: Create a Verified Answer for Sales by Category

- [ ] Select the **Sales by Category** visual.
- [ ] Select **Set verified answer**.
- [ ] Add the following trigger phrases:

```text
Show me sales by category
Which product categories have the most sales?
Break down revenue by product category
```

- [ ] Select **Apply**.
- [ ] Select **Close**.

### Expected Result

Questions matching configured triggers return predefined report visuals.

---

# Activity 5: Configure Linguistic Modeling

Add synonyms that improve natural language understanding.

## Sub-Activity 5.1: Open Q&A Setup

- [ ] Select **Modeling** > **Q&A setup**.
- [ ] Open the **Synonyms** tab.

## Sub-Activity 5.2: Configure Customer Synonyms

- [ ] Locate `Customer.CustomerName`.
- [ ] Add:

```text
buyer
client
```

## Sub-Activity 5.3: Configure Product Synonyms

- [ ] Locate `Product.Category`.
- [ ] Add:

```text
item
product category
```

- [ ] Select **OK** when prompted to share approved synonyms.

## Sub-Activity 5.4: Configure Profit Margin Synonyms

- [ ] Locate `Sales.Profit Margin`.
- [ ] Add:

```text
margin
profit percentage
profitability
```

## Sub-Activity 5.5: Configure Total Sales Synonyms

- [ ] Locate `Sales.Total Sales`.
- [ ] Add:

```text
income
revenue
total revenue
```

- [ ] Close **Q&A setup**.

### Expected Result

Copilot correctly maps alternative business terminology to model measures and fields.

---

# Activity 6: Publish the Solution

Make the semantic model available in Power BI Service.

## Sub-Activity 6.1: Publish the Report

- [ ] Save the report.
- [ ] Select **Publish**.
- [ ] Choose the created workspace.
- [ ] Wait for publishing to complete.
- [ ] Open the published report.

### Expected Result

The report and semantic model are available in Power BI Service.

---

# Activity 7: Validate Copilot Behavior

Confirm that semantic model preparation produces expected Copilot responses.

## Sub-Activity 7.1: Open Copilot

- [ ] Open the published report.
- [ ] Open the **Copilot** pane.
- [ ] Select **Understand the data** if available.

## Sub-Activity 7.2: Validate Verified Answers

- [ ] Submit:

```text
What were total sales?
```

- [ ] Verify that the predefined **Total Sales** card is returned.

- [ ] Submit:

```text
Show me sales by category
```

- [ ] Verify that the predefined category chart is returned.

## Sub-Activity 7.3: Validate Synonyms and AI Instructions

- [ ] Submit:

```text
Show me the top products by profitability
```

- [ ] Open **How Copilot arrived at this answer (HCAAT)**.
- [ ] Verify the use of **Profit Margin**.
- [ ] Confirm hidden fields are not used.

## Sub-Activity 7.4: Validate Open-Ended Queries

- [ ] Submit:

```text
Which city had the highest sales?
```

- [ ] Open HCAAT.
- [ ] Verify use of:
  - `City`
  - `Total Sales`
- [ ] Confirm surrogate keys and ETL metadata are not referenced.

### Remediation

- [ ] Update AI instructions if inaccurate responses occur.
- [ ] Add new verified answers when appropriate.
- [ ] Refine synonyms as needed.

---

# Activity 8: Approve the Semantic Model

Mark the semantic model as validated and ready for organizational AI usage.

## Sub-Activity 8.1: Configure Copilot Approval

- [ ] Return to the workspace.
- [ ] Refresh the browser if the semantic model is not visible.
- [ ] Open the semantic model **Settings**.
- [ ] Select **Copilot**.
- [ ] Enable **Approved for Copilot**.

### Expected Result

- Improved semantic model discoverability.
- Removal of approval warnings in standalone Copilot for Power BI.

---

# Activity 9: Clean Up Resources

Remove the lab environment after completion.

## Sub-Activity 9.1: Delete the Workspace

- [ ] Open the workspace in Power BI Service.
- [ ] Open **Workspace settings**.
- [ ] Select **Other**.
- [ ] Select **Remove this workspace**.

### Expected Result

All lab resources are removed.

---

## Media

### Downloaded Assets

| Asset | Purpose |
|---------|---------|
| 30-prepare-model-ai.zip | Lab files |
| 30-Starter-Sales Analysis.pbix | Starter Power BI report |
| 30-snippets.txt | Copilot questions and text snippets |

---

## Additional Information

### Training Resource

Related learning content:

- [Prepare the semantic layer for AI in Microsoft Fabric](https://learn.microsoft.com/training/modules/fabric-prepare-semantic-layer/)

### Copilot Validation Techniques

Use **How Copilot arrived at this answer (HCAAT)** to inspect:

- Measures used by Copilot.
- Fields selected by Copilot.
- Applied filters.
- Semantic model reasoning behavior.

---

## References

- [30-prepare-model-ai.zip](https://github.com/MicrosoftLearning/mslearn-fabric/raw/refs/heads/main/Allfiles/Labs/30/30-prepare-model-ai.zip)
- [30-snippets.txt](https://github.com/MicrosoftLearning/mslearn-fabric/raw/refs/heads/main/Allfiles/Labs/30/30-snippets.txt)
- [Microsoft Fabric Licenses](https://learn.microsoft.com/fabric/enterprise/licenses)
- [Power BI](https://app.powerbi.com/)
- [Power BI Desktop Download](https://www.microsoft.com/download/details.aspx?id=58494)
- [Prepare the Semantic Layer for AI in Microsoft Fabric](https://learn.microsoft.com/training/modules/fabric-prepare-semantic-layer/)
