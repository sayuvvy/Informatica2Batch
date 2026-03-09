Created comprehensive Informatica PowerCenter XML: VENDOR_FILE_IMPORT.xml

✅ Components Implemented Per Your Requirements:
Source:
VENDOR_DAILY.csv (Flat File - 14 fields)
VENDOR_ID, VENDOR_NAME, CONTACT_PERSON, EMAIL, PHONE
ADDRESS, CITY, STATE, ZIP_CODE, COUNTRY
VENDOR_TYPE, TAX_ID, STATUS, REGISTRATION_DATE
CSV format with comma delimiter, header row ignored
Transformations:
1. Source Qualifier (SQ_VENDOR_DAILY):

Reads all 14 fields from CSV file
Passes string data to Expression transformation
2. Expression (EXP_PARSE_VALIDATE):
Implements all your required logic:

✅ Parse fields:

VENDOR_ID_PARSED = LTRIM(RTRIM(VENDOR_ID))
VENDOR_NAME_PARSED = LTRIM(RTRIM(VENDOR_NAME))
EMAIL_PARSED = LOWER(LTRIM(RTRIM(EMAIL)))
STATE_PARSED = UPPER(LTRIM(RTRIM(STATE)))
REGISTRATION_DATE_PARSED = TO_DATE(REGISTRATION_DATE, 'MM/DD/YYYY')
All other fields trimmed and parsed
✅ Validate mandatory columns:

VALIDATION_FLAG = IIF(ISNULL(VENDOR_ID) OR IS_SPACES(VENDOR_ID), 'N', IIF(ISNULL(VENDOR_NAME) OR IS_SPACES(VENDOR_NAME), 'N', IIF(ISNULL(VENDOR_TYPE) OR IS_SPACES(VENDOR_TYPE), 'N', 'Y')))
ERROR_MESSAGE field builds detailed error messages for missing mandatory fields
Validates: VENDOR_ID, VENDOR_NAME, VENDOR_TYPE, REGISTRATION_DATE
Target:
VENDOR_STAGING table (19 fields)
All parsed vendor fields
STAGING_ID (auto-generated sequence)
VALIDATION_FLAG ('Y' for valid, 'N' for invalid)
ERROR_MESSAGE (details of validation failures)
FILE_NAME (source file name)
LOAD_DATE (timestamp)
Data Flow:
Additional Components:
Session: s_m_VENDOR_FILE_IMPORT
Truncates staging table before load
Commit Interval: 10,000 rows
File archiving to success/error folders
Workflow: wf_VENDOR_FILE_IMPORT
Daily schedule (06:00 AM)
Email notification on failure
Connections:
Vendor_File_Location (Flat File: C:\Informatica\Files\Vendor\Input)
Staging_Oracle_DB (Oracle database)
Key Features:
✅ Parses and trims all fields
✅ Validates mandatory columns (VENDOR_ID, VENDOR_NAME, VENDOR_TYPE)
✅ Captures validation errors in ERROR_MESSAGE field
✅ Date format conversion (String → Date)
✅ File archiving (success/error folders)
✅ Audit trail (FILE_NAME, LOAD_DATE)
The XML is ready to import into Informatica PowerCenter with complete error handling and validation!