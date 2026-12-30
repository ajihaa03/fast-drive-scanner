# Design Document

## Overview

This design describes a Python automation system that integrates Google Drive API and Google Sheets API to verify document completeness across structured Drive folders and update verification results to a tracking spreadsheet. The system uses OAuth2 authentication, efficient pagination for Drive scanning, intelligent location matching, and batch updates for Sheets operations.

**Key Design Decisions:**

1. **Single-script architecture**: All functionality in main.py for simplicity
2. **In-memory indexing**: Build complete file index before matching to minimize API calls
3. **Batch processing by UID**: Group Sheets updates by UID_UIW to reduce API requests
4. **Priority-based matching**: Use unique codes first, fall back to location combinations
5. **Case-insensitive search**: Normalize all text comparisons for robustness

## Architecture

```mermaid
flowchart TD
    A[main.py] --> B[Authentication Module]
    A --> C[Sheets Reader Module]
    A --> D[Drive Scanner Module]
    A --> E[Matcher Module]
    A --> F[Sheets Updater Module]
    
    B --> G[Google OAuth2]
    C --> H[Google Sheets API]
    D --> I[Google Drive API]
    F --> H
    
    E --> J[Location Matching Logic]
    E --> K[Document Detection Logic]
```

## Components and Interfaces

### 1. Authentication Module

**Purpose**: Handle Google API OAuth2 authentication and token management

**Functions:**

```python
def authenticate_google_apis() -> tuple[googleapiclient.discovery.Resource, googleapiclient.discovery.Resource]:
    """
    Authenticate with Google APIs using credentials.json
    
    Returns:
        Tuple of (drive_service, sheets_service)
    
    Raises:
        FileNotFoundError: If credentials.json is missing
        google.auth.exceptions.RefreshError: If token refresh fails
    """
```

**Implementation:**
- Load credentials from credentials.json
- Request scopes: `https://www.googleapis.com/auth/drive.readonly` and `https://www.googleapis.com/auth/spreadsheets`
- Check for token.json; if not found, run local OAuth flow
- Save token to token.json for future use
- Return authenticated service objects

### 2. Sheets Reader Module

**Purpose**: Read spreadsheet data and parse location information

**Functions:**

```python
def read_spreadsheet_data(sheets_service, spreadsheet_id: str) -> list[dict]:
    """
    Read data from target spreadsheet
    
    Args:
        sheets_service: Authenticated Google Sheets API service
        spreadsheet_id: ID of target spreadsheet
    
    Returns:
        List of dicts with keys: row_index, kode_unik, kode_tahap, uid_uiw,
        provinsi, kabupaten, kecamatan, desa, dusun, has_drive_link
    """
```

**Implementation:**
- Read range 'Sheet1!A2:AJ' to get all data from row 2 onwards
- Parse each row extracting columns A-J
- Check if column A contains a Drive link (skip if present)
- Return list of row dictionaries with row_index for later update

### 3. Drive Scanner Module

**Purpose**: Efficiently scan Drive folders and build file index

**Functions:**

```python
def scan_drive_folders(drive_service, root_folder_id: str) -> dict:
    """
    Recursively scan Drive folders and build file index
    
    Args:
        drive_service: Authenticated Google Drive API service
        root_folder_id: ID of root Drive folder
    
    Returns:
        Dict mapping folder_id to dict containing:
        - path: Full folder path
        - files: List of file names
        - parent_id: Parent folder ID
        - url: Drive folder URL
    """
```

**Implementation:**
- Use Drive API list method with pageSize=1000
- Request fields: "nextPageToken, files(id, name, mimeType, parents)"
- Build folder tree starting from root
- Filter for TAHAP folders (TAHAP 1, TAHAP 2, TAHAP 3, TAHAP 4)
- Recursively process UID folders inside TAHAP folders
- Store complete path for each folder for matching
- Handle pagination using nextPageToken

### 4. Matcher Module

**Purpose**: Match spreadsheet rows to Drive folders and detect documents

**Functions:**

```python
def match_row_to_folder(row: dict, folder_index: dict) -> tuple[str, dict]:
    """
    Match a spreadsheet row to a Drive folder
    
    Args:
        row: Row dict from spreadsheet
        folder_index: Drive folder index from scanner
    
    Returns:
        Tuple of (folder_id, document_status_dict) where document_status_dict
        contains boolean values for BAPHP, ABD, TUG, SLO, BOQ
    """
```

