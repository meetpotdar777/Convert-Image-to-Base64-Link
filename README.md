# Image to Link (Base64) Converter

A lightweight, client-side HTML tool that converts any image file into a **Base64 Data URL**. This allows you to embed images directly into HTML, CSS, or JSON without needing to host the image file on a separate server.

## 🚀 Features
- **Pure Client-Side:** No images are uploaded to a server. All processing happens in your browser for maximum privacy.
- **Instant Conversion:** Uses the JavaScript `FileReader` API for real-time string generation.
- **One-Click Copy:** Includes a built-in "Copy Link" button for ease of use.
- **Zero Dependencies:** Built with plain HTML, CSS, and Vanilla JavaScript.

## 📂 How to Use
1.  **Open the Tool:** Save the code as an `.html` file (e.g., `index.html`) and open it in any modern web browser.
2.  **Upload Image:** Click the "Choose File" button and select an image from your device.
3.  **Generate Link:** The tool will instantly populate the text area with a string starting with `data:image/...`.
4.  **Copy:** Click the **Copy Link** button to save the string to your clipboard.

## 🛠️ Technical Details
The tool utilizes the **Base64** encoding scheme. Base64 is used to represent binary data (like images) in an ASCII string format. 

### Usage Examples of the Generated Link:
- **In HTML:**
  ```html
  <img src="PASTE_GENERATED_LINK_HERE">
  ```
- **In CSS:**
  