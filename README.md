# 🎯 Career Intelligence Ecosystem

> An interactive career recommendation and skill-matching platform that analyzes technical skills, personality traits, industry interests, work preferences, and salary expectations to generate personalized career recommendations.

### 🚀 Live Demo

**[Open Career Intelligence Ecosystem](https://career-intelligence-ecosystem.streamlit.app/)**

### 💻 Source Code

**[GitHub Repository](https://github.com/BhuvanGogineni/career-intelligence-ecosystem)**

---

## 📌 Overview

Career Intelligence Ecosystem is an interactive web application built with **Python and Streamlit** that helps users explore career paths based on their skills, interests, personality traits, preferred work environment, and minimum salary expectations.

The application uses a multi-factor compatibility scoring engine to compare a user's profile against a predefined career database and rank the most suitable career options.

The system currently includes career profiles across domains such as **Technology, Healthcare, Education, Business, Design, and Engineering**. Each career profile contains required skills, personality traits, work environments, salary ranges, market demand, and future outlook. :contentReference[oaicite:1]{index=1}

---

## ✨ Features

### 🎯 Personalized Career Recommendations

Users provide their:

- Technical skills
- Industry interests
- Personality traits
- Preferred work environment
- Minimum compensation expectation
- Preferred industry/domain

The application then generates ranked career recommendations based on the submitted profile. :contentReference[oaicite:2]{index=2}

### 📊 Multi-Factor Compatibility Scoring

The recommendation engine evaluates career compatibility using four major dimensions:

| Dimension | Weight |
|---|---:|
| Technical Skills | 45% |
| Personality Traits | 25% |
| Work Environment | 15% |
| Salary Compatibility | 15% |

An additional **5-point industry-interest boost** is applied when a career's domain matches one of the user's selected interests. :contentReference[oaicite:3]{index=3}

### 🏆 Top Career Matches

The application displays the top career matches with:

- Compatibility score
- Career domain
- Career description
- Required personality traits
- Average salary
- Future outlook
- Missing technical skills

The top three matches are displayed to the user. :contentReference[oaicite:4]{index=4}

### 🕸️ Capability Radar

An interactive Plotly radar chart compares the top career matches across:

- Technical Skills
- Personality
- Environment
- Salary Match

This provides a visual representation of how well the user's profile aligns with recommended careers. :contentReference[oaicite:5]{index=5}

### 🗺️ Personalized Upskill Maps

The system identifies missing technical skills for the highest-ranked career and generates a learning journey containing:

1. Foundation
2. Application
3. Mastery

This helps users understand what skills they need to develop to become better aligned with their target career. :contentReference[oaicite:6]{index=6}

### 📈 Career Insights Dashboard

The Global Insights section provides:

- Top career demand comparison
- Average compatibility
- Average technical mastery
- Average demand index
- Top career data

Interactive charts are generated using Plotly. :contentReference[oaicite:7]{index=7}

### 📥 CSV Export

Users can export the top career analysis as a CSV file containing:

- Career title
- Domain
- Compatibility score
- Salary
- Future outlook

:contentReference[oaicite:8]{index=8}

---

## 🧠 How the Recommendation Engine Works

The system converts the user's profile into compatibility scores for each available career.

### 1. Technical Skill Match

The system compares the user's selected skills with the skills required by each career.

```text
Skill Match =
(Common User Skills / Required Career Skills) × 100
```

### 2. Personality Match

The user's selected personality traits are compared against the traits associated with each career.

### 3. Work Environment Match

The system checks whether the user's preferred environment matches the environments supported by the career.

Supported environments include:

- Remote
- Hybrid
- On-site
- Flexible

### 4. Salary Compatibility

The user's minimum compensation expectation is compared with the salary range associated with each career.

### 5. Final Compatibility Score

The weighted score is calculated as:

```text
Compatibility Score =
    Skill Match × 0.45
  + Personality Match × 0.25
  + Environment Match × 0.15
  + Salary Match × 0.15
```

An additional industry-interest boost can be applied, with the final score capped at 100. :contentReference[oaicite:9]{index=9}

---

## 🛠️ Technologies Used

### Programming Language

- **Python**

### Framework

- **Streamlit**

### Data Processing

- **Pandas**
- **NumPy**

### Data Visualization

- **Plotly Express**
- **Plotly Graph Objects**

The application imports Streamlit, Pandas, Plotly, and NumPy directly in the main application. :contentReference[oaicite:10]{index=10}

---

## 📂 Project Structure

```text
career-intelligence-ecosystem/
│
├── project.py          # Main Streamlit application
├── requirements.txt    # Python dependencies
├── .gitignore          # Ignored files and environments
└── README.md           # Project documentation
```

---

## ⚙️ Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/BhuvanGogineni/career-intelligence-ecosystem.git
```

### 2. Navigate into the project

```bash
cd career-intelligence-ecosystem
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
streamlit run project.py
```

The application will be available locally at:

```text
http://localhost:8501
```

---

## 🌐 Deployment

The application is deployed using **Streamlit Community Cloud** directly from this GitHub repository.

### Live Application

👉 **https://career-intelligence-ecosystem.streamlit.app/**

---

## 🔮 Future Improvements

Possible future enhancements include:

- Machine-learning-based career recommendations
- Larger real-world career datasets
- Job-market API integration
- Real-time salary and demand data
- Resume parsing and skill extraction
- Personalized course recommendations
- LinkedIn/job-board integration
- User accounts and saved career profiles
- More advanced career progression predictions

---

## 👨‍💻 Author

**Bhuvan Gogineni**

B.Tech Computer Science Engineering  
SRM University AP

- GitHub: [BhuvanGogineni](https://github.com/BhuvanGogineni)
- Project: [Career Intelligence Ecosystem](https://github.com/BhuvanGogineni/career-intelligence-ecosystem)
- Live Demo: [career-intelligence-ecosystem.streamlit.app](https://career-intelligence-ecosystem.streamlit.app/)

---

## ⭐ Project Links

| Resource | Link |
|---|---|
| 🚀 Live Demo | [Open Application](https://career-intelligence-ecosystem.streamlit.app/) |
| 💻 GitHub | [View Repository](https://github.com/BhuvanGogineni/career-intelligence-ecosystem) |
