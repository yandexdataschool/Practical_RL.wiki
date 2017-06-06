
## General good stuff
* Anytask is so far much more convenient than mailbox

## General bad stuff
* Probably need to re-adjust score thresholds for grades based on current threshold.
* Probably need to fix gym version at course staff to avoid broken assignments
* Soft deadlines formula is too complcated

## Syllabus

#### week0 - intro and genetic algorithms.

* The awesome part is that a lot of students went to great lengths beyond main assignment. 
  * Peculiar stuff: genetic algorithm on params of model, KNN-based decision making
* Probably wanna rm +1 point for merely visualizing frozenlake next time we run this course
* Add warning about frozenlake quality Vs t_max (Buslavyev Alexey)
* about time limit for Taxi-v2

#### week1 - CEM
* про time_limit = 200 в mountaincar
* Например если у вас перцентиль 50%, при этом 90% игр упираются в t_max, reward=-10000, а 10% какие-то осмысленные, то важно, чтобы при сравнении с порогом использовалось ">", а не ">=", ибо иначе в обучение пойдут вообще все сессии.
* It may be a good idea to merge this with the previous lecture once we'll be trying to squeeze more material into the course
* We were unable to get to PG slides in time
* __clarify MountainCar-v1 win criterion__ (that it's >= -180 )

#### week2 - q-learning
Okay, so far
 "students want their homework to evaluate quickly without rendering for 5 minutes",
 "the rendering window crashes the whole xsession under older opengl"
and that's all.
We probably need to (1) add a flag for variable time duration and (2) add a friendly warning for those with older GL that they should prefer ./alternative

Also bug reported by __xiAlex__, [04.03.17 15:59]  Привет. Запуск ./run_grid.sh из week2 падает с ошибкой вида «ImportError: No module named valueIterationAgents». В последней версии репозитория такого файла нет, и в описании домашки тоже не требуется его создать и заполнить. Я правильно понимаю, что на этой игре нам не нужно тестировать наш Q-learning?nit on some machines

#### week3 - v-based
* Add more lecture material :)
* don't f**ck up announcements :)


