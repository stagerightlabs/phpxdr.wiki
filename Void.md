A void represents null or an empty value. It is useful for certain edge cases that arise when creating composite data structures. 

To encode a void: 

```php
use StageRightLabs\PhpXdr\XDR;

$xdr = XDR::fresh()->write(XDR::VOID);
```

To decode a void: 

```php
use StageRightLabs\PhpXdr\XDR;
$xdr = XDR::fresh()->write(XDR::VOID);

$void = $xdr->read(XDR::VOID);
empty($void); // true
```