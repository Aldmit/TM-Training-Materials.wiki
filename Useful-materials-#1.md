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
# AJAX + CONNECT DB
### HTML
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
### PHP
```
	// Открытие соединения с БД
	$conn = mysqli_connect("адрес сервера (localhost)", "имя пользователя", "пароль")
		or die("Нет соединения: " . mysqli_error());
		
	mysqli_select_db($conn ,"название базы данных");
	
	// Если есть ошибка, то выводим, иначе работаем дальше
	if ($mysqli->connect_error)	return die('Ошибка : ('. $mysqli->connect_errno .')'. $mysqli->connect_error);
	else{
		// Добавление записей в таблицу
			$sql = "INSERT INTO `wp_rating_manager` (`level`) VALUES ('$mass[0]')";
			$arr = mysqli_query($conn, $sql) or die("Ошибка " . mysqli_error($conn));
		}
	}
	// Закрытие соединения
	mysqli_close($conn);
```
# MIME
### PHP-обработчик
```
	function sendMessage($data){ // Функция MIME
		// формирование переменных для функции mail()
		$to = "aldmitwork@yandex.ru"; // Адрес получателя
		$from = 'Yansex@webmaser.ru'; // Адрес отправителя
		$subject = "Заполнена контактная форма с ".$_SERVER['HTTP_REFERER']."Название формы "; // Заголовок письма
		$boundary = md5(date('r', time())); // формирование разделителя разделов
		$filesize = ''; // Понадобится для определения размера файла
		$headers = "MIME-Version: 1.0\r\n"; // формирование служебной информации для разметки MIME
		$headers .= "From: " . $from . "\r\n"; // Формирование адреса отправителя
		$headers .= "Reply-To: " . $from . "\r\n"; 
		$headers .= "Content-Type: multipart/mixed; boundary=\"$boundary\"\r\n"; // Определение типа контента
		/*
			Разметка разделов по MIME:
				Так задаётся тип раздела (Content-Type: multipart/mixed;)
				Так показывается вложенность разделов (boundary=\"$boundary\")
				Так разделы разграничиваются (--$boundary)
				Так происходит закрытие формирования сообщения (--$boundary--")
				Доп. информацию искать по запросам "Письма на MIME"
		*/
		$message="
			Content-Type: multipart/mixed; boundary=\"$boundary\" 
			--$boundary
			Заявка на Грин карту:
			Территория покрытия: ".$data." 
			--$boundary--";
		if(mail($to, $subject, $message, $headers)){
			//	header(''); // Тут можно указать адрес перенаправления
			echo "Ваше сообщение отправлено успешно";
		}else{
			echo "Ваше сообщение не отправлено";
		}
	}
```