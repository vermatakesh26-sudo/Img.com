```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <!-- SEO Meta -->
    <meta name="description" content="Compress your images online without losing quality. Modern, fast, and secure client-side image compression. Supports JPG, PNG, WebP.">
    <meta name="keywords" content="image compression, compress image, reduce image size, online compressor, web performance, SEO images, modern UI">
    <meta name="author" content="Aur Compressor">
    <meta name="robots" content="index, follow">
    <meta property="og:title" content="Aur Image Compression — Modern & SEO friendly">
    <meta property="og:description" content="Smart image compression right in your browser. Preserve quality, reduce file size, boost page speed.">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://via.placeholder.com/1200x630/0f172a/38bdf8?text=Aur+Compress">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Aur Image Compression">
    <meta name="twitter:description" content="Compress images instantly with a modern, intuitive interface.">
    <link rel="canonical" href="https://aurcompress.example.com">
    <title>Aur Image Compression · Modern · SEO ready</title>
    <!-- Preload fonts / fallback system fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #f8fafc 0%, #eef2ff 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            padding: 1.5rem;
            color: #0b1120;
        }

        /* modern glassmorphic card */
        .compressor-card {
            max-width: 880px;
            width: 100%;
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            background: rgba(255, 255, 255, 0.9);
            border-radius: 2.5rem;
            box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.15), 0 0 0 1px rgba(156, 163, 175, 0.1);
            padding: 2.5rem 2.2rem;
            transition: box-shadow 0.2s ease;
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        h1 {
            font-weight: 600;
            font-size: 2.4rem;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, #1e293b, #0f172a);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 0.4rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .badge {
            background: #3b82f6;
            color: white;
            font-size: 0.9rem;
            font-weight: 500;
            padding: 0.2rem 0.9rem;
            border-radius: 40px;
            letter-spacing: normal;
            background: linear-gradient(145deg, #2563eb, #1d4ed8);
            box-shadow: inset 0 1px 2px rgba(255,255,255,0.2);
        }

        .subhead {
            font-size: 1.1rem;
            color: #475569;
            margin-bottom: 2rem;
            border-left: 4px solid #3b82f6;
            padding-left: 1.2rem;
            font-weight: 400;
        }

        /* upload area */
        .upload-zone {
            background: #ffffffd6;
            backdrop-filter: blur(4px);
            -webkit-backdrop-filter: blur(4px);
            border: 2px dashed #cbd5e1;
            border-radius: 2rem;
            padding: 2.8rem 1.5rem;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s cubic-bezier(0.23, 1, 0.32, 1);
            background: rgba(255,255,255,0.7);
            margin-bottom: 2rem;
        }

        .upload-zone:hover {
            border-color: #3b82f6;
            background: rgba(239, 246, 255, 0.8);
            box-shadow: 0 8px 20px -8px rgba(37, 99, 235, 0.2);
        }

        .upload-zone.drag-active {
            border-color: #2563eb;
            background: #eef2ffcc;
            border-style: solid;
            transform: scale(1.01);
        }

        .upload-icon {
            font-size: 3.4rem;
            margin-bottom: 0.8rem;
            opacity: 0.8;
        }

        .upload-text {
            font-weight: 500;
            font-size: 1.2rem;
            color: #1e293b;
        }

        .upload-hint {
            color: #64748b;
            font-size: 0.95rem;
            margin-top: 0.5rem;
        }

        #fileInput {
            display: none;
        }

        /* controls & sliders — modern palette */
        .control-panel {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 1.2rem 2rem;
            margin-bottom: 2rem;
            background: #ffffffb3;
            padding: 1rem 1.8rem;
            border-radius: 60px;
            backdrop-filter: blur(4px);
            border: 1px solid #e2e8f0;
        }

        .quality-slider {
            display: flex;
            align-items: center;
            gap: 1.2rem;
            flex: 2 1 240px;
        }

        .quality-slider label {
            font-weight: 600;
            color: #0f172a;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .quality-slider span {
            background: #1e293b;
            color: white;
            padding: 0.2rem 0.8rem;
            border-radius: 40px;
            font-size: 0.9rem;
            font-weight: 500;
        }

        input[type="range"] {
            flex: 1;
            height: 6px;
            -webkit-appearance: none;
            background: linear-gradient(to right, #2563eb, #38bdf8);
            border-radius: 20px;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 22px;
            height: 22px;
            background: white;
            border-radius: 22px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            border: 2px solid #2563eb;
            cursor: pointer;
            transition: 0.1s;
        }

        .format-selector {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .format-selector label {
            font-weight: 500;
            color: #334155;
        }

        select {
            background: white;
            border: 1px solid #cbd5e1;
            border-radius: 40px;
            padding: 0.6rem 1.8rem 0.6rem 1.4rem;
            font-weight: 500;
            font-family: 'Inter', sans-serif;
            color: #0f172a;
            appearance: none;
            background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="%233b82f6" stroke-width="2"><polyline points="6 9 12 15 18 9"/></svg>');
            background-repeat: no-repeat;
            background-position: right 1rem center;
            background-size: 1rem;
            cursor: pointer;
            box-shadow: 0 1px 3px rgba(0,0,0,0.02);
        }

        .action-btn {
            background: #0f172a;
            color: white;
            border: none;
            padding: 0.8rem 2.2rem;
            border-radius: 60px;
            font-weight: 600;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.15s;
            box-shadow: 0 8px 18px -6px rgba(15, 23, 42, 0.3);
            border: 1px solid #1e293b;
            letter-spacing: -0.01em;
            margin-left: auto;
        }

        .action-btn:hover {
            background: #1e293b;
            transform: translateY(-1px);
            box-shadow: 0 14px 22px -8px #0f172a80;
        }

        .action-btn:active {
            transform: translateY(1px);
            box-shadow: 0 4px 10px -4px #0f172a;
        }

        .action-btn:disabled {
            opacity: 0.5;
            pointer-events: none;
            background: #94a3b8;
            box-shadow: none;
        }

        /* preview & result grid */
        .preview-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1.8rem;
            margin: 1.8rem 0 1.2rem;
        }

        .preview-card {
            background: white;
            border-radius: 1.5rem;
            padding: 1.2rem 1.2rem 1.5rem;
            box-shadow: 0 8px 20px -6px rgba(0,0,0,0.05);
            border: 1px solid #eef2ff;
        }

        .preview-title {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            margin-bottom: 1rem;
            font-weight: 500;
            color: #334155;
        }

        .image-container {
            background: #f1f5f9;
            border-radius: 1.2rem;
            min-height: 180px;
            display: flex;
            align-items: center;
            justify-content: center;
            border: 1px solid #e2e8f0;
            aspect-ratio: 16 / 12;
            overflow: hidden;
        }

        .image-container img {
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
        }

        .file-meta {
            margin-top: 0.9rem;
            font-size: 0.9rem;
            color: #475569;
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .size-badge {
            background: #f1f5f9;
            padding: 0.2rem 0.8rem;
            border-radius: 30px;
            color: #1e293b;
            font-weight: 500;
        }

        .compression-ratio {
            color: #2563eb;
            font-weight: 700;
            background: #dbeafe;
            padding: 0.2rem 0.8rem;
            border-radius: 30px;
        }

        .download-section {
            display: flex;
            justify-content: flex-end;
            margin-top: 1.2rem;
        }

        .download-btn {
            background: white;
            border: 1.5px solid #2563eb;
            color: #2563eb;
            padding: 0.8rem 2.2rem;
            border-radius: 60px;
            font-weight: 600;
            text-decoration: none;
            transition: 0.15s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            backdrop-filter: blur(4px);
            cursor: pointer;
        }

        .download-btn:hover {
            background: #2563eb;
            color: white;
            box-shadow: 0 6px 14px #3b82f680;
        }

        /* SEO friendly footer */
        .footer-note {
            margin-top: 2rem;
            text-align: center;
            color: #64748b;
            font-size: 0.85rem;
            border-top: 1px solid #cbd5e180;
            padding-top: 1.5rem;
        }

        .footer-note a {
            color: #2563eb;
            text-decoration: none;
            font-weight: 500;
        }

        .hidden {
            display: none !important;
        }

        .error-message {
            color: #b91c1c;
            background: #fee2e2;
            padding: 0.5rem 1rem;
            border-radius: 50px;
            margin: 0.5rem 0 0;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>
    <main class="compressor-card" itemscope itemtype="https://schema.org/WebApplication">
        <meta itemprop="name" content="Aur Image Compression">
        <meta itemprop="description" content="Modern client-side image compression tool with SEO friendly output.">
        <meta itemprop="applicationCategory" content="Utility, Image Processing">
        <meta itemprop="operatingSystem" content="Any (browser)">
        
        <header>
            <h1>
                <span itemprop="name">Aur Compress</span>
                <span class="badge">SEO · WebP ready</span>
            </h1>
            <div class="subhead">Compress images · preserve quality · boost page speed</div>
        </header>

        <!-- Upload area -->
        <div class="upload-zone" id="dropZone" role="button" aria-label="Upload image" tabindex="0">
            <div class="upload-icon">🖼️✨</div>
            <div class="upload-text">Drop your image here or <strong style="color:#2563eb;">browse</strong></div>
            <div class="upload-hint">JPG, PNG, WebP — up to 25MB</div>
            <input type="file" id="fileInput" accept="image/jpeg,image/png,image/webp,image/avif" aria-label="file input">
        </div>
        <div id="errorMsg" class="error-message hidden"></div>

        <!-- Controls -->
        <div class="control-panel">
            <div class="quality-slider">
                <label>🔧 Quality <span id="qualityValue">85%</span></label>
                <input type="range" id="qualityRange" min="10" max="100" value="85" step="1" aria-label="Compression quality">
            </div>
            <div class="format-selector">
                <label>📁 Format</label>
                <select id="formatSelect" aria-label="Output image format">
                    <option value="auto" selected>Auto (keep)</option>
                    <option value="image/jpeg">JPEG</option>
                    <option value="image/png">PNG</option>
                    <option value="image/webp">WebP</option>
                </select>
            </div>
            <button class="action-btn" id="compressBtn" disabled>Compress</button>
        </div>

        <!-- Preview & result grid -->
        <div class="preview-grid">
            <!-- Original preview -->
            <div class="preview-card">
                <div class="preview-title">
                    <span>📸 Original</span>
                    <span class="size-badge" id="originalSizeLabel">—</span>
                </div>
                <div class="image-container" id="originalPreviewContainer">
                    <img id="originalPreview" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100' height='80' viewBox='0 0 100 80'%3E%3Crect width='100' height='80' fill='%23f1f5f9'/%3E%3Ctext x='10' y='45' font-family='system-ui' font-size='12' fill='%2394a3b8'%3ENo image%3C/text%3E%3C/svg%3E" alt="Original preview">
                </div>
                <div class="file-meta">
                    <span>📏 <span id="originalDimensions">—</span></span>
                    <span>🗂️ <span id="originalType">—</span></span>
                </div>
            </div>

            <!-- Compressed preview -->
            <div class="preview-card">
                <div class="preview-title">
                    <span>✨ Compressed</span>
                    <span class="size-badge" id="compressedSizeLabel">—</span>
                </div>
                <div class="image-container" id="compressedPreviewContainer">
                    <img id="compressedPreview" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='100' height='80' viewBox='0 0 100 80'%3E%3Crect width='100' height='80' fill='%23f1f5f9'/%3E%3Ctext x='10' y='45' font-family='system-ui' font-size='12' fill='%2394a3b8'%3ECompressed%3C/text%3E%3C/svg%3E" alt="Compressed preview">
                </div>
                <div class="file-meta">
                    <span>📏 <span id="compressedDimensions">—</span></span>
                    <span>⚡ <span id="compressionRatio">—</span></span>
                </div>
            </div>
        </div>

        <div class="download-section">
            <a id="downloadLink" class="download-btn hidden" download="aur_compressed_image">⬇ Download compressed image</a>
        </div>

        <!-- SEO friendly footer with schema microdata -->
        <footer class="footer-note">
            <span>⚡ 100% client‑side · privacy first · </span>
            <a href="#" aria-label="learn more about compression">How it works</a> · 
            <span>© Aur Compress — modern palette · SEO optimized</span>
        </footer>
    </main>

    <script>
        (function(){
            "use strict";

            // DOM elements
            const dropZone = document.getElementById('dropZone');
            const fileInput = document.getElementById('fileInput');
            const compressBtn = document.getElementById('compressBtn');
            const qualityRange = document.getElementById('qualityRange');
            const qualitySpan = document.getElementById('qualityValue');
            const formatSelect = document.getElementById('formatSelect');
            const errorMsg = document.getElementById('errorMsg');
            
            const originalPreview = document.getElementById('originalPreview');
            const compressedPreview = document.getElementById('compressedPreview');
            const originalSizeLabel = document.getElementById('originalSizeLabel');
            const compressedSizeLabel = document.getElementById('compressedSizeLabel');
            const originalDimensions = document.getElementById('originalDimensions');
            const compressedDimensions = document.getElementById('compressedDimensions');
            const originalType = document.getElementById('originalType');
            const compressionRatioSpan = document.getElementById('compressionRatio');
            const downloadLink = document.getElementById('downloadLink');

            // State
            let originalFile = null;
            let originalImage = null;        // HTMLImageElement
            let compressedBlob = null;
            let originalBlobUrl = null;
            let compressedBlobUrl = null;

            // Helper: format bytes
            function formatBytes(bytes, decimals = 1) {
                if (bytes === 0) return '0 Bytes';
                const k = 1024;
                const dm = decimals < 0 ? 0 : decimals;
                const sizes = ['Bytes', 'KB', 'MB', 'GB'];
                const i = Math.floor(Math.log(bytes) / Math.log(k));
                return parseFloat((bytes / Math.pow(k, i)).toFixed(dm)) + ' ' + sizes[i];
            }

            // update UI after new file
            function loadOriginalFile(file) {
                if (!file) return;
                
                // validate type
                if (!file.type.startsWith('image/')) {
                    showError('Please select a valid image file (JPEG, PNG, WebP, etc.)');
                    return;
                }
                if (file.size > 25 * 1024 * 1024) {
                    showError('File size exceeds 25MB limit.');
                    return;
                }

                clearError();
                originalFile = file;
                
                // revoke old urls
                if (originalBlobUrl) URL.revokeObjectURL(originalBlobUrl);
                originalBlobUrl = URL.createObjectURL(file);
                originalPreview.src = originalBlobUrl;
                
                // load image to get dimensions
                const img = new Image();
                img.onload = function() {
                    originalImage = img;
                    originalDimensions.textContent = `${img.width} × ${img.height}`;
                    originalType.textContent = file.type.split('/')[1]?.toUpperCase() || 'IMG';
                    originalSizeLabel.textContent = fo
.
