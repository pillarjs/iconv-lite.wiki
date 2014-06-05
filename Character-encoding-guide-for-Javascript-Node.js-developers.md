# TL;DR
 
 * Read [Joel Spolsky's Guide to Unicode and Character Sets](http://www.joelonsoftware.com/articles/Unicode.html).
 * All external resources (files, http pages, etc) are **byte sequences**, and are naturally represented in Node.js program as `Buffer`s or `Stream`s of `Buffer`s.
 * When you **read** from external resource and want to operate on strings:
   * Know the character encoding of the external resource. It's a metadata. In general, you cannot deduce it from the byte sequence itself.
   * Make sure you provide original `Buffer`-s as input to decoder, as well as the correct encoding name.
   * If you have strings at some place in your program, then decoding *already happened* before, probably using default encoding 'utf-8'. You cannot convert it to another encoding on this stage. You need to get the original `Buffer`s, `concat()`enate them if needed, and pass it to decoder. [See more details](https://github.com/ashtuchkin/iconv-lite/wiki/Use-Buffers-when-decoding).
   * It is tricky to convert encodings when you get data in chunks. Use Streaming API.
 * When you **write** to external resource:
   * Decide which encoding you want to use. Most useful is utf-8, this is the default in Node.
   * Use Streaming API if you work with streams.
   * If you don't encode strings yourself, then Node.js will do that for you, with default encoding.
 * Javascript strings are stored in memory as [UTF-16](http://en.wikipedia.org/wiki/UTF-16) encoding.
   * If you work with Chinese ideographs or rare characters outside [Basic Multilingual Plane](http://en.wikipedia.org/wiki/Basic_Multilingual_Plane), be sure to familiarize yourself with Surrogate pairs. They can be a pain to work with.

## More references

[Unicode and Character Sets Guide](http://www.joelonsoftware.com/articles/Unicode.html) by Joel Spolsky  
http://kunststube.net/encoding/