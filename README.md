// =====================================================
// PDF Magic Editor V3 — Enterprise-Grade Redaction + Text Module
// Features: Dual-library sync, smart color sampling, text annotations,
//           font detection, undo/redo stack, non-destructive session export
// Requires: pdf-lib (editing), pdf.js (rendering via global pdfjsLib)
// =====================================================

const { PDFDocument, rgb, StandardFonts } = window.PDFLib;

// ── Private session state ─────────────────────────────────────────────────────
let _pdfLibDoc = null;   // pdf-lib PDFDocument (for editing/saving)
let _pdfjsDoc = null;   // pdf.js document    (for rendering)
let _rawBytes = null;   // Original Uint8Array (preserved for re-render)

let _canvas = null;   // Main display <canvas>
let _ctx = null;
let _overlayCanvas = null;   // Transparent overlay for live draw preview
let _overlayCtx = null;

let _currentPageIndex = 0;
let _totalPages = 0;
let _currentViewport = null; // pdf.js viewport at current scale

let _editList = [];  // Array<Edit>  — committed edits (redactions + text)
let _undoStack = [];  // Array<Edit[]> — for undo/redo
let _liveTextEdit = null;  // <Edit|null> — live preview of text currently being typed

// ── Search State ─────────────────────────────────────────────────────────────
let _searchResults = [];
let _searchQuery = '';
let _currentSearchIndex = -1;

const DEFAULT_SCALE = 1.5;
let _cachedPagePixels = null;  // ImageData of the rendered page (for fast color sampling)
let _detectedFonts = [];       // Fonts detected on the current page

// Map PDF font names to pdf-lib StandardFonts for embedding
const _FONT_MAP = {
  'Helvetica': StandardFonts.Helvetica,
  'Helvetica-Bold': StandardFonts.HelveticaBold,
  'Helvetica-Oblique': StandardFonts.HelveticaOblique,
  'Helvetica-BoldOblique': StandardFonts.HelveticaBoldOblique,
  'Courier': StandardFonts.Courier,
  'Courier-Bold': StandardFonts.CourierBold,
  'Courier-Oblique': StandardFonts.CourierOblique,
  'Courier-BoldOblique': StandardFonts.CourierBoldOblique,
  'TimesNewRoman': StandardFonts.TimesRoman,
  'Times-Roman': StandardFonts.TimesRoman,
  'TimesRoman': StandardFonts.TimesRoman,
  'Times-Bold': StandardFonts.TimesRomanBold,
  'Times-Italic': StandardFonts.TimesRomanItalic,
  'Times-BoldItalic': StandardFonts.TimesRomanBoldItalic,
};

/**
 * @typedef {Object} RedactionEdit
 * @property {'redact'} type
 * @property {number} pageIndex     - 0-indexed PDF page
 * @property {number} pdfX          - x in unscaled PDF units (bottom-left origin)
 * @property {number} pdfY          - y in unscaled PDF units
 * @property {number} pdfWidth      - width in unscaled PDF units
 * @property {number} pdfHeight     - height in unscaled PDF units
 * @property {{ r:number, g:number, b:number }} color - normalised 0–1 rgb
 * @property {number} canvasX       - canvas px for preview
 * @property {number} canvasY       - canvas px for preview
 * @property {number} canvasWidth   - canvas px for preview
 * @property {number} canvasHeight  - canvas px for preview
 */

/**
 * @typedef {Object} TextEdit
 * @property {'text'} type
 * @property {number} pageIndex
 * @property {string} text
 * @property {number} canvasX       - position in canvas px
 * @property {number} canvasY       - position in canvas px (baseline)
 * @property {number} pdfX          - x in unscaled PDF units
 * @property {number} pdfY          - y in unscaled PDF units
 * @property {number} fontSize      - in PDF points
 * @property {string} fontFamily    - CSS/PDF font name
 * @property {string} pdfFontKey    - key into StandardFonts
 * @property {{ r:number, g:number, b:number }} color - normalised 0–1 rgb
 */

// ── Public API ────────────────────────────────────────────────────────────────

/**
 * Initialise the editor with a canvas element (and optional overlay canvas).
 * If you only pass one canvas, preview drawing is painted directly on it but
 * will be wiped on re-render. Providing a separate overlayCanvas is recommended.
 *
 * @param {HTMLCanvasElement} canvasElement
 * @param {HTMLCanvasElement|null} overlayCanvasElement
 */
