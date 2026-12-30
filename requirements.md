# Requirements Document

## Introduction

This document specifies the requirements for a Python-based automation system that checks document completeness in Google Drive folders and updates the results to Google Sheets. The system will scan structured Drive folders, match them with spreadsheet entries based on location data, verify the presence of required documents, and update completion status.

## Glossary

- **THE system**: The Python script (main.py) that integrates Google Drive API and Google Sheets API
- **credential file**: The credentials.json OAuth Desktop App file for Google API authentication
- **target spreadsheet**: The Google Sheets document at https://docs.google.com/spreadsheets/d/1Ha9SInO5pF3pGvJlCsPL43R8TUJTF7L0K2CHq34t1c0/edit?gid=900483226#gid=900483226
- **root Drive folder**: The Google Drive folder at https://drive.google.com/drive/folders/1DryrPEsviQwokiaUzbL9fGLmutRKZoyo
- **UID folder**: Subfolder inside TAHAP folders, named with pattern like "1. UID ACEH", "4. UID SUMBAR"
- **location identifier**: Combination of DESA, DUSUN, KECAMATAN, KABUPATEN, or unique codes (KODE_UNIK, KODE_TAHAP)
- **document type**: One of five required documents: BAPHP, ABD, TUG, SLO, BOQ
- **batch update**: Updating multiple Google Sheets cells in a single API request using batchUpdate

## Requirements

### Requirement 1: Environment Setup and Dependencies

**User Story**: As a system administrator, I need the system to properly set up its Python environment and install required dependencies so that the Google API integration works correctly.

#### Acceptance Criteria

1.1 THE system SHALL use Python 3.7 or higher as the runtime environment

1.2 THE system SHALL install the google-api-python-client library for Google API access

1.3 THE system SHALL install the google-auth-httplib2 library for HTTP authentication

1.4 THE system SHALL install the google-auth-oauthlib library for OAuth2 authentication

1.5 WHEN credentials.json is not found in the working directory, THEN THE system SHALL terminate with an error message indicating the missing file

### Requirement 2: Google API Authentication

**User Story**: As a user, I need the system to authenticate with Google services using OAuth2 so that it can access my Drive and Sheets data securely.

#### Acceptance Criteria

2.1 THE system SHALL read credentials from credentials.json file in the same directory

2.2 THE system SHALL request OAuth2 scopes for Google Drive API (drive.readonly) and Google Sheets API (spreadsheets)

2.3 WHEN token.json does not exist, THEN THE system SHALL initiate OAuth2 flow and prompt user for authorization via browser

2.4 WHEN token.json exists and is valid, THEN THE system SHALL use the stored token without prompting the user

2.5 WHEN token.json exists but is expired and refresh token is available, THEN THE system SHALL automatically refresh the token

2.6 THE system SHALL save the authenticated token to token.json for future use

### Requirement 3: Google Sheets Data Retrieval

**User Story**: As a data processor, I need the system to read location and identifier data from the target spreadsheet so that it knows which folders to check in Google Drive.

#### Acceptance Criteria

3.1 THE system SHALL connect to spreadsheet ID 1Ha9SInO5pF3pGvJlCsPL43R8TUJTF7L0K2CHq34t1c0

3.2 THE system SHALL read data from Sheet1 starting at row 2

3.3 THE system SHALL read columns A through J and AF through AJ

3.4 THE system SHALL extract KODE_UNIK from column B

3.5 THE system SHALL extract KODE_TAHAP from column C

3.6 THE system SHALL extract UID_UIW from column D

3.7 THE system SHALL extract PROVINSI from column E

3.8 THE system SHALL extract KABUPATEN from column F

3.9 THE system SHALL extract KECAMATAN from column G

3.10 THE system SHALL extract DESA from column H

3.11 THE system SHALL extract DUSUN from column I

3.12 WHEN column A contains a Drive link, THEN THE system SHALL skip processing that row

### Requirement 4: Google Drive Folder Scanning

**User Story**: As a data processor, I need the system to efficiently scan the root Drive folder and all subfolders to build a complete file index.

#### Acceptance Criteria

4.1 THE system SHALL scan root folder ID 1DryrPEsviQwokiaUzbL9fGLmutRKZoyo

4.2 THE system SHALL use Google Drive API v3 for all Drive operations

4.3 THE system SHALL use pagination with pageSize=1000 for file listing

4.4 THE system SHALL request fields "nextPageToken, files(id, name, mimeType, parents)" to minimize data transfer

