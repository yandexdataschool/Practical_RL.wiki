# Homeworks
This course uses [Anytask](http://anytask.org/course/147) — a platform for submitting homeworks. Below are the invite codes onto it.

| Group| Invite code |
| --- | ----- |
| HSE:                    | 1GCYUVh|
| YDSA - Moscow on-site   | ZIyLkKb|
| YDSA - remote           |  gN9fUAR|

First thing you need to do is to register there. Just follow the [link above](http://anytask.org/course/147) and enter the appropriate code.

Please select your actual group. Otherwise we'll need to re-score all your assignments to account for difference in deadlines. 

# Default deadlines
Deadlines for each assignment are set in 10 days from the corresponding seminar, unless explicitly specified otherwise.
Assignments are added each week unless explicitly specified otherwise.


# Grading

The course grade depends entirely on points obtained mostly by completing homework assignments. __There will be no course exam at the end.__

Some assignment examples are “Implement value iteration algorithm for gridworld”, “Implement and optimize approximate crossentropy method with basic neural networks”, “Compare continuous RL approaches to bipedal robot walking problem”

__All assignments have descriptions in ./week*/README.md files like [this](https://github.com/yandexdataschool/Practical_RL/blob/master/week0/README.md)__

Almost all assignments will have a jupyter notebook handout and a “your code for X goes here” style problems.
A fully and correctly implemented assignment yields 10 points (sometimes more, depending on the assignment). Doing something great on top of that yields bonus points.

## Lateness penalty
Assignments are subject deadlines and will yield less points if submitted past deadline.
In particular, submissions past deadline will be penalized by __int(2*np.log2(daysPastDeadline+1))__ points.

E.g. if a homework would bring you 10 points before deadline, 3 days past due it's worth 6, in a week it becomes 4 points and so on.
Technically, 10-point homework decays entirely 31 days past deadline, but you can still submit them if you want feedback. Homework can't yield negative amount of points, even if submitted 2 years past deadline.

__Homeworks that got imperfect grade can (and should) be re-submitted with no additional lateness penalty.__

## Frameworks
One can use any languages/frameworks beyond the recommended one at his own risk.
Srsly, if you’re not Andrej Karpathy or Volodymyr Mnih or something, at least consider the recommended way;
Yes, we know that <your_language/framework_name> is infinitely superior in all aspects. So what?

## Final grade

The grading system was designed to allow you focus on assignments that you are really interested in. 
To get an A you're not required to submit every assignment. If you want to explore deeper than required in any assignment, this will also yield you bonus points.

### Grading table (base5)
* 5 (A): >=80 points
* 4 (B): >=60 points
* 3 (C): >= 40 points

### Grading table (base10)
* 10(A+): >=80 points
* 9(A): >=73 points
* 8(A-): >=67 points
* 7(B+): >=60 points
* 6(B): >=50 points
* 5(C+): >=40 points
* 4(C): >=30 points

## Recommended trajectory

There will be 11 assignments worth 10 points (more if you go beyond basic part) and also an optional course project for ~40 points.

It's ultimately your decision, but there are a few "recommended" course trajectories you may want to consider.

### Hacker's way 
 1. Get through homeworks 1,2,4 (0 is optional) and 1-2 other of your choosing.
 2. Suggest or pick a projects you really want to dive into.
 3. get 40-50 points from homeworks, 30+ from project for an A.

### Scholar's way
 1. Get through homeworks 1,2,3,4 (0 is optional).
 2. Pick 4+ other homeworks from the list
 3. get A.
