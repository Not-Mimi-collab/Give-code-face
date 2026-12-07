# Give-code-face
A Python Grade Checker application for CS111
#Student Information
Winimi Nibras Adakurugu
Cohort A
Grade checker
#Live application
You can access the Grade Checker here: https://grade-garden-averages.lovable.app/
#How to run the python program:
Download the Give-code-face repository
Open python/ google colab
Open the main.py file
Run the following command:
#User enters first course name and score
course1 = input("Enter the first course name: ")
score1 = float(input("Enter the first course score: "))
if score1 < 0 or score1 > 100:
  print("Invalid score. Please enter a score between 0 and 100.")
else:
  #Grading system
  if score1 >= 90:
    print("A")
  elif score1 >= 80:
    print("B")
  elif score1 >= 70:
    print("C")
  else:
    print("U")
  #User enters second course name and score
course2 = input("Enter the second course name: ")
score2 = float(input("Enter the second course score: "))
if score2 < 0 or score2 > 100:
  print("Invalid score. Please enter a score between 0 and 100.")
else:
  #Grading system
  if score2 >= 90:
    print("A")
  elif score2 >= 80:
    print("B")
  elif score2 >= 70:
    print("C")
  else:
    print("U")
  #User enters third course name and score
course3 = input("Enter the third course name: ")
score3 = float(input("Enter the third course score: "))
if score3 < 0 or score3 > 100:
  print("Invalid score. Please enter a score between 0 and 100.")
else:
  #Grading system
  if score3 >= 90:
    print("A")
  elif score3 >= 80:
    print("B")
  elif score3 >= 70:
    print("C")
  else:
    print("U")
#Calculation
total=score1+score2+score3
print("Total score:", total)
average=total/3
print("Average:", average)
if average > 60:
  print("You pass the semester")
else:
  print("You fail the semester")
#End of program
Follow the instructions displayed to enter the three course names and scores
The program will calculate the total score, average, individual grades and semester result
#Reflection:
I could still recognise my grading conditions, score validation, calculations and the final decision. However, the final output were made into a more attractive visual interface. In my tests with both the app and python, i got the same answers. The AI added a more visual layout that made the app easier to use. Students could use my app to check their grades. I would improve the interface and test with more users.