4.5 THE system SHALL recursively scan folders matching pattern "TAHAP 1", "TAHAP 2", "TAHAP 3", "TAHAP 4"

4.6 THE system SHALL scan UID folders inside TAHAP folders matching pattern like "1. UID ACEH", "4. UID SUMBAR"

4.7 THE system SHALL build an in-memory index of all files with their paths and parent folder information

4.8 THE system SHALL handle Drive API pagination by following nextPageToken until all files are retrieved

### Requirement 5: Location Matching Logic

**User Story**: As a data processor, I need the system to intelligently match spreadsheet rows to Drive folders using location identifiers so that document completeness can be verified for each location.

#### Acceptance Criteria

5.1 WHEN KODE_UNIK is present in folder path or file name, THEN THE system SHALL match the spreadsheet row to that folder with priority 1

5.2 WHEN KODE_TAHAP is present in folder path or file name, THEN THE system SHALL match the spreadsheet row to that folder with priority 1

5.3 WHEN DESA and DUSUN both match folder path or file name, THEN THE system SHALL match the spreadsheet row to that folder with priority 2

5.4 WHEN DUSUN is numeric or very short and DESA matches with KECAMATAN or KABUPATEN, THEN THE system SHALL match the spreadsheet row to that folder with priority 2

5.5 THE system SHALL perform case-insensitive matching for all location identifiers

5.6 THE system SHALL normalize whitespace and special characters when comparing location names

5.7 WHEN multiple folders match the same row, THEN THE system SHALL select the most specific match based on priority and number of matching fields

### Requirement 6: Document Type Detection

**User Story**: As a compliance officer, I need the system to detect the presence of required document types in matched folders so that I can verify document completeness.

#### Acceptance Criteria

6.1 THE system SHALL check for BAPHP document using case-insensitive regex pattern containing "BAPHP"

6.2 THE system SHALL check for ABD document using case-insensitive regex pattern containing "ABD" or "as-built" or "as built"

6.3 THE system SHALL check for TUG document using case-insensitive regex pattern containing "TUG"

6.4 THE system SHALL check for SLO document using case-insensitive regex pattern containing "SLO"

6.5 THE system SHALL check for BOQ document using case-insensitive regex pattern containing "BOQ"

6.6 THE system SHALL mark document type as present (TRUE) when at least one file matching the pattern is found

6.7 THE system SHALL mark document type as absent (FALSE) when no files matching the pattern are found

6.8 THE system SHALL check all files recursively within the matched folder and its subfolders

### Requirement 7: Google Sheets Update with Batch Processing

**User Story**: As a data processor, I need the system to efficiently update the spreadsheet with matching results and document status so that the data is current and accurate.

#### Acceptance Criteria

7.1 THE system SHALL update column A with a hyperlink formula to the matched Drive folder

7.2 THE system SHALL format column A as =HYPERLINK(url, display_text) where url is the Drive folder link and display_text is a friendly folder name

7.3 THE system SHALL update column AF with TRUE or FALSE for BAPHP document presence

7.4 THE system SHALL update column AG with TRUE or FALSE for ABD document presence

7.5 THE system SHALL update column AH with TRUE or FALSE for TUG document presence

7.6 THE system SHALL update column AI with TRUE or FALSE for SLO document presence

7.7 THE system SHALL update column AJ with TRUE or FALSE for BOQ document presence

7.8 THE system SHALL use batchUpdate API method to update multiple cells in a single request

7.9 THE system SHALL group updates by UID_UIW and perform batch update per UID

7.10 THE system SHALL use valueInputOption='USER_ENTERED' so that formulas and boolean values are interpreted correctly

7.11 THE system SHALL preserve existing data in columns that are not being updated

### Requirement 8: Progress Logging and Error Handling

**User Story**: As a system operator, I need the system to display clear progress information and handle errors gracefully so that I can monitor execution and troubleshoot issues.

#### Acceptance Criteria

8.1 THE system SHALL display a startup message indicating the beginning of the scan process

8.2 THE system SHALL log each UID_UIW as it begins processing

8.3 THE system SHALL log the number of rows processed for each UID_UIW

8.4 THE system SHALL log the number of rows updated for each UID_UIW

8.5 THE system SHALL log the number of rows skipped (with existing Drive links) for each UID_UIW

8.6 WHEN an API error occurs, THEN THE system SHALL log the error message with context

8.7 WHEN an API quota limit is reached, THEN THE system SHALL display a clear message and exit gracefully

8.8 THE system SHALL display a completion message with total statistics when finished

8.9 THE system SHALL continue processing remaining UIDs even if one UID encounters an error
