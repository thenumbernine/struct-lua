[![BuyMeACoffee](https://img.shields.io/badge/BuyMeA-Coffee-tan.svg)](https://buymeacoffee.com/thenumbernine)<br>

# Struct Class in LuaJIT

Example:
```
local struct = require 'struct'
local Foo_t = struct{
	name = 'Foo_t',
	fields = {
		{exampleField = 'fieldCType'},
	},
	-- optional: add any metatable index functions:
	metatable = function(m)
		function m:bar()
			print('Foo:bar '..self.exampleField)
		end
	end,
}
```

This automatically creates the field and calls ffi.cdef
