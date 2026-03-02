# Redacting-Sensitive-Data-with-the-DLP-API
Protecting Sensitive Resources  
#!/bin/bash
# =============================================================
# Google Cloud DLP API Demo: Inspect & Redact Sensitive Data
# =============================================================
# Author: Abu Godo
# Lab: DLP API Redaction
# =============================================================

# ------------------------------
# 1️⃣ Set your project
# ------------------------------
export GCLOUD_PROJECT=$DEVSHELL_PROJECT_ID
echo "ℹ️ Using project: $GCLOUD_PROJECT"

# ------------------------------
# 2️⃣ Clone Node.js DLP samples
# ------------------------------
git clone https://github.com/GoogleCloudPlatform/nodejs-docs-samples
cd nodejs-docs-samples/dlp

# ------------------------------
# 3️⃣ Install dependencies
# ------------------------------
npm install @google-cloud/dlp yargs mime@2.5.2

# ------------------------------
# 4️⃣ Inspect sensitive strings
# ------------------------------
echo "🔹 Inspecting email in text..."
node inspectString.js $GCLOUD_PROJECT "My email address is joe@example.com."

echo "🔹 Inspecting phone number in text..."
node inspectString.js $GCLOUD_PROJECT "My phone number is 555-555-5555."

# ------------------------------
# 5️⃣ Mask sensitive data
# ------------------------------
echo "🔹 Masking phone number..."
node deidentifyWithMask.js $GCLOUD_PROJECT "My phone number is 555-555-5555."

# ------------------------------
# 6️⃣ Redact sensitive data from an image
# ------------------------------
# Pre-requisite: Ensure you have an image 'dlp-input.png' in your home directory
echo "🔹 Redacting EMAIL_ADDRESS from image..."
node redactImage.js $GCLOUD_PROJECT ~/dlp-input.png "" EMAIL_ADDRESS ~/dlp-redacted.png

echo "✅ Redacted image saved to ~/dlp-redacted.png"

# ------------------------------
# 7️⃣ Summary
# ------------------------------
echo "🎉 DLP redaction workflow complete!"
echo "Check the results:"
echo "- Original image: ~/dlp-input.png"
echo "- Redacted image: ~/dlp-redacted.png"
