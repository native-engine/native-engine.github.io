# Игровой движок «NATiVE ENGiNE»

![Native Engine Banner](images/Bluesky-Horizontal-Ru.png)

•
Главная •
[Инструменты](tools.md) •
[Утилиты](utilities.md) •
[Обо Мне](about-me.md) •
[ENG](https://native-engine.github.io/)
•

---

Игровой движок «Native Engine» я разрабатываю для своих будущих игровых проектов жанров 3D-Action, RPG и Quest с возможностью выбора управления от 1-го и 3-го лица, и рассчитанных на людей, любящих на досуге сыграть в хорошую игру. Движок изначально разрабатывается и оптимизируется под Linux- и Windows-ПК, поддержка других платформ не планируется в принципе. В движке «Native Engine» используются свободные и вендоро-независимые технологии, управление будет реализовываться под клавиатуру, мышь, геймпад и, возможно, VR. В этом случае десктоп и VR будут поддерживаться одним дистрибутивом без разделения на десктопный и VR-дистрибутивы. Архитектура движка оптимизирована под многоядерные процессоры, а игровые форматы сбалансированы под оптимальное соотношение «размер / качество / скорость декомпрессии».

Игровой движок «Native Engine» и различные проекты на нём разрабатываются на основе компромисса моих требований и возможностей. Вначале это будет статичная сцена с довольно неплохим PBR-рендером, физика и звук, затем добавятся интерактивное взаимодействие, анимация и, возможно, воспроизведение видео. По мере освоения разработки компьютерных игр будут добавляться физика тканей и разрушений, персонажи и многое другое. Поскольку я являюсь поклонником исключительно качественных сюжетных игр, то в данном игровом движке не будет никакого мультиплеера, модификаций и загружаемого контента (DLC). Главный упор при разработке игр будет делаться на предельную кинематографичность и качественный книжный сюжет.

<iframe width="979" height="554" src="https://www.youtube.com/embed/liFyTTtrUjA?si=LDWXTnLwpVvcgQJG" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<br />
На данный момент идёт портирование рантайма движка с `WinAPI` и `X11` на библиотеку `SDL` и с графического API `OpenGL` на GAPI `Vulkan`, а редактор игровых объектов портируется с `GTK` на `Qt` и также с графического API `OpenGL` на GAPI `Vulkan`. В дальнейшем планируется переход с исходных шейдеров `GLSL` либо на `HLSL`, либо на `Slang`.

---

### © 2017-2026 • Даниил Петров

---

[![itch.io Logo](images/logotypes/itch-io.png)](https://nativeengine.itch.io/ "Демо на itch.io")&nbsp;&nbsp;
[![BlueSky Logo](images/logotypes/bluesky.png)](https://bsky.app/profile/native-engine.bsky.social "Англоязычный блог")&nbsp;&nbsp;
![Telegram Logo](images/logotypes/telegram.png)&nbsp;&nbsp;
[![YouTube Logo](images/logotypes/youtube.png)](https://www.youtube.com/@native-engine "Канал на YouTube")