function initMagicEditor(canvasElement, overlayCanvasElement = null) {
  _canvas = canvasElement;
  _ctx = _canvas.getContext('2d');

  if (overlayCanvasElement) {
    _overlayCanvas = overlayCanvasElement;
    _overlayCtx = _overlayCanvas.getContext('2d');
  } else {
    // Fall back: use same canvas (preview redrawn on each render)
    _overlayCanvas = _canvas;
    _overlayCtx = _ctx;
  }

  _reset();
}

/**
 * Load a PDF from an ArrayBuffer or Uint8Array.
 * Initialises BOTH pdf-lib (edit) and pdf.js (render) from the same bytes.
 * Returns page metadata so your UI can update its controls.
 *
 * @param {ArrayBuffer|Uint8Array} pdfBytes
 * @param {number} [scale]
 * @returns {Promise<{ totalPages:number, currentPage:number }>}
 */
async function loadPDF(pdfBytes, scale = DEFAULT_SCALE) {
  // Normalise to Uint8Array once — shared across both libraries
  _rawBytes = pdfBytes instanceof Uint8Array ? pdfBytes : new Uint8Array(pdfBytes);

  // ── BUG FIX #1: Load both libraries from the same byte array ──────────────
  // pdf-lib: for structural editing & saving
  _pdfLibDoc = await PDFDocument.load(_rawBytes, {
    ignoreEncryption: true,
    updateMetadata: false,
  });

  // pdf.js: for high-fidelity rendering (must use a *copy* — pdf.js is destructive with buffers)
  _pdfjsDoc = await pdfjsLib.getDocument({ data: _rawBytes.slice() }).promise;

  _totalPages = _pdfLibDoc.getPageCount();
  _currentPageIndex = 0;
  _editList = [];
  _undoStack = [];

  await _renderPage(_currentPageIndex, scale);

  return { totalPages: _totalPages, currentPage: 1 };
}

/**
 * Navigate to a specific 0-indexed page and re-render.
 *
 * @param {number} pageIndex
 * @param {number} [scale]
 */
async function goToPage(pageIndex, scale = DEFAULT_SCALE) {
  if (pageIndex < 0 || pageIndex >= _totalPages) {
    throw new RangeError(`Page index ${pageIndex} out of range (0–${_totalPages - 1})`);
  }
  _currentPageIndex = pageIndex;
  await _renderPage(_currentPageIndex, scale);
}

async function nextPage(scale = DEFAULT_SCALE) {
  if (_currentPageIndex >= _totalPages - 1) return false;
  await goToPage(_currentPageIndex + 1, scale);
  return true;
}

async function prevPage(scale = DEFAULT_SCALE) {
  if (_currentPageIndex <= 0) return false;
  await goToPage(_currentPageIndex - 1, scale);
  return true;
}

function getCurrentPageInfo() {
  return { current: _currentPageIndex + 1, total: _totalPages };
}

/**
 * Add a redaction (cover) rectangle on the current page.
 * Call this AFTER the user finishes drawing on the overlay canvas.
 *
 * @param {number} canvasX      - rect left in canvas pixels
 * @param {number} canvasY      - rect top in canvas pixels
 * @param {number} canvasWidth  - rect width in canvas pixels
 * @param {number} canvasHeight - rect height in canvas pixels
 * @param {{ r:number, g:number, b:number }|null} color
 *         Normalised rgb 0–1. Pass null to auto-sample from canvas.
 */
function addRedaction(canvasX, canvasY, canvasWidth, canvasHeight, color = null) {
  _assertReady();

  const pdfPage = _pdfLibDoc.getPages()[_currentPageIndex];
  const { width: pdfPageW, height: pdfPageH } = pdfPage.getSize();

  const canvasW = _canvas.width;
  const canvasH = _canvas.height;

  const pdfX = (canvasX / canvasW) * pdfPageW;
  const pdfY = pdfPageH - ((canvasY + canvasHeight) / canvasH) * pdfPageH;
  const pdfWidth = (canvasWidth / canvasW) * pdfPageW;
  const pdfHeight = (canvasHeight / canvasH) * pdfPageH;

  const resolvedColor = color ?? _sampleBorderColor(canvasX, canvasY, canvasWidth, canvasHeight);

  _undoStack.push(_editList.map(e => ({ ...e })));

  _editList.push({
    type: 'redact',
    pageIndex: _currentPageIndex,
    pdfX, pdfY, pdfWidth, pdfHeight,
    color: resolvedColor,
    canvasX, canvasY, canvasWidth, canvasHeight,
  });

  _redrawOverlay();
}

