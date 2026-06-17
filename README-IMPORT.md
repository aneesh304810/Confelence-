# CP Technology Practice — Import & Organization Guide

This bundle is organized into **business-function folders**. Each folder is a top-level
section in Confluence; the pages inside become its children.

## Folder = Confluence parent page
```
CP-Technology-Practice/            -> Space home (index.html)
  01-Architecture-Governance/      -> parent page (00-index.html)
  02-Data-Engineering/
  03-Platform-DevOps/
  04-Observability-Support/
  05-AI-Practice/
```
Inside each folder, `00-index.html` is the **section landing page**; the other HTML files
are its child pages.

## IMPORTANT: how Confluence builds the tree
Confluence Data Center's HTML importer creates the page hierarchy from the **parent/child
mapping you set during import**, NOT from the disk folders. The folders here are to (a) let
you browse by function on disk and (b) make the intended nesting obvious. You reproduce that
nesting in the import dialog.

## Steps (Confluence Data Center / Server)
1. Target space -> **Space Tools -> Content Tools -> Import**.
2. Source type: **HTML**. Upload the whole zip (or point at the unzipped folder).
3. In the mapping step, set parents to match the folders:
   - `index.html` -> Space home
   - each `00-index.html` -> child of home (these are your 5 function sections)
   - every other page -> child of its folder's `00-index.html`
4. Confirm. Relative links between pages are already written to work across folders,
   so cross-references resolve after import.

### If the importer flattens everything
Some importer versions ignore folders. If so, import flat, then in Confluence drag pages
under the right parent using the page tree — the `00-index.html` pages are your 5 parents.

### Manual fallback (no import access)
Open each HTML in a browser, copy into a new Confluence page, and nest per the folder layout.

## Suggested Confluence page tree
- CP Technology Practice (home)
  - Architecture & Governance
    - 1. Architecture & Governance
    - 1a. ADRs (+ ADR-001..005)
  - Data Engineering
    - 2. Data Pipeline Standards
    - 3. Developer Environment & Onboarding
  - Platform & DevOps
    - 4. DevOps & Platform
    - 5. Platform Image & Vulnerability Management
    - 5a. Air-Gap Threat Model
  - Observability & Support
    - 6. Observability & Support
    - 6a. Runbooks (+ 5 runbooks)
    - 6b. Support Model (GPM)
  - AI Practice
    - 7. CP AI Practice
    - 7a. AI Use-Case Portfolio
