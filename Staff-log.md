Here we (course staff) try to accumulate feedback on homework assignments as well as good and bad examples. Mostly in russian. Mostly for internal usage

## General
- We really need some planning algos next time. And they better be early in the course.
- Maybe bandits?
- Think about automatic checker
- Add some crash-course on Agentnet



## week0 (intro and genetic algos)
- Students really dove into experiments
- Probably gotta add ES-like strategies
- don't promise extra score for frozenlake8x8 visualization, it's too easy

## week1
1. Taxi-v1 vs Taxi-v2. One student proposed that Taxi-v1 has more easy states, where trip is a priori shorter. This means, that Taxi-v1 on gym cannot be solved using local sessions.  
2. Marking criteria which you think you solved is surprisingly good idea.
3. Good idea is continue learning a little bit, even if you matched the criteria. We sometimes give bonus points for high score
4. Please, send jupyter notebooks with actual results in output.
5. Include a gym submission link, if task implies so.


Good solutions
1. http://anytask.org/issue/41137
2. http://anytask.org/issue/40731
3. Env solved: http://anytask.org/issue/40783
4. Table of contents: http://anytask.org/issue/42056
5. argmax http://anytask.org/issue/42056 (max = 21)

Future notes
1. High grade on MountainCarContinuous might be overestimated
2. 2.4 criteria was not solved, I think, it should be clarified and be judged more strictly
3. 9+ score should be merged to main assignment
4. Taxi-v1 should be removed 

## week2
1. Seminar was quite short +1 for merge

### Critirea
+1 for each:

1. For 100% on mediumGrid
2. +0% on mediumGrid
3. +30% 
4. +60%
5. +80%
6. ~100%

### Homeworks
1. Solving mediumClassic is quite easy, maybe include to basic part?
2. Maybe mediumGrid is 1st part, mediumClassic is 2nd part, big is bounuses
3. Merge with HW3?

## week3 (more value-based methods)
- на лекции нужно рассказать eligibility traces
- нужно уточнить, что на cartpole нужен скор >200.
- многие сделали офигенные визуализации
- эксперименты на taxi не то, чтобы что-то иллюстрируют. Надо что-то более интересное.
- n-step на задаче не даёт профита, а иногда и проигрывает.
- в основном условия такие, когда побеждает e.v. sarsa, реже - qlearning
- гумбель сделали (Астраханцев)

Использовать на следующей итерации http://anytask.org/issue/43475 

## week3.5 (intro to DL)

## week4 Approximate reinforcement learning
1. mountaincar не учится ни у кого
2. Why do we count mean over last 3? It's still unstable

### Additional criteria
1. 3/5 for ~-100 on LL
1. +2 for doom_health_gathering __(add strict scores)__



### Solutions
1. Keras-rl http://anytask.org/issue/43951


## week5 Deep reinforcement learning

## week6 Policy gradient methods

## week6.5 RNN recap
There are three possible parts:
1. Char-level language modeling via lasagne layers
2. Seq2seq
3. Char-level language modeling via recurrence

Maybe get rid of the first part?

Химию нужно заменять, нерепрезентативно.

Семплирование с температурой я бы оставил на каком-нибудь более содержательном примере.

Понизить баллы за word-level, + доп баллы за h-softmax

## week7 Partially observable MDPs
As far as I know, lecture was too long

## week 8 Machine translation

