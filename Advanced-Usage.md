# Advanced Usage
Now that you've gone through the quickstart tutorial, here is a more fleshed out guide on the details of this library.

## Constraints & Limitations
### Unsigned Integers
The user must be aware that Fortran does not support unsigned integers, while MessagePack uses them routinely in its specification. This library has utilities to deal with them, but in specific circumstances the user must deal with them on their own. See the Integer Format Family for more info on this.

The binary & extension format family store values with the signed `byte` type, whereas they are truly unsigned.

## ?