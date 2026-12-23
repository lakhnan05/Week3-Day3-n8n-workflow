# Student Enrollments n8n Workflow

This project contains an n8n workflow that processes a student enrollment spreadsheet uploaded to Google Drive. The workflow extracts the spreadsheet data, uses OpenAI to clean and normalize each row, removes duplicates, splits the records by selected criteria, converts the results to XLS files, and uploads those files to Google Drive.

## Workflow overview

The workflow is exported in `Student Enrollments.json`. The n8n canvas has the following main flow:

1. **Google Drive Trigger** polls a configured Google Drive input folder for newly created files.
2. **Download file** downloads the uploaded file.
3. **Extract from File** extracts rows from the XLS spreadsheet.
4. **Basic LLM Chain** sends each row to OpenAI for cleaning and normalization.
5. **OpenAI Chat Model** provides the `gpt-4.1-mini` model used by the LLM chain.
6. **Code in JavaScript** parses the model response and standardizes the resulting fields.
7. **Remove Duplicates** removes records that match on `Name`, `Email`, and `Phone`.
8. **Switch** sends records to the Chennai and fee-paid branches.
9. **Convert to File** converts each branch's records to XLS.
10. **Upload file** uploads the generated XLS files to the configured Google Drive output folder.

The expected output files are:

- `Chennai_Students.xls` - students whose city is Chennai.
- `Fees_Paid_Students.xls` - students whose `Fee_Paid` value is true.

## Data cleanup

The OpenAI prompt and JavaScript formatting node normalize the student data:

| Field | Normalization |
| --- | --- |
| `Name` | Title Case |
| `Email` | Lowercase or `null` when missing/invalid |
| `Phone` | Digits only; values with fewer than 10 digits are marked missing |
| `Course` | Python, Machine Learning, or Data Science |
| `Fee_Paid` | Boolean `true`/`false` |
| `City` | Title Case; missing values use `UNKNOWN` |
| `Enrolled_Date` | Normalized date text, such as `December 12, 2026` |

The JavaScript node also:

- Parses the OpenAI response, including responses returned as text.
- Creates consistently named fields.
- Lowercases valid emails and converts invalid/missing emails to `null`.
- Removes duplicate records by `Name`, `Email`, and `Phone` after cleaning.

## Repository files

- `Student Enrollments.json` - n8n workflow export.
- `student_enrollment_raw.csv` - sample raw student enrollment data.
- `Chennai_Students.xls` - sample/result file for Chennai students.
- `Fees_Paid_Students.xls` - sample/result file for fee-paid students.

## Import and setup

1. Install and open n8n.
2. Import `Student Enrollments.json`.
3. Configure Google Drive credentials:
   - Trigger/download nodes use Google API authentication.
   - Upload nodes use Google Drive OAuth2 authentication.
4. Configure an OpenAI credential for the OpenAI Chat Model node.
5. Select the Google Drive input folder in **Google Drive Trigger**.
6. Select the Google Drive output folder in the two upload nodes.
7. Make sure the input file is a supported XLS/XLSX or extractable spreadsheet.
8. Activate the workflow and add a file to the watched input folder.

The workflow export contains Google Drive folder and credential references. Credential IDs and folder selections are environment-specific; reselect your own folders and create/select credentials in n8n after importing.

## Running the workflow

1. Place an enrollment spreadsheet in the configured input folder.
2. The trigger downloads and extracts the file.
3. OpenAI cleans each enrollment record.
4. The JavaScript and duplicate-removal nodes format and de-duplicate the data.
5. The switch creates the Chennai and fee-paid subsets.
6. The workflow generates XLS files and uploads them to the configured output folder.

## Notes

- The trigger is configured to poll every minute.
- The LLM prompt asks for raw JSON only; inspect and update the structured output parser if n8n's model response format changes.
- The switch branches can overlap: a student who is both from Chennai and has paid is included in both outputs.
- Repeated or overlapping Switch rules should be reviewed if the workflow is changed to require mutually exclusive outputs.
- Google Drive OAuth/API permissions and n8n credential names must match the accounts used by the instance.
