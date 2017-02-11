Welcome to the neo-gdb wiki!

# Development
## Remote API
Please read first neovim `:help msgpack-rpc`.

To generate all possible rpc-api calls use `:new|put =map(api_info().functions, 'v:val.name')`.

For the python API look at the [https://github.com/neovim/python-client](python-client). I highly recommend to look at the tests as they show what could be achieved without going much into detail. There's also a neovim help page `:help if_pyth.txt`.

## GDB interface
https://sourceware.org/gdb/onlinedocs/gdb/