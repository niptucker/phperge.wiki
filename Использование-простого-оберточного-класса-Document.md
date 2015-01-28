Все что нужно: 
* создать экземпляр класса Document, 
* заполнить поля значениями и 
* получить содержимое файла ПДФ с помощью метода getPDFContent:



    <?php

    // Подключаем скрипт автозагрузки классов (создается Композером)
    require '../vendor/autoload.php';

    // Загружаем массив с адресом сервера Verge вида
    // array("url" => "<address to Verge/Writer>")
    $connection = require 'connection.php';

    // Создаем экземпляр класса Document, первый аргумент - идентификатор шаблона с сервера Verge, второй параметр - массив опций подключения
    $doc = new \PHPerge\Document("sample", $connection);

    // Задаем значения полей
    // 'QUICKLY' - это название строкового пользовательского поля из шаблона
    $doc->setField("QUICKLY", "непосредственно");

    // 'CAN' - это название пользовательского поля, значение которого будет выбрано в зависимости от переданного значения
    $doc->setField("CAN", "0");

    // 'PIC' - это название картинки
    $doc->setImage("PIC", base64_encode(file_get_contents("pic.jpg")));

    // Задаем таблицу
    // 'TABLE' - название таблицы
    // 'TYPE', 'NAME', 'DESCRIPTION' and 'VALUES' - это названия полей таблицы
    $doc->setTable("TABLE", array(
                array("CELLVAL1"    => "Тип 1"
                    , "CELLVAL2"    => "Имя 1"
                    , "CELLVAL3"    => "Описание 1"
                    , "CELLVAL4"    => "Значения 1"),
                array("CELLVAL1"    => "Тип два"
                    , "CELLVAL2"    => "Имя два"
                    , "CELLVAL3"    => "Описание два"
                    , "CELLVAL4"    => "Значения два"),
                array("CELLVAL1"    => "Тип 3"
                    , "CELLVAL2"    => "Имя 3"
                    , "CELLVAL3"    => "Описание 3"
                    , "CELLVAL4"    => "Значения 3"),
            ));

    // Это вывод файла в браузер
    header("Content-Type: application/pdf");

    // Это сохранение ПДФ как файла
    // header("Content-Disposition: attachment; filename=Ля-ля-ля.pdf");

    // Запрос и вывод содержимого файла
    echo $doc->getPDFContent();
