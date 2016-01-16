

# The prx application #


### <a name="prx">prx</a> ###

An Erlang library for Unix process management and system programming
tasks.

prx provides:

<li> a safe interface to system calls and other POSIX operations that will</li>

not block the Erlang VM

<li> simple, reliable OS process management by mapping Erlang processes to</li>

a hierarchy of system processes

<li> an interface for privilege separation operations to restrict processes</li>

<li> operations to isolate processes like containers and jails</li>


#### <a name="Build">Build</a> ####

    $ rebar3 compile


#### <a name="Quick_Start">Quick Start</a> ####

`prx` has two basic operations: fork and exec.

~~~ erlang
% Spawn a new system process
{ok, Task} = prx:fork(),

% And a child of the process
{ok, Child} = prx:fork(Task).
~~~

After fork()'ing, other calls can be made. For example:

~~~ erlang
UID = prx:getuid(Task),
PID = prx:getpid(Child).
~~~

Calling exec() causes the process I/O to be treated as streams of data:

~~~ erlang
ok = prx:execvp(Child, ["/bin/cat", "-n"]),
prx:stdin(Child, "test\n"),
receive
{stdout,Child,Stdout} -> Stdout
end.
~~~


#### <a name="Usage">Usage</a> ####

~~~ erlang
{ok, Task} = prx:fork(),
ok = prx:execvp(Task, ["/bin/cat", "-n"],
prx:stdin(Task, "test\n"),
receive {stdout, Task, _} = Out -> Out end.
~~~

~~~ erlang
{ok, Task} = prx:fork(),
{ok, Child} = prx:fork(Task),
OSPid = prx:call(Child, getpid, []),
ok = prx:execvp(Child, ["/bin/cat", "-n"],
prx:stdin(Child, "test\n"),
receive {stdout, Child, _} = Out -> Out end.
~~~

~~~ erlang
application:set_env(prx, options, [{exec, "sudo -n"}]),
    {ok, Task} = prx:fork(),
    {ok, Child} = prx:clone(Task, [clone_newnet, clone_newpid, clone_newipc,
        clone_newuts, clone_newns]),
    OSPid = prx:call(Child, getpid, []),
    ok = prx:execvp(Child, ["/bin/cat", "-n"],
    prx:stdin(Child, "test\n"),
    receive {stdout, Child, _} = Out -> Out end.
~~~

<script>
// Jump directly to a referenced url given in trailing '[]:...'-notation
function goto(tag) { parent.document.location.href = url(tag); }
function url(tag) { var o=document.getElementById(tag); return o ? o.href : '#'+tag; }
</script>



## Modules ##


<table width="100%" border="0" summary="list of modules">
<tr><td><a href="prx.md" class="module">prx</a></td></tr>
<tr><td><a href="prx_drv.md" class="module">prx_drv</a></td></tr></table>

