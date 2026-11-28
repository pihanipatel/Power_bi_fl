# Student Performance Analysis Dashboard

## 1. Project Overview

This project is an interactive **Student Performance Analysis Dashboard** developed in **Microsoft Power BI**. It brings together student scores, attendance, behaviour, subject, class, exam-type and term information to help users explore academic performance and related student indicators.

The supplied Power BI report (`project.pbix`) contains two report pages:

1. **Student overview** – a high-level summary of student performance.
2. **Performance** – a more detailed view of performance by subject, exam type, term and attendance.

The report is designed for interactive exploration. Users can select slicer values and examine how the charts and tables respond.

## 2. Project Objectives

- Present student performance information in a clear visual dashboard.
- Compare average scores across subjects and classes.
- Analyse performance across terms.
- Explore score patterns by exam type.
- Show the distribution of behaviour types.
- Provide attendance-related indicators.
- Allow users to filter the report by status, subject, exam type and term.
- Make student-level score information easier to inspect.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard creation and report development |
| Power Query | Data preparation and transformation (where applied in the source project) |
| Data modelling | Organising the report tables and their relationships |
| DAX | Measures and calculated results used by report visuals, where defined in the model |
| Power BI visuals | Cards, slicers, bar charts, line charts, donut charts and tables |

**Main project file:** `project.pbix`

## 4. Data Model

The Power BI model metadata identifies the following tables:

| Table | Role indicated by the report |
|---|---|
| `Students` | Student-related information |
| `Scores` | Student score and academic performance information |
| `Attendance` | Attendance status and date information |
| `Behavior` | Student behaviour information |
| `Measure` | A dedicated table for measures |

Fields directly referenced by the report visuals and filters include:

- `StudentID`
- `Subject`
- `Class`
- `Score`
- `Term`
- `ExamType`
- `Status`
- `Date`
- `BehaviorType`

The report also uses the following displayed measure/metric names:

- `% Score`
- `Attendance %`
- `Avg. Score Per Sub.`
- `Behaviour Count per Type`

> **Data-model note:** The PBIX report definition exposes the table names and fields used by its visuals. It does not provide a reliable, human-readable listing of every source column, relationship, Power Query step or DAX formula in this README. Check the Model, Data and Measure views in Power BI Desktop for the complete definitions.

## 5. Dashboard Pages and Visualisations

### Page 1 – Student overview

This page provides a broad view of student performance.

| Visual | Information shown |
|---|---|
| `% Score` card | Overall score percentage metric |
| `Attendance %` card | Attendance percentage metric |
| `Avg. Score Per Sub.` card | Average score per subject |
| Average Scores By Subject And Class – clustered bar chart | Compares scores by subject and class |
| Performance Trend By Category – line chart | Shows score trends across terms |
| Behavior Type Distribution – donut chart | Shows the distribution of behaviour types |
| Score Of Student – table | Displays student score details, including student ID, subject and score |
| Subject / Exam Type score chart | Compares scores by subject and exam type |
| Slicers | Status, Subject, ExamType and Term |

### Page 2 – Performance

This page focuses on detailed performance comparisons and related indicators.

| Visual | Information shown |
|---|---|
| Average Scores By Subject And Exam Type – clustered bar chart | Compares subject scores across exam types |
| Performance Trend By Category – line chart | Shows score trends across terms |
| TermType Distribution – donut chart | Shows the distribution by term |
| Score of Student – table | Displays student ID, subject and score |
| Student Attendence – line chart | Displays attendance information using student ID, status and date |
| Term Distribution – donut chart | Shows score distribution by term |
| Metric cards | Includes behaviour count per type, attendance percentage, average score per subject and score percentage |
| Slicers | Status, Subject, ExamType and Term |

**Page-level filter:** The supplied report definition shows a `Status` filter set to `Present` on the Performance page. This means that page is configured to show records matching the Present status unless the filter is changed.

## 6. Interactive Features

The report includes slicers for:

- **Status** – filter records by attendance/status category.
- **Subject** – focus on a selected subject.
- **ExamType** – compare or inspect a selected exam type.
- **Term** – focus on a particular academic term.

Selecting a slicer value filters the visuals that are connected to that slicer. The report also includes page-navigation/action buttons.

## 7. How to Use the Dashboard

1. Open `project.pbix` in Power BI Desktop.
2. Wait for the report and data model to load.
3. Select **Student overview** or **Performance** from the page tabs/navigation.
4. Use the Status, Subject, ExamType and Term slicers to filter the report.
5. Hover over chart elements to view available tooltips.
6. Select chart elements to cross-filter or highlight other visuals where visual interactions are enabled.
7. Use the student score table to inspect student-level score records.
8. Clear slicer selections to return to a broader view.

## 8. Key Questions the Dashboard Can Help Explore

- How do average scores differ across subjects?
- How do scores compare between classes?
- How does performance change from term to term?
- How do scores vary by exam type?
- What behaviour types appear in the data, and how are they distributed?
- What attendance patterns are visible over time?
- What score information is available for an individual student?

## 9. Expected Outcomes

The dashboard makes it easier to:

- Review academic performance from an overall and detailed perspective.
- Identify subjects or exam types with different score patterns.
- Observe term-wise performance trends.
- Review attendance and behaviour indicators alongside score information.
- Narrow the analysis using interactive filters.

The dashboard is intended as an analytical aid. Conclusions should be made with reference to the underlying dataset, metric definitions and filter selections.

## 10. Project Structure

```text
Student-Performance-Analysis/
│
├── project.pbix       # Power BI report and data model
└── README.md          # Project documentation
```

If the project repository contains separate source-data files, screenshots or a demonstration video, add them to this structure and update this section with their actual filenames.

## 11. How to Open the Project

1. Install or open **Microsoft Power BI Desktop** on a supported Windows environment.
2. Download or clone the project repository.
3. Open `project.pbix`.
4. If Power BI asks for data-source credentials or cannot refresh the data, configure the original data-source location and credentials.
5. Review the report pages and interact with the slicers.

## 12. Limitations and Verification Notes

- The documentation is based on the supplied `project.pbix` report definition.
- The PBIX contains two report pages: `Student overview` and `Performance`.
- The source report metadata identifies the tables and visual fields listed above.
- The exact source dataset filename, row count, refresh credentials, full Power Query transformation sequence, relationship cardinalities and complete DAX expressions are not stated here because they cannot be confirmed from the readable report-definition metadata alone.
- Metric names are documented as they appear in the report. Their exact calculation logic should be checked in the Power BI model before using the values for formal reporting.
- The Performance page has a page-level Status filter set to `Present` in the supplied report definition.

## 13. Future Improvements

Possible future enhancements include:

- Add a date/term comparison view with clearly defined time periods.
- Add drill-through from summary visuals to individual student details.
- Add tooltip pages for more detailed chart explanations.
- Add clearly documented DAX definitions for every KPI.
- Add data-quality checks for missing or invalid student records.
- Add a concise insights section highlighting important findings from the actual dataset.
- Add a data dictionary describing each field and its meaning.

---

**Project:** Student Performance Analysis Dashboard  
**Platform:** Microsoft Power BI  
**Report file:** `project.pbix`
