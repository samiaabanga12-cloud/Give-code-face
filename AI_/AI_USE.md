Platform used: Lovable
course1 = int(input("Enter the score for course 1 (0-100):"))

course2 = int(input("Enter the score for course 2 (0-100): "))

course3 = int(input("Enter the score for course 3 (0-100): "))

if (course1 < 0 or course1 >100 or 

    course2 <0 or course2 > 100 or 

    course3 < 0 or course3 > 100):

  print("Invalid input: each score must be between o and 100>")

else:

  average = (course1 + course2 + course3) / 3

  def check_grade(score):

    if score >= 80:

      grade = "A"

    elif score >= 70:

      grade = "B"

    elif score >= 60:

      grade = "C"

    elif score >= 50:

      grade = "D"

    else:

      grade = "F"

    if score >= 50:

      result = "Pass"

    else:

      result = "Fail"

    return grade, result

  grade1, result1 = check_grade(course1)

  grade2, result2 = check_grade(course2)

  grade3, result3 = check_grade(course3)

  print("Grade Report")

  print("course 1:", grade1, result1)

  print("course 2:", grade2, result2)

  print("course 3:", grade3, result3)

  print("Average:", average)

  if course1 >= 50 and course2 >= 50 and course3 >= 50 and average >= 50:

    print("Congrats: Pass")

  else:

    print("Fail")
    Build a clean, interactive web application called Grade Checker based on the Python code I have provided.

The purpose of the application is to allow a student to enter their scores for three courses and receive their individual grades, pass/fail results, average score and overall academic verdict.

Functional requirements
Create three separate input fields labelled Course 1, Course 2 and Course 3.
Accept whole-number scores only (integers). Do not accept decimal numbers.
Allow scores between 0 and 100, inclusive.
Validate all inputs. If a score is below 0, above 100, empty or not a valid whole number, display an appropriate error message.
Apply the exact grading system from my Python code:
80–100: A
70–79: B
60–69: C
50–59: D
Below 50: F
Display Pass for scores of 50 and above, and Fail for scores below 50.
Calculate and display the average of the three course scores, rounded to two decimal places. The average may contain decimal places even though individual inputs must be whole numbers.
Display an overall PASS only when all three courses have scores of at least 50 and the average is at least 50. Otherwise, display FAIL.
Include a clearly visible Calculate Results button.
Display the results in an organised grade report after the user submits their scores.
Include a Reset button that clears all inputs and results.
Design requirements
Use a modern, attractive, student-friendly interface.
Use clear typography, attractive colours and neatly organised result cards.
Make the design responsive for mobile phones and laptops.
Include a heading, a short description and a grade report section.
Important technical instructions
Preserve the exact grading logic and conditions in my Python code.
Use integer input validation to reflect Python’s int() function.
Implement the web application using JavaScript or TypeScript because browsers cannot directly execute ordinary Python code.
Do not introduce additional grading rules or change the pass requirements.
Ensure all buttons and input fields work correctly.
The final result should be a functional, interactive visual representation of my Python Grade Checker program, not just a static design.
