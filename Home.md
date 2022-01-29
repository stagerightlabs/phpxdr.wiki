### Overview

XDR, or External Data Representation, is a system for representing data structures as bytes for transmission between systems. The [RFC 4506](https://datatracker.ietf.org/doc/html/rfc4506.html) spec defines a handful of data types that can be encoded and decoded as XDR.  These data types are very flexible and can be used to compose larger complex data structures that still adhere to the spec. 

XDR is convenient because it can transmit a large amout of information in a relatively small collection of bytes.  However, the downside is that the sender and the receiver must agree the structure of interpretation ahead of time.  

This package provides tools for reading and writing XDR data types in PHP.  It offers a set of interfaces that can be used to allow your custom classes to be treated as XDR data types. 

Data Types
* [Integer](integer)
* [Unsigned Integer](unsigned-integer)
* [Enumeration](enumeration)
* [Boolean](boolean)
* [Hyper Integer / Hyper Unsigned Integer](hyper)
* [Floating Point](float)
* [Double Precision Floating Point](double)
* [Fixed Length Opaque Data](fixed-length-opaque)
* [Variable Length Opaque Data](variable-length-opaque)
* [String](string)
* [Fixed Length Array](fixed-length-array)
* [Variable Length Array](variable-length-array)
* [Structure](structure)
* [Discriminated Union](discriminated-union)
* [Void](void)
* [Optional Data](optional-data) 

The only data type in the spec that has not been implemented is Quadruple Precision Floating Point. However, if you would like to use this type in your project you can still do that with careful use of the tools provided. 

### Typedefs

A [typedef](typedef) is not a data type itself, but rather a means for creating custom data types from existing primitives. This is a common practice in strongly typed languages.  For our purposes it is also a very easy way to create custom data types that can be interpreted as XDR. 

### Exceptions

When reading or writing certain data types some validation will be performed.  If that validation fails an exception will be thrown, either an `InvalidArgumentException` or an `UnexpectedValueException`.  It may be beneficial to wrap your XDR calls in a try/catch block, depending on what you are doing. 

### An important note about numerical limitations in PHP

The nature of the PHP language is such that there are some inherent limitations in place when handling large numbers.   Internally, PHP stores all integers as signed, and the largest signed integer available to you will be dependent on the platform you are running on.  To get around this you can either handle the raw binary values directly or you can make use of a package like [brick/math](https://github.com/brick/math) that does this for you and provides a methodology for performing numerical operations that exceed the limitations of integers in PHP. 

From [the PHP manual](https://www.php.net/manual/en/language.types.integer.php):

> PHP does not support unsigned integers. Integer size can be determined using the constant PHP_INT_SIZE, and maximum value using the constant PHP_INT_MAX since PHP 4.4.0 and PHP 5.0.5.

> 64-bit platforms usually have a maximum value of about 9E18, except on Windows prior to PHP 7, where it was always 32 bit.

Due to limitations of the language it is not possible for this package to determine if you are attempting to encode an integer value that exceeds the applicable bounds. By default PHP will automatically convert the number into a float.  If you attempt to cast it to an int, the value will wrap around: `PHP_INT_MAX` + 1 = `PHP_INT_MIN`. 

This package provides a [reference implementation](https://github.com/stagerightlabs/phpxdr/blob/df2ec11aa32ed44ca3c708b23766b4789e4f0993/tests/TypeDefTest.php) of a Brick/Math `BigInteger` class that can be interpreted as XDR.