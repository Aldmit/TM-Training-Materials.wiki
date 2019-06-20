# Слайдер на HTML+CSS
### HTML
```
<section class="b-gallery">
	<h1 class="b-gallery__header">Gallery</h1>
	<div class="b-slider">
		<input type="radio" id="btn-1" name="toggle" checked>
		<input type="radio" id="btn-2" name="toggle">
		<input type="radio" id="btn-3" name="toggle">
		<div class="b-slider-inner">
			<div class="b-slider-inner__slides">
				<img src="./image/background_01.jpg" alt="Подпись">
				<img src="./image/background_02.jpg" alt="Подпись">
				<img src="./image/background_03.jpg" alt="Подпись">
			</div>     
		</div>
		<div class="b-slider-controls">
			<label for="btn-1">1</label>
			<label for="btn-2">2</label>
			<label for="btn-3">3</label>
		</div>
	</div>
</section>
```
### CSS
```
.b-gallery { // Основной блок
  display: flex;
  justify-content: center;
}
.b-gallery__header { // Заголовок галлереи
  position: absolute;
  z-index: 1;
}
.b-slider { position: relative;} // Оболочка слайдера
.b-slider input[type="radio"] { display: none;} // Сокрытие кнопок
.b-slider-inner {overflow: hidden;} // Внешний контейнер с картинками
.b-slider-inner__slides { // Внутренний контейнер с картинками
  transition: transform 1s ease; 
  width: 500%;                 // 100% * количество изображений
}      
.b-slider-inner__slides img { // Картинки
  position: relative;
  width: 980px; height: 980px; // Размеры изображения
  float: left;
}
.b-slider-controls { // Контейнер с контроллерами
  position: relative;
  text-align: center;
}
.b-slider-controls label { // Контроллеры
  display: inline-block;
  width: 50px; height: 50px;
  cursor: pointer;
  transition: transform 1s ease;
}
#btn-1:checked ~ .b-slider-controls label[for="btn-1"],
#btn-2:checked ~ .b-slider-controls label[for="btn-2"],
#btn-3:checked ~ .b-slider-controls label[for="btn-3"] { // Изменение контроллеров при выделении
  background-color: #faf9eb;
  border: 2px solid #3d2d3a;
  color: #3d2d3a;
}
// Сдвиг внутреннего контейнера по X 
#btn-1:checked ~ .b-slider-inner .b-slider-inner__slides { transform: translate(0px);}
#btn-2:checked ~ .b-slider-inner .b-slider-inner__slides { transform: translate(-980px);}
#btn-3:checked ~ .b-slider-inner .b-slider-inner__slides { transform: translate(-1960px);}
```
# AJAX
### PHP
```
	$('#button').on('click', function(e){ // При событии
		var form_data = new FormData(); // Создаём объект данных
		
		form_data.append('ключ', значение); // Добавляем данные в объект данных
		
		// Отсылаем информацию в обработчик
		$.ajax({
			method: "POST", // Метод ( type: "POST",)
			url: "../search_handler.php", // Принимающий файл
			data: form_data, // Объект, которым кидаемся (Данные)
			contentType: false, // Отключаем стандартную кодировку при отправке
			processData: false, // Указываем на то, что нам не нужна конвертация в какой-то формат
			success: function(data){ // В случае успешного получения данных
				if(data) { console.log("Успех!"); }
			}
		});
	}); 
```
