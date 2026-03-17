# Автоматизация сборки SQLite (CMake)

## Описание
Данный проект реализует кроссплатформенную сборку библиотеки SQLite из исходных кодов (амальгамация) с использованием системы сборки CMake.
Выполнены пункты 1-4 тестового задания.

## Состав архива
1. sqlite3.c / sqlite3.h — Исходные коды SQLite (версия 3.26.0).
2. CMakeLists.txt — Конфигурационный файл сборки.
3. Dockerfile — Конфигурация сборочного окружения (Debian).
4. build_log_linux.txt — Лог сборки под Linux (GCC).
5. build_log_windows.txt — Лог сборки под Windows (MSVC).
6. Readme.txt — Данный файл.

-------------------------------------------------------------------------
ИНСТРУКЦИЯ ПО СБОРКЕ
-------------------------------------------------------------------------

1. Сборка под Linux (GCC)
-------------------------
Требования: GCC, Make, CMake 3.10+
Платформа разработки: Arch Linux

Команды для сборки:
  mkdir build_linux
  cd build_linux
  cmake -DCMAKE_BUILD_TYPE=Release ..
  cmake --build .

Результат:
  Файл libsqlite3.so в директории build_linux.

2. Сборка под Windows (MSVC)
----------------------------
Требования: Visual Studio Build Tools (MSVC), CMake.

Примечание:
Так как разработка велась в среде Linux, для сборки Windows-версии (x64 DLL) была использована среда CI/CD GitHub Actions (runner windows-latest). Это гарантирует воспроизводимость сборки в чистом окружении MSVC.

Команды (аналогичные выполненным в CI):
  mkdir build_win
  cd build_win
  cmake -G "Visual Studio 17 2022" -A x64 ..
  cmake --build . --config Release

Результат:
  Файл sqlite3.dll в директории build_win/Release.
  Лог сборки приложен в файле build_log_windows.txt.

3. Сборка в Docker (Пункт 4)
----------------------------
Для инициализации легковесного окружения и проверки сборки подготовлен Dockerfile (базовый образ debian:stable-slim).

Шаг 1: Сборка образа
  docker build -t sqlite-builder .

Шаг 2: Запуск контейнера и сборка библиотеки
  docker run --rm -v "$(pwd):/app" sqlite-builder sh -c "mkdir -p build_docker && cd build_docker && cmake .. && cmake --build ."

Результат:
  В корне проекта появится папка build_docker с файлом libsqlite3.so, собранным внутри контейнера.

-------------------------------------------------------------------------
ТЕХНИЧЕСКИЕ КОММЕНТАРИИ И РЕШЕНИЕ ПРОБЛЕМ
-------------------------------------------------------------------------

1. Ошибка: Undefined reference to 'dlopen', 'pthread_create' (Linux)
   Решение: В CMakeLists.txt добавлены явные зависимости:
   target_link_libraries(sqlite3 PRIVATE Threads::Threads dl m)

2. Ошибка: Отсутствие .lib файла при сборке DLL (Windows)
   Описание: По умолчанию MSVC не экспортирует символы, если в коде нет __declspec(dllexport).
   Решение: Включена опция CMake для автоматического экспорта всех символов:
   set_target_properties(sqlite3 PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS ON)

3. Предупреждение компилятора (Warning)
   В логах может встречаться "warning: function may return address of local variable" в файле sqlite3.c.
   Это связано с особенностями старой версии кода SQLite (2018 год) и строгими проверками современных компиляторов GCC. На работоспособность библиотеки не влияет.

-------------------------------------------------------------------------
АВТОМАТИЗАЦИЯ (Пункты 5-7)
-------------------------------------------------------------------------
Реализовано полное развертывание сборочного окружения на виртуальной машине
под управлением Arch Linux с использованием Vagrant и Ansible.

Инструменты:
- VirtualBox 7.x
- Vagrant 2.4+
- Ansible (core 2.16+)

Структура:
Папка /automation содержит IaC конфигурацию.

Инструкция по запуску:
1. Перейдите в папку автоматизации:
   cd automation

2. Запустите виртуальную машину (автоматически скачается бокс generic/arch):
   vagrant up

3. Настройте окружение (установка Docker, Python, зависимостей):
   ansible-playbook -i hosts.ini install_docker.yml

4. Запустите сборку проекта и Docker-образа внутри VM:
   ansible-playbook -i hosts.ini run_build.yml

Результат:
- Внутри VM будет собран проект и Docker-образ.
- Лог сборки из VM будет автоматически скопирован на хост-машину в файл build_log_from_vm.txt.