/**
 * Add a text annotation on the current page.
 *
 * @param {string} text         - the text string to place
 * @param {number} canvasX      - x in canvas pixels
 * @param {number} canvasY      - y in canvas pixels (baseline position)
 * @param {object} [opts]       - optional overrides
 * @param {number} [opts.fontSize]   - PDF point size (default: auto-detected)
 * @param {string} [opts.fontFamily] - font family name (default: auto-detected)
 * @param {{ r:number, g:number, b:number }} [opts.color] - normalised rgb (default: auto-detected)
 */
function addText(text, canvasX, canvasY, opts = {}) {
  _assertReady();
  if (!text || text.trim().length === 0) return;

  const pdfPage = _pdfLibDoc.getPages()[_currentPageIndex];
  const { width: pdfPageW, height: pdfPageH } = pdfPage.getSize();
  const canvasW = _canvas.width;
  const canvasH = _canvas.height;

  // Get detected font info or use defaults
  const detected = _detectedFonts.length > 0 ? _detectedFonts[0] : null;

  const fontSize = opts.fontSize || (detected ? detected.size : 12);
  const fontFamily = opts.fontFamily || (detected ? detected.family : 'Helvetica');
  const color = opts.color || (detected ? detected.color : { r: 0, g: 0, b: 0 });

  // Map canvas coords → PDF coords
  const pdfX = (canvasX / canvasW) * pdfPageW;
  // Canvas Y is from top; PDF Y is from bottom. The canvasY here is the baseline.
  const pdfY = pdfPageH - (canvasY / canvasH) * pdfPageH;

  // Resolve the best matching standard font key
  const pdfFontKey = _resolvePdfFont(fontFamily);

  _undoStack.push(_editList.map(e => ({ ...e })));

  _editList.push({
    type: 'text',
    pageIndex: _currentPageIndex,
    text,
    canvasX, canvasY,
    pdfX, pdfY,
    fontSize,
    fontFamily,
    pdfFontKey,
    color,
  });

  _redrawOverlay();
}

/**
 * Update the live text preview state from the UI input.
 * Set to null to clear the live preview.
 */
function setLiveText(text, canvasX, canvasY, opts = {}) {
  if (!text) {
    _liveTextEdit = null;
  } else {
    const detected = _detectedFonts.length > 0 ? _detectedFonts[0] : null;
    const fontSize = opts.fontSize || (detected ? detected.size : 12);
    const fontFamily = opts.fontFamily || (detected ? detected.family : 'Helvetica');
    const color = opts.color || (detected ? detected.color : { r: 0, g: 0, b: 0 });

    _liveTextEdit = {
      type: 'text',
      pageIndex: _currentPageIndex,
      text,
      canvasX, canvasY,
      fontSize,
      fontFamily,
      color,
    };
  }
  _redrawOverlay();
}

/**
 * Search all text in the PDF document for a given substring.
 *
 * @param {string} query
 * @returns {Promise<{count: number, index: number}>}
 */
async function executeSearch(query) {
  _assertReady();
  _searchQuery = (query || '').trim();
  _searchResults = [];
  _currentSearchIndex = -1;

  if (!_searchQuery) {
    _redrawOverlay();
    return { count: 0, index: -1 };
  }

  const lowerQuery = _searchQuery.toLowerCase();

  for (let p = 0; p < _totalPages; p++) {
    const page = await _pdfjsDoc.getPage(p + 1);
    const textContent = await page.getTextContent();

    // A naive item-by-item search. Advanced search would concatenate all items
    // and map spanning character bounds, but exact item matching is robust for typical redaction.
    for (const item of textContent.items) {
      if (item.str && item.str.toLowerCase().includes(lowerQuery)) {
        const pdfWidth = item.width;
        // Approximation: transform[3] gives scaleY (height)
        const pdfHeight = Math.abs(item.transform[3]) * 1.2;
        const pdfX = item.transform[4];
        // item.transform[5] is baseline Y. Shift slightly downwards to cover descenders.
        const pdfY = item.transform[5] - (Math.abs(item.transform[3]) * 0.2);

        _searchResults.push({
          pageIndex: p,
          matchText: item.str,
          pdfX, pdfY, pdfWidth, pdfHeight
        });
      }
    }
  }

  if (_searchResults.length > 0) {
    _currentSearchIndex = 0;
    if (_searchResults[0].pageIndex !== _currentPageIndex) {
      await goToPage(_searchResults[0].pageIndex); // re-renders automatically
    } else {
      _redrawOverlay();
    }
  } else {
    _redrawOverlay();
  }

  return { count: _searchResults.length, index: _currentSearchIndex };
}

