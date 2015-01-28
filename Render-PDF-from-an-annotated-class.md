Example:

1. Create a class with annotations

<?php

namespace PHPerge\Examples;

use PHPerge\Annotations as PHPerge;

/**
 * Шаблонный шаблон
 *
 * @PHPerge\Id("sample")
 * @PHPerge\Description("Шаблонный шаблон")
 */
class Sample extends \PHPerge\BasicTemplate {

    /**
     * Обязательное строковое поле
     * Синоним к слову «быстро»
     *
     * @var string
     *
     * @PHPerge\Description("Синоним к слову «быстро»")
     * @PHPerge\String("quickly")
     */
    protected $quickly;

    /**
     * Строковое поле, значение которого может быть неопределено
     *
     * @var string
     *
     * @PHPerge\Description("Проверка опциональной строки")
     * @PHPerge\Optional("")
     * @PHPerge\String("optional_string")
     */
    protected $optionalString;

    /**
     * Необязательное строковое поле со значением по умолчанию
     *
     * @var string
     *
     * @PHPerge\Description("Проверка опциональной строки")
     * @PHPerge\Optional("значение по умолчанию")
     * @PHPerge\String("default_string")
     */
    protected $defaultString;



    const CAN_MAY  = "0";
    const CAN_NEED = "1";
    const CAN_WANT = "2";

    /**
     * Перечисление (поле с выбором из карты значений; обязательное)
     * Синоним к слову «нужно»
     *
     * @var Enum
     *
     * @PHPerge\Description("Синоним к слову «нужно»")
     * @PHPerge\Enum("can")
     *
     * @PHPerge\Values({
     *     self::CAN_MAY  = "можно",
     *     self::CAN_NEED = "нужно",
     *     self::CAN_WANT = "хочется"
     * })
     */
    protected $can;


    const OPTIONAL_ENUM_ZERO = "0";
    const OPTIONAL_ENUM_FIRST   = "1";
    const OPTIONAL_ENUM_SECOND  = "2";

    /**
     * Необязательное перечисление
     * Проверка опционального поля
     *
     * @var Enum
     *
     * @PHPerge\Description("Проверка опционального поля")
     * @PHPerge\Enum("optional_enum")
     * @PHPerge\Optional(self::OPTIONAL_ENUM_SECOND)
     * @PHPerge\Values({
     *     self::OPTIONAL_ENUM_ZERO    = "значение",
     *     self::OPTIONAL_ENUM_FIRST   = "заданное значение",
     *     self::OPTIONAL_ENUM_SECOND  = "еще одно заданное значение"
     * })
     */
    protected $optionalEnum;


    const DEFAULT_ENUM_DEFAULT = "0";
    const DEFAULT_ENUM_FIRST   = "1";
    const DEFAULT_ENUM_SECOND  = "2";

    /**
     * Проверка опционального поля (со значением по умолчанию)
     *
     * @var Enum
     * @PHPerge\Optional(self::DEFAULT_ENUM_DEFAULT)
     * @PHPerge\Description("Проверка опционального поля")
     * @PHPerge\Enum("default_enum")
     *
     * @PHPerge\Values({
     *     self::DEFAULT_ENUM_DEFAULT = "значение по умолчанию",
     *     self::DEFAULT_ENUM_FIRST   = "заданное значение",
     *     self::DEFAULT_ENUM_SECOND  = "еще одно заданное значение"
     * })
     */
    protected $defaultEnum;

    /**
     * @var Image
     *
     * @PHPerge\Description("Картинка для проверки")
     * @PHPerge\Image("pic")
     */
    protected $pic;

    /**
     * Таблица для примера
     *
     * @var array
     *
     * @PHPerge\Table(id="table", rowClass="PHPerge\Examples\SampleTableRow")
     */
    protected $table;


    /**
     * Gets the Синоним к слову «быстро».
     *
     * @return string
     */
    public function getQuickly()
    {
        return $this->quickly;
    }

    /**
     * Sets the Синоним к слову «быстро».
     *
     * @param string $quickly the quickly
     *
     * @return self
     */
    public function setQuickly($quickly)
    {
        $this->quickly = $quickly;

        return $this;
    }

    /**
     * Gets the Синоним к слову «быстро».
     *
     * @return string
     */
    public function getCan()
    {
        return $this->can;
    }

    /**
     * Sets the Синоним к слову «быстро».
     *
     * @param string $can the can
     *
     * @return self
     */
    public function setCan($can)
    {
        $this->can = $can;

        return $this;
    }

    /**
     * Gets the Синоним к слову «быстро».
     *
     * @return string
     */
    public function getPic()
    {
        return $this->pic;
    }

    /**
     * Sets the Синоним к слову «быстро».
     *
     * @param string $pic the pic
     *
     * @return self
     */
    public function setPic($pic)
    {
        $this->pic = $pic;

        return $this;
    }

    /**
     * Gets the Таблица для примера.
     *
     * @return array
     */
    public function getTable()
    {
        return $this->table;
    }

    /**
     * Sets the Таблица для примера.
     *
     * @param array $table the table
     *
     * @return self
     */
    public function setTable(array $table)
    {
        $this->table = $table;

        return $this;
    }

}

2. Create an instance of this class and fill the class properties:
<?php

use PHPerge\Examples\Sample;
use PHPerge\Examples\SampleTableRow;

// Usage

// install via composer
// bootstrap with vendor/autoload.php
require '../vendor/autoload.php';
// require '../bootstrap.php';

// require connection options with format:
// array("url" => "<address to Verge/Writer>")
$connection = require 'connection.php';


$sample = (new Sample())
    ->setQuickly("неожиданно быстро")
    ->setCan(Sample::CAN_WANT)
    ->setPic(__DIR__ . "/pic.jpg")
    ->setTable(array(
        (new SampleTableRow())
            ->setCellval1("val1-1")
            ->setCellval2("val1-2")
            ->setCellval3("val1-3")
            ->setCellval4("val1-4"),
        (new SampleTableRow())
            ->setCellval1("val2-1")
            ->setCellval2("val2-2")
            ->setCellval3("val2-3")
            ->setCellval4("val2-4"),
        (new SampleTableRow())
            ->setCellval1("val3-1")
            ->setCellval2("val3-2")
            ->setCellval3("val3-3")
            ->setCellval4("val3-4"),
        ));

3. Call render method with $connection array

header("Content-Type: application/pdf");
echo $sample->render($connection);

