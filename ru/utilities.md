## УТИЛИТЫ

![Native Engine Banner](images/Bluesky-Horizontal-Ru.png)

•
[Главная](README.md) •
[Инструменты](tools.md) •
Утилиты •
[Обо Мне](about-me.md) •
[ENG](https://native-engine.github.io/utilities.html)
•

---

Свои игровые редакторы я разрабатываю с целью замены одной программой множества сторонних программ, утилит и плагинов, чтобы, например, в одном редакторе игровых объектов можно было предельно оптимизировать модели, настраивать их материалы, коллизии, шарниры и скелеты, а также делать презентационные рендеры новых моделей для их публикации в интернете. Даже для сборки Windows-иконок я использую [самописную утилиту](https://nativeengine.itch.io/icon-builder), которая собирает их из набора PNG-файлов Linux-иконки. Точно также я предельно оптимизирую под себя возможности и удобство интерфейса данных редакторов.

<iframe width="979" height="615" src="https://www.youtube.com/embed/kd5l1NZzbiE?si=Xw_qO37eniBPmu1o" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<br />
Упаковщик игровых архивов: `BASH` скрипт, компилирующий `Lua` скрипты в формат `LuaC` и упаковывающий игровые архивы самописной утилитой `AssetCompressor`, в будущем эти функции войдут в состав редактора игрового мира.

![AssetCompressor Screenshot](images/AssetCompressor.png)

Для компиляции Lua-скриптов используется утилита `luac`, а для компиляции `GLSL` шейдеров в формат `SPIR-V` используется утилита `glslang`.

---

### © 2017-2026 • Даниил Петров

---

[![itch.io Logo](images/logotypes/itch-io.png)](https://nativeengine.itch.io/ "Демо на itch.io")&nbsp;&nbsp;
[![BlueSky Logo](images/logotypes/bluesky.png)](https://bsky.app/profile/native-engine.bsky.social "Англоязычный блог")&nbsp;&nbsp;
![Telegram Logo](images/logotypes/telegram.png)&nbsp;&nbsp;
[![YouTube Logo](images/logotypes/youtube.png)](https://www.youtube.com/@native-engine "Канал на YouTube")