```python
def detect_documents(files: list[str]) -> dict[str, bool]:
    """
    Detect presence of required documents in file list
    
    Args:
        files: List of file names
    
    Returns:
        Dict with keys BAPHP, ABD, TUG, SLO, BOQ and boolean values
    """
```

**Implementation:**

**Matching Priority:**
1. Check if KODE_UNIK appears in folder path (case-insensitive)
2. Check if KODE_TAHAP appears in folder path (case-insensitive)
3. Check if DESA + DUSUN appear in folder path
4. If DUSUN is short/numeric, check DESA + KECAMATAN or DESA + KABUPATEN

**Document Detection:**
- Use regex patterns: `r'baphp'`, `r'abd|as[-\s]?built'`, `r'tug'`, `r'slo'`, `r'boq'`
- Apply case-insensitive matching (re.IGNORECASE)
- Return TRUE if any file matches, FALSE otherwise

### 5. Sheets Updater Module

**Purpose**: Batch update spreadsheet with results

**Functions:**

```python
def update_spreadsheet_batch(sheets_service, spreadsheet_id: str, updates: list[dict]):
    """
    Batch update spreadsheet cells
    
    Args:
        sheets_service: Authenticated Google Sheets API service
        spreadsheet_id: ID of target spreadsheet
        updates: List of update dicts with keys:
            - row_index: Row number (1-indexed)
            - folder_url: Drive folder URL
            - folder_name: Display name for hyperlink
            - baphp: Boolean
            - abd: Boolean
            - tug: Boolean
            - slo: Boolean
            - boq: Boolean
    """
```

**Implementation:**
- Group updates by UID for batch processing
- Build batchUpdate request with valueInputOption='USER_ENTERED'
- For column A: Use formula `=HYPERLINK("url", "display_name")`
- For columns AF-AJ: Use boolean TRUE/FALSE values
- Execute batch update per UID group
- Handle API rate limits with exponential backoff if needed

## Data Models

### SpreadsheetRow
```python
{
    "row_index": int,          # 1-indexed row number
    "kode_unik": str,          # Column B
    "kode_tahap": str,         # Column C (e.g., "2026_T1_0015")
    "uid_uiw": str,            # Column D
    "provinsi": str,           # Column E
    "kabupaten": str,          # Column F
    "kecamatan": str,          # Column G
    "desa": str,               # Column H
    "dusun": str,              # Column I
    "has_drive_link": bool     # True if column A is not empty
}
```

### DriveFolder
```python
{
    "folder_id": str,
    "name": str,
    "path": str,               # Full path from root
    "parent_id": str,
    "url": str,                # Drive URL
    "files": list[str]         # List of file names in folder
}
```

### DocumentStatus
```python
{
    "BAPHP": bool,
    "ABD": bool,
    "TUG": bool,
    "SLO": bool,
    "BOQ": bool
}
```

### UpdateRecord
```python
{
    "row_index": int,
    "folder_url": str,
    "folder_name": str,
    "baphp": bool,
    "abd": bool,
    "tug": bool,
    "slo": bool,
    "boq": bool
}
```

## Error Handling

1. **Missing credentials.json**: Exit with clear error message
2. **OAuth failure**: Display authorization URL and wait for user
3. **API quota exceeded**: Log error and exit gracefully
4. **Network errors**: Retry with exponential backoff (max 3 attempts)
5. **Invalid spreadsheet ID**: Exit with error message
6. **Invalid Drive folder ID**: Exit with error message
7. **Partial failures**: Log error but continue processing other rows

## Testing Strategy

### Unit Tests
- Test location matching logic with various input combinations
- Test document detection regex patterns
- Test HYPERLINK formula generation
- Test batch update grouping by UID

### Integration Tests
- Test OAuth flow with mock credentials
- Test Drive API pagination with large folder structure
- Test Sheets API batch update with sample data
- Test end-to-end flow with small test dataset

### Manual Testing
- Verify OAuth flow in browser
- Verify correct folder matching with sample rows
- Verify document detection accuracy
- Verify Sheets update formatting (hyperlinks and checkboxes)
- Verify skipping of rows with existing Drive links
- Verify progress logging output

This system primarily performs API orchestration, data retrieval, pattern matching, and batch updates. The testing strategy focuses on integration tests for API interactions, unit tests for matching logic and document detection, and manual verification of Sheets formatting rather than property-based testing.

**Validates: Requirements 1.1-8.9**
