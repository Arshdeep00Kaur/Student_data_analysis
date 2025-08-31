# Student Data Analysis Project

## Overview
This project analyzes student registration data from a Computer Science Engineering (CSE) workshop. It focuses on data cleaning, preprocessing, and visualization to gain insights into student demographics, course distributions, technology familiarity, and areas of interest.

## Project Structure
```
analysis/
├── main.ipynb           # Main analysis notebook
├── CSE_Data.ipynb      # Detailed CSE data analysis
├── students_data.csv   # Raw student registration data
├── WORKSHOP.pbit       # Power BI template file
└── README.md           # This file
```

## Dataset Description
The `students_data.csv` file contains student registration information with the following columns:
- **Timestamp**: Registration date and time
- **Name**: Student name
- **Email**: Student email address
- **Mobile Number**: Primary contact number
- **Extra Mobile Number**: Optional secondary contact
- **Course**: Academic course (various B.Tech programs)
- **Section**: Class section (typically 'A')
- **Semester**: Current semester
- **Area of Interest**: Student's preferred field (Web Development, Data Science, etc.)
- **Technology Familiarity**: Known programming languages and technologies
- **Social Accounts**: Professional networking profiles (LinkedIn, GitHub)

## Analysis Features

### Data Cleaning
- **Course Name Standardization**: Normalizes various course name formats
  - Converts inconsistent entries like "Btech Cse", "B Tech CSE", "B.Tech CSE" to "B.Tech(CSE)"
  - Standardizes AI/ML course variants to "B.Tech (AI/ML)"
- **Data Quality Checks**: Identifies and handles duplicates
- **Text Processing**: Removes leading/trailing whitespaces

### Visualizations
- **Course Distribution**: Count plot showing student enrollment across different courses
- **Technology Skills Analysis**: Overview of students' technical knowledge
- **Area of Interest Trends**: Popular fields among students

## Technologies Used
- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **seaborn**: Statistical data visualization
- **Jupyter Notebook**: Interactive development environment

## Getting Started

### Prerequisites
Ensure you have the following installed:
- Python 3.7 or higher
- Jupyter Notebook or VS Code with Jupyter extension
- Required Python packages (see Installation section)

### Installation
1. Clone or download this repository
2. Install required packages:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```

### Running the Analysis
1. Open either `main.ipynb` or `CSE_Data.ipynb` in your Jupyter environment
2. Run cells sequentially to perform the analysis
3. View generated visualizations and insights

## Key Insights
Based on the analysis, this project reveals:
- Distribution of students across different B.Tech programs
- Most popular areas of interest among CSE students
- Technology skill levels and familiarity patterns
- Student engagement with professional platforms

## Files Description

### `main.ipynb`
- Primary analysis notebook
- Data loading and basic exploration
- Course name standardization
- Basic visualization of course distribution

### `CSE_Data.ipynb`
- Detailed analysis focused on CSE students
- Advanced data cleaning techniques
- Comprehensive course name normalization using regex
- Enhanced visualizations

### `students_data.csv`
- Raw dataset with 54 student records
- Contains registration information from September 2024
- Mix of first-year and advanced students

### `WORKSHOP.pbit`
- Power BI template for additional analysis and reporting
- Can be used for interactive dashboards
  <img width="1291" height="721" alt="image" src="https://github.com/user-attachments/assets/3a3f88fa-738a-4d07-82fd-ff9a69bfa99a" />


## Data Quality Notes
- Some students have inconsistent course name entries
- Technology familiarity ranges from "No Knowledge" to advanced skills
- Most students are in first semester, with some in 3rd and 5th semesters
- Primary social platform preference is LinkedIn

## Future Enhancements
- Add more sophisticated visualizations
- Implement skill-level categorization
- Create predictive models for student success
- Expand analysis to include correlation studies
- Add export functionality for cleaned data

## Usage
This analysis can be used for:
- Workshop planning and curriculum design
- Understanding student backgrounds and skill levels
- Identifying popular technology trends
- Academic program evaluation

## Contributing
To contribute to this project:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License
This project is for educational purposes as part of the student Workshop analysis.

---
*Last updated: August 31, 2025*
