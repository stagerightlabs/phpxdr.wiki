A discriminated union is arguable the most useful XDR data structure, and perhaps also the hardest to understand. An XDR union consists of a 'discriminator' and a value.  

The discriminant is used to determine the value type.  With only four bytes it can only be an integer, unsigned integer, boolean or an enum. 

The union value can be of any XDR type. It is the responsibility of the user to determine the type based on the value of the discriminant. The options are sometimes referred to as 'arms'.

To define a union, create a class that implements the `StageRightLabs\PhpXdr\Interfaces\XdrUnion` interface.  This interface has seven methods: 

- `getXdrDiscriminator(): int|bool|XdrEnum`: Return the value of the discriminant. 
- `static function getXdrDiscriminatorType(): string`: Return a string that represents the type of discriminant: `XDR::INT`, `XDR::UINT`, `XDR::BOOL`, or the name of a class that implements the `XdrEnum` interface. 
- `getXdrValue(): mixed`: Return the value of the union.
- `getXdrValueType(): string`: A string that represents the data type of the implied value, aka the selected arm.  This can either be one of the primitive constants, or the name of a custom class that implements an XDR interface.
- `getXdrValueLength(): ?int`:  If the value type requires a specified length return that here.  Otherwise return null.
- `static newFromXdr(int|bool|XdrEnum $discriminator): static`:  Create a new instance of the class. The decoded discriminator value is the only provided parameter. 
- `setValueFromXdr(int|bool|XdrEnum $discriminator, mixed $value): void`:  Set the value of the union after a class instance has been instantiated.

The spec requires that the value type must be a known arm, otherwise the data structure is invalid and won't translate. It is possible to have a default value type for a union but this is the responsibility of the implementing class.

For example:

```php
use StageRightLabs\PhpXdr\XDR;
use StageRightLabs\PhpXdr\Interfaces\XdrUnion;

class NameOrNumber implements XdrUnion
{
    public function getXdrDiscriminator(): int|bool|XdrEnum
    {
        return $this->type;
    }

    public static function getXdrDiscriminatorType(): string
    {
        return XDR::INT;
    }

    public function getXdrValue(): mixed
    {
        return $this->getValue();
    }

    public function getXdrValueType(): string
    {
        if (array_key_exists($this->type, $this->union)) {
            return $this->arms[$this->type];
        }

        return $this->arms[self::DEFAULT];
    }

    public function getXdrValueLength(): ?int
    {
        return null;
    }

    public static function newFromXdr(int|bool|XdrEnum $discriminator): static
    {
        return new static($discriminator);
    }

    public function setValueFromXdr(int|bool|XdrEnum $discriminator, mixed $value)
    {
        $this->setValue($discriminator, $value);
    }

    // The methods below are not required by the interface

    const DEFAULT = 20;

    protected $arms = [
        10 => XDR::STRING,
        20 => XDR::INT,
    ];
    
    public function __construct(public ?int $type = null, protected ?mixed $value = null)
    {
        $this->type = $type ?? self::DEFAULT;
        $this->value = $value;
    }

    public function setValue($type, $value): void
    {
        $this->type = $type;
        $this->value = $value;
    }

    public function getValue(): mixed
    {
        return $this->value;
    }
}
```

To encode a union:

```php 
use StageRightLabs\PhpXdr\XDR;

$union = new NameOrNumber;
$union->setValue(20, 42)
$xdr = XDR::fresh()->write($union, XDR::UNION);
```

To decode a union:

```php
use StageRightLabs\PhpXdr\XDR;

$union = $xdr->read(XDR::UNION, NameOrNumber::class);
$union->getValue(); // 42
```