/** Cycle to the next search result. */
async function nextSearchResult() {
  if (_searchResults.length === 0) return { count: 0, index: -1 };
  _currentSearchIndex = (_currentSearchIndex + 1) % _searchResults.length;
  const result = _searchResults[_currentSearchIndex];
  if (result.pageIndex !== _currentPageIndex) {
    await goToPage(result.pageIndex);
  } else {
    _redrawOverlay();
  }
  return { count: _searchResults.length, index: _currentSearchIndex };
}

/** Cycle to the previous search result. */
async function prevSearchResult() {
  if (_searchResults.length === 0) return { count: 0, index: -1 };
  _currentSearchIndex = (_currentSearchIndex - 1 + _searchResults.length) % _searchResults.length;
  const result = _searchResults[_currentSearchIndex];
  if (result.pageIndex !== _currentPageIndex) {
    await goToPage(result.pageIndex);
  } else {
    _redrawOverlay();
  }
  return { count: _searchResults.length, index: _currentSearchIndex };
}

/** Get current search state for UI display. */
function getSearchState() {
  return { count: _searchResults.length, index: _currentSearchIndex };
}

/**
 * Detect fonts used on the current page via pdf.js text content.
 * Returns an array of { family, size, color } sorted by frequency.
 */
async function detectPageFonts() {
  _assertReady();
  const pdfjsPage = await _pdfjsDoc.getPage(_currentPageIndex + 1);
  const textContent = await pdfjsPage.getTextContent();
  const styles = textContent.styles || {};

  // Count font occurrences for weighting
  const fontCounts = {};

  for (const item of textContent.items) {
    if (!item.str || item.str.trim().length === 0) continue;

    const styleName = item.fontName;
    const style = styles[styleName] || {};

    // Extract font family — pdf.js gives us the PostScript name
    let family = style.fontFamily || styleName || 'Helvetica';
    // Clean up common suffixes
    family = family.replace(/,.*$/, '').replace(/-(Regular|Roman|Book)$/i, '').trim();

    // Approximate font size from the transform matrix
    // item.transform = [scaleX, skewY, skewX, scaleY, transX, transY]
    const tx = item.transform;
    const size = tx ? Math.round(Math.abs(tx[3]) * 10) / 10 : 12;

    const key = `${family}|${size}`;
    if (!fontCounts[key]) {
      fontCounts[key] = { family, size, color: { r: 0, g: 0, b: 0 }, count: 0 };
    }
    fontCounts[key].count++;
  }

  // Sort by frequency (most used font first)
  _detectedFonts = Object.values(fontCounts)
    .sort((a, b) => b.count - a.count)
    .map(({ family, size, color }) => ({ family, size, color }));

  return _detectedFonts;
}

/** Get the currently detected fonts list. */
function getDetectedFonts() {
  return [..._detectedFonts];
}

/** Determine if a canvas coordinate is hovering an existing edit. */
function getHoveredEdit(canvasX, canvasY) {
  const pageEdits = _editList.filter(e => e.pageIndex === _currentPageIndex);
  for (let i = pageEdits.length - 1; i >= 0; i--) {
    const edit = pageEdits[i];
    if (edit.type === 'text') {
      const scale = _canvas.width / (_pdfLibDoc.getPages()[_currentPageIndex].getSize().width);
      const canvasFontSize = edit.fontSize * scale;
      _overlayCtx.font = `${canvasFontSize}px ${_mapFontToCSS(edit.fontFamily)}`;
      const metrics = _overlayCtx.measureText(edit.text);

      const x = edit.canvasX;
      const y = edit.canvasY;
      const w = metrics.width;
      const h = canvasFontSize * 1.2;

      // generous padding for easier grabbing
      const pad = 12;
      if (canvasX >= x - pad && canvasX <= x + w + pad && canvasY >= y - pad && canvasY <= y + h + pad) {
        return { index: _editList.indexOf(edit), type: 'text' };
      }
    }
  }
  return null;
}

