# 1. Всегда первая строка: минимальная версия CMake
cmake_minimum_required(VERSION 3.10)

# 2. Имя проекта и язык
project(Triangle C CXX)

# 3. Создаем исполняемый файл из всех наших .c/.cpp файлов
add_executable(${PROJECT_NAME}
    main.cpp
    src/glad.c
)

# 4. Указываем папку с заголовочными файлами
target_include_directories(${PROJECT_NAME} PRIVATE include)

# 5. Прилинковываем внешние библиотеки (OpenGL и GLFW)
# Стандартный способ найти OpenGL в системе
find_package(OpenGL REQUIRED)
# Стандартный способ найти GLFW (он должен быть установлен в системе или указан иначе)
find_package(glfw3 REQUIRED)

target_link_libraries(${PROJECT_NAME}
    OpenGL::GL
    glfw
)