# WeChat Document to Text Converter

A free, browser-based tool to extract chat records from Word documents containing WeChat screenshots.

## 🌟 Features

- **100% Free** - No API keys or subscriptions required
- **Offline Processing** - All OCR happens in your browser (after initial setup)
- **Chinese + English Support** - Recognizes both languages using Tesseract.js
- **Beautiful UI** - Modern, responsive design with real-time progress tracking
- **Privacy First** - No data sent to any server, everything stays local
- **Drag & Drop** - Easy file upload with visual feedback

## 🚀 How to Use

1. **Open** `chat_extractor.html` in any modern web browser
2. **Upload** your .docx files containing WeChat screenshots
3. **Wait** for OCR processing (first-time download ~50MB)
4. **Download** the extracted text as a formatted .txt file

## 📋 Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for first-time OCR library download
- .docx files with embedded images (WeChat screenshots)

## 🛠️ Technical Details

### Technologies Used
- **JSZip** - Extract images from .docx files
- **Tesseract.js** - Free OCR engine with Chinese support
- **Pure HTML/CSS/JavaScript** - No build tools or dependencies required

### How It Works
1. Extracts .docx file (which is a ZIP archive)
2. Finds all images in `word/media/` folder
3. Uses Tesseract OCR to read text from each image
4. Formats the output chronologically
5. Generates downloadable .txt file

## 📝 Example Files

This repository includes example Word documents with WeChat chat screenshots:
- `Thomas成交前与phoebe的沟通.docx` - Pre-sale conversation
- `Thamos成交后群聊记录.docx` - Post-sale group chat
- `Thomas_complete_chat_records.txt` - Example extracted output

## 🔒 Privacy & Security

- All processing happens client-side in your browser
- No data is uploaded to any server
- No tracking or analytics
- Your chat records stay private on your device

## 🐛 Troubleshooting

**OCR not accurate?**
- Tesseract works best with clear, high-contrast images
- For better accuracy with complex Chinese text, consider using Claude API (requires key)

**First load is slow?**
- This is normal - Tesseract downloads ~50MB of language data
- After the first time, it works offline and much faster

## 📄 License

This project is open source and available for free use.

## 🤝 Contributing

Feel free to open issues or submit pull requests!

## ⭐ Credits

Created with Claude Code
