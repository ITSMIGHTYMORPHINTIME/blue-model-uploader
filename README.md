<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Texture Goldifier (Advanced)</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;800&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #111827;
            color: #e5e7eb;
        }

        .checkerboard {
            background-image: 
                linear-gradient(45deg, #1f2937 25%, transparent 25%), 
                linear-gradient(-45deg, #1f2937 25%, transparent 25%), 
                linear-gradient(45deg, transparent 75%, #1f2937 75%), 
                linear-gradient(-45deg, transparent 75%, #1f2937 75%);
            background-size: 20px 20px;
            background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
        }

        /* Custom Range Slider Styling */
        input[type=range] {
            -webkit-appearance: none; 
            background: transparent; 
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 16px;
            width: 16px;
            border-radius: 50%;
            background: #fbbf24;
            cursor: pointer;
            margin-top: -6px; 
            box-shadow: 0 0 0 2px #111827;
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 4px;
            cursor: pointer;
            background: #4b5563;
            border-radius: 2px;
        }

        /* Gradient preview for visual feedback */
        #gradientPreview {
            height: 20px;
            border-radius: 4px;
            border: 1px solid #374151;
            background: linear-gradient(to right, 
                var(--color-dark), 
                var(--color-mid), 
                var(--color-light));
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center py-10 px-4">

    <div class="w-full max-w-4xl">
        <!-- Header -->
        <div class="text-center mb-10">
            <h1 class="text-4xl font-bold text-amber-400 mb-2">Texture Goldifier (Advanced)</h1>
            <p class="text-gray-400">Maps grayscale luminance to a custom gold gradient.</p>
        </div>

        <!-- Main Workspace -->
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
            
            <!-- Left Column: Controls -->
            <div class="bg-gray-800 p-6 rounded-xl shadow-lg h-fit">
                <h2 class="text-xl font-semibold mb-6 border-b border-gray-700 pb-2">Settings</h2>
                
                <div class="space-y-6">
                    <!-- Gradient Color Pickers -->
                    <div>
                        <label class="block text-sm font-medium text-gray-300 mb-2">Gold Gradient Mapping</label>
                        <div id="gradientPreview" style="--color-dark: #673f11; --color-mid: #d8ac25; --color-light: #d9c024;"></div>
                        <p class="text-xs text-gray-500 mt-1 mb-3">Adjust these colors to define your gold range:</p>
                        
                        <div class="flex flex-col space-y-4">
                            <div class="flex items-center space-x-3">
                                <label for="colorDark" class="text-gray-400 text-sm w-16">Darkest:</label>
                                <input type="color" id="colorDark" value="#673f11" class="h-10 w-full cursor-pointer rounded border border-gray-600 bg-gray-700 p-1">
                            </div>
                            <div class="flex items-center space-x-3">
                                <label for="colorMid" class="text-gray-400 text-sm w-16">Mid-tone:</label>
                                <input type="color" id="colorMid" value="#d8ac25" class="h-10 w-full cursor-pointer rounded border border-gray-600 bg-gray-700 p-1">
                            </div>
                            <div class="flex items-center space-x-3">
                                <label for="colorLight" class="text-gray-400 text-sm w-16">Lightest:</label>
                                <input type="color" id="colorLight" value="#d9c024" class="h-10 w-full cursor-pointer rounded border border-gray-600 bg-gray-700 p-1">
                            </div>
                        </div>
                    </div>

                    <!-- Preservation Toggles -->
                    <div class="space-y-4 pt-4 border-t border-gray-700">
                        <div class="flex items-center justify-between">
                            <label for="preserveBlack" class="text-sm font-medium text-gray-300">Preserve Pure Black (0,0,0)</label>
                            <input type="checkbox" id="preserveBlack" checked class="h-5 w-5 rounded border-gray-600 text-amber-500 focus:ring-amber-500 bg-gray-700">
                        </div>
                        
                        <div class="space-y-2 border-t border-gray-700 pt-3">
                            <div class="flex items-center justify-between">
                                <label for="preserveWhite" class="text-sm font-medium text-gray-300">Snap Brights to Pure White</label>
                                <input type="checkbox" id="preserveWhite" checked class="h-5 w-5 rounded border-gray-600 text-amber-500 focus:ring-amber-500 bg-gray-700">
                            </div>
                            
                            <!-- Threshold Slider (Only active if Preserve White is checked) -->
                            <div id="whiteThresholdContainer" class="pl-2 transition-opacity duration-200">
                                <label class="flex justify-between text-xs text-gray-400 mb-1">
                                    <span>Threshold (Range: <span id="whiteThresholdVal">190</span>-255)</span>
                                </label>
                                <input type="range" id="whiteThreshold" min="150" max="255" value="190" class="w-full h-2 bg-gray-700 rounded-lg appearance-none cursor-pointer">
                                <p class="text-[10px] text-gray-500 mt-1">Pixels brighter than this will be forced to 255,255,255.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Actions -->
                    <div class="pt-4 border-t border-gray-700">
                        <button id="downloadBtn" class="w-full py-3 bg-amber-500 hover:bg-amber-600 text-black font-bold rounded-lg transition shadow-lg disabled:opacity-50 disabled:cursor-not-allowed" disabled>
                            Download Result
                        </button>
                    </div>
                </div>
            </div>

            <!-- Right Column: Canvas / Preview -->
            <div class="lg:col-span-2 space-y-6">
                
                <!-- Drop Zone -->
                <div id="dropZone" class="border-2 border-dashed border-gray-600 rounded-xl bg-gray-900/50 h-64 flex flex-col items-center justify-center transition-colors hover:border-amber-500 hover:bg-gray-800 group cursor-pointer relative overflow-hidden">
                    <input type="file" id="fileInput" class="absolute inset-0 w-full h-full opacity-0 cursor-pointer" accept="image/*">
                    
                    <div class="text-center pointer-events-none z-10">
                        <svg class="w-12 h-12 text-gray-500 mx-auto mb-3 group-hover:text-amber-400 transition" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"></path></svg>
                        <p class="text-gray-300 font-medium">Click or Drop Image Here</p>
                        <p class="text-gray-500 text-sm mt-1">Supports PNG, JPG, WEBP</p>
                    </div>
                </div>

                <!-- Comparison View -->
                <div id="previewContainer" class="hidden bg-gray-800 p-4 rounded-xl shadow-lg">
                    <h3 class="text-sm font-medium text-gray-400 mb-3 uppercase tracking-wider">Result</h3>
                    <div class="checkerboard rounded-lg overflow-hidden flex justify-center p-4 border border-gray-700">
                        <canvas id="canvas" class="max-w-full h-auto shadow-2xl"></canvas>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <script>
        // Elements
        const dropZone = document.getElementById('dropZone');
        const fileInput = document.getElementById('fileInput');
        const canvas = document.getElementById('canvas');
        const ctx = canvas.getContext('2d');
        const colorDarkInput = document.getElementById('colorDark');
        const colorMidInput = document.getElementById('colorMid');
        const colorLightInput = document.getElementById('colorLight');
        const preserveBlackCheckbox = document.getElementById('preserveBlack');
        const preserveWhiteCheckbox = document.getElementById('preserveWhite');
        const whiteThresholdInput = document.getElementById('whiteThreshold');
        const downloadBtn = document.getElementById('downloadBtn');
        const previewContainer = document.getElementById('previewContainer');
        const gradientPreview = document.getElementById('gradientPreview');
        
        // State
        let originalImage = null;

        // Initialization
        function init() {
            setupEventListeners();
            updateGradientPreview(); // Set initial gradient preview
            toggleWhiteThreshold(); // Initial state of slider visibility
        }

        function setupEventListeners() {
            // Drag and Drop visuals
            dropZone.addEventListener('dragover', (e) => {
                e.preventDefault();
                dropZone.classList.add('border-amber-500', 'bg-gray-800');
            });

            dropZone.addEventListener('dragleave', () => {
                dropZone.classList.remove('border-amber-500', 'bg-gray-800');
            });

            dropZone.addEventListener('drop', (e) => {
                e.preventDefault();
                dropZone.classList.remove('border-amber-500', 'bg-gray-800');
                if (e.dataTransfer.files.length) {
                    handleFile(e.dataTransfer.files[0]);
                }
            });

            fileInput.addEventListener('change', (e) => {
                if (e.target.files.length) {
                    handleFile(e.target.files[0]);
                }
            });

            // Live Updates
            colorDarkInput.addEventListener('input', () => { updateGradientPreview(); processImage(); });
            colorMidInput.addEventListener('input', () => { updateGradientPreview(); processImage(); });
            colorLightInput.addEventListener('input', () => { updateGradientPreview(); processImage(); });
            preserveBlackCheckbox.addEventListener('change', processImage);
            
            // Updated White Preservation Listeners
            preserveWhiteCheckbox.addEventListener('change', () => {
                toggleWhiteThreshold();
                processImage();
            });
            whiteThresholdInput.addEventListener('input', (e) => {
                document.getElementById('whiteThresholdVal').textContent = e.target.value;
                processImage();
            });

            // Download
            downloadBtn.addEventListener('click', () => {
                const link = document.createElement('a');
                link.download = 'gold-texture.png';
                link.href = canvas.toDataURL();
                link.click();
            });
        }

        function handleFile(file) {
            const reader = new FileReader();
            reader.onload = (event) => {
                originalImage = new Image();
                originalImage.onload = () => {
                    previewContainer.classList.remove('hidden');
                    downloadBtn.disabled = false;
                    
                    // Set canvas size to match image
                    canvas.width = originalImage.width;
                    canvas.height = originalImage.height;
                    
                    processImage();
                };
                originalImage.src = event.target.result;
            };
            reader.readAsDataURL(file);
        }

        function hexToRgb(hex) {
            const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
            return result ? {
                r: parseInt(result[1], 16),
                g: parseInt(result[2], 16),
                b: parseInt(result[3], 16)
            } : null;
        }

        function lerp(start, end, amount) {
            return start + (end - start) * amount;
        }

        function updateGradientPreview() {
            gradientPreview.style.setProperty('--color-dark', colorDarkInput.value);
            gradientPreview.style.setProperty('--color-mid', colorMidInput.value);
            gradientPreview.style.setProperty('--color-light', colorLightInput.value);
        }

        function toggleWhiteThreshold() {
            const container = document.getElementById('whiteThresholdContainer');
            if (preserveWhiteCheckbox.checked) {
                container.classList.remove('opacity-50', 'pointer-events-none');
            } else {
                container.classList.add('opacity-50', 'pointer-events-none');
            }
        }

        function processImage() {
            if (!originalImage) return;

            // 1. Draw original
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.drawImage(originalImage, 0, 0);

            // 2. Get pixel data
            const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
            const data = imageData.data;

            // 3. Get settings
            const colorDark = hexToRgb(colorDarkInput.value);
            const colorMid = hexToRgb(colorMidInput.value);
            const colorLight = hexToRgb(colorLightInput.value);
            const preserveBlack = preserveBlackCheckbox.checked;
            const preserveWhite = preserveWhiteCheckbox.checked;
            const whiteThreshold = parseInt(whiteThresholdInput.value);

            // 4. Loop through pixels
            for (let i = 0; i < data.length; i += 4) {
                const r_orig = data[i];
                const g_orig = data[i + 1];
                const b_orig = data[i + 2];
                const a = data[i + 3];

                // Skip fully transparent pixels
                if (a === 0) continue;

                // Check for pure black if preserveBlack is enabled
                if (preserveBlack && r_orig === 0 && g_orig === 0 && b_orig === 0) {
                    continue; // Keep black as is
                }

                // Check for white range if preserveWhite is enabled
                // Uses the slider value to force pixels to white
                if (preserveWhite && r_orig >= whiteThreshold && g_orig >= whiteThreshold && b_orig >= whiteThreshold) {
                    // Force to Pure White
                    data[i] = 255;
                    data[i+1] = 255;
                    data[i+2] = 255;
                    continue; 
                }

                // Calculate Grayscale (Luminance) for mapping
                // Using standard luma coefficients, normalized to 0-1
                const gray = (0.299 * r_orig + 0.587 * g_orig + 0.114 * b_orig) / 255;

                let newR, newG, newB;

                if (gray <= 0.5) { // Map to dark-mid gradient
                    const amount = gray * 2; // Normalize to 0-1 for this segment
                    newR = lerp(colorDark.r, colorMid.r, amount);
                    newG = lerp(colorDark.g, colorMid.g, amount);
                    newB = lerp(colorDark.b, colorMid.b, amount);
                } else { // Map to mid-light gradient
                    const amount = (gray - 0.5) * 2; // Normalize to 0-1 for this segment
                    newR = lerp(colorMid.r, colorLight.r, amount);
                    newG = lerp(colorMid.g, colorLight.g, amount);
                    newB = lerp(colorMid.b, colorLight.b, amount);
                }

                // Clamping
                data[i]     = Math.min(255, Math.max(0, newR));
                data[i + 1] = Math.min(255, Math.max(0, newG));
                data[i + 2] = Math.min(255, Math.max(0, newB));
                // Alpha remains same
            }

            // 5. Put data back
            ctx.putImageData(imageData, 0, 0);
        }

        init();
    </script>
</body>
</html>
