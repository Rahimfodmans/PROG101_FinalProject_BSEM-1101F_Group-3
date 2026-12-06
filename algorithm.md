# Algorithm - Student Attendance Monitoring System

## Steps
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

## Correctness Checks
- **Initialisation:** presentCount = 0, absentCount = 0 and studentCount = 1 are set before the main loop.
- **Loop condition:** studentCount <= totalStudents - for totalStudents = 10 the loop runs for studentCount = 1 to 10 (10 times).
- **Counter update:** studentCount increases by 1 at the end of every pass, so the loop always terminates.
- **Counting:** each valid status increases exactly one counter, so presentCount + absentCount = totalStudents when the loop ends.
- **Invalid input:** the validation loops never allow an invalid value to reach the counters.
- **Division by zero:** the percentage calculation gives 0 if totalStudents is not greater than 0.
