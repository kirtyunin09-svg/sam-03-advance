# Интерфейс оператора производственной линии — продвинутый уровень (вариант 12)

## Предметная область

Панель управления производственной линией: этапы, датчики, брак.

## Архитектура SCSS

- `abstracts/` — токены, темы, функции, миксины
- `base/` — reset, typography
- `layout/` — container, grid
- `components/` — line, stage, sensor, defect, status, panel

## Токены (все с !default)

| Категория | Примеры |
|---|---|
| Цвета | $color-bg, $color-surface, $color-surface-alt, $color-primary, $color-success, $color-warning, $color-danger, $color-info, $color-text, $color-muted |
| Отступы | $space-unit (8px), $space-xs…$space-xl |
| Размеры шрифтов | $font-size-base (16px), $font-size-sm, $font-size-lg, $font-size-xl |
| Радиусы | $radius-sm, $radius-md, $radius-lg |
| Брейкпоинты | $bp-sm 480px, $bp-md 768px, $bp-lg 1024px, $bp-xl 1280px |

Все токены объявлены с `!default`, что позволяет переопределить тему через `@use` перед подключением токенов.

## Переопределение темы

В `_themes.scss` описана карта `$theme-light` и миксин `apply-theme($theme)`.
Тема применяется через CSS-переменные `--color-*`.

## Миксины

| Миксин | Параметры | Назначение |
|---|---|---|
| from($width) | ширина | Media query Mobile First с @content |
| to($width) | ширина | Media query Desktop First с @content |
| container($max) | 1280px | Сеточный контейнер |
| grid($cols, $gap) | 1, 16px | Сетка |
| panel($padding, $bg) | 16px, $color-surface | Карточка |
| state-border($color) | цвет | Левая граница + осветление фона |
| size($padding) | 16px | Компактный/расширенный |

## Функции

| Функция | Назначение |
|---|---|
| contrast-text($bg) | Выбор контрастного цвета текста через @if |
| rem($px, $base) | Перевод px в rem |
| fluid($min, $max) | Обёртка над clamp() |

## Статусы (7 состояний, генерация через @each)

`offline`, `standby`, `ready`, `flight`, `warning`, `critical`, `return`.

Генерируются в `_status.scss` циклом `@each` по карте `$statuses`:

```scss
@each $name, $data in t.$statuses {
    $color: map.get($data, color);

    &--#{$name} {
        border-color: $color;
        background: rgba($color, 0.14);
        color: f.contrast-text(t.$color-surface);
        border-left: 4px solid $color;
    }
}
