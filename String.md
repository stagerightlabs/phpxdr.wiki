A string is really just a collection of bytes, which makes it very easy to convert to XDR. The methodology for conversion is similar to variable length opaque values. The spec limits strings to 4294967295 bytes in length.

To encode a string: 

```php
use StageRightLabs\PhpXdr\XDR;

// Encode
$xdr = XDR::fresh()->write('foobar', XDR::STRING);
```

To decode a string: 

```php
use StageRightLabs\PhpXdr\XDR;
$xdr = XDR::fresh()->write('foobar', XDR::STRING);

// Decode
$string = $xdr->read(XDR::STRING); // 'foobar'
```
