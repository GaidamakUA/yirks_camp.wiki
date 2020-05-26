# Як створити рівень для гри Табір Їрка
## 1. Відкирити проек
Для цього потрібно завантажити Godot та завантажити сам проект.
1. Відкриваємо Godot. У мене вже багато проєктів, у вас скоріш за все - порожньо.
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/project_list_window.png)
1. Натискаємо "Імпортувати проєкт"
1. Відкриваємо теку з проєктом
1. Обираємо `project.godot`
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/project_godot.png)
1. Бачимо перед собою таку картину.
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/project_window.png)
1. Відкриваємо `levels`. `Level1.tscn` - це перший рівень. `TestLevel2.tscn` - тестовий рівень який містить майже усі об'єкти в грі

![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/file_system.png)
## 2. Як створити новий рівень
1. Натискаємо `Сцена -> Нова успадкована сцена`
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/new_scene_menu.png)
1. Відкриваємо `levels`
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/file_system.png)
1. Обираємо `BaseLevel.tscn`
1. Бачимо таку картину
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/blank_level.png)
## 3. Як заповнити задній план
1. Натискаємо `Background`
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background.png)
1. Бачимо таку панель. Тут ми можемо обрати необхідний тайл і заповнити ним сіру порожнечу.
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background_tiles.png)
1. Обираємо і заповнюємо
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background_filled.png)
1. Profit.
## 4. Як додати додати до заднього плану бруд і хвильки
1. Відкриваємо `BackgroundOverlay`
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background_overlay.png)
1. Бачимо панель аналогічну попередній
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background_overlay_tiles.png)
1. Робимо ті самі дії що і в попередньому розділі
![](https://github.com/GaidamakUA/yirks_camp/blob/master/misc/tutorial_images/background_overlay_filled.png)