- [ ] Implement methods for Buffer, typed arrays etc.
- [X] Implement isParent method.
- [ ] WeakMap and WeakSet.
- [X] Implement "true" method(true value evaluates like Python bool).
- [X] Implement "any" methods. Example:
```javascript
       var assert = require('useful-assert');

       function foo(v) {
         // throws AssertionError, if v is not string or number
         assert.any(assert.str, assert.num, v);
       }
```
- [X] Implement methods for optional parameters. Example:
```javascript
       var assert = require('useful-assert');

       function foo(v) {
         // Check that v is string or undefined. In other case- throws AssertionError
         assert.ostr(assert.str, assert.undef, v);
       }
```
- [ ] Implement pretty print for tested values in assertions error messages.
- [ ] Implement assert.array.type method, that assert all elements of array have a certain type.  
Also, there must be available "none" sub-method.
- [X ] Implement assert.bool method.