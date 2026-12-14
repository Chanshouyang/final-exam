# Does More Sleep Lead to Better Exam Scores?

## About Me
Hello! My student ID is 0153B010. I am interested in data analysis and daily health habits, and I hope to explore the relationship between sleep duration and academic performance using Python.

## My Question
Is a student's average daily sleep duration positively correlated with their midterm exam score?

## My Dataset
This is a self-created small practice dataset (`sleep_scores.csv`) containing 20 records with three columns: Student ID (`Student_ID`), average daily sleep duration (`Sleep_Hours`), and midterm exam score (`Exam_Score`).

## Python Tools
- **pandas**: Used to read, organize, and export CSV data tables.
- **matplotlib**: Used to plot the scatter plot of sleep hours versus exam scores.
- **io**: Used to process string-formatted data streams and convert them into a DataFrame.

## Results
### Figure 1: Daily Sleep Hours vs. Midterm Exam Score
![Figure 1](figure1.png)


**Interpretation:** From the scatter plot, students who sleep between 7 and 8 hours per day generally achieve the highest midterm exam scores (ranging from 82 to 95). Scores tend to decrease for those who sleep too little (under 5 hours) or too much (over 9 hours), although there is an outlier who scored 88 with only 5 hours of sleep.
### Figure 2: Average Exam Score by Sleep Duration Group
![Figure 2](figure2.png)

**Interpretation:** Grouping the data into four sleep duration intervals clearly shows that the **7.5 - 8.5 hrs** group achieved the highest average score (**89.8**), while the **<= 5.5 hrs** group had the lowest average score (**68.6**). This confirms that sufficient sleep contributes to better exam performance, whereas excessive sleep (**>= 9.0 hrs**, average **76.0**) may lead to lower scores.


## Code I Can Explain
Here are three core code blocks used in my project along with simple explanations:

1. **Reading Data and Exporting to a CSV File:**
```python
df = pd.read_csv(io.StringIO(csv_data))
df.to_csv('sleep_scores.csv', index=False)
```
* **Explanation:** These two lines use `pandas` to read the formatted text data into a table (DataFrame) and automatically save it as a file named `sleep_scores.csv` (`index=False` prevents saving the default row index numbers).

2. **Creating the Scatter Plot and Setting Appearance:**
```python
plt.figure(figsize=(8, 5))
plt.scatter(df['Sleep_Hours'], df['Exam_Score'], color='royalblue', s=60)
```
* **Explanation:** The first line sets the figure dimensions to 8x5 inches. The second line creates a scatter plot with "Sleep Hours" on the X-axis and "Exam Score" on the Y-axis, setting the data points to royal blue with a size of 60.

3. **Adding Titles, Gridlines, and Saving the Image:**
```python
plt.title('Sleep Hours vs Exam Score')
plt.xlabel('Daily Sleep Hours')
plt.ylabel('Exam Score')
plt.grid(True, linestyle='--', alpha=0.6)
plt.savefig('figure1.png', bbox_inches='tight')
```
* **Explanation:** These lines add the main title and axis labels, enable dashed gridlines for easier reading, and automatically trim extra white space while saving the chart as `figure1.png`.

## How I Used GenAI
In this project, I used Generative AI to help brainstorm the research topic, create a synthetic practice dataset, and generate basic syntax for `matplotlib` plotting and Markdown formatting. By interacting with AI and running the code in Google Colab, I learned how to adjust chart parameters and publish local files onto a GitHub repository.

## What I Learned
Through this hands-on project, I learned how to use Python's `pandas` and `matplotlib` libraries to turn raw numbers into clear visual charts. I also became familiar with creating a GitHub repository, formatting content with Markdown, and publicly presenting my data analysis results.

## Notebook
- [View my Google Colab Notebook](https://colab.research.google.com/drive/1T-C6zHyafWuw7boAsf57e5CklxslB0iS?hl=zh-tw)
- [Download .ipynb File](0153B010.ipynb)

## Project Demo Video
- Project Demo Video (To be added: `video/project_demo.mp4`)



