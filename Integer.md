An XDR integer is a signed integer between -2147483648 and 2147483647.

You can encode an integer value like so:

```php
use StageRightLabs\PhpXdr\XDR;

// Encode
$xdr = XDR::fresh()->write(42, XDR::INT);
```
To retrieve an integer value from the XDR buffer, you can decode it like so: 


```php
use StageRightLabs\PhpXdr\XDR;
$xdr = XDR::fresh()->write(42, XDR::INT);

// Decode
$int = $xdr->read(XDR::INT); // 42
```