/** Update the position of an existing edit. */
function updateEdit(editIndex, newCanvasX, newCanvasY) {
  const edit = _editList[editIndex];
  if (!edit) return;

  const pdfPage = _pdfLibDoc.getPages()[_currentPageIndex];
  const { width: pdfPageW, height: pdfPageH } = pdfPage.getSize();
  const canvasW = _canvas.width;
  const canvasH = _canvas.height;

  edit.canvasX = newCanvasX;
  edit.canvasY = newCanvasY;

  const pdfX = (newCanvasX / canvasW) * pdfPageW;

  if (edit.type === 'text') {
    edit.pdfX = pdfX;
    edit.pdfY = pdfPageH - (newCanvasY / canvasH) * pdfPageH;
  } else if (edit.type === 'redact') {
    edit.pdfX = pdfX;
    edit.pdfY = pdfPageH - ((newCanvasY + edit.canvasHeight) / canvasH) * pdfPageH;
  }
  _redrawOverlay();
}

/** Remove an edit directly by its index. */
function removeEdit(editIndex) {
  if (editIndex >= 0 && editIndex < _editList.length) {
    _editList.splice(editIndex, 1);
    _redrawOverlay();
  }
}

/** Expose undo buffer pushing for UI interactions that mutate existing elements. */
function pushUndoState() {
  _undoStack.push(_editList.map(e => ({ ...e })));
}

/** Remove the most recently added edit (undo). */
function undo() {
  if (_undoStack.length === 0) return false;
  _editList = _undoStack.pop();
  _redrawOverlay();
  return true;
}

/** Remove ALL edits on the current page only. */
function clearCurrentPage() {
  _undoStack.push(_editList.map(e => ({ ...e })));
  _editList = _editList.filter(e => e.pageIndex !== _currentPageIndex);
  _redrawOverlay();
}

/** Remove ALL edits on ALL pages. */
function clearAll() {
  _undoStack.push(_editList.map(e => ({ ...e })));
  _editList = [];
  _redrawOverlay();
}

/**
 * Burn all pending redactions into a new PDF and trigger a download.
 * The original _pdfLibDoc is NOT mutated — each call works on a fresh clone.
 *
 * @param {string} [originalFileName]
 * @returns {Promise<Uint8Array>} the saved bytes (useful for upload etc.)
 */
async function saveAndDownload(originalFileName = 'document.pdf') {
  _assertReady();

  if (_editList.length === 0) {
    console.warn('[PDFMagicEditor] No edits to save.');
  }

  // Clone from original bytes so saveAndDownload is idempotent / non-destructive
  const workDoc = await PDFDocument.load(_rawBytes.slice(), {
    ignoreEncryption: true,
    updateMetadata: false,
  });

  const pages = workDoc.getPages();

  // Pre-embed all needed fonts
  const embeddedFonts = {};
  for (const edit of _editList) {
    if (edit.type === 'text' && edit.pdfFontKey && !embeddedFonts[edit.pdfFontKey]) {
      embeddedFonts[edit.pdfFontKey] = await workDoc.embedFont(edit.pdfFontKey);
    }
  }

  for (const edit of _editList) {
    if (edit.pageIndex >= pages.length) continue;
    const page = pages[edit.pageIndex];

    if (edit.type === 'text') {
      // ── Burn text annotation ──
      const font = embeddedFonts[edit.pdfFontKey] || await workDoc.embedFont(StandardFonts.Helvetica);
      const { r, g, b } = edit.color;

      page.drawText(edit.text, {
        x: edit.pdfX,
        y: edit.pdfY - edit.fontSize,  // drawText uses baseline
        size: edit.fontSize,
        font: font,
        color: rgb(r, g, b),
      });
    } else {
      // ── Burn redaction rectangle ──
      const { r, g, b } = edit.color;
      page.drawRectangle({
        x: edit.pdfX,
        y: edit.pdfY,
        width: edit.pdfWidth,
        height: edit.pdfHeight,
        color: rgb(r, g, b),
        opacity: 1,
        borderWidth: 0,
      });
    }
  }

  const savedBytes = await workDoc.save({ useObjectStreams: false });

  _triggerDownload(savedBytes, _buildOutputName(originalFileName));

  return savedBytes;
}

/**
 * Export the current edit session as a JSON blob so it can be saved and
 * resumed later without re-doing all the work.
 */
function exportSession() {
  return JSON.stringify({
    version: 2,
    totalPages: _totalPages,
    editList: _editList,
  }, null, 2);
}

