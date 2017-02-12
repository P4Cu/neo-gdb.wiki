=Architecture
This page shows most fundamental decision made for this plugin.

==Remote plugin
We're using python remote plugin API to communicate with neovim instance in which gdb have been run.

Gdb ~/.gdbinit file is used to insert ourselves as a hook to GDB instances.
We hook into all ran gdb but we will only start our script if we detect we've been run inside of neovim.

==Threads
There are two major threads in our application.

===GDB
*Gdb* thread is the one which initialize our application. We will also receive callback in context of gdb thread. All our operations have to be performed while the callback is active so we cannot release it before we finish the task but we also *CANNOT* block it forever as we would hang GDB.

===Neovim
For *smooth* neovim communication we need to *start_loop* which will block the thread. Alas we can't do it in gdb thread. To work around that problem we spawn another thread in which we will run the loop. But from that moment we're *obliged* to perform any neovim API call within that mainloop thread.

===Half sync - half async approach
When gdb runs callback we use a ConditionVariable synchronization and call_async the mainloop thread. This gives us clean half sync / half async pattern.
GDB thread is locked as long as we're not finished with the task in mainloop.

===GDB stack limitation
There's one problem left. Some gdb data is inaccessible in any other than *gdb* thread due to the fact it comes from the gdb thread callstack which is inaccessible in mainloop thread.
One solution may be to deepcopy data before it's accessed.

===Neovim thread <->Neovim editor
One final word. Neovim API uses greenlets to communicate with application. Bare in mind that all synchronous actions will lock either editor or mainloop thread.