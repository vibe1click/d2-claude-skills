# Скіли D2 для Claude

Перевірений каталог неофіційних скілів для команди D2. Кожен плагін маленький і вузький, щоб не забивати контекст Claude: ставте лише те, що потрібно вашому відділу.

## Як встановити (один раз)

1. Потрібен Claude Pro або вищий план, а в **Settings → Capabilities** має бути увімкнене **Code execution**.
2. Відкрийте [claude.ai/customize/plugins](https://claude.ai/customize/plugins), натисніть **Add → Add marketplace** і вставте:

   ```
   vibe1click/d2-claude-skills
   ```
3. У каталозі **d2** натисніть **Install** біля потрібного плагіна. Він з'явиться й у Claude Code.

## Що всередині

| Плагін | Для кого | Скіли | Джерело |
|---|---|---|---|
| `d2-vibecoding` | усі, хто вайбкодить | `grill-me`, `grilling` | [mattpocock/skills](https://github.com/mattpocock/skills) @ `dc4eb4d` |
| `d2-texts` | маркетинг, HR, усі, хто пише англійською | `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) @ `a7d8ee0` |
| `d2-marketing` | маркетинг | `copywriting`, `copy-editing`, `emails`, `seo-audit` | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) @ `64d38bd` |

## Правила каталогу

- Тут лежать **копії** скілів із зафіксованої версії, а не посилання на оригінал. Зміни авторів до нас не потрапляють, поки ми їх не переглянемо й не оновимо копію.
- Беремо лише скіли без хуків, фонових процесів і завантаження програм.
- Ліцензії оригіналів (MIT) лежать поруч зі скілами в кожному плагіні. Скіли — робота їхніх авторів; ми лише відібрали й упакували їх.
