A discriminated union is arguable the most useful XDR data structure, and also the hardest to understand. An XDR union consists of a 'discriminator' as well as a set of implied values.  

The discriminant is used to determine which of those values the union represents.  It is only allocated four bytes - it can only be an integer, unsigned integer, boolean or an enum. 

The available value options are sometimes called "arms"; they can consist of any XDR data type. 

To implement a union, create a class that implements the `StageRightLabs\PhpXdr\Interfaces\XdrUnion` interface.  This interface has eight methods: 

- `getXdrDiscriminator(): mixed`: Return the value of the discriminant. 
- `static function getXdrDiscriminatorType(): string`: Return a string that represents the type of discriminant: `XDR::INT`, `XDR::UINT`, `XDR::BOOL`, or `XDR::ENUM`. 
- `isValidXdrDiscriminator(int $discriminator): bool`:  Determine whether or not a given value is a valid discriminator possibility.
- `getXdrValue(): mixed`: Return the implied value of the union, aka the selected arm.
- `getXdrValueType(): string`: A string that represents the data type of the implied value.   This can either be one of the primitive constants, or the name of a custom class that implements an XDR interface.
- `getXdrValueLength(): ?int`:  If the implied value type requires a specified length, return that here.  Otherwise return null.
- `static function newFromXdr($discriminator): static`:  Create a new instance of the class. The decoded discriminator value is the only provided parameter. 
- `setValueFromXdr($discriminator, $value)`:  Set the implied value of the union after a class instance has been instantiated.

The spec requires that the implied value of union must be a known ARM, otherwise the data structure is invalid and won't translate. It is possible to have a default value for a union but this is the responsibility of the implementing class.

For example:

```php
use StageRightLabs\PhpXdr\XDR;
use StageRightLabs\PhpXdr\Interfaces\XdrUnion;

class NameOrNumber implements XdrUnion
{
    public function getXdrDiscriminator(): mixed
    {
        return $this->type;
    }

    public static function getXdrDiscriminatorType(): string
    {
        return XDR::INT;
    }

    public function isValidXdrDiscriminator(int $discriminator): bool
    {
        return in_array($discriminator, array_keys($this->union));
    }

    public function getXdrValue(): mixed
    {
        return $this->getValue();
    }

    public function getXdrValueType(): string
    {
        if (array_key_exists($this->type, $this->union)) {
            return $this->union[$this->type];
        }

        return $this->union[self::DEFAULT];
    }

    public function getXdrValueLength(): ?int
    {
        return null;
    }

    public static function newFromXdr($discriminator): static
    {
        return new static($discriminator);
    }

    public function setValueFromXdr($discriminator, $value)
    {
        $this->setValue($discriminator, $value);
    }

    // The methods below are not required by the interface

    const DEFAULT = 20;

    protected $union = [
        10 => XDR::STRING,
        20 => XDR::INT,
    ];

    protected $arms = [
        XDR::STRING => null,
        XDR::INT => null,
    ];
    
    public function __construct(public ?int $type)
    {
        $this->type = $type ?? self::DEFAULT;
    }

    public function setValue($type, $value): void
    {
        if ($this->isValidXdrDiscriminator($discriminator)) {
            $this->type = $type;
            $this->arms[$this->union[$this->type]] = $value;
        }
    }

    public function getValue(): mixed
    {
        return $this->arms[$this->union[$this->type]];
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
