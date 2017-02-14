# Homeworks
This course uses [Anytask](http://anytask.org/course/147) — a platform for submitting homeworks. Below are the invite codes onto it.

| Group| Invite code |
| --- | ----- |
| HSE:                    | 1GCYUVh|
| YDSA - Moscow on-site   | ZIyLkKb|
| YDSA - remote           |  gN9fUAR|

First thing you need to do is to register there. Just follow the [link above](http://anytask.org/course/147) and enter the appropriate code.

Please select your actual group. Otherwise we'll need to re-score all your assignments to account for difference in deadlines. 

# Grading
_If you prefer to read in russian, there's a russian version of this text blob below._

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

