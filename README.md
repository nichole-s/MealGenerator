# Meal Generator – Python GUI Application

A Python desktop application that helps users generate balanced meal ideas based on their preferred ingredients and flavor profiles. Built with Tkinter as a final project for a college course, this app demonstrates GUI programming, file parsing, user input handling, and dynamic content generation.

---

## Features

- Graphical user interface (GUI) built with Tkinter  
- Multi-select listboxes for:
  - Proteins  
  - Vegetables  
  - Smart Carbs  
  - Healthy Fats  
  - Flavor Profiles  
- “Save” button to store the current selections for each category  
- “Reset” button to clear all selections and internal state  
- “Generate Meal” button that:
  - Randomly chooses one item from each selected category  
  - Retrieves cooking instructions and spice recommendations from a text file  
  - Displays a formatted meal suggestion in a scrollable text box  

---

## Tech Stack

- Language: Python  
- GUI Framework: Tkinter  
- Standard Library: `random`, `tkinter`, and `tkinter.ttk`  
- Data Source: `cooking.txt` file containing instructions and spice profiles  

---

## How It Works

1. The app displays five listboxes (one for each category).  
2. The user can select as many options as they like in each category.  
3. When they click “Save”:
   - The app reads the highlighted selections from each listbox.  
   - It stores them in dedicated lists such as `selected_proteins`, `selected_veggies`, etc.  
4. When the user clicks “Generate Meal”:
   - The app checks that each category has at least one saved selection.  
   - If any category is empty, a helpful message is shown instead of generating a meal.  
   - If all categories have selections:
     - It randomly picks one protein, vegetable, smart carb, healthy fat, and flavor profile.  
     - It looks up matching cooking instructions and spice suggestions in a dictionary built from `cooking.txt`.  
     - It prints a nicely formatted “Meal Option” into a `Text` widget.  
5. “Reset” clears both the UI selections and the stored lists, allowing the user to start fresh.

---

## Technical Highlights

### File Parsing: `create_dictionary()`
- Reads a structured text file (`cooking.txt`) containing:
  - Ingredient or flavor name on one line (as the key)  
  - One or more lines of instructions/spice notes  
  - Blank lines separating entries  
- Builds a dictionary mapping each key (ingredient/flavor) to a combined instruction string.

### GUI Design & State Management
- Uses the grid layout to organize labels, listboxes, and buttons.  
- Stores references to all listboxes in a list (`self.listboxes`) so they can be iterated over.  
- Uses parallel lists (for example, `self.selected_proteins`, `self.selected_veggies`, etc.) to store the user’s choices and keep UI and internal state in sync.

### Input Validation & UX
- Ensures each category has at least one saved choice before generating a meal.  
- Provides clear instructions at the top of the window.  
- Uses a multi-line `Text` widget to present the meal in a readable format.

---

## Getting Started

1. Clone the repository:

    git clone https://github.com/nichole-s/MealGenerator  
    cd MealGenerator

2. Ensure `cooking.txt` is in the same directory as the Python script or in the expected relative path used in the code.

3. Run the application:

    python meal_generator.py

(or adjust the filename/path if your script is located inside a subfolder such as `FinalProject/`.)

---

## My Role

I designed and implemented the entire application, including:

- Overall concept and UX flow  
- Tkinter layout (labels, listboxes, buttons, and text area)  
- File parsing logic for cooking instructions and flavor profiles  
- Randomized meal generation logic  
- Input validation and error handling  
- Display formatting in the text output area  

---

## Future Enhancements

- Allow generating multiple meal options in one click  
- Add filters for dietary needs (vegetarian, gluten-free, etc.)  
- Let users save and export favorite meals  
- Package the app as an executable for non-technical users  

---

## License

This project is for educational and portfolio demonstration purposes.

