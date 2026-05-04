# 📚 Smart Study Planner System

A C++ console application that generates an optimized day-wise study schedule using the **Greedy Algorithm**. It intelligently prioritizes subjects based on exam urgency, difficulty level, and remaining chapters.

---

## 🚀 Features

- 📅 **Day-wise schedule generation** across all exam dates
- 🧠 **Greedy Algorithm** for real-time best-choice selection each hour
- 📊 **Dual priority system** — separate formulas for studying and revision
- 🔁 **Automatic revision mode** once all chapters of a subject are completed
- 🗂️ **Multi-subject support** with customizable difficulty and chapters
- ✅ **Final status report** showing completed vs remaining chapters

---

## 🧮 Algorithm Details

### Study Priority Formula
```
Priority = (Difficulty × 2) + (Chapters Remaining × 3) + Urgency Score
Urgency Score = 20 / Days Remaining
```

### Revision Priority Formula
```
Revision Priority = (Difficulty × 2) + Urgency Score
Urgency Score = 30 / Days Remaining
```

> The greedy approach picks the subject with the **highest priority score** at every study hour, ensuring the most critical subjects are always tackled first.

---

## 🛠️ How to Compile & Run

### Prerequisites
- A C++ compiler (g++ recommended)
- C++11 or later

### Compile
```bash
g++ -o smart_study_planner smart_study_planner.cpp
```

### Run
```bash
./smart_study_planner
```

---

## 💡 Sample Input / Output

### Input
```
Enter number of subjects: 2
Enter study hours available per day: 3

Subject 1:
  Name: Maths
  Days left for exam: 5
  Difficulty (1-10): 8
  Number of chapters: 6

Subject 2:
  Name: History
  Days left for exam: 3
  Difficulty (1-10): 5
  Number of chapters: 4
```

### Output (excerpt)
```
=========================================
          DAY-WISE STUDY SCHEDULE
=========================================

Day 1 Study Plan:
Hour 1: Study Maths - Complete 1 chapter/session
Hour 2: Study History - Complete 1 chapter/session
Hour 3: Study Maths - Complete 1 chapter/session

Day 2 Study Plan:
Hour 1: Study History - Complete 1 chapter/session
...

=========================================
             FINAL STATUS
=========================================
Maths: All chapters completed.
History: All chapters completed.
```

---

## 📁 Project Structure

```
smart_study_planner/
│
├── smart_study_planner.cpp   # Main source file
└── README.md                 # Project documentation
```

---

## 🔍 Code Structure

| Function | Description |
|---|---|
| `calculateStudyPriority()` | Computes priority score for unfinished subjects |
| `calculateRevisionPriority()` | Computes priority score for completed subjects needing revision |
| `findBestSubjectToStudy()` | Greedy selection of the best subject to study each hour |
| `findBestSubjectToRevise()` | Greedy selection of the best subject to revise each hour |
| `main()` | Handles input, schedule loop, and output display |

---

## 📌 Concepts Used

- **Greedy Algorithm** — locally optimal choice at each step
- **Structs** — to model subject data
- **Vectors** — dynamic subject storage
- **Priority scoring** — combining difficulty, chapters, and urgency

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
