# Implementation Plan

## Overview

This plan implements a Python script that scans Google Drive folders, matches them with spreadsheet entries, verifies document completeness, and updates Google Sheets with results.

## Tasks

- [ ] 1. Set up Python environment and install dependencies
  - [-] 1.1 Create requirements.txt with google-api-python-client, google-auth-httplib2, google-auth-oauthlib
  - [ ] 1.2 Install dependencies using pip
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [ ] 2. Implement Google API authentication module
  - [~] 2.1 Create authenticate_google_apis() function
  - [~] 2.2 Implement OAuth2 flow with credentials.json
  - [~] 2.3 Implement token.json storage and refresh logic
  - [~] 2.4 Add error handling for missing credentials
  - _Requirements: 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

- [ ] 3. Implement Google Sheets data reader
  - [~] 3.1 Create read_spreadsheet_data() function
  - [~] 3.2 Read Sheet1 range A2:AJ with Sheets API
  - [~] 3.3 Parse columns B-J into location identifiers
  - [~] 3.4 Check column A for existing Drive links and mark rows to skip
  - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 3.12_

- [ ] 4. Implement Google Drive folder scanner
  - [~] 4.1 Create scan_drive_folders() function
  - [~] 4.2 Implement pagination with pageSize=1000
  - [~] 4.3 Build recursive folder tree starting from root
  - [~] 4.4 Filter and process TAHAP folders and UID subfolders
  - [~] 4.5 Build in-memory index with folder paths and file lists
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8_

- [ ] 5. Implement location matching logic
  - [~] 5.1 Create match_row_to_folder() function
  - [~] 5.2 Implement priority 1 matching (KODE_UNIK, KODE_TAHAP)
  - [~] 5.3 Implement priority 2 matching (DESA+DUSUN, DESA+KECAMATAN/KABUPATEN)
  - [~] 5.4 Add case-insensitive and whitespace normalization
  - [~] 5.5 Implement logic to select most specific match when multiple folders match
  - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_

- [ ] 6. Implement document type detection
  - [~] 6.1 Create detect_documents() function
  - [~] 6.2 Implement regex patterns for BAPHP, ABD, TUG, SLO, BOQ
  - [~] 6.3 Apply case-insensitive matching across all files in folder
  - [~] 6.4 Return boolean status dict for each document type
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8_

- [ ] 7. Implement Google Sheets batch updater
  - [~] 7.1 Create update_spreadsheet_batch() function
  - [~] 7.2 Build HYPERLINK formula for column A
  - [~] 7.3 Prepare boolean values for columns AF-AJ
  - [~] 7.4 Group updates by UID_UIW
  - [~] 7.5 Execute batchUpdate with valueInputOption='USER_ENTERED'
  - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 7.9, 7.10, 7.11_

- [ ] 8. Implement main orchestration and logging
  - [~] 8.1 Create main() function that coordinates all modules
  - [~] 8.2 Add startup and completion logging
  - [~] 8.3 Add per-UID progress logging (processing, updated, skipped counts)
  - [~] 8.4 Implement error handling with graceful degradation
  - [~] 8.5 Add try-except blocks for API errors and quota limits
  - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8, 8.9_

- [ ] 9. Test and verify the complete system
  - [~] 9.1 Test OAuth flow and authentication
  - [~] 9.2 Verify Drive scanning with pagination
  - [~] 9.3 Verify location matching accuracy
  - [~] 9.4 Verify document detection regex patterns
  - [~] 9.5 Verify Sheets update with hyperlinks and checkboxes
  - [~] 9.6 Verify row skipping logic for existing Drive links

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3.1", "3.2", "3.3", "3.4", "4.1", "4.2", "4.3", "4.4", "4.5"] },
    { "id": 3, "tasks": ["5.1", "5.2", "5.3", "5.4", "5.5", "6.1", "6.2", "6.3", "6.4"] },
    { "id": 4, "tasks": ["7.1", "7.2", "7.3", "7.4", "7.5"] },
    { "id": 5, "tasks": ["8.1", "8.2", "8.3", "8.4", "8.5"] },
    { "id": 6, "tasks": ["9.1", "9.2", "9.3", "9.4", "9.5", "9.6"] }
  ]
}
```

## Notes

- The system uses efficient batch processing to minimize API calls
- OAuth flow requires user interaction on first run
- Drive scanning may take time for large folder structures but pagination ensures speed
- Batch updates are grouped by UID to optimize Sheets API usage
- Error handling allows partial completion if individual UIDs fail