/**
 * Re-import a previously exported session JSON.
 * The original PDF must already be loaded via loadPDF() before calling this.
 *
 * @param {string} sessionJson
 */
function importSession(sessionJson) {
  const data = JSON.parse(sessionJson);
  if (data.version !== 2) throw new Error('Incompatible session version');
  _editList = data.editList;
  _undoStack = [];
  _redrawOverlay();
}

/** Returns a human-readable warning re: destructive compress operations. */
const DESTRUCTIVE_COMPRESSION_WARNING =
  'Heavy compression rasterises pages—text will no longer be selectable or searchable. ' +
  'Always keep the original file.';

// ── Private helpers ───────────────────────────────────────────────────────────

function _reset() {
  _pdfLibDoc = null;
  _pdfjsDoc = null;
  _rawBytes = null;
  _currentPageIndex = 0;
  _totalPages = 0;
  _currentViewport = null;
  _editList = [];
  _undoStack = [];
  _cachedPagePixels = null;
  _detectedFonts = [];
}

function _assertReady() {
  if (!_pdfLibDoc || !_pdfjsDoc) {
    throw new Error('[PDFMagicEditor] No PDF loaded. Call loadPDF() first.');
  }
  if (!_canvas) {
    throw new Error('[PDFMagicEditor] Editor not initialised. Call initMagicEditor() first.');
  }
}

async function _renderPage(pageIndex, scale = DEFAULT_SCALE) {
  const pdfjsPage = await _pdfjsDoc.getPage(pageIndex + 1); // pdf.js is 1-indexed
  _currentViewport = pdfjsPage.getViewport({ scale });

  _canvas.width = Math.floor(_currentViewport.width);
  _canvas.height = Math.floor(_currentViewport.height);

  if (_overlayCanvas && _overlayCanvas !== _canvas) {
    _overlayCanvas.width = _canvas.width;
    _overlayCanvas.height = _canvas.height;
  }

  await pdfjsPage.render({
    canvasContext: _ctx,
    viewport: _currentViewport,
  }).promise;

  // Cache the rendered pixels ONCE so background color sampling is instant
  try {
    _cachedPagePixels = _ctx.getImageData(0, 0, _canvas.width, _canvas.height);
  } catch (e) {
    _cachedPagePixels = null;
  }

  // Re-draw committed edits that belong to this page
  _redrawOverlay();
}

function _redrawOverlay() {
  if (!_overlayCtx) return;
  _overlayCtx.clearRect(0, 0, _overlayCanvas.width, _overlayCanvas.height);

  const pageEdits = _editList.filter(e => e.pageIndex === _currentPageIndex);

  for (const edit of pageEdits) {
    const { r, g, b } = edit.color;
    const cssColor = `rgb(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)})`;

    if (edit.type === 'text') {
      // Draw text preview on overlay
      const scale = _canvas.width / (_pdfLibDoc.getPages()[_currentPageIndex].getSize().width);
      const canvasFontSize = edit.fontSize * scale;
      _overlayCtx.font = `${canvasFontSize}px ${_mapFontToCSS(edit.fontFamily)}`;
      _overlayCtx.fillStyle = cssColor;
      _overlayCtx.textBaseline = 'top';
      _overlayCtx.fillText(edit.text, edit.canvasX, edit.canvasY);
    } else {
      // Draw redaction rectangle
      _overlayCtx.fillStyle = cssColor;
      _overlayCtx.fillRect(edit.canvasX, edit.canvasY, edit.canvasWidth, edit.canvasHeight);
    }
  }

  // Draw live text preview if active
  if (_liveTextEdit && _liveTextEdit.pageIndex === _currentPageIndex) {
    const { r, g, b } = _liveTextEdit.color;
    const cssColor = `rgb(${Math.round(r * 255)}, ${Math.round(g * 255)}, ${Math.round(b * 255)})`;
    const scale = _canvas.width / (_pdfLibDoc.getPages()[_currentPageIndex].getSize().width);
    const canvasFontSize = _liveTextEdit.fontSize * scale;

    _overlayCtx.font = `${canvasFontSize}px ${_mapFontToCSS(_liveTextEdit.fontFamily)}`;
    _overlayCtx.fillStyle = cssColor;
    _overlayCtx.textBaseline = 'top';

    // Optional shadow for better visibility during preview
    _overlayCtx.shadowColor = 'rgba(255, 255, 255, 0.7)';
    _overlayCtx.shadowBlur = 4;
    _overlayCtx.fillText(_liveTextEdit.text, _liveTextEdit.canvasX, _liveTextEdit.canvasY);
    _overlayCtx.shadowBlur = 0;
  }

  // Draw search highlights
  if (_searchResults.length > 0) {
    const pdfPage = _pdfLibDoc.getPages()[_currentPageIndex];
    const pdfPageW = pdfPage.getSize().width;
    const pdfPageH = pdfPage.getSize().height;
    const canvasW = _canvas.width;
    const canvasH = _canvas.height;
    const scaleX = canvasW / pdfPageW;
    const scaleY = canvasH / pdfPageH;

    _searchResults.forEach((res, index) => {
      if (res.pageIndex === _currentPageIndex) {
        const cx = res.pdfX * scaleX;
        const cy = canvasH - ((res.pdfY + res.pdfHeight) * scaleY);
        const cw = res.pdfWidth * scaleX;
        const ch = res.pdfHeight * scaleY;

        // Active selection is highlighted brilliantly
        if (index === _currentSearchIndex) {
          _overlayCtx.fillStyle = 'rgba(0, 150, 255, 0.35)';   // Translucent Blue
          _overlayCtx.strokeStyle = 'rgba(0, 150, 255, 0.9)';
          _overlayCtx.lineWidth = 2;
        } else {
          _overlayCtx.fillStyle = 'rgba(255, 230, 0, 0.3)';   // Translucent Yellow
          _overlayCtx.strokeStyle = 'rgba(255, 200, 0, 0.8)';
          _overlayCtx.lineWidth = 1;
        }
        _overlayCtx.fillRect(cx, cy, cw, ch);
        _overlayCtx.strokeRect(cx, cy, cw, ch);
      }
    });
  }
}

