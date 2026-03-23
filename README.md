# 🎓 Liwa GPA & CGPA Calculator

A fully interactive web application to calculate **Semester GPA** and **Cumulative CGPA** based on Liwa University’s grading system.

This project provides a smooth multi-step user experience, subject-wise breakdown, and a downloadable unofficial transcript.

---

## 🚀 Features

### 📊 GPA & CGPA Calculation
- Calculates **Semester GPA** using credit-weighted grade points
- Computes **Cumulative CGPA** using:
CGPA = (Previous CGPA × Previous Credits + Current Semester Points) / Total Credits

### 🧾 Subject Breakdown
- Input:
- Course name
- Credit hours
- Marks (%)
- Output:
- GPA per subject
- Letter grade (A → F)
- Color-coded grading system

### 🎯 Accurate Grading System
- Exact GPA mapping:
- 90+ → 4.0 (A)
- 87–89 → 3.7 (A-)
- 84–86 → 3.3 (B+)
- 80–83 → 3.0 (B)
- 77–79 → 2.7 (B-)
- 74–76 → 2.3 (C+)
- 70–73 → 2.0 (C)
- 67–69 → 1.7 (C-)
- 64–66 → 1.3 (D+)
- 60–63 → 1.0 (D)
- <60 → 0.0 (F)

### 📄 PDF Transcript Generator
- Generates a professional **Unofficial Transcript**
- Includes:
- University header
- GPA & CGPA summary
- Subject table
- Watermark ("UNOFFICIAL")
- Built using:
- `jsPDF`
- `jspdf-autotable`

### 🧠 Smart UX
- Multi-step interface (4 screens)
- Input caching (data persists while navigating)
- Validation for missing/incorrect inputs
- Editable results

---

## 🖥️ Tech Stack

- HTML5  
- CSS3  
- JavaScript (Vanilla)  
- jsPDF  
- jspdf-autotable  

---

## 📂 Project Structure
Liwa-GPA-Calculator/ │ ├── index.html   # Main application └── README.md    # Documentation

> Entire project is built in a single HTML file for simplicity and portability.

---

## ⚙️ How It Works

### 1. Previous Record
User enters:
- Total Credit Hours (CH)
- Previous CGPA

### 2. Current Semester
- Select number of subjects
- Enter:
  - Course name
  - Credits
  - Marks

### 3. Calculation
- Converts marks → GPA
- Maps GPA → Letter grade
- Calculates:
  - Semester GPA
  - Updated CGPA

### 4. Results
Displays:
- GPA & CGPA
- Subject-wise breakdown

Options:
- Edit inputs
- Download transcript
- Reset calculator

---

## 🧮 Core Functions

- `gradePoint(mark)` → Converts marks to GPA  
- `letterGrade(gpa)` → Converts GPA to letter grade  
- `calculate()` → Handles full calculation logic  
- `downloadTranscript()` → Generates PDF  

---

## 🎨 UI Highlights

- Clean, modern design  
- Card-based layout  
- Responsive (mobile-friendly)  
- Color-coded grades:
  - Green → A range  
  - Yellow → B  
  - Orange → C  
  - Red → D/F  

---

## ⚠️ Limitations

- Not connected to official university system  
- Manual data entry required  
- Hardcoded grading system  
- No backend / data persistence after refresh  
- Single-file structure (not scalable for large apps)  

---

## 💡 Future Improvements

- Integrate with student portal (API)
- Add GPA trend graphs
- Save results (LocalStorage / Firebase)
- Predict future CGPA
- Convert to React / Next.js
- Build mobile app version

---

## 🎯 Use Case

- Students tracking academic performance  
- Quick GPA estimation  
- Portfolio project showcasing:
  - JavaScript logic
  - UI/UX design
  - PDF generation

---

## 📌 Disclaimer

This tool is **unofficial** and for **personal reference only**.  
Actual GPA/CGPA may vary based on university calculations.

---

## 🏁 Conclusion

This project demonstrates:
- Strong JavaScript fundamentals  
- Real-world problem solving  
- Clean UI design  
- Integration of external libraries  

Check this out:
https://liwagpa.com


---
