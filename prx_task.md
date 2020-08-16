

# Module prx_task #
* [Data Types](#types)
* [Function Index](#index)
* [Function Details](#functions)

Copyright (c) 2016-2020 Michael Santos <michael.santos@gmail.com>

<a name="types"></a>

## Data Types ##




### <a name="type-config">config()</a> ###


<pre><code>
config() = {init,fun((<a href="prx.md#type-task">prx:task()</a>) -&gt; {ok, <a href="prx.md#type-task">prx:task()</a>} | {error, <a href="prx.md#type-posix">prx:posix()</a>})} |{terminate, fun((<a href="prx.md#type-task">prx:task()</a>, <a href="prx.md#type-task">prx:task()</a>) -&gt; any())}
</code></pre>




### <a name="type-op">op()</a> ###


<pre><code>
op() = {function(), list()} |{module(), function(), list()} |{module(), function(), list(), [<a href="#type-option">option()</a>]}
</code></pre>




### <a name="type-option">option()</a> ###


<pre><code>
option() = state | errexit |{state, boolean()} |{errexit, boolean()} |{transform,fun((any()) -&gt;ok | {ok, State :: any()} | {error, <a href="prx.md#type-posix">prx:posix()</a>})}
</code></pre>

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#do-3">do/3</a></td><td></td></tr><tr><td valign="top"><a href="#do-4">do/4</a></td><td></td></tr><tr><td valign="top"><a href="#with-3">with/3</a></td><td></td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="do-3"></a>

### do/3 ###

<pre><code>
do(Parent :: <a href="prx.md#type-task">prx:task()</a>, Ops :: [<a href="#type-op">op()</a> | [<a href="#type-op">op()</a>]], State :: any()) -&gt;{ok, <a href="prx.md#type-task">prx:task()</a>} | {error, <a href="prx.md#type-posix">prx:posix()</a>}
</code></pre>

<a name="do-4"></a>

### do/4 ###

<pre><code>
do(Parent :: <a href="prx.md#type-task">prx:task()</a>,Ops :: [<a href="#type-op">op()</a> | [<a href="#type-op">op()</a>]],State :: any(),Config :: [<a href="#type-config">config()</a>]) -&gt;{ok, <a href="prx.md#type-task">prx:task()</a>} | {error, <a href="prx.md#type-posix">prx:posix()</a>}
</code></pre>

<a name="with-3"></a>

### with/3 ###

<pre><code>
with(Task :: <a href="prx.md#type-task">prx:task()</a>, Ops :: [<a href="#type-op">op()</a> | [<a href="#type-op">op()</a>]], State :: any()) -&gt;ok |{error, any()} |{badop, {module(), function(), list()}, [<a href="#type-op">op()</a>]} |{badarg, any()}
</code></pre>

