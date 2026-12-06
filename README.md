## 1. Project Overview
A software **design** (not an application) for recording, validating, counting and summarising student attendance, using programming logic, Flowgorithm flowcharts, Open Source principles, Digital Public Goods principles and the SDGs. Official title: *Designing Digital Solutions for Sierra Leone Using Programming Logic, Digital Public Goods and Open Source Principles*.

## 2. Problem Statement
Attendance is recorded for every student in every class, but manual or poorly organised methods can cause counting errors, inconsistent entries, missing records and slow summaries. This project proposes a structured logical solution to such attendance-recording challenges. It does not claim that every school, college or university has the same problem, and it contains no invented statistics.

## 3. Background
Attendance records support teaching, student support, administration and policy. The same logical task repeats: identify the class, identify each student, record PRESENT or ABSENT, count, and report.

## 4. Project Aim and Objectives
**Aim:** to design a clear, beginner-friendly logical solution that records, validates, counts and summarises student attendance.
1. Design a structured attendance-recording process.
2. Record student identification details.
3. Record PRESENT or ABSENT for each student.
4. Validate the student count and each status.
5. Count present and absent students.
6. Calculate attendance percentage = (presentCount / totalStudents) x 100.
7. Generate an attendance summary.
8. Improve the organisation of attendance information.
9. Demonstrate programming logic with algorithms, pseudocode and Flowgorithm.

## 5. Requirements Analysis
**Functional:** class entry, student count entry and validation (> 0), student information entry, attendance recording, status validation (PRESENT/ABSENT), present and absent counting, percentage calculation, report generation.
**Non-functional:** usability, accuracy, reliability, simplicity, accessibility, data privacy, security, maintainability.
**Users:** teacher, authorised class representative, school administrator (read-only reports).
**Scope:** one class session; no saved records, no databases, no biometrics. Not an implemented or tested application.

## 6. Proposed Solution
The user starts the process, enters the class name and total students (validated), then for each student enters ID, name and status (validated). Counters are updated, the percentage is calculated and a report is displayed.

## 7. Computational Thinking
- **Decomposition:** setup, student identification, status recording, counting, percentage, report.
- **Pattern recognition:** the same steps repeat for every student, so one loop is used.
- **Abstraction:** only ID, name and status are kept.
- **Algorithm design:** a numbered sequence with decisions and a loop.

## 8. Algorithm
1. START the system.
2. Display the welcome message: STUDENT ATTENDANCE MONITORING SYSTEM.
3. Declare variables: className, studentName, studentID, attendanceStatus, remark (String); totalStudents, studentCount, presentCount, absentCount (Integer); attendancePercentage (Real).
4. INPUT className.
5. INPUT totalStudents.
6. IS totalStudents > 0? NO: display "Invalid number of students. Enter a number greater than zero." and GO TO step 5. YES: continue to step 7.
7. SET presentCount = 0.
8. SET absentCount = 0.
9. SET studentCount = 1.
10. IS studentCount <= totalStudents? YES: continue to step 11. NO: GO TO step 18.
11. INPUT studentID and studentName.
12. INPUT attendanceStatus (must be PRESENT or ABSENT).
13. IS attendanceStatus = "PRESENT" OR attendanceStatus = "ABSENT"? NO: display "Invalid attendance status. Enter PRESENT or ABSENT." and GO TO step 12. YES: continue to step 14.
14. IS attendanceStatus = "PRESENT"? YES: SET presentCount = presentCount + 1 and GO TO step 16. NO: continue to step 15.
15. SET absentCount = absentCount + 1.
16. SET studentCount = studentCount + 1.
17. GO TO step 10 (repeat for the next student).
18. IS totalStudents > 0? YES: SET attendancePercentage = presentCount * 100 / totalStudents. NO: SET attendancePercentage = 0 (protection against division by zero).
19. Determine the remark: IF attendancePercentage >= 75 SET remark = "Good attendance"; ELSE IF attendancePercentage >= 50 SET remark = "Moderate attendance"; ELSE SET remark = "Low attendance - follow-up recommended".
20. DISPLAY the attendance report: className, totalStudents, presentCount, absentCount, attendancePercentage and remark.
21. DISPLAY "Thank you. Attendance has been recorded successfully."
22. END.

## 9. Pseudocode
Full pseudocode is in [Pseudocode.md](Pseudocode.md) and in the project report. Main loop extract:
```
SET presentCount = 0
SET absentCount = 0
SET studentCount = 1
WHILE studentCount <= totalStudents DO
    INPUT studentID
    INPUT studentName
    SET attendanceStatus = RecordAttendance()
    IF attendanceStatus = PRESENT_LABEL THEN
        SET presentCount = presentCount + 1
    ELSE
        SET absentCount = absentCount + 1
    END IF
    SET studentCount = studentCount + 1
END WHILE
SET attendancePercentage = CalculateAttendancePercentage(presentCount, totalStudents)
```

