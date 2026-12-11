# MantOS Sketch ColorPencil

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tkinter](https://img.shields.io/badge/Tkinter-GUI-2563EB?style=for-the-badge&logo=python&logoColor=white)](https://docs.python.org/3/library/tkinter.html)
[![OpenCV](https://img.shields.io/badge/OpenCV-CV2-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Pillow](https://img.shields.io/badge/Pillow-Imaging-059669?style=for-the-badge&logo=python&logoColor=white)](https://python-pillow.org/)

An OpenCV + Tkinter color pencil sketch generator that transforms photos into soft colored-pencil illustrations with live preview and export.

![MantOS Sketch ColorPencil Preview](screenshots/preview.png)

---

## Why This Project?

Standard grayscale pencil filters strip away natural color warmth from portraits and landscapes.

* Combines OpenCV dodge-blending luminance shading with original BGR color channels (`cv2.cvtColor`, Gaussian blur, and color division).
* Lets you preview and save high-resolution colored-pencil artwork in one click.

---

## Features

| Feature | Description | Status |
|---|---|---|
| Color Pencil Shading | Blends soft graphite edge shading with natural photo colors via OpenCV. | Complete |
| Responsive Live Preview | Displays fitted output previews cleanly inside the Tkinter window. | Complete |
| Full-Res Image Export | Saves finished colored-pencil artwork directly to disk. | Complete |

---

## Tech Stack & Dependencies

| Layer | Technology | Purpose |
|---|---|---|
| Core GUI | Python `tkinter` (`filedialog`, `messagebox`) | Image picker, canvas preview, save dialog, and Help modal |
| Computer Vision | `opencv-python` (`cv2`) | Color-channel blending, Gaussian blur, and sketch synthesis |
| Display Rendering | `Pillow` (`Image`, `ImageTk`) | Fitted UI preview rendering and app icon |

---

## Project Structure

```text
MantOS Sketch ColorPencil/
├── MantOS_Sketch_ColorPencil.py           # Application source & entry point
├── LICENSE                                # MIT License
├── README.md                             
├── .gitignore                            
├── assets/
│   └── icons/
│       └── my_icon.ico
├── docs/
│   ├── HOW_TO_USE.txt
│   └── LICENSE.txt
├── MantOS - Sketch ColorPencil Setup.exe # Signed Windows installer
└── screenshots/
    └── preview.png
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/mantrariziya/SketchColorPencil.git
   cd SketchColorPencil
   ```
2. Install required Python packages:
   ```bash
   pip install opencv-python pillow
   ```
3. Run the application:
   ```bash
   python MantOS_Sketch_ColorPencil.py
   ```
4. Optional (Windows): Install via `MantOS - Sketch ColorPencil Setup.exe` (also available in **Releases**).

---

## Author

Mantra Riziya

[![Portfolio](https://img.shields.io/badge/Portfolio-mantos.in-22D3EE?style=flat&logo=googlechrome&logoColor=white)](https://mantos.in)
[![GitHub](https://img.shields.io/badge/GitHub-mantrariziya-181717?style=flat&logo=github)](https://github.com/mantrariziya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mantra--riziya-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/mantra-riziya-7aa1752b6)
[![Email](https://img.shields.io/badge/Email-riziyamantra@gmail.com-D14836?style=flat&logo=gmail)](mailto:riziyamantra@gmail.com)

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
