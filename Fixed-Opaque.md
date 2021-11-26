An 'opaque' encoding allows you to pass bytes directly into an XDR buffer without having to interpret them.  A fixed length opaque allows you to allocate a known number of bytes for the value. 

To encode a fixed length opaque value: 

```php
use StageRightLabs\PhpXdr\XDR;

// Encode
$xdr = XDR::fresh()->write(hex2bin('12345678'), XDR::OPAQUE_FIXED, 4);
// Note that we are specifying that we want to use 4 bytes to store this value. 
```

To decode a fixed length opaque value: 

```php
use StageRightLabs\PhpXdr\XDR;
$xdr = XDR::fresh()->write(hex2bin('12345678'), XDR::OPAQUE_FIXED, 4);

// Decode
$opaque = $xdr->read(XDR::OPAQUE_FIXED, length: 4);
$opaque == hex2bin('12345678'); // true
```