## 10. Flowchart Descriptions
Flowgorithm flowcharts (to be built and added by the group in `02_Flowcharts/`):
- **FC1** Main System Flowchart
- **FC2** ValidateStudentCount
- **FC3** ValidateAttendanceStatus
- **FC4** RecordAttendance
- **FC5** CalculateAttendancePercentage
- **FC6** GetAttendanceRemark
- **FC7** GenerateAttendanceReport

Supporting Mermaid diagram of the main flow (not a Flowgorithm file):
```mermaid
flowchart TD
  S([START]) --> D["Declare variables"]
  D --> I1[/"Input className"/]
  I1 --> I2[/"Input totalStudents"/]
  I2 --> V{"ValidateStudentCount: totalStudents > 0?"}
  V -- NO --> E1[/"Output: invalid number of students"/]
  E1 --> I2
  V -- YES --> A1["presentCount = 0; absentCount = 0; studentCount = 1"]
  A1 --> L{"studentCount <= totalStudents?"}
  L -- YES --> I3[/"Input studentID and studentName"/]
  I3 --> I4[/"Input attendanceStatus"/]
  I4 --> VS{"Status is PRESENT or ABSENT?"}
  VS -- NO --> E2[/"Output: invalid attendance status"/]
  E2 --> I4
  VS -- YES --> P{"attendanceStatus == PRESENT?"}
  P -- YES --> C1["presentCount = presentCount + 1"]
  P -- NO --> C2["absentCount = absentCount + 1"]
  C1 --> N["studentCount = studentCount + 1"]
  C2 --> N
  N --> L
  L -- NO --> PC["attendancePercentage = CalculateAttendancePercentage(presentCount, totalStudents)"]
  PC --> R["remark = GetAttendanceRemark(attendancePercentage)"]
  R --> O[/"Call GenerateAttendanceReport"/]
  O --> TY[/"Output: Thank you. Attendance has been recorded successfully."/]
  TY --> X([END])
```

## 11. Functional Modules
M1 Student Information, M2 Student Count Validation, M3 Attendance Recording, M4 Attendance Validation, M5 Attendance Counting, M6 Percentage Calculation, M7 Report Generation.
Functions: ValidateStudentCount(), ValidateAttendanceStatus(), RecordAttendance(), CalculateAttendancePercentage(), GetAttendanceRemark(), GenerateAttendanceReport(). Counting is done by the decision inside the main loop.

## 12. IPO Design
| Process | Input | Processing | Output |
|---|---|---|---|
| Class setup | className, totalStudents | Validate totalStudents > 0 | Accepted details or error |
| Student identification | studentID, studentName | Accept details | Student identified |
| Attendance recording | attendanceStatus (capital letters) | Validate PRESENT or ABSENT | Valid status or error |
| Counting | Valid status | Update presentCount / absentCount | Updated counters |
| Percentage | presentCount, totalStudents | presentCount * 100 / totalStudents, zero protection | attendancePercentage, remark |
| Report | All results | Format values | Attendance report |

## 13. Expected Outputs (illustrative, hand-traced, not actual test results)
| Scenario | Total | Present | Absent | Percentage |
|---|---|---|---|---|
| Some present, some absent | 10 | 8 | 2 | 80% |
| All present | 10 | 10 | 0 | 100% |
| All absent | 10 | 0 | 10 | 0% |

Invalid status (e.g. LATE) shows "Invalid attendance status. Enter PRESENT or ABSENT." and asks again. Invalid count (0 or -5) shows "Invalid number of students. Enter a number greater than zero." and asks again.

## 14. Open Source Strategy
Open source lets institutions use and adapt the design at low cost, makes the rules transparent, and lets local students and developers contribute through issues and pull requests. Long-term sustainability depends on clear documentation, an open licence, named maintainers and modular design. **Licence:** [group to choose an OSI-approved licence and add a LICENSE file].

## 15. Digital Public Goods Alignment
The project has the **potential** to align with DPG principles (accessibility, open licensing, privacy and security, inclusion, public benefit, sustainability). It has **not** been registered, assessed or certified as a Digital Public Good.

## 16. SDG Contribution
Primary: **SDG 4 Quality Education** (supports attendance records and educational administration). Supporting: SDG 9 (innovation and local skills) and SDG 16 (effective institutions). Contribution is potential, not proven.

## 17. Expected Community Impact
Expected, not proven: clearer records and less counting time for teachers; fairer, earlier student support; consistent reports for administrators; open solutions and skills for the wider community.

## 18. Repository Structure
```
PROG101_FinalProject_Class_GroupName/
  README.md
  01_Project_Report/
  02_Flowcharts/
  03_Pseudocode/
  04_Meeting_Minutes/
  05_Project_Documentation/
  06_Project_Presentation/
  07_Supporting_Evidence/
```

## 19. Group Contributions
| Member | Role | Contribution (with commit or file evidence) |
|---|---|---|
| [INSERT] | [INSERT] | [INSERT] |

*Only record contributions that are supported by evidence.*

## References
See the project report (Harvard style). Verify every source before submission.
