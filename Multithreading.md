### Fibers

- http://stackoverflow.com/questions/765368/how-to-implement-a-practical-fiber-scheduler
- http://swtch.com/libtask/

### Green threads - пока не ясно чем отличаются от волокон 

- http://en.wikipedia.org/wiki/Green_threads - есть библиотека для CPython - это радует, но нужно понять можно ли ее запустить на Pi

### (C, Stackless)Python

- http://opensource.hyves.org/concurrence/

####`Ruby` - кажется отказались от этого

####`Erlang`

http://yaws.hyber.org/ - Сервер для высоконагруженных систем

### `Node.js` - кажется тоже о том

### OS Threads

...

## Потоки/библиотеки/идеи
http://maxim.int.ru/bookshelf/PthreadsProgram/toc.html - pthread book

http://www.ibm.com/developerworks/ru/library/au-porting2/index.html - перенос приложений Win->Lin C++

Вообще лучше использовать решения не на уровне примитивов, а на уровне библиотек. Многопоточность штука сложная и опасная. 

http://www10.informatik.uni-erlangen.de/Teaching/Courses/SS2011/CPP/czilli.pdf

http://threadpool.sourceforge.net/ - пол потоков (тоже может улучшить отклик системы), но можно ли скомпилировать boost on RPi? вопрос...

**Trouble:**
*Boost or Qt or Pthread or OpenMP or Other for* **MultyThreading**

- Хороша бы переносимость 
- Выскоуровневость API(Pthread страдает низкоуровневость)
- Возможность вставки в текущий проект - VS2008
- ?
http://portfolio.delinkx.com/files/Qt.pdf - Qt msvc

http://www.raspberrypi.org/phpBB3/viewtopic.php?t=8111&p=317301

http://qt-project.org/downloads - там и аддоны для разных иде

в Qt важен pool threads

## Qt Threading

- http://stackoverflow.com/questions/8971168/how-to-use-qmutex - **QMutex** + http://harmattan-dev.nokia.com/docs/library/html/qt4/qmutexlocker.html