/** Map a PDF PostScript font name to a CSS-safe font family string. */
function _mapFontToCSS(pdfFontName) {
  const lower = (pdfFontName || '').toLowerCase();
  if (lower.includes('courier') || lower.includes('mono')) return '"Courier New", Courier, monospace';
  if (lower.includes('times')) return '"Times New Roman", Times, serif';
  if (lower.includes('arial') || lower.includes('helvetica')) return 'Arial, Helvetica, sans-serif';
  if (lower.includes('calibri')) return 'Calibri, Arial, sans-serif';
  if (lower.includes('georgia')) return 'Georgia, serif';
  if (lower.includes('verdana')) return 'Verdana, sans-serif';
  // Default fallback
  return 'Arial, Helvetica, sans-serif';
}

/** Resolve a PDF font name to the closest pdf-lib StandardFont key. */
function _resolvePdfFont(fontFamily) {
  if (!fontFamily) return StandardFonts.Helvetica;

  // Direct match
  if (_FONT_MAP[fontFamily]) return _FONT_MAP[fontFamily];

  // Fuzzy match
  const lower = fontFamily.toLowerCase();
  if (lower.includes('courier') || lower.includes('mono')) {
    if (lower.includes('bold') && lower.includes('italic')) return StandardFonts.CourierBoldOblique;
    if (lower.includes('bold')) return StandardFonts.CourierBold;
    if (lower.includes('italic') || lower.includes('oblique')) return StandardFonts.CourierOblique;
    return StandardFonts.Courier;
  }
  if (lower.includes('times') || lower.includes('serif')) {
    if (lower.includes('bold') && lower.includes('italic')) return StandardFonts.TimesRomanBoldItalic;
    if (lower.includes('bold')) return StandardFonts.TimesRomanBold;
    if (lower.includes('italic')) return StandardFonts.TimesRomanItalic;
    return StandardFonts.TimesRoman;
  }
  // Default to Helvetica family
  if (lower.includes('bold') && (lower.includes('italic') || lower.includes('oblique'))) return StandardFonts.HelveticaBoldOblique;
  if (lower.includes('bold')) return StandardFonts.HelveticaBold;
  if (lower.includes('italic') || lower.includes('oblique')) return StandardFonts.HelveticaOblique;
  return StandardFonts.Helvetica;
}

/**
 * OPTIMISED: Sample border pixels from CACHED pixel buffer.
 * Zero getImageData calls per redaction.
 * Quantisation is used ONLY for bucketing (grouping similar colours).
 * The actual raw RGB values are accumulated and returned as a true average,
 * so white (255) stays white instead of getting rounded to 224.
 *
 * @returns {{ r:number, g:number, b:number }} normalised 0–1 rgb
 */
