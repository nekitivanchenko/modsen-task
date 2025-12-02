Иванченко Никита, 2 курс

1. Создаем локальный репозиторий и инициализируем его

git init



2\) Создаем файл Readme.md который будет меняться в ходе работы и коммитим его



git add Readme.md

git commit -m "first commit: Readme.md"



3\) связываем наш локальный репозиторий с GitHub



git remote add origin git@github.com:nekitivanchenko/modsen-task.git

git push -u origin main





4) создаем и переходим в ветку с первым задинием по лекциям общего бэкэнда (lecture-task-1), создаем и коммитим файл с дз и пушим его в GitHub



git add IvanchenkoEdits.png

git commit -m "Homework 1 DataBase"

git push origin lecture-task-1

(тут пришлось сделать 2 коммита так как забыл изметить Readme.md :) )



