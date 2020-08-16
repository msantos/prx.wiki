

# Module prx #
* [Data Types](#types)
* [Function Index](#index)
* [Function Details](#functions)

Copyright (c) 2015-2020 Michael Santos <michael.santos@gmail.com>

__Behaviours:__ [`gen_statem`](gen_statem.md).

<a name="types"></a>

## Data Types ##




### <a name="type-call">call()</a> ###


<pre><code>
call() = <a href="/home/msantos/src/erlang/alcove/doc/alcove_proto.md#type-call">alcove_proto:call()</a> | reexec | replace_process_image | getcpid
</code></pre>




### <a name="type-constant">constant()</a> ###


<pre><code>
constant() = atom() | integer()
</code></pre>




### <a name="type-cpid">cpid()</a> ###


<pre><code>
cpid() = #{pid =&gt; <a href="#type-pid_t">pid_t()</a>, flowcontrol =&gt; <a href="#type-uint32_t">uint32_t()</a>, signaloneof =&gt; <a href="#type-uint32_t">uint32_t()</a>, exec =&gt; boolean(), fdctl =&gt; <a href="#type-fd">fd()</a>, stdin =&gt; <a href="#type-fd">fd()</a>, stdout =&gt; <a href="#type-fd">fd()</a>, stderr =&gt; <a href="#type-fd">fd()</a>}
</code></pre>




### <a name="type-cstruct">cstruct()</a> ###


<pre><code>
cstruct() = [binary() | {ptr, binary() | non_neg_integer()}, ...]
</code></pre>




### <a name="type-fd">fd()</a> ###


<pre><code>
fd() = <a href="#type-int32_t">int32_t()</a>
</code></pre>




### <a name="type-gid_t">gid_t()</a> ###


<pre><code>
gid_t() = <a href="#type-uint32_t">uint32_t()</a>
</code></pre>




### <a name="type-int32_t">int32_t()</a> ###


<pre><code>
int32_t() = -2147483647..2147483647
</code></pre>




### <a name="type-int64_t">int64_t()</a> ###


<pre><code>
int64_t() = -9223372036854775807..9223372036854775807
</code></pre>




### <a name="type-mode_t">mode_t()</a> ###


<pre><code>
mode_t() = <a href="#type-uint32_t">uint32_t()</a>
</code></pre>




### <a name="type-off_t">off_t()</a> ###


<pre><code>
off_t() = <a href="#type-uint64_t">uint64_t()</a>
</code></pre>




### <a name="type-pid_t">pid_t()</a> ###


<pre><code>
pid_t() = <a href="#type-int32_t">int32_t()</a>
</code></pre>




### <a name="type-posix">posix()</a> ###


<pre><code>
posix() = <a href="alcove.md#type-posix">alcove:posix()</a>
</code></pre>




### <a name="type-prx_opt">prx_opt()</a> ###


<pre><code>
prx_opt() = maxchild | exit_status | maxforkdepth | termsig |flowcontrol | signaloneof
</code></pre>




### <a name="type-ptr_arg">ptr_arg()</a> ###


<pre><code>
ptr_arg() = binary() | <a href="#type-constant">constant()</a> | <a href="#type-cstruct">cstruct()</a>
</code></pre>




### <a name="type-ptr_val">ptr_val()</a> ###


<pre><code>
ptr_val() = binary() | integer() | <a href="#type-cstruct">cstruct()</a>
</code></pre>




### <a name="type-size_t">size_t()</a> ###


<pre><code>
size_t() = <a href="#type-uint64_t">uint64_t()</a>
</code></pre>




### <a name="type-ssize_t">ssize_t()</a> ###


<pre><code>
ssize_t() = <a href="#type-int64_t">int64_t()</a>
</code></pre>




### <a name="type-task">task()</a> ###


<pre><code>
task() = pid()
</code></pre>




### <a name="type-uid_t">uid_t()</a> ###


<pre><code>
uid_t() = <a href="#type-uint32_t">uint32_t()</a>
</code></pre>




### <a name="type-uint32_t">uint32_t()</a> ###


<pre><code>
uint32_t() = 0..4294967295
</code></pre>




### <a name="type-uint64_t">uint64_t()</a> ###


<pre><code>
uint64_t() = 0..18446744073709551615
</code></pre>




### <a name="type-waitstatus">waitstatus()</a> ###


<pre><code>
waitstatus() = {exit_status, <a href="#type-int32_t">int32_t()</a>} |{termsig, atom()} |{stopsig, atom()} |continued
</code></pre>

<a name="index"></a>

## Function Index ##


<table width="100%" border="1" cellspacing="0" cellpadding="2" summary="function index"><tr><td valign="top"><a href="#atexit-2">atexit/2</a></td><td>Register a function to be called at task termination.</td></tr><tr><td valign="top"><a href="#call-3">call/3</a></td><td>Make a synchronous call into the port driver.</td></tr><tr><td valign="top"><a href="#cap_enter-1">cap_enter/1</a></td><td>(FreeBSD only) cap_enter(2) : put process into capability mode.</td></tr><tr><td valign="top"><a href="#cap_fcntls_get-2">cap_fcntls_get/2</a></td><td>(FreeBSD only) cap_fcntls_get(2) : get allowed fnctl(2)
commands on file descriptor.</td></tr><tr><td valign="top"><a href="#cap_fcntls_limit-3">cap_fcntls_limit/3</a></td><td>(FreeBSD only) cap_fcntls_limit(2) : set allowed fnctl(2)
commands on file descriptor.</td></tr><tr><td valign="top"><a href="#cap_getmode-1">cap_getmode/1</a></td><td>(FreeBSD only) cap_getmode(2) : returns capability mode status
of process.</td></tr><tr><td valign="top"><a href="#cap_ioctls_limit-3">cap_ioctls_limit/3</a></td><td>(FreeBSD only) cap_ioctls_limit(2) : set allowed ioctl(2)
commands on file descriptor.</td></tr><tr><td valign="top"><a href="#cap_rights_limit-3">cap_rights_limit/3</a></td><td>(FreeBSD only) cap_rights_limit(2) : set allowed rights(4)
of file descriptor.</td></tr><tr><td valign="top"><a href="#chdir-2">chdir/2</a></td><td>chdir(2) : change process current working directory.</td></tr><tr><td valign="top"><a href="#chmod-3">chmod/3</a></td><td>chmod(2) : change file permissions.</td></tr><tr><td valign="top"><a href="#chown-4">chown/4</a></td><td>chown(2) : change file ownership.</td></tr><tr><td valign="top"><a href="#chroot-2">chroot/2</a></td><td>chroot(2) : change root directory.</td></tr><tr><td valign="top"><a href="#clearenv-1">clearenv/1</a></td><td>clearenv(3) : zero process environment.</td></tr><tr><td valign="top"><a href="#clone-2">clone/2</a></td><td>(Linux only) clone(2) : create a new process.</td></tr><tr><td valign="top"><a href="#close-2">close/2</a></td><td>close(2) : close a file descriptor.</td></tr><tr><td valign="top"><a href="#cmd-2">cmd/2</a></td><td></td></tr><tr><td valign="top"><a href="#controlling_process-2">controlling_process/2</a></td><td>assign a new process owner.</td></tr><tr><td valign="top"><a href="#cpid-1">cpid/1</a></td><td>Returns the list of child PIDs for this process.</td></tr><tr><td valign="top"><a href="#cpid-2">cpid/2</a></td><td>retrieve process info for forked processes.</td></tr><tr><td valign="top"><a href="#drv-1">drv/1</a></td><td></td></tr><tr><td valign="top"><a href="#environ-1">environ/1</a></td><td>environ(7) : return the process environment variables.</td></tr><tr><td valign="top"><a href="#eof-2">eof/2</a></td><td>close stdin of child process.</td></tr><tr><td valign="top"><a href="#eof-3">eof/3</a></td><td>close stdin, stdout or stderr of child process.</td></tr><tr><td valign="top"><a href="#execed-1">execed/1</a></td><td>test if the task has called exec(2).</td></tr><tr><td valign="top"><a href="#execve-3">execve/3</a></td><td>execve(2) : replace the process image, specifying the environment
for the new process image.</td></tr><tr><td valign="top"><a href="#execve-4">execve/4</a></td><td>execve(2) : replace the process image, specifying the environment
for the new process image.</td></tr><tr><td valign="top"><a href="#execvp-2">execvp/2</a></td><td>execvp(2) : replace the current process image using the search path.</td></tr><tr><td valign="top"><a href="#execvp-3">execvp/3</a></td><td>execvp(2) : replace the current process image using the search path.</td></tr><tr><td valign="top"><a href="#exit-2">exit/2</a></td><td>exit(3) : cause the child process to exit.</td></tr><tr><td valign="top"><a href="#fcntl-3">fcntl/3</a></td><td>fcntl(2) : perform operation on a file descriptor.</td></tr><tr><td valign="top"><a href="#fcntl-4">fcntl/4</a></td><td>fcntl(2) : perform operation on a file descriptor with argument.</td></tr><tr><td valign="top"><a href="#fexecve-4">fexecve/4</a></td><td>fexecve(2) : replace the process image, specifying the environment
for the new process image, using a previously opened file descriptor.</td></tr><tr><td valign="top"><a href="#filter-2">filter/2</a></td><td>filter() : restrict calls available to a control process.</td></tr><tr><td valign="top"><a href="#fork-0">fork/0</a></td><td>fork(2) : create a new system process.</td></tr><tr><td valign="top"><a href="#fork-1">fork/1</a></td><td>fork(2) : create a child process.</td></tr><tr><td valign="top"><a href="#forkchain-1">forkchain/1</a></td><td></td></tr><tr><td valign="top"><a href="#getcpid-2">getcpid/2</a></td><td>getcpid() : Get options for child process of prx control process.</td></tr><tr><td valign="top"><a href="#getcpid-3">getcpid/3</a></td><td>getcpid() : Retrieve attributes set by the prx control process
for a child process.</td></tr><tr><td valign="top"><a href="#getcwd-1">getcwd/1</a></td><td>getcwd(3) : return the current working directory.</td></tr><tr><td valign="top"><a href="#getenv-2">getenv/2</a></td><td>getenv(3) : retrieve an environment variable.</td></tr><tr><td valign="top"><a href="#getgid-1">getgid/1</a></td><td>getgid(2) : retrieve the processes' group ID.</td></tr><tr><td valign="top"><a href="#getgroups-1">getgroups/1</a></td><td>getgroups(2) : retrieve the list of supplementary groups.</td></tr><tr><td valign="top"><a href="#gethostname-1">gethostname/1</a></td><td>gethostname(2) : retrieve the system hostname.</td></tr><tr><td valign="top"><a href="#getopt-2">getopt/2</a></td><td>getopt() : get options for the prx control process.</td></tr><tr><td valign="top"><a href="#getpgrp-1">getpgrp/1</a></td><td>getpgrp(2) : retrieve the process group.</td></tr><tr><td valign="top"><a href="#getpid-1">getpid/1</a></td><td>getpid(2) : retrieve the system PID of the process.</td></tr><tr><td valign="top"><a href="#getpriority-3">getpriority/3</a></td><td>getpriority(2) : retrieve scheduling priority of process,
process group or user.</td></tr><tr><td valign="top"><a href="#getresgid-1">getresgid/1</a></td><td>getresgid(2) : get real, effective and saved group ID.</td></tr><tr><td valign="top"><a href="#getresuid-1">getresuid/1</a></td><td>getresuid(2) : get real, effective and saved user ID.</td></tr><tr><td valign="top"><a href="#getrlimit-2">getrlimit/2</a></td><td>getrlimit(2) : retrieve the resource limits for a process.</td></tr><tr><td valign="top"><a href="#getsid-2">getsid/2</a></td><td>getsid(2) : retrieve the session ID.</td></tr><tr><td valign="top"><a href="#getuid-1">getuid/1</a></td><td>getuid(2) : returns the process user ID.</td></tr><tr><td valign="top"><a href="#ioctl-4">ioctl/4</a></td><td>ioctl(2) : control device.</td></tr><tr><td valign="top"><a href="#jail-2">jail/2</a></td><td>(FreeBSD only) jail(2) : restrict the current process in a system jail.</td></tr><tr><td valign="top"><a href="#kill-3">kill/3</a></td><td>kill(2) : terminate a process.</td></tr><tr><td valign="top"><a href="#lseek-4">lseek/4</a></td><td>lseek(2) : set file offset for read/write.</td></tr><tr><td valign="top"><a href="#mkdir-3">mkdir/3</a></td><td>mkdir(2) : create a directory.</td></tr><tr><td valign="top"><a href="#mkfifo-3">mkfifo/3</a></td><td>mkfifo(3) : create a named pipe.</td></tr><tr><td valign="top"><a href="#mount-6">mount/6</a></td><td>mount(2) : mount a filesystem, Linux style.</td></tr><tr><td valign="top"><a href="#mount-7">mount/7</a></td><td>(Solaris only) mount(2) : mount a filesystem.</td></tr><tr><td valign="top"><a href="#open-3">open/3</a></td><td>open(2) : returns a file descriptor associated with a file.</td></tr><tr><td valign="top"><a href="#open-4">open/4</a></td><td>open(2) : create a file, specifying permissions.</td></tr><tr><td valign="top"><a href="#parent-1">parent/1</a></td><td></td></tr><tr><td valign="top"><a href="#pidof-1">pidof/1</a></td><td>retrieves the system PID of the process similar to getpid(2).</td></tr><tr><td valign="top"><a href="#pivot_root-3">pivot_root/3</a></td><td>(Linux only) pivot_root(2) : change the root filesystem.</td></tr><tr><td valign="top"><a href="#pledge-3">pledge/3</a></td><td>(OpenBSD only) pledge(2) : restrict system operations
<pre>  prx:pledge(Task, "stdio proc exec", [])</pre></td></tr><tr><td valign="top"><a href="#prctl-6">prctl/6</a></td><td>(Linux only) prctl(2) : operations on a process.</td></tr><tr><td valign="top"><a href="#ptrace-5">ptrace/5</a></td><td>(Linux only) ptrace(2) : trace processes.</td></tr><tr><td valign="top"><a href="#read-3">read/3</a></td><td>read(2) : read bytes from a file descriptor.</td></tr><tr><td valign="top"><a href="#readdir-2">readdir/2</a></td><td>readdir(3) : retrieve list of objects in a directory.</td></tr><tr><td valign="top"><a href="#reexec-1">reexec/1</a></td><td>Fork+exec prx process.</td></tr><tr><td valign="top"><a href="#reexec-3">reexec/3</a></td><td>Replace the port process image using execve(2)/fexecve(2).</td></tr><tr><td valign="top"><a href="#replace_process_image-1">replace_process_image/1</a></td><td>Alias for reexec/1.</td></tr><tr><td valign="top"><a href="#replace_process_image-3">replace_process_image/3</a></td><td>Alias for reexec/3.</td></tr><tr><td valign="top"><a href="#rmdir-2">rmdir/2</a></td><td>rmdir(2) : delete a directory.</td></tr><tr><td valign="top"><a href="#seccomp-4">seccomp/4</a></td><td>seccomp(2) : restrict system operations.</td></tr><tr><td valign="top"><a href="#select-5">select/5</a></td><td>select(2) : poll a list of file descriptor for events.</td></tr><tr><td valign="top"><a href="#setcpid-3">setcpid/3</a></td><td>setcpid() : Set options for child process of prx control process.</td></tr><tr><td valign="top"><a href="#setcpid-4">setcpid/4</a></td><td>setcpid() : Set options for child process of prx control process.</td></tr><tr><td valign="top"><a href="#setenv-4">setenv/4</a></td><td>setenv(3) : set an environment variable.</td></tr><tr><td valign="top"><a href="#setgid-2">setgid/2</a></td><td>setgid(2) : set the GID of the process.</td></tr><tr><td valign="top"><a href="#setgroups-2">setgroups/2</a></td><td>setgroups(2) : set the supplementary groups of the process.</td></tr><tr><td valign="top"><a href="#sethostname-2">sethostname/2</a></td><td>sethostname(2) : set the system hostname.</td></tr><tr><td valign="top"><a href="#setns-2">setns/2</a></td><td>(Linux only) setns(2) : attach to a namespace.</td></tr><tr><td valign="top"><a href="#setns-3">setns/3</a></td><td>(Linux only) setns(2) : attach to a namespace, specifying
namespace type.</td></tr><tr><td valign="top"><a href="#setopt-3">setopt/3</a></td><td>setopt() : set options for the prx control process.</td></tr><tr><td valign="top"><a href="#setpgid-3">setpgid/3</a></td><td>setpgid(2) : set process group.</td></tr><tr><td valign="top"><a href="#setpriority-4">setpriority/4</a></td><td>setpriority(2) : set scheduling priority of process, process
group or user.</td></tr><tr><td valign="top"><a href="#setproctitle-2">setproctitle/2</a></td><td>setproctitle(3) : set the process title.</td></tr><tr><td valign="top"><a href="#setresgid-4">setresgid/4</a></td><td>setresgid(2) : set real, effective and saved group ID.</td></tr><tr><td valign="top"><a href="#setresuid-4">setresuid/4</a></td><td>setresuid(2) : set real, effective and saved user ID.</td></tr><tr><td valign="top"><a href="#setrlimit-3">setrlimit/3</a></td><td>setrlimit(2) : set a resource limit.</td></tr><tr><td valign="top"><a href="#setsid-1">setsid/1</a></td><td>setsid(2) : create a new session.</td></tr><tr><td valign="top"><a href="#setuid-2">setuid/2</a></td><td>setuid(2) : change UID.</td></tr><tr><td valign="top"><a href="#sh-2">sh/2</a></td><td></td></tr><tr><td valign="top"><a href="#sigaction-3">sigaction/3</a></td><td>sigaction(2) : set process behaviour for signals.</td></tr><tr><td valign="top"><a href="#socket-4">socket/4</a></td><td>socket(2) : retrieve file descriptor for communication endpoint.</td></tr><tr><td valign="top"><a href="#start_link-1">start_link/1</a></td><td></td></tr><tr><td valign="top"><a href="#stdin-2">stdin/2</a></td><td>Send data to the standard input of the process.</td></tr><tr><td valign="top"><a href="#stdio-2">stdio/2</a></td><td>assign a process to receive stdio.</td></tr><tr><td valign="top"><a href="#stop-1">stop/1</a></td><td>terminate the task.</td></tr><tr><td valign="top"><a href="#sudo-0">sudo/0</a></td><td>Convenience function to fork a privileged process in the shell.</td></tr><tr><td valign="top"><a href="#sudo-1">sudo/1</a></td><td>Convenience function to fork a privileged process in the shell.</td></tr><tr><td valign="top"><a href="#task-3">task/3</a></td><td></td></tr><tr><td valign="top"><a href="#task-4">task/4</a></td><td></td></tr><tr><td valign="top"><a href="#umount-2">umount/2</a></td><td>umount(2) : unmount a filesystem.</td></tr><tr><td valign="top"><a href="#umount2-3">umount2/3</a></td><td>umount2(2) : unmount a filesystem.</td></tr><tr><td valign="top"><a href="#unlink-2">unlink/2</a></td><td>unlink(2) : delete references to a file.</td></tr><tr><td valign="top"><a href="#unsetenv-2">unsetenv/2</a></td><td>unsetenv(3) : remove an environment variable.</td></tr><tr><td valign="top"><a href="#unshare-2">unshare/2</a></td><td>(Linux only) unshare(2) : allows creating a new namespace in
the current process.</td></tr><tr><td valign="top"><a href="#unveil-3">unveil/3</a></td><td>(OpenBSD only) unveil(2) : restrict filesystem view
<pre>  prx:unveil(Task, "/bin", "rx")</pre></td></tr><tr><td valign="top"><a href="#waitpid-3">waitpid/3</a></td><td>waitpid(2) : wait for child process.</td></tr><tr><td valign="top"><a href="#write-3">write/3</a></td><td>write(2): writes a buffer to a file descriptor and returns the
number of bytes written.</td></tr></table>


<a name="functions"></a>

## Function Details ##

<a name="atexit-2"></a>

### atexit/2 ###

<pre><code>
atexit(Task :: <a href="#type-task">task()</a>,Fun :: fun((pid(), [<a href="#type-pid_t">pid_t()</a>], <a href="#type-pid_t">pid_t()</a>) -&gt; any())) -&gt;ok
</code></pre>

Register a function to be called at task termination

The atexit function runs in the parent of the process. atexit/2 must
use prx_drv:call/4 to manipulate the task.

The default function closes stdin, stdout and stderr of the system
process:

```
  fun(Drv, ForkChain, Pid) ->
   prx_drv:call(Drv, ForkChain, close, [maps:get(stdout, Pid)]),
   prx_drv:call(Drv, ForkChain, close, [maps:get(stdin, Pid)]),
   prx_drv:call(Drv, ForkChain, close, [maps:get(stderr, Pid)])
  end
```

<a name="call-3"></a>

### call/3 ###

<pre><code>
call(Task :: <a href="#type-task">task()</a>, Call :: <a href="#type-call">call()</a>, Argv :: [any()]) -&gt; any()
</code></pre>

Make a synchronous call into the port driver.

The list of available calls and their arguments can be found here:

[`https://github.com/msantos/alcove#alcove-1`](https://github.com/msantos/alcove#alcove-1)

For example, to directly call `alcove:execve/5`:

```
  call(Task, execve,
   ["/bin/ls", ["/bin/ls", "-al"], ["HOME=/home/foo"]])
```

<a name="cap_enter-1"></a>

### cap_enter/1 ###

<pre><code>
cap_enter(Task :: <a href="#type-task">task()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_enter(2) : put process into capability mode

<a name="cap_fcntls_get-2"></a>

### cap_fcntls_get/2 ###

<pre><code>
cap_fcntls_get(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-fd">fd()</a>) -&gt;{ok, <a href="#type-int32_t">int32_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_fcntls_get(2) : get allowed fnctl(2)
commands on file descriptor

<a name="cap_fcntls_limit-3"></a>

### cap_fcntls_limit/3 ###

<pre><code>
cap_fcntls_limit(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-fd">fd()</a>,Arg2 :: [<a href="#type-constant">constant()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_fcntls_limit(2) : set allowed fnctl(2)
commands on file descriptor

<a name="cap_getmode-1"></a>

### cap_getmode/1 ###

<pre><code>
cap_getmode(Task :: <a href="#type-task">task()</a>) -&gt; {ok, 0 | 1} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_getmode(2) : returns capability mode status
of process

* `0` : false
* `1` : true

<a name="cap_ioctls_limit-3"></a>

### cap_ioctls_limit/3 ###

<pre><code>
cap_ioctls_limit(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-fd">fd()</a>,Arg2 :: [<a href="#type-constant">constant()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_ioctls_limit(2) : set allowed ioctl(2)
commands on file descriptor

<a name="cap_rights_limit-3"></a>

### cap_rights_limit/3 ###

<pre><code>
cap_rights_limit(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-fd">fd()</a>,Arg2 :: [<a href="#type-constant">constant()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(FreeBSD only) cap_rights_limit(2) : set allowed rights(4)
of file descriptor

<a name="chdir-2"></a>

### chdir/2 ###

<pre><code>
chdir(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

chdir(2) : change process current working directory.

<a name="chmod-3"></a>

### chmod/3 ###

<pre><code>
chmod(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: <a href="#type-mode_t">mode_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

chmod(2) : change file permissions

<a name="chown-4"></a>

### chown/4 ###

<pre><code>
chown(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: <a href="#type-uid_t">uid_t()</a>,Arg3 :: <a href="#type-gid_t">gid_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

chown(2) : change file ownership

<a name="chroot-2"></a>

### chroot/2 ###

<pre><code>
chroot(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

chroot(2) : change root directory

<a name="clearenv-1"></a>

### clearenv/1 ###

<pre><code>
clearenv(Task :: <a href="#type-task">task()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

clearenv(3) : zero process environment

<a name="clone-2"></a>

### clone/2 ###

<pre><code>
clone(Task :: <a href="#type-task">task()</a>, Flags :: [<a href="#type-constant">constant()</a>]) -&gt;{ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) clone(2) : create a new process

<a name="close-2"></a>

### close/2 ###

<pre><code>
close(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-fd">fd()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

close(2) : close a file descriptor.

<a name="cmd-2"></a>

### cmd/2 ###

<pre><code>
cmd(Task :: <a href="#type-task">task()</a>, Cmd :: [iodata()]) -&gt;binary() | {error, <a href="#type-posix">posix()</a>}
</code></pre>

<a name="controlling_process-2"></a>

### controlling_process/2 ###

<pre><code>
controlling_process(Task :: <a href="#type-task">task()</a>, Pid :: pid()) -&gt;ok | {error, badarg}
</code></pre>

assign a new process owner

call mode: the controlling process is allowed to make calls to the
prx process.

exec mode: the controlling process receives standard output and
standard error from the prx process

<a name="cpid-1"></a>

### cpid/1 ###

<pre><code>
cpid(Task :: <a href="#type-task">task()</a>) -&gt; [<a href="#type-cpid">cpid()</a>]
</code></pre>

Returns the list of child PIDs for this process.

Each child task is a map composed of:
* pid: system pid
* exec: true if the child has called exec()
* fdctl: parent end of CLOEXEC file descriptor used to monitor if
the child process has called exec()
* stdin: parent end of the child process' standard input
* stdout: parent end of the child process' standard output
* stderr: parent end of the child process' standard error

<a name="cpid-2"></a>

### cpid/2 ###

<pre><code>
cpid(Task :: <a href="#type-task">task()</a>, Pid :: <a href="#type-task">task()</a> | <a href="#type-pid_t">pid_t()</a>) -&gt; <a href="#type-cpid">cpid()</a> | error
</code></pre>

retrieve process info for forked processes

Retrieve the map for a child process as returned in prx:cpid/1.

cpid/2 searches the list of a process' children for a PID (an erlang or
a system PID) and returns a map containing the parent's file descriptors
towards the child.

<a name="drv-1"></a>

### drv/1 ###

<pre><code>
drv(Task :: <a href="#type-task">task()</a>) -&gt; pid()
</code></pre>

<a name="environ-1"></a>

### environ/1 ###

<pre><code>
environ(Task :: <a href="#type-task">task()</a>) -&gt; [binary()]
</code></pre>

environ(7) : return the process environment variables

<a name="eof-2"></a>

### eof/2 ###

<pre><code>
eof(Task :: <a href="#type-task">task()</a>, Pid :: <a href="#type-task">task()</a> | <a href="#type-pid_t">pid_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

close stdin of child process

<a name="eof-3"></a>

### eof/3 ###

<pre><code>
eof(Task :: <a href="#type-task">task()</a>,Pid :: <a href="#type-task">task()</a> | <a href="#type-pid_t">pid_t()</a>,Stdio :: stdin | stdout | stderr) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

close stdin, stdout or stderr of child process

<a name="execed-1"></a>

### execed/1 ###

<pre><code>
execed(Task :: <a href="#type-task">task()</a>) -&gt; boolean()
</code></pre>

test if the task has called exec(2)

Returns `true` if the task is running in exec mode.

<a name="execve-3"></a>

### execve/3 ###

<pre><code>
execve(Task :: <a href="#type-task">task()</a>, Argv :: [iodata()], Env :: [iodata()]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

execve(2) : replace the process image, specifying the environment
for the new process image.

<a name="execve-4"></a>

### execve/4 ###

<pre><code>
execve(Task :: <a href="#type-task">task()</a>,Arg0 :: iodata(),Argv :: [iodata()],Env :: [iodata()]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

execve(2) : replace the process image, specifying the environment
for the new process image.

Allows setting the command name in the process list:

```
  prx:execve(Task, "/bin/cat", ["name-in-process-list", "-n"], ["VAR=1"])
```

<a name="execvp-2"></a>

### execvp/2 ###

<pre><code>
execvp(Task :: <a href="#type-task">task()</a>, Argv :: [iodata()]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

execvp(2) : replace the current process image using the search path

<a name="execvp-3"></a>

### execvp/3 ###

<pre><code>
execvp(Task :: <a href="#type-task">task()</a>, Arg0 :: iodata(), Argv :: [iodata()]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

execvp(2) : replace the current process image using the search path

Allows setting the command name in the process list:

```
  prx:execvp(Task, "cat", ["name-in-process-list", "-n"])
```

<a name="exit-2"></a>

### exit/2 ###

<pre><code>
exit(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-int32_t">int32_t()</a>) -&gt; ok
</code></pre>

exit(3) : cause the child process to exit

<a name="fcntl-3"></a>

### fcntl/3 ###

<pre><code>
fcntl(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-fd">fd()</a>, Arg2 :: <a href="#type-constant">constant()</a>) -&gt;{ok, <a href="#type-int64_t">int64_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

fcntl(2) : perform operation on a file descriptor

<a name="fcntl-4"></a>

### fcntl/4 ###

<pre><code>
fcntl(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-fd">fd()</a>,Arg2 :: <a href="#type-constant">constant()</a>,Arg3 :: <a href="#type-int64_t">int64_t()</a>) -&gt;{ok, <a href="#type-int64_t">int64_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

fcntl(2) : perform operation on a file descriptor with argument

<a name="fexecve-4"></a>

### fexecve/4 ###

<pre><code>
fexecve(Task :: <a href="#type-task">task()</a>,FD :: <a href="#type-int32_t">int32_t()</a>,Argv :: [iodata()],Env :: [iodata()]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

fexecve(2) : replace the process image, specifying the environment
for the new process image, using a previously opened file descriptor. The
file descriptor can be set to close after exec() by passing the O_CLOEXEC
flag to open:

```
  {ok, FD} = prx:open(Task, "/bin/ls", [o_rdonly,o_cloexec]),
  ok = prx:fexecve(Task, FD, ["-al"], ["FOO=123"]).
```

Linux and FreeBSD only. Linux requires an environment be set unlike
with execve(2). The environment can be empty:

```
  % Environment required on Linux
  ok = prx:fexecve(Task, FD, ["-al"], [""]),
  [<<>>] = prx:environ(Task).
```

<a name="filter-2"></a>

### filter/2 ###

<pre><code>
filter(Task :: <a href="#type-task">task()</a>,Calls :: [<a href="#type-call">call()</a>] | {allow, [<a href="#type-call">call()</a>]} | {deny, [<a href="#type-call">call()</a>]}) -&gt;ok
</code></pre>

filter() : restrict calls available to a control process

filter/2 restricts calls for a prx control process. A control process
will continue to proxy data as well as monitor and reap subprocesses.

Invoking a filtered call will crash the process with 'undef'.

If the filter/1 call is filtered, subsequent calls to filter/1
will fail.

Calls can be either whitelisted or blacklisted. If a call is
whitelisted, all other calls are filtered:

```
  % only these calls are filtered
  prx:filter(Task, {deny, [fork, clone, execve, execvp]})
  % equivalent to {deny, [fork, clone, execve, execvp]}
  prx:filter(Task, [fork, clone, execve, execvp])
  % all other calls are filtered including filter
  prx:filter(Task, {allow, [fork, clone, execve, execvp]})
```

Once a filter for a call is added, the call cannot be removed from
the filter set.

Filters are inherited by the child process from the parent.

```
  {ok, Ctrl} = prx:fork(),
  {ok, Task} = prx:fork(Ctrl),
  ok = prx:filter(Ctrl, [fork]),
  {'EXIT', {undef, _}} = (catch prx:fork(Ctrl)).
```

<a name="fork-0"></a>

### fork/0 ###

<pre><code>
fork() -&gt; {ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

fork(2) : create a new system process

The behaviour of the process can be controlled by setting the
application environment:

```
  Option = {exec, string()}
   | {progname, string()}
   | {ctldir, string()}
```

* `{exec, Exec}`

Default: ""

Sets a command to run the port under such as sudo or valgrind.

For example, to start the process as root using `sudo`, allow running
`prx` as root:

```
   sudo visudo -f /etc/sudoers.d/99_prx
   <user> ALL = NOPASSWD: /path/to/prx/priv/prx
   Defaults!/path/to/alcove/priv/alcove !requiretty
   ```
   Then:
   ```
   application:set_env(prx, options, [{exec, "sudo -n"}])
```

* `{progname, Path}`

Default: priv/prx

Sets the path to the prx executable.

* `{ctldir, Path}`

Default: priv

A control directory writable by the prx port process (the Unix
process may be running under a different user than the Erlang VM).

The control directory contains a FIFO shared by beam and the port
process which is used to notify the Erlang VM that the port process
has called exec().

<a name="fork-1"></a>

### fork/1 ###

<pre><code>
fork(Task :: <a href="#type-task">task()</a>) -&gt; {ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

fork(2) : create a child process

Forks child processes from an existing task. For example:

```
  {ok, Task} = prx:fork(),             % PID 16341
  {ok, Child1} = prx:fork(Task),       % PID 16349
  {ok, Child2} = prx:fork(Task),       % PID 16352
  {ok, Child2a} = prx:fork(Child2),    % PID 16354
  {ok, Child2aa} = prx:fork(Child2a),  % PID 16357
  {ok, Child2ab} = prx:fork(Child2a).  % PID 16482
```

Results in a process tree:

```
  prx(16341)-+-prx(16349)
             `-prx(16352)---prx(16354)-+-prx(16357)
                                       `-prx(16482)
```

<a name="forkchain-1"></a>

### forkchain/1 ###

<pre><code>
forkchain(Task :: <a href="#type-task">task()</a>) -&gt; [<a href="#type-pid_t">pid_t()</a>]
</code></pre>

<a name="getcpid-2"></a>

### getcpid/2 ###

<pre><code>
getcpid(Task :: <a href="#type-task">task()</a>, Opt :: atom()) -&gt; <a href="#type-int32_t">int32_t()</a> | false
</code></pre>

getcpid() : Get options for child process of prx control process

Control behaviour of an exec()'ed process.

See getcpid/3 for options.

<a name="getcpid-3"></a>

### getcpid/3 ###

<pre><code>
getcpid(Task :: <a href="#type-task">task()</a>,Pid :: <a href="#type-task">task()</a> | <a href="#type-cpid">cpid()</a> | <a href="#type-pid_t">pid_t()</a>,Opt :: atom()) -&gt;<a href="#type-int32_t">int32_t()</a> | false
</code></pre>

getcpid() : Retrieve attributes set by the prx control process
for a child process

* flowcontrol: number of messages allowed from process

-1 : flowcontrol disabled
0 : stdout/stderr for process is not read
0+ : read this many messages from the process

* signaloneof: signal sent to child process on shutdown

<a name="getcwd-1"></a>

### getcwd/1 ###

<pre><code>
getcwd(Task :: <a href="#type-task">task()</a>) -&gt; {ok, binary()} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getcwd(3) : return the current working directory

<a name="getenv-2"></a>

### getenv/2 ###

<pre><code>
getenv(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; binary() | false
</code></pre>

getenv(3) : retrieve an environment variable

<a name="getgid-1"></a>

### getgid/1 ###

<pre><code>
getgid(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-gid_t">gid_t()</a>
</code></pre>

getgid(2) : retrieve the processes' group ID

<a name="getgroups-1"></a>

### getgroups/1 ###

<pre><code>
getgroups(Task :: <a href="#type-task">task()</a>) -&gt; {ok, [<a href="#type-gid_t">gid_t()</a>]} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getgroups(2) : retrieve the list of supplementary groups

<a name="gethostname-1"></a>

### gethostname/1 ###

<pre><code>
gethostname(Task :: <a href="#type-task">task()</a>) -&gt; {ok, binary()} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

gethostname(2) : retrieve the system hostname

<a name="getopt-2"></a>

### getopt/2 ###

<pre><code>
getopt(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-prx_opt">prx_opt()</a>) -&gt; false | <a href="#type-int32_t">int32_t()</a>
</code></pre>

getopt() : get options for the prx control process

Retrieve port options for a prx control process. These options are
configurable per process, with the default settings inherited
from the parent.

The initial values for these options are set for the port by
prx:fork/0:

maxchild : non_neg_integer() : (ulimit -n) / 4 - 4

Number of child processes allowed for this process. This
value can be modified by adjusting RLIMIT_NOFILE for
the process.

exit_status : 1 | 0 : 1

Controls whether the controlling Erlang process is
informed of a process' exit value.

maxforkdepth : non_neg_integer() : 16

Sets the maximum length of the fork chain.

termsig : 1 | 0 : 1

If a child process exits because of a signal, notify
the controlling Erlang process.

flowcontrol : int32_t() : -1 (disabled)

Sets the default flow control behaviour for a newly
forked process. Flow control is applied after the child
process calls exec().

See setcpid/3,4.

signaloneof : 0-254 : 15

Send a signal to a child process on shutdown (stdin of
the alcove control process is closed).

See setcpid/3,4.

<a name="getpgrp-1"></a>

### getpgrp/1 ###

<pre><code>
getpgrp(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-pid_t">pid_t()</a>
</code></pre>

getpgrp(2) : retrieve the process group.

<a name="getpid-1"></a>

### getpid/1 ###

<pre><code>
getpid(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-pid_t">pid_t()</a>
</code></pre>

getpid(2) : retrieve the system PID of the process.

<a name="getpriority-3"></a>

### getpriority/3 ###

<pre><code>
getpriority(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-constant">constant()</a>, Arg2 :: <a href="#type-int32_t">int32_t()</a>) -&gt;{ok, <a href="#type-int32_t">int32_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getpriority(2) : retrieve scheduling priority of process,
process group or user

<a name="getresgid-1"></a>

### getresgid/1 ###

<pre><code>
getresgid(Task :: <a href="#type-task">task()</a>) -&gt;{ok, <a href="#type-gid_t">gid_t()</a>, <a href="#type-gid_t">gid_t()</a>, <a href="#type-gid_t">gid_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getresgid(2) : get real, effective and saved group ID

Supported on Linux and BSD's.

<a name="getresuid-1"></a>

### getresuid/1 ###

<pre><code>
getresuid(Task :: <a href="#type-task">task()</a>) -&gt;{ok, <a href="#type-uid_t">uid_t()</a>, <a href="#type-uid_t">uid_t()</a>, <a href="#type-uid_t">uid_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getresuid(2) : get real, effective and saved user ID

Supported on Linux and BSD's.

<a name="getrlimit-2"></a>

### getrlimit/2 ###

<pre><code>
getrlimit(Task::<a href="#type-task">task()</a>, Resource::<a href="#type-constant">constant()</a>) -&gt; {ok, #{cur =&gt; <a href="#type-uint64_t">uint64_t()</a>, max =&gt; <a href="#type-uint64_t">uint64_t()</a>}} | {error, <a href="#type-posix">posix()</a>}
</code></pre>
<br />

getrlimit(2) : retrieve the resource limits for a process

<a name="getsid-2"></a>

### getsid/2 ###

<pre><code>
getsid(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-pid_t">pid_t()</a>) -&gt;{ok, <a href="#type-pid_t">pid_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

getsid(2) : retrieve the session ID

<a name="getuid-1"></a>

### getuid/1 ###

<pre><code>
getuid(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-uid_t">uid_t()</a>
</code></pre>

getuid(2) : returns the process user ID

<a name="ioctl-4"></a>

### ioctl/4 ###

<pre><code>
ioctl(Task::<a href="#type-task">task()</a>, Arg1::<a href="#type-fd">fd()</a>, Arg2::<a href="#type-constant">constant()</a>, Arg3::<a href="#type-cstruct">cstruct()</a>) -&gt; {ok, #{return_value =&gt; integer(), arg =&gt; iodata()}} | {error, <a href="#type-posix">posix()</a>}
</code></pre>
<br />

ioctl(2) : control device

Controls a device using a file descriptor previously obtained
using open/4.

Argp can be either a binary or a list representation of a C
struct. See prctl/6 below for a description of the list elements.

On success, ioctl/4 returns a 2-tuple containing a map. The map keys are:

return_value: an integer equal to the return value of the ioctl.

Usually 0, however some ioctl's on Linux use the return
value as the output parameter.

arg: the value depends on the type of the input parameter Argp.

cstruct: contains the contents of the memory pointed to by Argp

integer/binary: an empty binary

An example of creating a tap device in a net namespace on Linux:

```
  {ok, Child} = prx:clone(Task, [clone_newnet]),
  {ok, FD} = prx:open(Child, "/dev/net/tun", [o_rdwr], 0),
  {ok, #{return_value = 0, arg = <<"tap", N, _/binary>>}} = prx:ioctl(Child, FD,
      tunsetiff, <<
      0:(16*8), % generate a tuntap device name
      (16#0002 bor 16#1000):2/native-unsigned-integer-unit:8, % IFF_TAP, IFF_NO_PI
      0:(14*8)
      >>),
  {ok, <<"tap", N>>}.
```

<a name="jail-2"></a>

### jail/2 ###

<pre><code>
jail(Task::<a href="#type-task">task()</a>, Arg1::#{version =&gt; <a href="alcove.md#type-uint32_t">alcove:uint32_t()</a>, path =&gt; iodata(), hostname =&gt; iodata(), jailname =&gt; iodata(), ip4 =&gt; [<a href="inet.md#type-ip4_address">inet:ip4_address()</a>], ip6 =&gt; [<a href="inet.md#type-ip6_address">inet:ip6_address()</a>]} | <a href="#type-cstruct">cstruct()</a>) -&gt; {ok, <a href="#type-int32_t">int32_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>
<br />

(FreeBSD only) jail(2) : restrict the current process in a system jail

<a name="kill-3"></a>

### kill/3 ###

<pre><code>
kill(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-pid_t">pid_t()</a>, Arg2 :: <a href="#type-constant">constant()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

kill(2) : terminate a process

<a name="lseek-4"></a>

### lseek/4 ###

<pre><code>
lseek(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-fd">fd()</a>,Arg2 :: <a href="#type-off_t">off_t()</a>,Arg3 :: <a href="#type-int32_t">int32_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

lseek(2) : set file offset for read/write

<a name="mkdir-3"></a>

### mkdir/3 ###

<pre><code>
mkdir(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: <a href="#type-mode_t">mode_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

mkdir(2) : create a directory

<a name="mkfifo-3"></a>

### mkfifo/3 ###

<pre><code>
mkfifo(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: <a href="#type-mode_t">mode_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

mkfifo(3) : create a named pipe

<a name="mount-6"></a>

### mount/6 ###

<pre><code>
mount(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: iodata(),Arg3 :: iodata(),Arg4 :: <a href="#type-uint64_t">uint64_t()</a> | [<a href="#type-constant">constant()</a>],Arg5 :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

mount(2) : mount a filesystem, Linux style

The arguments are:

* `source`
* `target`
* `filesystem type`
* `flags`
* `data`

An empty binary may be used to specify NULL.

For example, filesystems mounted in a Linux mount namespace may be
visible in the global mount namespace. To avoid this, first remount the
root filesystem within mount namespace using the `MS_REC|MS_PRIVATE`
flags:

```
  {ok, Task} = prx:clone(Parent, [clone_newns]),
  ok = prx:mount(Task, "none", "/", <<>>, [ms_rec, ms_private], <<>>).
```

On BSD systems, the Source argument is ignored and passed to
the system mount call as:

mount(FSType, Target, Flags, Data);

<a name="mount-7"></a>

### mount/7 ###

<pre><code>
mount(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: iodata(),Arg3 :: iodata(),Arg4 :: <a href="#type-uint64_t">uint64_t()</a> | [<a href="#type-constant">constant()</a>],Arg5 :: iodata(),Arg6 :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Solaris only) mount(2) : mount a filesystem

On Solaris, some mount options are passed in the Options argument
as a string of comma separated values terminated by a NULL.
Other platforms ignore the Options parameter.

<a name="open-3"></a>

### open/3 ###

<pre><code>
open(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: <a href="#type-int32_t">int32_t()</a> | [<a href="#type-constant">constant()</a>]) -&gt;{ok, <a href="#type-fd">fd()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

open(2) : returns a file descriptor associated with a file

Lists of values are OR'ed:

```
  prx:open(Task, "/etc/motd", [o_rdonly])
```

<a name="open-4"></a>

### open/4 ###

<pre><code>
open(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: <a href="#type-int32_t">int32_t()</a> | [<a href="#type-constant">constant()</a>],Arg3 :: <a href="#type-mode_t">mode_t()</a>) -&gt;{ok, <a href="#type-fd">fd()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

open(2) : create a file, specifying permissions

```
  prx:open(Task, "/tmp/test", [o_wronly,o_creat], 8#644)
```

<a name="parent-1"></a>

### parent/1 ###

<pre><code>
parent(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-task">task()</a> | noproc
</code></pre>

<a name="pidof-1"></a>

### pidof/1 ###

<pre><code>
pidof(Task :: <a href="#type-task">task()</a>) -&gt; <a href="#type-pid_t">pid_t()</a> | noproc
</code></pre>

retrieves the system PID of the process similar to getpid(2)

Returns the cached value for the PID of the system process.

```
  OSPid = prx:getpid(Task),
  OSPid = prx:pidof(Task).
```

<a name="pivot_root-3"></a>

### pivot_root/3 ###

<pre><code>
pivot_root(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) pivot_root(2) : change the root filesystem

<a name="pledge-3"></a>

### pledge/3 ###

<pre><code>
pledge(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata() | null,Arg2 :: iodata() | null) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(OpenBSD only) pledge(2) : restrict system operations

```
  prx:pledge(Task, "stdio proc exec", [])
```

<a name="prctl-6"></a>

### prctl/6 ###

<pre><code>
prctl(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-constant">constant()</a>,Arg2 :: <a href="#type-ptr_arg">ptr_arg()</a>,Arg3 :: <a href="#type-ptr_arg">ptr_arg()</a>,Arg4 :: <a href="#type-ptr_arg">ptr_arg()</a>,Arg5 :: <a href="#type-ptr_arg">ptr_arg()</a>) -&gt;{ok,integer(),<a href="#type-ptr_val">ptr_val()</a>,<a href="#type-ptr_val">ptr_val()</a>,<a href="#type-ptr_val">ptr_val()</a>,<a href="#type-ptr_val">ptr_val()</a>} |{error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) prctl(2) : operations on a process

This function can be used to set BPF syscall filters on processes
(seccomp mode).

A list can be used for prctl operations requiring a C structure
as an argument. List elements are used to contiguously populate
a buffer (it is up to the caller to add padding):

* `binary()`: the element is copied directly into the buffer

On return, the contents of the binary is returned to the
caller.

* `{ptr, N}`: N bytes of zero'ed memory is allocated. The pointer
is placed in the buffer.

On return, the contents of the memory is returned to the
caller.

* `{ptr, binary()}`

Memory equal to the size of the binary is allocated and
initialized with the contents of the binary.

On return, the contents of the memory is returned to the
caller.

For example, to enforce a seccomp filter:

```
  % NOTE: this filter will result in the port being sent a SIGSYS
  % The prx process requires the following syscalls to run:
  %    sys_exit
  %    sys_exit_group
  %    sys_getrlimit
  %    sys_poll
  %    sys_read
  %    sys_restart_syscall
  %    sys_rt_sigreturn
  %    sys_setrlimit
  %    sys_sigreturn
  %    sys_ugetrlimit
  %    sys_write
  %    sys_writev
  Arch = prx:call(Task, syscall_constant, [alcove:audit_arch]),
  Filter = [
      ?VALIDATE_ARCHITECTURE(Arch),
      ?EXAMINE_SYSCALL,
      sys_read,
      sys_write
  ],
  {ok,_,_,_,_,_} = prx:prctl(Task, pr_set_no_new_privs, 1, 0, 0, 0),
  Pad = (erlang:system_info({wordsize,external}) - 2) * 8,
  Prog = [
      <<(iolist_size(Filter) div 8):2/native-unsigned-integer-unit:8>>,
      <<0:Pad>>,
      {ptr, list_to_binary(Filter)}
  ],
  prx:prctl(Task, pr_set_seccomp, seccomp_mode_filter, Prog, 0, 0).
```

<a name="ptrace-5"></a>

### ptrace/5 ###

<pre><code>
ptrace(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-constant">constant()</a>,Arg2 :: <a href="#type-pid_t">pid_t()</a>,Arg3 :: <a href="#type-ptr_arg">ptr_arg()</a>,Arg4 :: <a href="#type-ptr_arg">ptr_arg()</a>) -&gt;{ok, integer(), <a href="#type-ptr_val">ptr_val()</a>, <a href="#type-ptr_val">ptr_val()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) ptrace(2) : trace processes

<a name="read-3"></a>

### read/3 ###

<pre><code>
read(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-fd">fd()</a>, Arg2 :: <a href="#type-size_t">size_t()</a>) -&gt;{ok, binary()} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

read(2) : read bytes from a file descriptor

<a name="readdir-2"></a>

### readdir/2 ###

<pre><code>
readdir(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt;{ok, [binary()]} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

readdir(3) : retrieve list of objects in a directory

<a name="reexec-1"></a>

### reexec/1 ###

<pre><code>
reexec(Task :: <a href="#type-task">task()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

Fork+exec prx process

Fork+exec is a way of randomizing the memory space of a process:

https://poolp.org/posts/2016-09-12/opensmtpd-6.0.0-is-released/

prx processes fork recursively: 
* the calls stack increases in size 
* the memory space layout is identical to the parent

After forking a prx process using fork/1, the controlling process will 
typically instruct the new prx process to execute a command using one 
of the exec(3) functions: execvp/2, execve/3.

Some "system" or "supervisor" type processes may remain in call mode: 
these processes can call reexec/1 to exec() the port.

On platforms supporting fexecve(2) (FreeBSD, Linux), prx will open a 
file descriptor to the port binary and use it to re-exec() the port.

On other OS'es, execve(2) will be used with the the default path to 
the port binary.

If the binary is not accessible or, on Linux, /proc is not mounted,
reexec/1 will fail.

<a name="reexec-3"></a>

### reexec/3 ###

<pre><code>
reexec(Task :: <a href="#type-task">task()</a>,Argv :: {fd, <a href="#type-int32_t">int32_t()</a>, iodata()} | iodata(),Env :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

Replace the port process image using execve(2)/fexecve(2)

Specify the port program path or a file descriptor to the binary and
the process environment.

<a name="replace_process_image-1"></a>

### replace_process_image/1 ###

<pre><code>
replace_process_image(Task :: <a href="#type-task">task()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

Alias for reexec/1

<a name="replace_process_image-3"></a>

### replace_process_image/3 ###

<pre><code>
replace_process_image(Task :: <a href="#type-task">task()</a>,Argv :: {fd, <a href="#type-int32_t">int32_t()</a>, iodata()} | iodata(),Env :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

Alias for reexec/3

<a name="rmdir-2"></a>

### rmdir/2 ###

<pre><code>
rmdir(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

rmdir(2) : delete a directory

<a name="seccomp-4"></a>

### seccomp/4 ###

<pre><code>
seccomp(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-constant">constant()</a>,Arg2 :: <a href="#type-constant">constant()</a>,Arg3 :: <a href="#type-cstruct">cstruct()</a>) -&gt;boolean()
</code></pre>

seccomp(2) : restrict system operations

See prctl/6.

<a name="select-5"></a>

### select/5 ###

<pre><code>
select(Task::<a href="#type-task">task()</a>, Readfds::[<a href="#type-fd">fd()</a>], Writefds::[<a href="#type-fd">fd()</a>], Exceptfds::[<a href="#type-fd">fd()</a>], Timeout::null | NULL | #{sec =&gt; <a href="#type-int64_t">int64_t()</a>, usec =&gt; <a href="#type-int64_t">int64_t()</a>}) -&gt; {ok, [<a href="#type-fd">fd()</a>], [<a href="#type-fd">fd()</a>], [<a href="#type-fd">fd()</a>]} | {error, <a href="#type-posix">posix()</a>}
</code></pre>
<br />

select(2) : poll a list of file descriptor for events

select/5 will block until an event occurs on a file descriptor,
a timeout is reached or interrupted by a signal.

The Timeout value may be:

* `null` (block forever)

* a map containing:

```
    sec : number of seconds to wait
    usec : number of microseconds to wait
```

For example:

```
  {ok,[],[],[]} = prx:select(Task, [], [], [], #{sec => 10, usec => 100}).
```


<a name="setcpid-3"></a>

### setcpid/3 ###

<pre><code>
setcpid(Task :: <a href="#type-task">task()</a>, Opt :: atom(), Val :: <a href="#type-int32_t">int32_t()</a>) -&gt;boolean()
</code></pre>

setcpid() : Set options for child process of prx control process

Control behaviour of an exec()'ed process.

See setcpid/4 for options.

<a name="setcpid-4"></a>

### setcpid/4 ###

<pre><code>
setcpid(Task :: <a href="#type-task">task()</a>,Pid :: <a href="#type-task">task()</a> | <a href="#type-cpid">cpid()</a> | <a href="#type-pid_t">pid_t()</a>,Opt :: atom(),Val :: <a href="#type-int32_t">int32_t()</a>) -&gt;boolean()
</code></pre>

setcpid() : Set options for child process of prx control process

* flowcontrol: enable rate limiting of the stdout and stderr
of a child process. stdin is not rate limited
(default: -1 (disabled))

0 : stdout/stderr for process is not read
1-2147483646 : read this many messages from the process
-1 : disable flow control

NOTE: the limit applies to stdout and stderr. If the limit
is set to 1, it is possible to get:

* 1 message from stdout
* 1 message from stderr
* 1 message from stdout and stderr

* signaloneof: the prx control process sends this signal
to the child process on shutdown (default: 15 (SIGTERM))

<a name="setenv-4"></a>

### setenv/4 ###

<pre><code>
setenv(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata(),Arg2 :: iodata(),Arg3 :: <a href="#type-int32_t">int32_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setenv(3) : set an environment variable

<a name="setgid-2"></a>

### setgid/2 ###

<pre><code>
setgid(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-gid_t">gid_t()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setgid(2) : set the GID of the process

<a name="setgroups-2"></a>

### setgroups/2 ###

<pre><code>
setgroups(Task :: <a href="#type-task">task()</a>, Arg1 :: [<a href="#type-gid_t">gid_t()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setgroups(2) : set the supplementary groups of the process

<a name="sethostname-2"></a>

### sethostname/2 ###

<pre><code>
sethostname(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

sethostname(2) : set the system hostname

This function is probably only useful if running in a uts namespace:

```
  {ok, Child} = prx:clone(Task, [clone_newuts]),
  ok = prx:sethostname(Child, "test"),
  Hostname1 = prx:gethostname(Task),
  Hostname2 = prx:gethostname(Child),
  Hostname1 =/= Hostname2.
```

<a name="setns-2"></a>

### setns/2 ###

<pre><code>
setns(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) setns(2) : attach to a namespace

A process namespace is represented as a path in the /proc
filesystem. The path is `/proc/<pid>/ns/<ns>`, where:

* `pid` = the system PID

* `ns` = a file representing the namespace

The available namespaces is dependent on the kernel version. You
can see which are supported by running:

```
   ls -al /proc/$$/ns
```

For example, to attach to another process' network namespace:

```
  {ok, Child1} = prx:clone(Task, [clone_newnet]),
  {ok, Child2} = prx:fork(Task),
  % Move Child2 into the Child1 network namespace
  {ok,FD} = prx:open(Child2,
   ["/proc/", integer_to_list(Child1), "/ns/net"], [o_rdonly], 0),
  ok = prx:setns(Child2, FD, 0),
  ok = prx:close(Child2, FD).
```

<a name="setns-3"></a>

### setns/3 ###

<pre><code>
setns(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: <a href="#type-constant">constant()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) setns(2) : attach to a namespace, specifying
namespace type

```
  ok = prx:setns(Task, FD, clone_newnet)
```

<a name="setopt-3"></a>

### setopt/3 ###

<pre><code>
setopt(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-prx_opt">prx_opt()</a>, Arg2 :: <a href="#type-int32_t">int32_t()</a>) -&gt;boolean()
</code></pre>

setopt() : set options for the prx control process

See getopt/3 for options.

<a name="setpgid-3"></a>

### setpgid/3 ###

<pre><code>
setpgid(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-pid_t">pid_t()</a>, Arg2 :: <a href="#type-pid_t">pid_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setpgid(2) : set process group

<a name="setpriority-4"></a>

### setpriority/4 ###

<pre><code>
setpriority(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-constant">constant()</a>,Arg2 :: <a href="#type-int32_t">int32_t()</a>,Arg3 :: <a href="#type-int32_t">int32_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setpriority(2) : set scheduling priority of process, process
group or user

<a name="setproctitle-2"></a>

### setproctitle/2 ###

<pre><code>
setproctitle(Task :: <a href="#type-task">task()</a>, Name :: iodata()) -&gt; ok
</code></pre>

setproctitle(3) : set the process title

Set the process title displayed in utilities like ps(1).

Linux systems may also want to set the command name using prctl/6:

```
  prx:prctl(Task, pr_set_name, <<"newname">>, 0, 0, 0)
```


<a name="setresgid-4"></a>

### setresgid/4 ###

<pre><code>
setresgid(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-gid_t">gid_t()</a>,Arg2 :: <a href="#type-gid_t">gid_t()</a>,Arg3 :: <a href="#type-gid_t">gid_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setresgid(2) : set real, effective and saved group ID

Supported on Linux and BSD's.

<a name="setresuid-4"></a>

### setresuid/4 ###

<pre><code>
setresuid(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-uid_t">uid_t()</a>,Arg2 :: <a href="#type-uid_t">uid_t()</a>,Arg3 :: <a href="#type-uid_t">uid_t()</a>) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setresuid(2) : set real, effective and saved user ID

Supported on Linux and BSD's.

<a name="setrlimit-3"></a>

### setrlimit/3 ###

<pre><code>
setrlimit(Task::<a href="#type-task">task()</a>, Resource::<a href="#type-constant">constant()</a>, Rlim::#{cur =&gt; <a href="#type-uint64_t">uint64_t()</a>, max =&gt; <a href="#type-uint64_t">uint64_t()</a>}) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>
<br />

setrlimit(2) : set a resource limit

<a name="setsid-1"></a>

### setsid/1 ###

<pre><code>
setsid(Task :: <a href="#type-task">task()</a>) -&gt; {ok, <a href="#type-pid_t">pid_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setsid(2) : create a new session

<a name="setuid-2"></a>

### setuid/2 ###

<pre><code>
setuid(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-uid_t">uid_t()</a>) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

setuid(2) : change UID

<a name="sh-2"></a>

### sh/2 ###

<pre><code>
sh(Task :: <a href="#type-task">task()</a>, Cmd :: iodata()) -&gt; binary() | {error, <a href="#type-posix">posix()</a>}
</code></pre>

<a name="sigaction-3"></a>

### sigaction/3 ###

<pre><code>
sigaction(Task :: <a href="#type-task">task()</a>,Signal :: <a href="#type-constant">constant()</a>,Arg2 ::atom() |{sig_info,fun((pid(), [<a href="#type-pid_t">pid_t()</a>], atom(), binary()) -&gt; any())} |&lt;&lt;&gt;&gt;) -&gt;{ok, atom()} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

sigaction(2) : set process behaviour for signals

* `sig_dfl` : uses the default behaviour for the signal

* `sig_ign` : ignores the signal

* `sig_info` : catches the signal and sends the controlling Erlang
process an event: `{signal, atom(), Info}`

'Info' is a binary containing the siginfo_t
structure. See sigaction(2) for details.

* `<<>>` : retrieve current handler for signal

Multiple caught signals of the same type may be reported as one event.

<a name="socket-4"></a>

### socket/4 ###

<pre><code>
socket(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-constant">constant()</a>,Arg2 :: <a href="#type-constant">constant()</a>,Arg3 :: <a href="#type-int32_t">int32_t()</a>) -&gt;{ok, <a href="#type-fd">fd()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

socket(2) : retrieve file descriptor for communication endpoint

```
  {ok, FD} = prx:socket(Task, af_inet, sock_stream, 0).
```

<a name="start_link-1"></a>

### start_link/1 ###

<pre><code>
start_link(Owner :: pid()) -&gt; {ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

<a name="stdin-2"></a>

### stdin/2 ###

<pre><code>
stdin(Task :: <a href="#type-task">task()</a>, Buf :: iodata()) -&gt; ok
</code></pre>

Send data to the standard input of the process.

<a name="stdio-2"></a>

### stdio/2 ###

<pre><code>
stdio(Task :: <a href="#type-task">task()</a>, Pid :: pid()) -&gt; ok | {error, badarg}
</code></pre>

assign a process to receive stdio

Change the process receiving prx standard output and standard error.

stdio/2 and controlling_process/2 can be used to transfer a prx process
between erlang processes without losing output when exec(3) is called:

~~~
ok = prx:stdio(Owner, NewOwner),
ok = prx:execvp(Owner, Argv),
ok = prx:controlling_process(Owner, NewOwner).
~~~

<a name="stop-1"></a>

### stop/1 ###

<pre><code>
stop(Task :: <a href="#type-task">task()</a>) -&gt; ok
</code></pre>

terminate the task

<a name="sudo-0"></a>

### sudo/0 ###

<pre><code>
sudo() -&gt; ok
</code></pre>

Convenience function to fork a privileged process in the shell

Sets the application environment so prx can fork a privileged
process. `sudo` must be configured to run the prx binary.

The application environment must be set before prx:fork/0 is called.

Equivalent to:

```
  application:set_env(prx, options, [{exec, "sudo -n"}]),
  {ok, Task} = prx:fork(),
  0 = prx:getuid(Task).
```

<a name="sudo-1"></a>

### sudo/1 ###

<pre><code>
sudo(Exec :: string()) -&gt; ok
</code></pre>

Convenience function to fork a privileged process in the shell

Allows specifying the command. For example, on OpenBSD:

```
  prx:sudo("doas"),
  {ok, Task} = prx:fork(),
  0 = prx:getuid(Task).
```

<a name="task-3"></a>

### task/3 ###

<pre><code>
task(Task :: <a href="#type-task">task()</a>,Ops :: [<a href="prx_task.md#type-op">prx_task:op()</a> | [<a href="prx_task.md#type-op">prx_task:op()</a>]],State :: any()) -&gt;{ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

<a name="task-4"></a>

### task/4 ###

<pre><code>
task(Task :: <a href="#type-task">task()</a>,Ops :: [<a href="prx_task.md#type-op">prx_task:op()</a> | [<a href="prx_task.md#type-op">prx_task:op()</a>]],State :: any(),Config :: [<a href="prx_task.md#type-config">prx_task:config()</a>]) -&gt;{ok, <a href="#type-task">task()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

<a name="umount-2"></a>

### umount/2 ###

<pre><code>
umount(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

umount(2) : unmount a filesystem

On BSD systems, calls unmount(2).

<a name="umount2-3"></a>

### umount2/3 ###

<pre><code>
umount2(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata(), Arg2 :: [<a href="#type-constant">constant()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

umount2(2) : unmount a filesystem

On BSD systems, calls unmount(2).

<a name="unlink-2"></a>

### unlink/2 ###

<pre><code>
unlink(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt; ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

unlink(2) : delete references to a file

<a name="unsetenv-2"></a>

### unsetenv/2 ###

<pre><code>
unsetenv(Task :: <a href="#type-task">task()</a>, Arg1 :: iodata()) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

unsetenv(3) : remove an environment variable

<a name="unshare-2"></a>

### unshare/2 ###

<pre><code>
unshare(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-int32_t">int32_t()</a> | [<a href="#type-constant">constant()</a>]) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(Linux only) unshare(2) : allows creating a new namespace in
the current process

unshare(2) lets you make a new namespace without calling clone(2):

```
  % The port is now running in a namespace without network access.
  ok = prx:unshare(Task, [clone_newnet]).
```

<a name="unveil-3"></a>

### unveil/3 ###

<pre><code>
unveil(Task :: <a href="#type-task">task()</a>,Arg1 :: iodata() | null,Arg2 :: iodata() | null) -&gt;ok | {error, <a href="#type-posix">posix()</a>}
</code></pre>

(OpenBSD only) unveil(2) : restrict filesystem view

```
  prx:unveil(Task, "/bin", "rx")
```

<a name="waitpid-3"></a>

### waitpid/3 ###

<pre><code>
waitpid(Task :: <a href="#type-task">task()</a>,Arg1 :: <a href="#type-pid_t">pid_t()</a>,Arg2 :: <a href="#type-int32_t">int32_t()</a> | [<a href="#type-constant">constant()</a>]) -&gt;{ok, <a href="#type-pid_t">pid_t()</a>, <a href="#type-int32_t">int32_t()</a>, [<a href="#type-waitstatus">waitstatus()</a>]} |{error, <a href="#type-posix">posix()</a>}
</code></pre>

waitpid(2) : wait for child process

To use waitpid/3, disable handling of child processes by the event
loop:

```
  {ok, sig_dfl} = prx:sigaction(Task, sigchld, sig_info),
  {ok, Child} = prx:fork(Task),
  Pid = prx:getpid(Child),
  ok = prx:exit(Child, 2),
  {ok, Pid, _, [{exit_status, 2}]} = prx:waitpid(Task, Pid, [wnohang]).
```

<a name="write-3"></a>

### write/3 ###

<pre><code>
write(Task :: <a href="#type-task">task()</a>, Arg1 :: <a href="#type-fd">fd()</a>, Arg2 :: iodata()) -&gt;{ok, <a href="#type-ssize_t">ssize_t()</a>} | {error, <a href="#type-posix">posix()</a>}
</code></pre>

write(2): writes a buffer to a file descriptor and returns the
number of bytes written.

