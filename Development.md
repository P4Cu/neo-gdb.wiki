# API

## Remote API
Please read first neovim `:help msgpack-rpc`.

To generate all possible rpc-api calls use `:new|put =map(api_info().functions, 'v:val.name')`.

For the python API look at the [https://github.com/neovim/python-client](python-client). I highly recommend to look at the tests as they show what could be achieved without going much into detail. There's also a neovim help page `:help if_pyth.txt`.

## GDB interface
https://sourceware.org/gdb/onlinedocs/gdb/

## Known issue

Call is not thread-safe
>Traceback (most recent call last):
>  File "<stdin>", line 1, in <module>
>  File "/usr/local/lib/python3.4/dist-packages/neovim/api/nvim.py", line 209, in eval
>    return self.request('vim_eval', string, **kwargs)
>  File "/usr/local/lib/python3.4/dist-packages/neovim/api/nvim.py", line 129, in request
>    res = self._session.request(name, *args, **kwargs)
>  File "/usr/local/lib/python3.4/dist-packages/neovim/msgpack_rpc/session.py", line 89, in request
>    v = self._yielding_request(method, args)
>  File "/usr/local/lib/python3.4/dist-packages/neovim/msgpack_rpc/session.py", line 154, in _yielding_request
>    return parent.switch()
>AttributeError: 'NoneType' object has no attribute 'switch'
If you see stack that's much alike to the one above then most probably the call to neovim API is not made from neovim thread. To fix that issue use call_async.