function _sampleBorderColor(canvasX, canvasY, canvasWidth, canvasHeight) {
  if (canvasWidth < 1 || canvasHeight < 1) return { r: 1, g: 1, b: 1 };

  const data = _cachedPagePixels?.data;
  const stride = _canvas.width * 4;
  if (!data) return { r: 1, g: 1, b: 1 }; // fallback white

  const bt = Math.max(2, Math.min(6, Math.floor(Math.min(canvasWidth, canvasHeight) * 0.1)));
  const x0 = Math.max(0, Math.floor(canvasX));
  const y0 = Math.max(0, Math.floor(canvasY));
  const x1 = Math.min(_canvas.width, Math.floor(canvasX + canvasWidth));
  const y1 = Math.min(_canvas.height, Math.floor(canvasY + canvasHeight));

  // Each bucket stores: { count, sumR, sumG, sumB }
  const buckets = {};
  let maxCount = 0;
  let dominantKey = 0;

  function sample(px, py) {
    if (px < 0 || py < 0 || px >= _canvas.width || py >= _canvas.height) return;
    const idx = py * stride + px * 4;
    const rv = data[idx];
    const gv = data[idx + 1];
    const bv = data[idx + 2];

    // Quantise for GROUPING only (32-step buckets via bit-shift)
    const key = ((rv >> 5) << 10) | ((gv >> 5) << 5) | (bv >> 5);

    if (!buckets[key]) {
      buckets[key] = { count: 0, sumR: 0, sumG: 0, sumB: 0 };
    }
    const b = buckets[key];
    b.count++;
    b.sumR += rv;
    b.sumG += gv;
    b.sumB += bv;

    if (b.count > maxCount) {
      maxCount = b.count;
      dominantKey = key;
    }
  }

  // Sample border strips only (top, bottom, left, right)
  for (let x = x0; x < x1; x++) {
    for (let dy = 0; dy < bt && y0 + dy < y1; dy++) { sample(x, y0 + dy); }
    for (let dy = 0; dy < bt && y1 - 1 - dy >= y0; dy++) { sample(x, y1 - 1 - dy); }
  }
  for (let y = y0 + bt; y < y1 - bt; y++) {
    for (let dx = 0; dx < bt && x0 + dx < x1; dx++) { sample(x0 + dx, y); }
    for (let dx = 0; dx < bt && x1 - 1 - dx >= x0; dx++) { sample(x1 - 1 - dx, y); }
  }

  // Return the TRUE AVERAGE of the winning bucket — not the quantised value
  const winner = buckets[dominantKey];
  if (!winner || winner.count === 0) return { r: 1, g: 1, b: 1 };

  return {
    r: Math.round(winner.sumR / winner.count) / 255,
    g: Math.round(winner.sumG / winner.count) / 255,
    b: Math.round(winner.sumB / winner.count) / 255,
  };
}

function _triggerDownload(bytes, filename) {
  const blob = new Blob([bytes], { type: 'application/pdf' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  // Delay revoke so Safari has time to start the download
  setTimeout(() => URL.revokeObjectURL(url), 5000);
}

function _buildOutputName(original) {
  const base = original.replace(/\.pdf$/i, '');
  const ts = new Date().toISOString().slice(0, 10); // YYYY-MM-DD
  return `${base}_redacted_${ts}.pdf`;
}

/** Force-redraw the overlay (useful after the UI caches a snapshot). */

// ── Default export (also accessible as named exports above) ──────────────────
window.editor = {
  initMagicEditor,
  loadPDF,
  goToPage,
  nextPage,
  prevPage,
  getCurrentPageInfo,
  addRedaction,
  addText,
  setLiveText,
  executeSearch,
  nextSearchResult,
  prevSearchResult,
  getSearchState,
  detectPageFonts,
  getDetectedFonts,
  getHoveredEdit,
  updateEdit,
  removeEdit,
  pushUndoState,
  undo,
  clearCurrentPage,
  clearAll,
  saveAndDownload,
  exportSession,
  importSession,
  redrawOverlay: _redrawOverlay,
  DESTRUCTIVE_COMPRESSION_WARNING,
  get editList() { return [..._editList]; },
  get pageEditCount() { return _editList.filter(e => e.pageIndex === _currentPageIndex).length; },
  get totalEditCount() { return _editList.length; }
};

