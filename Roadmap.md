- [ ] Implement methods for Buffer, typed arrays etc.
- [ ] Implement methods for check instance.
- [ ] Implement "or" methods. Example:
```javascript
       var assert = require('useful-assert');

       function foo(v) {
         assert.or(assert.str, assert.num, v); // throws AssertionError, if v is not string or number
       }
```
