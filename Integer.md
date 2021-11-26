An XDR integer is a signed integer between -2147483648 and 2147483647.

You can encode an integer value like so:

```php
use StageRightLabs\PhpXdr\XDR;

// Encode
$xdr = XDR::fresh()->write(42, XDR::INT);
```


