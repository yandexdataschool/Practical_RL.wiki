# Homeworks
This course uses [Anytask](http://anytask.org/course/147) — a platform for submiting homeworks. Below are the invite codes onto it.

| Group| Invite code |
| --- | ----- |
| HSE:                    | 1GCYUVh|
| YDSA - Moscow on-site   | ZIyLkKb|
| YDSA - remote           |  gN9fUAR|

Please select your actual group not get all your assignments rescored. You can find a more detailed information on homework grading [here](https://github.com/yandexdataschool/Practical_RL/wiki/%D0%9E%D1%82%D1%87%D1%91%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C,-%D0%B4%D0%BE%D0%BC%D0%B0%D1%88%D0%BA%D0%B8,-%D0%B4%D0%B5%D0%B4%D0%BB%D0%B0%D0%B9%D0%BD%D1%8B-(grading))


# Grading
_If you prefer to read in russian, there's a russian version of this text blob below._

The course grade depends entirely on points obtained mostly by completing homework assignments. __There will be no course exam at the end.__

Some assignment examples are “Implement value iteration algorithm for gridworld”, “Implement and optimize approximate crossentropy method with basic neural networks”, “Compare continuous RL approaches to bipedal robot walking problem”

__All assignments have descriptions in ./week*/README.md files like [this](https://github.com/yandexdataschool/Practical_RL/blob/master/week0/README.md)__

Almost all assignments will have a jupyter notebook handout and a “your code for doing X goes here” style problems.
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

# По-русски
Оценка выставляется исключительно по баллам, экзаменов нет.

## Домашки 

Основной источник баллов – домашние задания. Они выдаются после семинаров, делаются, отправляются, проверяются и приносят вам баллы. 
Всего домашних заданий будет 10+.
Верно выполненная базовая часть ДЗ - 10 баллов. 
Крутое и изобретательное решение или любая значительная инициатива сверх обязательного минимума - бонусные баллы

## Дедлайны и штрафы
Всё то, что имеет дедлайн (домашки, стадии проектов), предпочитает быть сданным до этого дедлайна.
Домашние задания, сданные после дедлайна, штрафуются на __int(2*np.log2(дни_просрочки+1))__ баллов.

Если отправленная к дедлайну домашка даст 10 баллов, то через 3 дня после дедлайна их останется 6, через неделю - 4 и т.п. 

Технически, домашка полностью протухает через месяц (31 день) после дедлайна - присылать можно, но уже не за баллы. 
Домашки в которых нашлись ошибки можно (и нужно) исправлять за дополнительные баллы, при этом штраф за просроченную домашку считается с первой посылки. 

Хороший тон - исправлять i-тую домашку до того, как отправлять i+1-ую.
Также все домашки нужно сдать до момента проставления оценок, если вы хотите получить за них баллы.

## Проекты
Второй источник баллов — проекты. Их можно делать, а можно не делать, зато делать больше домашек. Проекты — решение любой нетривиальной задачи RL, воспроизведение статьи или что-то близкое по духу. Правила для проектов аналогичны нашему курсу deep learning - https://github.com/yandexdataschool/HSE_deeplearning/wiki/Course-projects (он примерно одинаковый в ШАДе и в ВШЭ). 
Подробнее про проекты расскажем где-то в середине курса. Если вы затеваете что-то грандиозное - лучше сами подходите ASAP.

Разбалловка устроена так, что можно делать не все домашки/проекты и всё равно получить максимальный балл.
Перевод из баллов в оценку (5-бальная система)
* 5 (отл): >=80 баллов
* 4 (хор): >=60 баллов
* 3 (удв): >= 40 баллов

То же самое по 10-бальной системе (только для HSE)
* 10(отл): >=80 баллов
* 9(отл): >=73 баллов
* 8(отл): >=67 баллов
* 7(хор): >=60 баллов
* 6(хор): >=50 баллов
* 5(удв): >=40 баллов
* 4(удв): >=30 баллов