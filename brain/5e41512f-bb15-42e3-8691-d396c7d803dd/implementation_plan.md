# Merge Commissioner's Updates into Live Kiosk System

This plan outlines the steps to carefully integrate the new features provided in `kiosk-update-by-commissioner` into the live `iskiosk` codebase, ensuring that previous fixes (like duplicate email prevention and hardware mock logic) are preserved.

## User Review Required

> [!WARNING]
> Please review this plan to ensure no custom business logic from the live system will be inadvertently overwritten. I will be doing line-by-line patching rather than full file replacements to safeguard our previous work.

## Proposed Changes

### Dependencies Layer

#### [MODIFY] [composer.json](file:///c:/laragon/www/iskiosk/composer.json)
- Require `barryvdh/laravel-dompdf` for the new barcode PDF download feature.

---

### Backend Components

#### [NEW] [DocumentsExport.php](file:///c:/laragon/www/iskiosk/app/Exports/DocumentsExport.php)
- Copy the newly created Excel export class from the commissioner's update.

#### [MODIFY] [AdminController.php](file:///c:/laragon/www/iskiosk/app/Http/Controllers/AdminController.php)
- Add `use Barryvdh\DomPDF\Facade\Pdf;`
- Add `downloadAllBarcodes()` method to generate PDFs of all user barcodes.

#### [MODIFY] [DocumentController.php](file:///c:/laragon/www/iskiosk/app/Http/Controllers/DocumentController.php)
- Add `use Maatwebsite\Excel\Facades\Excel;` and `use App\Exports\DocumentsExport;`
- Add `confirmScan()` method changes to support new JSON return payloads for the frontend modal popup.
- Add `export()` method for Excel report generation.

#### [MODIFY] [web.php](file:///c:/laragon/www/iskiosk/routes/web.php)
- Add the following new routes:
  - `GET /users/barcodes/pdf` -> `users.barcodes.pdf`
  - `POST /documents/confirm-scan` -> `documents.confirmScan`
  - `GET /documents/export` -> `documents.export`

---

### Frontend Components

#### [NEW] [user-barcodes.blade.php](file:///c:/laragon/www/iskiosk/resources/views/pdf/user-barcodes.blade.php)
- Copy the new blade view used for rendering the PDF barcodes.

#### [MODIFY] [submit.blade.php](file:///c:/laragon/www/iskiosk/resources/views/kiosk/submit.blade.php)
- Integrate the new `scanResultModal` markup.
- Update the `handleScan()` JavaScript to process the new JSON responses (like `data.new_status`, `data.status === 'no_change'`) and trigger the SweetAlert/Bootstrap modal properly.
- **Crucial**: Ensure the `// --- HARDWARE MOCK MODE ---` logic recently implemented remains fully intact.

#### [MODIFY] [document.blade.php](file:///c:/laragon/www/iskiosk/resources/views/admin/document.blade.php)
- Add the Export to Excel button and its associated logic.

#### [MODIFY] [user.blade.php](file:///c:/laragon/www/iskiosk/resources/views/admin/user.blade.php)
- Add the "Download All Barcodes" button.

## Verification Plan

### Automated Tests
- Run `composer update` to install the new DOMPDF package.
- Run `php artisan route:list` to ensure the new routes are registered successfully without conflicts.

### Manual Verification
- Test exporting reports to Excel from the Admin Panel.
- Test downloading all user barcodes as a PDF from the Admin Panel.
- Test scanning a document in the Kiosk UI to ensure the new confirmation popups display correctly and that mock mode still works.
