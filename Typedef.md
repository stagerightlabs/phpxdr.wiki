The XDR spec allows us to define new types based on existing primitives, or even complex composites. Given that PHP is not a strongly typed language this is not a common need, though we can accomplish a simulacrum with class inheritance and interfaces. 

As it turns out, this is also a very beneficial way to allow a lot of flexibility when you want to interpret a custom class or data transfer object as XDR. 

You can define your own XDR data type by creating a class that implements the `StageRightLabs\PhpXdr\Interfaces\XdrTypedef` interface. This interface has two methods:

- `toXdr(XDR &$xdr): void`: Append the XDR representation of your class to the referenced XDR buffer.
- `static newFromXdr(XDR &$xdr): static`: Read the XDR for your data type from the referenced XDR buffer and return a new instance of your class. 

When creating custom types it is your responsibility to ensure that the bytes are written in the correct order.  The spec prefers that the most significant byte be written first and the least significant byte be written last (aka [big endianness](https://en.wikipedia.org/wiki/Endianness)). It also requires that data be written in chunks of bytes that are divisible by four. Beyond that, you can interpret the bytes any way you would like. 

Imagine that we might want to create a version of a `Brick/Math` big integer that can be interpreted as XDR:

```php
use Brick\Math\BigInteger;
use StageRightLabs\PhpXdr\XDR;
use StageRightLabs\PhpXdr\Interfaces\XdrTypedef;

class Int256 implements XdrTypedef
{
    public function toXdr(XDR &$xdr): void
    {
        $pad = $this->bigInteger->getSign() === 1 ? chr(0) : chr(255);
        $bytes = XDR::pad($this->toBytes(), 32, $pad, STR_PAD_LEFT);
        $xdr->write($bytes, XDR::OPAQUE_FIXED, 32);
    }

    public static function newFromXdr(XDR &$xdr): static
    {
        return self::fromBytes($xdr->read(XDR::OPAQUE_FIXED, length: 32));
    }

    // The methods below are not required by the interface

    protected $bigInteger;

    protected function __construct($bigInteger)
    {
        $this->bigInteger = $bigInteger;
    }

    public static function of($value): static
    {
        return new static(BigInteger::of($value));
    }

    public static function fromBytes(string $value, bool $signed = true): static
    {
        return new static(BigInteger::fromBytes($value, true));
    }

    public function toBytes($signed = true): string
    {
        return $this->bigInteger->toBytes($signed);
    }

    public function getBitLength(): int
    {
        return $this->bigInteger->getBitLength();
    }

    public function toBase(int $base): string
    {
        return $this->bigInteger->toBase($base);
    }
}
```

Note how we do some legwork to determine how to pad the value to fit 32 bytes.  This keeps us in line with the byte storage requirements.  If you write an opaque value that has a length not divisible by four the extra padding will be applied automatically.  By applying the padding here we can control how the padding works. 

To encode a custom type:

```php
$bigInt = Int256::of('3402823669209384634633746074317682114570');
$xdr = XDR::fresh()->write($bigInt);
```

To decode a custom type:

```php
$bigInt = $xdr->read(Int256::class);
```