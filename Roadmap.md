- [ ] Implement methods for Buffer, typed arrays etc.
- [ ] Implement methods for check instance.
- [ ] WeakMap and WeakSet.
- [ ] Implement "true" method(true value evaluates like Python bool).
- [ ] Implement "or" methods. Example:
```javascript
       var assert = require('useful-assert');

       function foo(v) {
         // throws AssertionError, if v is not string or number
         assert.or(assert.str, assert.num, v);
       }
```
- [ ] Implement assert.undefined. Example:
```javascript
       var assert = require('useful-assert');

       function foo(v) {
         // Check that v is string or undefined. In other case- throws AssertionError
         assert.or(assert.str, assert.undef, v);
       }
```
- [ ] Implement pretty print for tested values in assertions error messages.