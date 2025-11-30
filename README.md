# BMI Calculator

A user-friendly desktop application built with Python and Tkinter that calculates Body Mass Index (BMI) and provides health insights based on the result.

## 📋 Features

- **Interactive GUI**: Modern and intuitive graphical user interface
- **Dual Input Methods**: 
  - Manual entry via text fields
  - Interactive sliders for easy adjustment
- **Real-time Visual Feedback**: 
  - Dynamic man image that resizes based on height slider
  - Visual scale representation
- **BMI Calculation**: Accurate BMI calculation using the standard formula (weight in kg / height in m²)
- **Health Categories**: Automatic classification into:
  - Underweight (BMI ≤ 18.5)
  - Normal (18.5 < BMI ≤ 25)
  - Overweight (25 < BMI ≤ 30)
  - Obese (BMI > 30)
- **Health Recommendations**: Personalized messages based on BMI category
- **Error Handling**: Input validation with user-friendly error messages

## 🛠️ Technologies Used

- **Python 3.x**: Programming language
- **Tkinter**: GUI framework (built-in with Python)
- **PIL (Pillow)**: Image processing library for dynamic image resizing

## 📦 Requirements

- Python 3.6 or higher
- Pillow library (PIL)

## 🔧 Installation

1. **Clone or download this repository**

2. **Install required dependencies**:
   ```bash
   pip install Pillow
   ```

3. **Ensure all assets are in place**:
   - Make sure the `asetes` folder contains all required images:
     - `icon.png`
     - `top.png`
     - `box.png`
     - `scale.png`
     - `man.png`

## 🚀 How to Run

1. Navigate to the project directory:
   ```bash
   cd "BMI Calculator"
   ```

2. Run the application:
   ```bash
   python main.py
   ```

## 💻 Usage

1. **Enter Height**: 
   - Use the height slider (0-220 cm) or type directly in the height field
   - The man image will dynamically resize as you adjust the height

2. **Enter Weight**: 
   - Use the weight slider (0-200 kg) or type directly in the weight field

3. **Calculate BMI**: 
   - Click the "View Report" button to calculate your BMI

4. **View Results**: 
   - Your BMI value will be displayed
   - Your health category will be shown (Underweight, Normal, Overweight, or Obese)
   - Health recommendations will appear based on your BMI category

## 📁 Project Structure

```
BMI Calculator/
│
├── main.py              # Main application file
├── asetes/              # Assets folder
│   ├── icon.png         # Application icon
│   ├── top.png          # Top banner image
│   ├── box.png          # Input box image
│   ├── scale.png        # Scale visualization
│   └── man.png          # Man image (resizes dynamically)
└── README.md            # Project documentation
```

## 📊 BMI Categories

| BMI Range | Category | Description |
|-----------|----------|-------------|
| ≤ 18.5 | Underweight | Lower weight than normal body |
| 18.5 - 25 | Normal | Healthy weight range |
| 25 - 30 | Overweight | Slightly overweight, may need to lose weight |
| > 30 | Obese | Health may be at risk, weight loss recommended |

## 🎨 Features in Detail

- **Dynamic Image Resizing**: The man image automatically adjusts its height based on the height slider value, providing visual feedback
- **Synchronized Inputs**: Sliders and text fields are synchronized - changing one updates the other
- **Input Validation**: The application handles invalid inputs gracefully with error messages
- **Fixed Window Size**: Optimized window size (470x580) for a clean, focused user experience

## ⚠️ Note

This calculator is for informational purposes only. For medical advice, please consult with a healthcare professional.

## 📝 License

This project is part of an internship program with Oasis Infobyte.

## 👨‍💻 Author

Developed as part of the Oasis Infobyte internship program.

---

**Enjoy calculating your BMI! Stay healthy! 💪**

