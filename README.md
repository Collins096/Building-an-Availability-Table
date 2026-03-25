# 📊 Availability Table (CSS Lab)

## 📌 Overview

This project is a **responsive availability table** built using **HTML and CSS**.
It displays time slots and availability levels across different days, with visual indicators using borders and gradients.

---

## 🚀 Features

* 🗓️ Table with days of the week as column headers
* ⏰ Time slots displayed in the first column
* 👥 Availability levels using classes (`available-0` to `available-5`)
* 🎨 Alternating row borders (solid & dashed) using CSS variables
* 🌈 Legend with gradient showing availability scale

---

## 🛠️ Technologies Used

* HTML5
* CSS3

  * CSS Variables (`:root`)
  * Linear Gradients
  * Class-based styling

---

## 📂 Project Structure

```
/project-folder
│── index.html
│── styles.css
│── README.md
```

---

## 🎯 How It Works

### 1. Table Structure

* First row → Days (Monday, Tuesday, Wednesday)
* First column → Time slots
* Remaining cells → Availability values

### 2. Availability Classes

Each data cell uses a class:

```
available-0 → lowest availability
available-5 → highest availability
```

### 3. Row Styling

* `sharp` → solid border
* `half` → dashed border

### 4. Legend

A gradient visually represents availability levels from 0 to 5.

---

## ▶️ How to Run

1. Download or clone the repository
2. Open `index.html` in your browser

---

## 📌 Future Improvements

* Add color styling to `available-#` cells
* Add hover effects
* Make the table fully responsive
* Add JavaScript for dynamic updates

---

## 👨‍💻 Author

**Collins Mwangi**

---

## ⭐ Acknowledgment

Built as part of a CSS learning lab to practice table layout and styling techniques.
