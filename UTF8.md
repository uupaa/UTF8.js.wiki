## API

```js
var UTF8 = {
    "fromString":   UTF8_fromString,   // UTF8.fromString(source:String):UTF8String
    "toString":     UTF8_toString,     // UTF8.toString(source:UTF8String = undefined):String
    "encode":       UTF8_encode,       // UTF8.encode(source:Uint8Array|Uint16Array|Uint32Array|String):Uint8Array
    "decode":       UTF8_decode,       // UTF8.decode(source:Uint8Array, toString:Boolean = false):Uint32Array|String
};
```

## UTF8.fromString

UTF8.fromString(source:String):UTF8String は String を UTF8String に変換します。

## UTF8.toString

UTF8.toString(source:UTF8String = undefined):String は UTF8String を String に変換します。

## UTF8.encode

UTF8.encode(source:Uint8Array|Uint16Array|Uint32Array|String):Uint8Array は TypedArray を UTF8Array に変換します。

## UTF8.decode

UTF8.decode(source:Uint8Array, toString:Boolean = false):Uint32Array|String は Uint8Array を Uint32Array または String に変換します

