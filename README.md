# Лабораторная работа 9

## Работа с изображениями, хранимыми в базе данных

Выполнил: Кунёв Антон

### Описание

Проект сделан на Windows Forms (.NET Framework) с использованием Entity Framework.
В работе используется база данных `Students` и таблица `Student`, где хранятся ФИО студента, группа и фотография.

В приложении реализовано:

- вывод списка студентов в `DataGridView`;
- отображение фотографии из поля `Photo`;
- форма добавления нового студента;
- выбор изображения через `OpenFileDialog`;
- сохранение фотографии в базу данных в виде массива байтов.

### Состав проекта

- `LabWork9.slnx` - файл решения;
- `LabWork9_Kunev_Anton` - проект Windows Forms;
- `Students.sql` - скрипт для создания базы данных и таблицы;
- `FolderModel` - классы модели Entity Framework.

### Как запустить

1. Открыть SQL Server Management Studio.
2. Подключиться к серверу `localhost\SQLEXPRESS` через проверку подлинности Windows.
3. Выполнить скрипт `Students.sql`.
4. Открыть решение `LabWork9.slnx` в Visual Studio.
5. Проверить строку подключения в `App.config`.
6. Запустить проект.

Строка подключения настроена на локальный SQL Server Express:

```xml
data source=localhost\SQLEXPRESS;initial catalog=Students;integrated security=True;encrypt=False
```

