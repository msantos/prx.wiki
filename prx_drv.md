

# Module prx_drv #
* [Function Index](#index)
* [Function Details](#functions)

Copyright (c) 2015-2020 Michael Santos <michael.santos@gmail.com>

__Behaviours:__ [`gen_server`](gen_server.md).

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#call-4">call/4</a></td><td>Make a synchronous call into the port driver.</td></tr><tr><td valign="top"><a href="#stdin-3">stdin/3</a></td><td>Send standard input to process.</td></tr><tr><td valign="top"><a href="#stop-1">stop/1</a></td><td></td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="call-4"></a>

### call/4 ###

<pre><code>
call(PrxDrv :: pid(),Chain :: [<a href="prx.md#type-pid_t">prx:pid_t()</a>],Call :: atom(),Argv :: list()) -&gt;any()
</code></pre>

Make a synchronous call into the port driver.

The list of available calls and their arguments can be found here:

[`https://github.com/msantos/alcove#alcove-1`](https://github.com/msantos/alcove#alcove-1)

For example, to directly call `alcove:execve/5`:

```
  call(Drv, ForkChain, execve,
   ["/bin/ls", ["/bin/ls", "-al"], ["HOME=/home/foo"]])
```

<a name="stdin-3"></a>

### stdin/3 ###

<pre><code>
stdin(PrxDrv :: pid(), Chain :: [<a href="prx.md#type-pid_t">prx:pid_t()</a>], Buf :: iodata()) -&gt;ok
</code></pre>

Send standard input to process.

<a name="stop-1"></a>

### stop/1 ###

<pre><code>
stop(PrxDrv :: pid()) -&gt; ok
</code></pre>

