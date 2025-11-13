# Parts & Materials Data Collection Form - Code Guide

## Overview

This form is designed to collect detailed information about parts and materials for manufacturing documentation. It dynamically creates form sections, validates input, structures data into JSON format, and can send that data to a webhook for automated document generation.

---

## Table of Contents

1. [Configuration Variables](#configuration-variables)
2. [Core Data Structure](#core-data-structure)
3. [Materials Section](#materials-section)
4. [Parts Section](#parts-section)
5. [JSON Generation](#json-generation)
6. [Webhook Integration](#webhook-integration)
7. [Helper Functions](#helper-functions)
8. [Common Modifications](#common-modifications)

---

## Configuration Variables

At the top of the JavaScript section, you'll find configuration variables that control key integrations:

```javascript
const WEBHOOK_URL = 'YOUR_WEBHOOK_URL_HERE';
```

**What it does:** Defines the endpoint where the form will send data when "Generate Documentation" is clicked.

**To modify:** Replace `'YOUR_WEBHOOK_URL_HERE'` with your actual Make.com (or other) webhook URL.

---

## Core Data Structure

The form uses three main tracking variables:

```javascript
let materialCounter = 0;  // Tracks total materials created
let partCounter = 0;      // Tracks total parts created
let materials = {};       // Stores active material IDs
```

### How they work:

- **materialCounter & partCounter:** Increment each time you add a material or part. They provide unique IDs (1, 2, 3, etc.)
- **materials object:** Keeps track of which materials currently exist. When a material is removed, its ID is deleted from this object. This is used to populate the material dropdown in parts.

**Example:**
```javascript
materials = {
  "1": true,
  "3": true,
  "5": true
}
// Materials 2 and 4 were deleted
```

---

## Materials Section

### Adding Materials - `addMaterial()`

**Location:** Line ~170

**What it does:**
1. Increments `materialCounter` to get a new unique ID
2. Removes "empty state" message if present
3. Creates HTML for a new material card with input fields
4. Adds the material ID to the `materials` object
5. Updates all part dropdowns to include the new material

**Key fields in each material:**
- Raw Material Number
- Raw Material Description
- Raw Material UOM (Unit of Measure)
- Vendor ID (dropdown with preset values)
- Custom Vendor ID (appears when "Other" is selected)

### Removing Materials - `removeMaterial(materialId)`

**Location:** Line ~200

**What it does:**
1. Finds and removes the material card from the page
2. Deletes the material ID from the `materials` object
3. Updates all part dropdowns to remove the deleted material
4. Shows "empty state" message if no materials remain

**Important:** When a material is removed, any parts that were using that material will have an empty material selection in the JSON output.

### Vendor ID Logic - `toggleVendorCustomInput(materialId)`

**Location:** Line ~330

**What it does:**
- Shows/hides the custom vendor ID input field based on dropdown selection
- If "Other" is selected, reveals a text input
- If preset vendor selected (Foster, Compounding Solutions, Peak), hides custom input

**Vendor ID mapping:**
- Foster → `1138`
- Compounding Solutions → `1015`
- Peak → `1769`
- Other → User enters custom value

---

## Parts Section

### Adding Parts - `addPart()`

**Location:** Line ~220

**What it does:**
1. Increments `partCounter` to get a new unique ID
2. Removes "empty state" message if present
3. Creates HTML for a new part card with all input fields
4. Updates the material dropdown to include all active materials

**Key fields in each part:**
- MIS Part Number (used for grouping in JSON)
- Tab (distinguishes variations of the same part number)
- Unit (inches or mm - used for dimension formatting)
- Dimensions: ID, OD, WT, Length (all with tolerance)
- Material (dropdown linked to materials section)
- Cert (certification level: 1, 2, or 3)

### Removing Parts - `removePart(partId)`

**Location:** Line ~290

**What it does:**
1. Finds and removes the part card from the page
2. Shows "empty state" message if no parts remain

### Duplicating Parts - `duplicatePart(sourcePartId)`

**Location:** Line ~305

**What it does:**
1. Reads all field values from the source part
2. Calls `addPart()` to create a new part
3. Copies all values into the new part
4. Scrolls to the newly created part

**Use case:** Great for creating multiple similar parts - duplicate and make small changes rather than re-entering everything.

### Updating Material Dropdowns - `updatePartMaterialSelects()`

**Location:** Line ~280

**What it does:**
1. Gets list of all active material IDs from the `materials` object
2. Loops through all part material dropdowns
3. Rebuilds each dropdown with current materials
4. Preserves the user's selection if it still exists

**Called by:** `addMaterial()`, `removeMaterial()`, `addPart()`

---

## JSON Generation

### Main Function - `generateJSON()`

**Location:** Line ~360

This is the most complex function. Here's what it does step by step:

#### Step 1: Validate Global Fields
```javascript
const customerName = document.getElementById('customerName').value;
const yourEmail = document.getElementById('yourEmail').value;
const projectName = document.getElementById('projectName').value;
```

Checks that Customer Name, Email, and Project Name are filled. Shows alert if any are missing.

#### Step 2: Collect All Part Entries

Loops through all parts (1 to `partCounter`) and for each part:
- Reads all field values
- Gets the selected unit (in or mm)
- Applies unit markers to dimension fields using `addUnitMarkers()`
- Pulls in material data if a material is selected
- Creates a part entry object

#### Step 3: Group Parts by MIS Part Number

```javascript
const partGroups = {};
allPartEntries.forEach(entry => {
    const partNumber = entry.misPartNumber || 'NO_PART_NUMBER';
    if (!partGroups[partNumber]) {
        partGroups[partNumber] = [];
    }
    partGroups[partNumber].push(entry.data);
});
```

**Why?** Multiple part entries with the same MIS Part Number become "tabs" under that part number.

**Example:**
- Part 1: MIS-001, Tab A → Groups under MIS-001
- Part 2: MIS-001, Tab B → Groups under MIS-001
- Part 3: MIS-002, Tab A → Groups under MIS-002

**Result:**
```json
{
  "MIS-001": [tab A data, tab B data],
  "MIS-002": [tab A data]
}
```

#### Step 4: Convert to Array Format

Transforms the grouped object into an array of parts, each with a "tabs" array:

```json
"parts": [
  {
    "MIS part number": "MIS-001",
    "tabs": [
      { "Tab": "A", ... },
      { "Tab": "B", ... }
    ]
  }
]
```

#### Step 5: Collect All Materials

Loops through the `materials` object and creates an array of all materials with their data, including vendor ID logic.

#### Step 6: Build Final Output

Creates the complete JSON structure:
```json
[{
  "customer": "...",
  "email": "...",
  "project": "...",
  "parts": [...],
  "materials": [...]
}]
```

#### Step 7: Display and Return

- Converts to formatted JSON string
- Displays in the output div
- Scrolls to show the output
- Returns the data object for use by other functions

### Unit Markers - `addUnitMarkers(text, unit)`

**Location:** Line ~345

**What it does:**
Uses a regular expression to find all numbers in a text string and appends the unit marker:
- If unit is "in" → adds `"` after each number
- If unit is "mm" → adds `mm` after each number

**Pattern matched:** `-?\d+\.?\d*`
- `-?` = optional negative sign
- `\d+` = one or more digits
- `\.?` = optional decimal point
- `\d*` = zero or more digits after decimal

**Examples:**
- Input: `0.050 ± 0.001`, Unit: "in" → Output: `0.050" ± 0.001"`
- Input: `25.4 +0.1/-0.2`, Unit: "mm" → Output: `25.4mm +0.1mm/-0.2mm`

**Applied to fields:**
- Item Description
- ID with Tolerance
- OD with Tolerance
- WT with Tolerance
- Length with Tolerance

---

## Webhook Integration

### Send to Webhook - `generateDocumentation()`

**Location:** Line ~550

**What it does:**

1. **Validates webhook URL is configured**
   ```javascript
   if (WEBHOOK_URL === 'YOUR_WEBHOOK_URL_HERE') {
       alert('Please configure your webhook URL...');
       return;
   }
   ```

2. **Generates JSON data**
   Calls `generateJSON()` which validates fields and creates the data structure

3. **Updates button state**
   Changes button text to "Sending..." and disables it during the request

4. **Sends POST request**
   ```javascript
   const response = await fetch(WEBHOOK_URL, {
       method: 'POST',
       headers: {
           'Content-Type': 'application/json',
       },
       body: JSON.stringify(data[0])
   });
   ```
   Note: Sends `data[0]` (the first object) rather than the full array

5. **Handles response**
   - Success: Shows success alert
   - Failure: Shows error alert and logs to console

6. **Resets button**
   Restores original text and re-enables button

### Copy JSON - `copyJSON()`

**Location:** Line ~540

**What it does:**
- Checks if JSON has been generated
- Copies the JSON text to clipboard using the Clipboard API
- Shows success/failure alert

---

## Helper Functions

### Empty State Management

The form shows helpful messages when sections are empty:
- "No materials added yet. Click 'Add Material' to get started."
- "No parts added yet. Click 'Add Part' to get started."

These are removed when the first item is added and restored when the last item is removed.

**Implementation:** Checks if container has children, adds/removes empty state div accordingly.

---

## Common Modifications

### Adding a New Field to Materials

**Example: Add "Supplier Contact" field**

1. **Update `addMaterial()` HTML** (Line ~170)
   ```javascript
   <div class="form-group">
       <label>Supplier Contact</label>
       <input type="text" id="material-${materialId}-contact" placeholder="Enter contact">
   </div>
   ```

2. **Update `generateJSON()` materials collection** (Line ~490)
   ```javascript
   materialsArray.push({
       "Material ID": materialId,
       "Raw material number": ...,
       // Add new field:
       "Supplier Contact": document.getElementById(`material-${materialId}-contact`).value
   });
   ```

### Adding a New Field to Parts

**Example: Add "Color" field**

1. **Update `addPart()` HTML** (Line ~220)
   ```javascript
   <div class="form-group">
       <label>Color</label>
       <input type="text" id="part-${partId}-color" placeholder="Enter color">
   </div>
   ```

2. **Update `duplicatePart()` to copy the field** (Line ~305)
   ```javascript
   const sourceValues = {
       // ... existing fields
       color: document.getElementById(`part-${sourcePartId}-color`).value
   };
   
   // Later in the function:
   document.getElementById(`part-${newPartId}-color`).value = sourceValues.color;
   ```

3. **Update `generateJSON()` part data** (Line ~380)
   ```javascript
   const partEntry = {
       // ... existing data
       data: {
           // ... existing fields
           "Color": document.getElementById(`part-${i}-color`).value
       }
   };
   ```

### Changing Vendor ID Options

**Location:** `addMaterial()` function, Vendor ID select (Line ~190)

```javascript
<select id="material-${materialId}-vendor" onchange="toggleVendorCustomInput(${materialId})">
    <option value="">Select vendor</option>
    <option value="1138">Foster</option>
    <option value="1015">Compounding Solutions</option>
    <option value="1769">Peak</option>
    <option value="NEW_ID">New Vendor Name</option>
    <option value="other">Other</option>
</select>
```

Just add new `<option>` elements with the vendor ID as the value.

### Modifying Unit Options

**Location:** `addPart()` function, Unit select (Line ~235)

```javascript
<select id="part-${partId}-unit">
    <option value="">Select unit</option>
    <option value="in">in</option>
    <option value="mm">mm</option>
    <!-- Add new unit: -->
    <option value="cm">cm</option>
</select>
```

**Then update `addUnitMarkers()`** (Line ~345)
```javascript
function addUnitMarkers(text, unit) {
    if (!text || !unit) {
        return text;
    }

    let unitMarker;
    if (unit === 'in') {
        unitMarker = '"';
    } else if (unit === 'mm') {
        unitMarker = 'mm';
    } else if (unit === 'cm') {
        unitMarker = 'cm';
    }
    
    // ... rest of function
}
```

### Changing Cert Options

**Location:** `addPart()` function, Cert select (Line ~280)

```javascript
<select id="part-${partId}-cert">
    <option value="">Select cert level</option>
    <option value="1">1</option>
    <option value="2">2</option>
    <option value="3">3</option>
    <!-- Add new cert level: -->
    <option value="4">4</option>
</select>
```

### Modifying JSON Structure

The final JSON structure is built in `generateJSON()` starting at line ~505:

```javascript
const output = [{
    "customer": customerName,
    "email": yourEmail,
    "project": projectName,
    "parts": parts,
    "materials": materialsArray
}];
```

To add a new top-level field:
1. Collect the data earlier in the function
2. Add it to the output object

**Example: Add "Date Created" field**
```javascript
const dateCreated = new Date().toISOString();

const output = [{
    "customer": customerName,
    "email": yourEmail,
    "project": projectName,
    "dateCreated": dateCreated,  // Add here
    "parts": parts,
    "materials": materialsArray
}];
```

### Debugging Tips

1. **View generated JSON:** Click "Generate JSON" to see the output before sending to webhook

2. **Check browser console:** Press F12 and look at the Console tab for errors

3. **Test incrementally:** Add one field at a time and test after each addition

4. **Verify element IDs:** Make sure ID patterns match:
   - Materials: `material-${materialId}-fieldname`
   - Parts: `part-${partId}-fieldname`

5. **Check for typos:** Common issues:
   - Missing closing tags
   - Incorrect ID references
   - Missing commas in JSON objects

---

## File Structure Summary

The complete file has three main sections:

1. **HTML** - Form structure and containers
2. **CSS** - Styling (not covered in this guide)
3. **JavaScript** - All functionality described above

**JavaScript function order:**
1. Configuration variables
2. `addMaterial()` - Create material sections
3. `removeMaterial()` - Delete material sections
4. `addPart()` - Create part sections
5. `removePart()` - Delete part sections
6. `duplicatePart()` - Copy part sections
7. `updatePartMaterialSelects()` - Sync material dropdowns
8. `toggleVendorCustomInput()` - Show/hide custom vendor field
9. `addUnitMarkers()` - Format dimensions with units
10. `generateJSON()` - Build complete JSON structure
11. `copyJSON()` - Copy to clipboard
12. `generateDocumentation()` - Send to webhook

---

## Integration with Make.com

The form sends data to Make.com (or any webhook endpoint) in this format:

```json
{
  "customer": "Company Name",
  "email": "user@email.com",
  "project": "Project ABC",
  "parts": [
    {
      "MIS part number": "PART-001",
      "tabs": [
        {
          "Tab": "A",
          "MIS part number Revision": "Rev 1",
          "Item Description": "Description with 0.5\" dimensions",
          "UOM": "EA",
          "ID with Tolerance": "0.050\" ± 0.001\"",
          "OD with Tolerance": "0.125\" ± 0.002\"",
          "Cert": "2",
          "Raw material number": "MAT-001",
          "Vendor ID": "1138"
        }
      ]
    }
  ],
  "materials": [
    {
      "Material ID": "1",
      "Raw material number": "MAT-001",
      "Raw material description": "Steel tubing",
      "Raw material UOM": "LBS",
      "Vendor ID": "1138"
    }
  ]
}
```

**In Make.com:**
1. Use a **Webhook** module to receive this data
2. Use **Iterator** modules to loop through parts and tabs
3. Use **Document modules** to fill templates with the data
4. Use **Aggregator** to combine multiple documents

---

## Conclusion

This form is designed to be flexible and extensible. The modular structure makes it easy to add new fields, modify existing ones, or change the JSON output format. Always test changes in the browser console and verify the JSON output before sending to production webhooks.

For questions or issues, check:
1. Browser console for JavaScript errors
2. JSON output for structure issues
3. Webhook logs in Make.com for integration problems
