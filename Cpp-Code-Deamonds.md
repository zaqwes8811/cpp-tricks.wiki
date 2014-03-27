**Требования на исходные файлы части проекта на С++**

- Не создавать новых проектов в репозитории без крайней необходимости
- Разделять проекты и исходные файлы 

>`slns` - решения и проекты
>
>`src/components` - исходные коды
>
>`third_party` - сторонние библиотеки(не большого размера)

- Комплект файлов 

>Минимальный:
>>
>>some_name.cc 
>>
>>some_name.h
>>
>>some_name_test.cc
>>
>>some_name_benchmark.cc
>>
>>Не обязательно, чтобы в одном файле был один класс "Manually exclude all the *_test.cc and !!*_bench.cc!! files you don't want
   to build. There should only be one .cc file with a main() in your project." 
   
>With python:
>>some_name_py.h - cодержит инициализирующую модули функцию
>>
>>some_name_py.cc, some_name_py_embtest.cc
>>

>For call from Python
>>`some_name_py_test.py`
>>
>>`setup.py`

>With V8:
>>`some_name_v8.cc`
>>
>>`some_name_v8_test.cc`

- [Требования для повышения тестабильности](http://misko.hevery.com/code-reviewers-guide/)
- Исходные файлы оформлены согласно принятому стилю для С++ (Google C++ Style Guide)
- Тестовый фреймворк [Google C++ Testing Framework](https://code.google.com/p/googletest/) 
- Фреймворк для симуляции [Google C++ Mocking Framework](https://code.google.com/p/googlemock/)
- http://www.chromium.org/developers/how-tos/visualstudio-tricks - настройка Visual Studio





