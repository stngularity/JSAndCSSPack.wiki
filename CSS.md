# CSS
## Чекбоксы переключатели
```html
<input type="checkbox" id="check1" class="toggle">
<label for="check1">Обычный переключатель</label>

<input type="checkbox" id="check2" class="toggle colored">
<label for="check2">Цветной переключатель</label>

<input type="checkbox" id="check3" class="toggle" disabled>
<label for="check3">Выключенный переключатель</label>
```

## Кнопки
```html
<button class="btn">Обычная кнопка</button>
<button class="btn danger">Опасная(красная) кнопка</button>
<button class="btn success">Успешная(зелёная) кнопка</button>
<button class="btn main">Главная кнопка</button>
```

## Инпуты
```html
<input type="text" class="input" placeholder="Текстовый инпут">
<input type="file" class="input">
<input type="text" class="input validation" required placeholder="Текстовое поле с валидатором">
<select class="select">
    <option value="1">Селект меню</option>
</select>
```

## Полоса прокрутки
```html
<html class="new-scrollbar">
    ...
</html>
```