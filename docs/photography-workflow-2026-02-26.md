# Photography Workflow: From Import to Final Delivery

This document describes my complete photography workflow --- from RAW
import to stock submission and client delivery.

------------------------------------------------------------------------

# 1. System Architecture Overview

SD Card\
↓\
Adobe Bridge (Photo Downloader)\
↓\
RAW Archive (project-based folders)\
↓\
Culling in Bridge\
↓\
Import Selected Images → Lightroom\
↓\
Edit for Stock (clean base)\
↓\
Create Virtual Copy\
↓\
Edit for Client (film style)\
↓\
Export\
├── Product/Stock\
└── Product/Client\
↓\
Stock → AI Keywords → Python Embed\
Client → Frame Photo App (border + text)

------------------------------------------------------------------------

# 2. Folder Structure

## 2.1 Archive Layer (RAW)

RAW/ yymmdd-projectname/

Naming format during download:

yymmdd-customtext-##

Example:

260224-winterfarm-01.NEF

------------------------------------------------------------------------

## 2.2 Product Layer (Exported JPEGs)

Product/ Stock/ Client/

Example:

Product/ Stock/ 260224-red-barn-01.jpg Client/ 260224-red-barn-01.jpg

------------------------------------------------------------------------

# 3. Import & Culling

Tool: Adobe Bridge -- Photo Downloader

-   Auto-create folders by date (yymmdd)
-   Auto-rename files
-   No manual Finder copying

Culling is done in Bridge to keep Lightroom catalog clean and fast.

------------------------------------------------------------------------

# 4. Editing Workflow (Lightroom)

## 4.1 Stock Edit First

-   Natural color
-   Correct exposure
-   Commercial-safe look
-   Minimal stylistic grading

## 4.2 Client Version (Virtual Copy)

-   Create Virtual Copy
-   Apply film-style color grading
-   Add mood and atmosphere

Principle:

Clean base → Creative interpretation

------------------------------------------------------------------------

# 5. Export Presets

Two presets:

-   Stock → Product/Stock
-   Client → Product/Client

Shared settings:

-   JPEG
-   100% Quality
-   sRGB
-   Full resolution
-   No watermark
-   Include metadata
-   Rename format: yymmdd-title-##

------------------------------------------------------------------------

# 6. Metadata Workflow

## RAW Files

Only: - Title - City

## Stock JPEG Files

1.  Export JPEG
2.  Generate keywords using AI
3.  Batch embed keywords using Python script

------------------------------------------------------------------------

# 7. Client Presentation

Tool: Frame Photo App

Add: - Border - Title - Caption - Date - Author

------------------------------------------------------------------------

# 8. Design Philosophy

Three-layer system:

Archive Layer → RAW\
Product Layer → JPEG\
Presentation Layer → Framed Client

This structure ensures scalability, automation, and clean separation
between commercial and creative outputs.

------------------------------------------------------------------------

End of Document
