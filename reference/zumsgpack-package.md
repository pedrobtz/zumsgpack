# zumsgpack: Deterministic and Secure MessagePack Encoding and Decoding

Encodes R values as MessagePack, the binary serialization format of
Furuhashi (2013) "MessagePack specification"
<https://github.com/msgpack/msgpack/blob/master/spec.md>, and decodes
MessagePack into ordinary R vectors and lists. Decoding checks the whole
input against configurable depth, size and item limits before any R
object is built, so untrusted input from network peers cannot drive
large allocations. Encoding is deterministic: identical R objects always
produce identical bytes. Timestamps convert to and from POSIXct, and
extension types can be given meaning by user handlers.

## Scope

zumsgpack reads and writes MessagePack as its current specification
defines it, and leaves out:

- a text notation: MessagePack has none, and zumsgpack does not invent
  one;

- the pre-2013 `raw` type, which meant text and bytes alike: every `str`
  is read as text and must be valid UTF-8, and bytes are `bin`;

- a schema language;

- a canonical form: the specification defines none, so the rules under
  "Deterministic encoding" in
  [`msgpack_encode()`](https://pedrobtz.github.io/zumsgpack/reference/msgpack_encode.md)
  are zumsgpack's own, and another decoder is not entitled to expect
  them.

## See also

Useful links:

- <https://github.com/pedrobtz/zumsgpack>

- <https://pedrobtz.github.io/zumsgpack/>

- Report bugs at <https://github.com/pedrobtz/zumsgpack/issues>

## Author

**Maintainer**: Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]

Authors:

- Pedro Baltazar <pedrobtz@gmail.com> \[copyright holder\]
