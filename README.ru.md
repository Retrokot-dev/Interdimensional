[English](README.md) | [Русский](README.ru.md)

# Interdimensional

***Проект не поддерживается. Возможны ошибки в работе игры.***

- **Тип:** командный проект (геймджем «Там, где нас нет»)
- **Моя роль:** общий нарративный дизайн (совместно с командой), разработка уровня «Невозможное пространство», исправление багов
- **Стек технологий:** Unity 2022.3.9f1, Blender, Krita
- **Платформа:** Windows

## Описание

Игровое демо, разработанное в рамках геймджема «Там, где нас нет». Главный герой — испытатель технологии сверхдальнего перемещения между мирами. Однако во время испытания технология не срабатывает, и портал закрывается, оставляя испытателя в другом мире. Герою нужно вернуться в свой мир с помощью встроенного в костюм устройства для открытия порталов в местах «тонких граней» между мирами.

Это первый проект в новом составе команды, а также эксперимент с механикой порталов.

## Управление

- Mouse - Камера
- WASD - Перемещение
- E - Взаимодействовать
- Space - Прыжок
- Удерживать F - Открыть портал

## Демо

<a href="https://www.youtube.com/watch?v=-G4i_CI-kco">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Скриншоты

| ![Главное меню](img/menu.png) | ![Мир 1](img/world-1.png) |
|---|---|
| Главное меню | Мир 1 - Нестабильная гравитация |
| ![Мир 2](img/world-2.png) | ![Мир 3](img/world-3.png) |
| Мир 2 - Лес снов | Мир 3 - Горящий мир |
| ![Мир 4](img/world-4.png) | ![Мир 4.1](img/world-41.png) |
| Мир 4 - Невозможное пространство (зацикленная лестница) | Мир 4 - Невозможное пространство (хаотичные лестницы) |
| ![Мир 5](img/world-5.png) | ![Мир 6](img/world-6.png) |
| Мир 5 - Замёрзший мир | Мир 6 - Мир-сборщик |

## Над чем я работал

- **Нарративный дизайн (совместно с командой):** команда была новой, поэтому главной целью проекта было привыкнуть друг к другу и вовлечь новичков в работу. Для этого каждый участник делал свой уровень, а сюжет должен был связать миры, разные по качеству реализации, и учесть желание одного из участников поработать с механикой порталов. Вместе с несколькими членами команды я работал над нарративным дизайном.
- **Уровень «Невозможное пространство»:** джем был для команды экспериментальным, а основной механикой стали порталы, поэтому я решил поработать с «иллюзиями»: зацикленным движением, сменой перспективы и гравитации. Ориентиром послужила работа М. К. Эшера «Relativity»: сначала игрок попадает на бесконечный лестничный пролет, а затем в невозможное пространство. В итоге получился уровень с бесконечной лестницей и несколькими «хаотичными» лестницами, однако полностью проработать уровень не удалось (см. ретроспективу).
- **Исправление багов:** помощь команде в исправлении ошибок.

## Ретроспектива

- Главный недостаток моей части — недоработанный уровень «Невозможное пространство». Из-за особенностей реализации порталов виртуальные камеры не видели сквозь детали уровня, поэтому лестницы пришлось располагать далеко друг от друга. В итоге эта часть уровня выглядит пустой и недоработанной. Сейчас такую проблему, вероятно, можно было бы решить с помощью наклонной проекции камеры (oblique projection), выровненной по рамке портала, но на тот момент у нас решения не было. Также одни только лестницы выглядят блекло и после прохождения бесконечного лестничного пролета вторая часть уровня является просто очень долгим перемещением от одного портала к другому. Уровень стоило разнообразить плоскостями и арками, выстроив из них лабиринт, или сделать больший упор на различия в перспективе: например, сделать разрыв пути который изначально кажется цельным проходом с точки зрения игрока.
- Демо завершается на шестом уровне без концовки, поскольку игрок не может преодолеть необходимый прыжок.
- Демо получилось неоднозначным: большая часть уровней — это «прогулка» по созданной карте. Многие идеи не были реализованы из-за недостатка опыта и изменений в ходе разработки. Тем не менее команда сочла проект успешным с точки зрения изначальных целей: участники попробовали себя в разных аспектах создания игры и выбрали роли и области интересов для следующих проектов.

## Ассеты и благодарности

Проект некоммерческий. Права на сторонние материалы принадлежат их авторам.

- ProBuilder – Unity Technologies
- [Translucent Crystals](https://assetstore.unity.com/packages/3d/environments/fantasy/translucent-crystals-106274) – SineVFX
- [Stylized Wood Textures](https://assetstore.unity.com/packages/2d/textures-materials/wood/stylized-wood-textures-213607) – Camisado Studios
- [Free Sci-Fi Office Pack](https://assetstore.unity.com/packages/3d/environments/sci-fi/free-sci-fi-office-pack-195067) – Terresquall
- [Old Water Well](https://assetstore.unity.com/packages/3d/environments/old-water-well-138903) – Miling
- [Hand Painted Nature Kit LITE](https://assetstore.unity.com/packages/3d/environments/hand-painted-nature-kit-lite-69220) – Silver Cats
- [Particle Pack | Starter Assets](https://assetstore.unity.com/packages/vfx/particles/particle-pack-starter-assets-127325) – Unity Technologies
- [Sci Fi Space Soldier PolygonR](https://assetstore.unity.com/packages/3d/characters/humanoids/sci-fi/sci-fi-space-soldier-polygonr-66384) – PolygonR
- [Nature Pack – Low Poly Trees & Bushes](https://assetstore.unity.com/packages/3d/vegetation/nature-pack-low-poly-trees-bushes-210184) – Downtown Game Studio
- [Abandoned House](https://sketchfab.com/3d-models/abandoned-house-a0c01ce35a474545b805c0739806aace) – Sengchor, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Blue whale](https://sketchfab.com/3d-models/blue-whale-98f39ec637474e5fae8c4fc38869ea44) – misaooo, [CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)
- [Sci-fi Door Loops](https://sketchfab.com/3d-models/sci-fi-door-loops-1fe448392407438dbfdc7b92030bdd5e) – maxwelle1023 (на основе модели «SciFi Door 5» автора TooManyDemons), [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Old kerosene / oil lamp](https://sketchfab.com/3d-models/old-kerosene-oil-lamp-free-for-download-ed58301fd5854d9ab6341f9c86c97008) – Scritta, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Paper debris v2](https://sketchfab.com/3d-models/paper-debris-v2-00e6bacc8029415fb970f03651d5ee2d) – Sousinho, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [European Beech 3D Model](https://www.cgtrader.com/free-3d-models/plant/leaf/european-beech-3d-model) – Gugurun

Список ассетов может быть неполным.

Если вы автор какого-либо ассета и хотите уточнить указание авторства или удалить материал из сборки, свяжитесь со мной через Issues этого репозитория.

## Запуск

Скачайте архив из раздела Releases этого репозитория, распакуйте его и запустите исполняемый файл игры. Требуется компьютер с Windows.
