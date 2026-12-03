## Часть 1. Базовая работа с репозиторием

1. **Инициализация репозитория, проверка текущей ветки (`git status`) и первого коммита (`git log`):**
![Инициализация и первый коммит](images/img1.png)<img width="908" height="714" alt="image" src="https://github.com/user-attachments/assets/8b3e62bb-2a3c-468c-8b52-82ddbdd4a7e0" />


2. **Создание файла `sort.c`, проверка статуса до и после индексации (`git add`), первый коммит функции сортировки:**
![Создание и коммит sort.c] <img width="1150" height="1125" alt="image" src="https://github.com/user-attachments/assets/243c7686-b4a5-413f-a539-927399757778" />


3. **Добавление первого комментария в `sort.c`, проверка индекса и история коммитов:**
![Первый комментарий и git log]<img width="1156" height="1111" alt="image" src="https://github.com/user-attachments/assets/f6809a45-a6b3-455c-8073-89dfbadef07c" />


4. **Добавление второго комментария, коммит и отправка изменений на удалённый репозиторий (`git push`):**
![Второй комментарий и git push] <img width="1042" height="1117" alt="image" src="https://github.com/user-attachments/assets/43c284cd-050c-4436-9929-10d7dc946dd2" />


---

## Часть 2. Работа с ветками

5. **Создание файла `README.md`, создание ветки `mybranch` и переключение на неё (`git switch`):**
![Создание ветки mybranch]<img width="1062" height="1117" alt="image" src="https://github.com/user-attachments/assets/4f794aa5-5377-4765-a13a-b0e848a61701" />
 6. **Создание и коммит `file1.txt` в ветке `mybranch`, проверка графа коммитов и возврат в `master`:**
![Коммит в mybranch и возврат в master]<img width="1026" height="1125" alt="image" src="https://github.com/user-attachments/assets/35192e7d-2758-4456-8034-b69262f0feb2" />


7. **Создание `file2.txt` в ветке `master`, просмотр расхождения веток (`git log --graph --all`) и возврат в `mybranch`:**
![Расхождение веток в графе]<img width="1108" height="1125" alt="image" src="https://github.com/user-attachments/assets/786bf740-7ba3-4747-b979-dabe6bcb381b" />


8. **Сравнение веток (`git diff mybranch master`) и отправка обеих веток на GitHub:**
![Сравнение веток и отправка на сервер] <img width="908" height="1113" alt="image" src="https://github.com/user-attachments/assets/7279d3ec-9b3d-451a-b7d7-4727cfa6feca" />


9. **Добавление функции `main()` в `sort.c`, проверка разницы в рабочей области (`git diff`) и в индексе (`git diff --staged`):**
![Проверка diff и diff --staged] <img width="820" height="1125" alt="image" src="https://github.com/user-attachments/assets/afb65a7f-9806-48ba-89c8-8efe10da4669" />


10. **Повторное изменение массива в `sort.c`: разница между рабочей папкой и индексом:**
![Двойное изменение файла sort.c]<img width="848" height="1091" alt="image" src="https://github.com/user-attachments/assets/dab9d37d-ed78-45f7-99cc-88246af3ec22" />


11. **Отображение файла дважды в `git status`, отмена индексации (`git restore --staged`) и коммит:**
![Снятие с индекса и коммит]<img width="1128" height="1063" alt="image" src="https://github.com/user-attachments/assets/175b2d97-7848-4e7a-8d6a-75fb5d5965fc" />


12. **Откат несохранённых изменений в рабочей директории (`git restore sort.c`) и отправка ветки:**
![Откат изменений через git restore] <img width="1038" height="1045" alt="image" src="https://github.com/user-attachments/assets/b86b040c-23f6-42a7-9cec-1eb22dbbf75c" />

13. **Создание файла `greeting.txt`, ответвление `feature/uppercase` и изменение текста на верхний регистр:**
![Создание feature/uppercase]<img width="1162" height="751" alt="image" src="https://github.com/user-attachments/assets/fd44e783-5928-47df-a38a-7007c07646c5" />


14. **Сравнение веток, выполнение Fast-Forward слияния (`git merge feature/uppercase`) и проверка содержимого файла:**
![Fast-forward слияние](images/img14.png)<img width="1136" height="1123" alt="image" src="https://github.com/user-attachments/assets/3c18853d-9638-4583-9afc-17abb16b4a77" />


15. **Удаление ветки `feature/uppercase`, финальное слияние `mybranch` в `master`, итоговый граф веток и отправка на GitHub:**
![Финальное слияние и граф коммитов] <img width="1692" height="1073" alt="image" src="https://github.com/user-attachments/assets/393b41a8-4199-4e92-b7ac-a6262d5a10ed" />


