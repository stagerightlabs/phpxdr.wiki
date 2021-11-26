An XDR floating point number is encoded into four bytes using the [IEEE standard](https://en.wikipedia.org/wiki/IEEE_754#Representation_and_encoding_in_memory) for single precision floating point numbers. 

To encode a single precision floating point number:

```php
use StageRightLabs\PhpXdr\XDR;

// Encode
$xdr = XDR::fresh()->write(3.1425, XDR::FLOAT);
```

To decode a single precision floating point number:

```php
use StageRightLabs\PhpXdr\XDR;
$xdr = XDR::fresh()->write(3.1415, XDR::FLOAT);

// Decode
$float = $xdr->read(XDR::FLOAT); // ~3.1415
```

NB:  It is likely that you will run into precision errors when decoding floating point values: https://floating-point-gui.de/errors/comparison/
