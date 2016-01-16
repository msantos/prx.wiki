  ----------------------------------- ------------------------------------------------------
  [Overview](overview-summary.html)   [![erlang logo](erlang.png)](http://www.erlang.org/)
  ----------------------------------- ------------------------------------------------------

* * * * *

Module prx
==========

-   [Data Types](#types)
-   [Function Index](#index)
-   [Function Details](#functions)

Copyright © 2015 Michael Santos \<michael.santos@gmail.com\>

**Behaviours:** [`gen_fsm`](gen_fsm.html).

Data Types
----------

### child() {.typedecl}

`child() = #{pid => pid_t(), exec => boolean(), fdctl => fd(), stdin => fd(), stdout => fd(), stderr => fd()}`

### constant() {.typedecl}

`constant() = atom() | integer()`

### cstruct() {.typedecl}

`cstruct() = [binary() | {ptr, binary() | non_neg_integer()}, ...]`

### fd() {.typedecl}

`fd() = int32_t()`

### gid\_t() {.typedecl}

`gid_t() = uint32_t()`

### int32\_t() {.typedecl}

`int32_t() = -2147483647..2147483647`

### int64\_t() {.typedecl}

`int64_t() = -9223372036854775807..9223372036854775807`

### mode\_t() {.typedecl}

`mode_t() = uint32_t()`

### off\_t() {.typedecl}

`off_t() = uint64_t()`

### pid\_t() {.typedecl}

`pid_t() = int32_t()`

### posix() {.typedecl}

`posix() = alcove:posix()`

### prctl\_arg() {.typedecl}

`prctl_arg() = binary() | constant() | cstruct()`

### prctl\_val() {.typedecl}

`prctl_val() = binary() | integer() | cstruct()`

### size\_t() {.typedecl}

`size_t() = uint64_t()`

### ssize\_t() {.typedecl}

`ssize_t() = int64_t()`

### task() {.typedecl}

`task() = pid()`

### uid\_t() {.typedecl}

`uid_t() = uint32_t()`

### uint32\_t() {.typedecl}

`uint32_t() = 0..4294967295`

### uint64\_t() {.typedecl}

`uint64_t() = 0..18446744073709551615`

Function Index
--------------

+--------------------------------------+--------------------------------------+
| [atexit/2](#atexit-2)                | Register a function to be called at  |
|                                      | task termination.                    |
+--------------------------------------+--------------------------------------+
| [call/3](#call-3)                    | Make a synchronous call into the     |
|                                      | port driver.                         |
+--------------------------------------+--------------------------------------+
| [cap\_enter/1](#cap_enter-1)         | (FreeBSD only) cap\_enter(2) : put   |
|                                      | process into capability mode.        |
+--------------------------------------+--------------------------------------+
| [cap\_fcntls\_limit/3](#cap_fcntls_l | (FreeBSD only) cap\_fcntls\_limit(2) |
| imit-3)                              | : set allowed fnctl(2) commands on   |
|                                      | file descriptor.                     |
+--------------------------------------+--------------------------------------+
| [cap\_getmode/1](#cap_getmode-1)     | (FreeBSD only) cap\_getmode(2) :     |
|                                      | returns capability mode status of    |
|                                      | process:                             |
|                                      |        0 : false                     |
|                                      |        1 : true                      |
+--------------------------------------+--------------------------------------+
| [cap\_rights\_limit/3](#cap_rights_l | (FreeBSD only) cap\_rights\_limit(2) |
| imit-3)                              | : set allowed rights(4) of file      |
|                                      | descriptor.                          |
+--------------------------------------+--------------------------------------+
| [chdir/2](#chdir-2)                  | chdir(2) : change process current    |
|                                      | working directory.                   |
+--------------------------------------+--------------------------------------+
| [children/1](#children-1)            | Returns the list of child PIDs for   |
|                                      | this process.                        |
+--------------------------------------+--------------------------------------+
| [chmod/3](#chmod-3)                  | chmod(2) : change file permissions.  |
+--------------------------------------+--------------------------------------+
| [chown/4](#chown-4)                  | chown(2) : change file ownership.    |
+--------------------------------------+--------------------------------------+
| [chroot/2](#chroot-2)                | chroot(2) : change root directory.   |
+--------------------------------------+--------------------------------------+
| [clearenv/1](#clearenv-1)            | clearenv(3) : zero process           |
|                                      | environment.                         |
+--------------------------------------+--------------------------------------+
| [clone/2](#clone-2)                  | (Linux only) clone(2) : create a new |
|                                      | process.                             |
+--------------------------------------+--------------------------------------+
| [close/2](#close-2)                  | close(2) : close a file descriptor.  |
+--------------------------------------+--------------------------------------+
| [cmd/2](#cmd-2)                      |                                      |
+--------------------------------------+--------------------------------------+
| [drv/1](#drv-1)                      |                                      |
+--------------------------------------+--------------------------------------+
| [environ/1](#environ-1)              | environ(7) : return the process      |
|                                      | environment variables.               |
+--------------------------------------+--------------------------------------+
| [execve/3](#execve-3)                | execve(2) : replace the process      |
|                                      | image, specifying the environment    |
|                                      | for the new process image.           |
+--------------------------------------+--------------------------------------+
| [execvp/2](#execvp-2)                | execvp(2) : replace the current      |
|                                      | process image using the search path. |
+--------------------------------------+--------------------------------------+
| [exit/2](#exit-2)                    | exit(3) : cause the child process to |
|                                      | exit.                                |
+--------------------------------------+--------------------------------------+
| [fcntl/3](#fcntl-3)                  | fcntl(2) : perform operations on a   |
|                                      | file descriptor.                     |
+--------------------------------------+--------------------------------------+
| [fexecve/4](#fexecve-4)              | fexecve(2) : replace the process     |
|                                      | image, specifying the environment    |
|                                      | for the new process image, using a   |
|                                      | previously opened file descriptor.   |
+--------------------------------------+--------------------------------------+
| [fork/0](#fork-0)                    | fork(2) : create a new system        |
|                                      | process.                             |
+--------------------------------------+--------------------------------------+
| [fork/1](#fork-1)                    | fork(2) : create a child process.    |
+--------------------------------------+--------------------------------------+
| [forkchain/1](#forkchain-1)          |                                      |
+--------------------------------------+--------------------------------------+
| [getcwd/1](#getcwd-1)                | getcwd(3) : return the current       |
|                                      | working directory.                   |
+--------------------------------------+--------------------------------------+
| [getenv/2](#getenv-2)                | getenv(3) : retrieve an environment  |
|                                      | variable.                            |
+--------------------------------------+--------------------------------------+
| [getgid/1](#getgid-1)                | getgid(2) : retrieve the processes'  |
|                                      | group ID.                            |
+--------------------------------------+--------------------------------------+
| [getgroups/1](#getgroups-1)          | getgroups(2) : retrieve the list of  |
|                                      | supplementary groups.                |
+--------------------------------------+--------------------------------------+
| [gethostname/1](#gethostname-1)      | gethostname(2) : retrieve the system |
|                                      | hostname.                            |
+--------------------------------------+--------------------------------------+
| [getpgrp/1](#getpgrp-1)              | getpgrp(2) : retrieve the process    |
|                                      | group.                               |
+--------------------------------------+--------------------------------------+
| [getpid/1](#getpid-1)                | getpid(2) : retrieve the system PID  |
|                                      | of the process.                      |
+--------------------------------------+--------------------------------------+
| [getpriority/3](#getpriority-3)      | getpriority(2) : retrieve scheduling |
|                                      | priority of process, process group   |
|                                      | or user.                             |
+--------------------------------------+--------------------------------------+
| [getresgid/1](#getresgid-1)          | getresgid(2) : get real, effective   |
|                                      | and saved group ID.                  |
+--------------------------------------+--------------------------------------+
| [getresuid/1](#getresuid-1)          | getresuid(2) : get real, effective   |
|                                      | and saved user ID.                   |
+--------------------------------------+--------------------------------------+
| [getrlimit/2](#getrlimit-2)          | getrlimit(2) : retrieve the resource |
|                                      | limits for a process.                |
+--------------------------------------+--------------------------------------+
| [getsid/2](#getsid-2)                | getsid(2) : retrieve the session ID. |
+--------------------------------------+--------------------------------------+
| [getuid/1](#getuid-1)                | getuid(2) : returns the process user |
|                                      | ID.                                  |
+--------------------------------------+--------------------------------------+
| [ioctl/4](#ioctl-4)                  | ioctl(2) : control device.           |
+--------------------------------------+--------------------------------------+
| [jail/2](#jail-2)                    | (FreeBSD only) jail(2) : restrict    |
|                                      | the current process in a system      |
|                                      | jail.                                |
+--------------------------------------+--------------------------------------+
| [kill/3](#kill-3)                    | kill(2) : terminate a process.       |
+--------------------------------------+--------------------------------------+
| [lseek/4](#lseek-4)                  | lseek(2) : set file offset for       |
|                                      | read/write.                          |
+--------------------------------------+--------------------------------------+
| [mkdir/3](#mkdir-3)                  | mkdir(2) : create a directory.       |
+--------------------------------------+--------------------------------------+
| [mkfifo/3](#mkfifo-3)                | mkfifo(3) : create a named pipe.     |
+--------------------------------------+--------------------------------------+
| [mount/6](#mount-6)                  | mount(2) : mount a filesystem, Linux |
|                                      | style.                               |
+--------------------------------------+--------------------------------------+
| [mount/7](#mount-7)                  |                                      |
+--------------------------------------+--------------------------------------+
| [open/3](#open-3)                    | open(2) : returns a file descriptor  |
|                                      | associated with a file.              |
+--------------------------------------+--------------------------------------+
| [open/4](#open-4)                    |                                      |
+--------------------------------------+--------------------------------------+
| [pivot\_root/3](#pivot_root-3)       | pivot\_root(2) : change the root     |
|                                      | filesystem.                          |
+--------------------------------------+--------------------------------------+
| [prctl/6](#prctl-6)                  | (Linux only) prctl(2) : operations   |
|                                      | on a process.                        |
+--------------------------------------+--------------------------------------+
| [read/3](#read-3)                    | read(2) : read bytes from a file     |
|                                      | descriptor.                          |
+--------------------------------------+--------------------------------------+
| [readdir/2](#readdir-2)              | readdir(3) : retrieve list of        |
|                                      | objects in a directory.              |
+--------------------------------------+--------------------------------------+
| [replace\_process\_image/1](#replace | Replace the port process image using |
| _process_image-1)                    | exec().                              |
+--------------------------------------+--------------------------------------+
| [replace\_process\_image/2](#replace |                                      |
| _process_image-2)                    |                                      |
+--------------------------------------+--------------------------------------+
| [rmdir/2](#rmdir-2)                  | rmdir(2) : delete a directory.       |
+--------------------------------------+--------------------------------------+
| [select/5](#select-5)                | select(2) : poll a list of file      |
|                                      | descriptor for events.               |
+--------------------------------------+--------------------------------------+
| [setenv/4](#setenv-4)                | setenv(3) : set an environment       |
|                                      | variable.                            |
+--------------------------------------+--------------------------------------+
| [setgid/2](#setgid-2)                | setgid(2) : set the GID of the       |
|                                      | process.                             |
+--------------------------------------+--------------------------------------+
| [setgroups/2](#setgroups-2)          | setgroups(2) : set the supplementary |
|                                      | groups of the process.               |
+--------------------------------------+--------------------------------------+
| [sethostname/2](#sethostname-2)      | sethostname(2) : set the system      |
|                                      | hostname.                            |
+--------------------------------------+--------------------------------------+
| [setns/2](#setns-2)                  | (Linux only) setns(2) : attach to a  |
|                                      | namespace.                           |
+--------------------------------------+--------------------------------------+
| [setns/3](#setns-3)                  |                                      |
+--------------------------------------+--------------------------------------+
| [setpgid/3](#setpgid-3)              | setpgid(2) : set process group.      |
+--------------------------------------+--------------------------------------+
| [setpriority/4](#setpriority-4)      | setpriority(2) : set scheduling      |
|                                      | priority of process, process group   |
|                                      | or user.                             |
+--------------------------------------+--------------------------------------+
| [setproctitle/2](#setproctitle-2)    | setproctitle(3) : set the process    |
|                                      | title.                               |
+--------------------------------------+--------------------------------------+
| [setresgid/4](#setresgid-4)          | setresgid(2) : set real, effective   |
|                                      | and saved group ID.                  |
+--------------------------------------+--------------------------------------+
| [setresuid/4](#setresuid-4)          | setresuid(2) : set real, effective   |
|                                      | and saved user ID.                   |
+--------------------------------------+--------------------------------------+
| [setrlimit/3](#setrlimit-3)          | setrlimit(2) : set a resource limit. |
+--------------------------------------+--------------------------------------+
| [setsid/1](#setsid-1)                | setsid(2) : create a new session.    |
+--------------------------------------+--------------------------------------+
| [setuid/2](#setuid-2)                | setuid(2) : change UID.              |
+--------------------------------------+--------------------------------------+
| [sh/2](#sh-2)                        |                                      |
+--------------------------------------+--------------------------------------+
| [sigaction/3](#sigaction-3)          | sigaction(2) : set process behaviour |
|                                      | for signals.                         |
+--------------------------------------+--------------------------------------+
| [start\_link/1](#start_link-1)       |                                      |
+--------------------------------------+--------------------------------------+
| [stdin/2](#stdin-2)                  | Send data to the standard input of   |
|                                      | the process.                         |
+--------------------------------------+--------------------------------------+
| [stop/1](#stop-1)                    | terminate the task.                  |
+--------------------------------------+--------------------------------------+
| [task/4](#task-4)                    |                                      |
+--------------------------------------+--------------------------------------+
| [umount/2](#umount-2)                | umount(2) : unmount a filesystem.    |
+--------------------------------------+--------------------------------------+
| [unlink/2](#unlink-2)                | unlink(2) : delete references to a   |
|                                      | file.                                |
+--------------------------------------+--------------------------------------+
| [unsetenv/2](#unsetenv-2)            | unsetenv(3) : remove an environment  |
|                                      | variable.                            |
+--------------------------------------+--------------------------------------+
| [unshare/2](#unshare-2)              | (Linux only) unshare(2) : allows     |
|                                      | creating a new namespace in the      |
|                                      | current process.                     |
+--------------------------------------+--------------------------------------+
| [write/3](#write-3)                  | write(2): writes a buffer to a file  |
|                                      | descriptor and returns the number of |
|                                      | bytes written.                       |
+--------------------------------------+--------------------------------------+

Function Details
----------------

### atexit/2 {.function}

`atexit(Task::task(), Fun::fun((pid(), [pid_t()], pid_t()) -> any())) -> ok`\

Register a function to be called at task termination

The atexit function runs in the parent of the process. atexit/2 must use
prx\_drv:call/4 to manipulate the task.

The default function closes stdin, stdout and stderr of the system
process:

      fun(Drv, ForkChain, Pid) ->
       prx_drv:call(Drv, ForkChain, close, [maps:get(stdout, Pid)]),
       prx_drv:call(Drv, ForkChain, close, [maps:get(stdin, Pid)]),
       prx_drv:call(Drv, ForkChain, close, [maps:get(stderr, Pid)])
      end

### call/3 {.function}

`call(Task::task(), Call::atom(), Argv::[any()]) -> any()`\

Make a synchronous call into the port driver.

The list of available calls and their arguments can be found here:

[`https://github.com/msantos/alcove#alcove-1`](https://github.com/msantos/alcove#alcove-1)

For example, to directly call `alcove:execve/5`:

      call(Task, execve,
       ["/bin/ls", ["/bin/ls", "-al"], ["HOME=/home/foo"]])

### cap\_enter/1 {.function}

`cap_enter(Task::task()) -> ok | {error, posix()}`\

(FreeBSD only) cap\_enter(2) : put process into capability mode

### cap\_fcntls\_limit/3 {.function}

`cap_fcntls_limit(Task::task(), Arg1::fd(), Arg2::[constant()]) -> ok | {error, posix()}`\

(FreeBSD only) cap\_fcntls\_limit(2) : set allowed fnctl(2) commands on
file descriptor

### cap\_getmode/1 {.function}

`cap_getmode(Task::task()) -> {ok, 0 | 1} | {error, posix()}`\

(FreeBSD only) cap\_getmode(2) : returns capability mode status of
process:

       0 : false
       1 : true

### cap\_rights\_limit/3 {.function}

`cap_rights_limit(Task::task(), Arg1::fd(), Arg2::[constant()]) -> ok | {error, posix()}`\

(FreeBSD only) cap\_rights\_limit(2) : set allowed rights(4) of file
descriptor

### chdir/2 {.function}

`chdir(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

chdir(2) : change process current working directory.

### children/1 {.function}

`children(Task::task()) -> [child()]`\

Returns the list of child PIDs for this process.

Each child task is a map composed of:

-   pid: system pid
-   exec: true if the child has called exec()
-   fdctl: parent end of CLOEXEC file descriptor used to monitor if the
    child process has called exec()
-   stdin: parent end of the child process' standard input
-   stdout: parent end of the child process' standard output
-   stderr: parent end of the child process' standard error

### chmod/3 {.function}

`chmod(Task::task(), Arg1::iodata(), Arg2::mode_t()) -> ok | {error, posix()}`\

chmod(2) : change file permissions

### chown/4 {.function}

`chown(Task::task(), Arg1::iodata(), Arg2::uid_t(), Arg3::gid_t()) -> ok | {error, posix()}`\

chown(2) : change file ownership

### chroot/2 {.function}

`chroot(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

chroot(2) : change root directory

### clearenv/1 {.function}

`clearenv(Task::task()) -> ok | {error, posix()}`\

clearenv(3) : zero process environment

### clone/2 {.function}

`clone(Task::task(), Flags::[constant()]) -> {ok, task()} | {error, posix()}`\

(Linux only) clone(2) : create a new process

### close/2 {.function}

`close(Task::task(), Arg1::fd()) -> ok | {error, posix()}`\

close(2) : close a file descriptor.

### cmd/2 {.function}

`cmd(Task::task(), Cmd::[iodata()]) -> binary() | {error, posix()}`\

### drv/1 {.function}

`drv(Task::task()) -> pid()`\

### environ/1 {.function}

`environ(Task::task()) -> [binary()]`\

environ(7) : return the process environment variables

### execve/3 {.function}

`execve(Task::task(), Argv::[iodata()], Env::[iodata()]) -> ok | {error, posix()}`\

execve(2) : replace the process image, specifying the environment for
the new process image.

### execvp/2 {.function}

`execvp(Task::task(), Argv::[iodata()]) -> ok | {error, posix()}`\

execvp(2) : replace the current process image using the search path

### exit/2 {.function}

`exit(Task::task(), Arg1::int32_t()) -> ok`\

exit(3) : cause the child process to exit

### fcntl/3 {.function}

`fcntl(Task::task(), Arg1::fd(), Arg2::constant()) -> {ok, int64_t()} | {error, posix()}`\

fcntl(2) : perform operations on a file descriptor

### fexecve/4 {.function}

`fexecve(Task::task(), FD::int32_t(), Argv::[iodata()], Env::[iodata()]) -> ok | {error, posix()}`\

fexecve(2) : replace the process image, specifying the environment for
the new process image, using a previously opened file descriptor. The
file descriptor can be set to close after exec() by passing the
O\_CLOEXEC flag to open:

      {ok, FD} = prx:open(Task, "/bin/ls", [o_rdonly,o_cloexec]),
      ok = prx:fexecve(Task, FD, ["-al"], ["FOO=123"]).

### fork/0 {.function}

`fork() -> {ok, task()} | {error, posix()}`\

fork(2) : create a new system process

The behaviour of the process can be controlled by setting the
application environment:

      Option = {exec, string()}
       | {progname, string()}
       | {ctldir, string()}

-   `{exec, Exec}`

    Default: ""

    Sets a command to run the port under such as sudo or valgrind.

    For example, to start the process as root:

          application:set_env(prx, options, [{exec, "sudo -n"}])

-   `{progname, Path}`

    Default: priv/prx

    Sets the path to the prx executable.

-   `{ctldir, Path}`

    Default: priv

    A control directory writable by the prx port process (the Unix
    process may be running under a different user than the Erlang VM).

    The control directory contains a FIFO shared by beam and the port
    process which is used to notify the Erlang VM that the port process
    has called exec().

### fork/1 {.function}

`fork(Task::task()) -> {ok, task()} | {error, posix()}`\

fork(2) : create a child process

Forks child processes from an existing task. For example:

      {ok, Task} = prx:fork(),             % PID 16341
      {ok, Child1} = prx:fork(Task),       % PID 16349
      {ok, Child2} = prx:fork(Task),       % PID 16352
      {ok, Child2a} = prx:fork(Child2),    % PID 16354
      {ok, Child2aa} = prx:fork(Child2a),  % PID 16357
      {ok, Child2ab} = prx:fork(Child2a).  % PID 16482

Results in a process tree:

      prx(16341)-+-prx(16349)
                 `-prx(16352)---prx(16354)-+-prx(16357)
                                           `-prx(16482)

### forkchain/1 {.function}

`forkchain(Task::task()) -> [pid_t()]`\

### getcwd/1 {.function}

`getcwd(Task::task()) -> {ok, binary()} | {error, posix()}`\

getcwd(3) : return the current working directory

### getenv/2 {.function}

`getenv(Task::task(), Arg1::iodata()) -> binary() | false`\

getenv(3) : retrieve an environment variable

### getgid/1 {.function}

`getgid(Task::task()) -> gid_t()`\

getgid(2) : retrieve the processes' group ID

### getgroups/1 {.function}

`getgroups(Task::task()) -> {ok, [gid_t()]} | {error, posix()}`\

getgroups(2) : retrieve the list of supplementary groups

### gethostname/1 {.function}

`gethostname(Task::task()) -> {ok, binary()} | {error, posix()}`\

gethostname(2) : retrieve the system hostname

### getpgrp/1 {.function}

`getpgrp(Task::task()) -> pid_t()`\

getpgrp(2) : retrieve the process group.

### getpid/1 {.function}

`getpid(Task::task()) -> pid_t()`\

getpid(2) : retrieve the system PID of the process.

### getpriority/3 {.function}

`getpriority(Task::task(), Arg1::constant(), Arg2::int32_t()) -> {ok, int32_t()} | {error, posix()}`\

getpriority(2) : retrieve scheduling priority of process, process group
or user

### getresgid/1 {.function}

`getresgid(Task::task()) -> {ok, gid_t(), gid_t(), gid_t()} | {error, posix()}`\

getresgid(2) : get real, effective and saved group ID

Supported on Linux and BSD's.

### getresuid/1 {.function}

`getresuid(Task::task()) -> {ok, uid_t(), uid_t(), uid_t()} | {error, posix()}`\

getresuid(2) : get real, effective and saved user ID

Supported on Linux and BSD's.

### getrlimit/2 {.function}

`getrlimit(Task::task(), Resource::constant()) -> {ok, #{cur => uint64_t(), max => uint64_t()}} | {error, posix()}`\

getrlimit(2) : retrieve the resource limits for a process

### getsid/2 {.function}

`getsid(Task::task(), Arg1::pid_t()) -> {ok, pid_t()} | {error, posix()}`\

getsid(2) : retrieve the session ID

### getuid/1 {.function}

`getuid(Task::task()) -> uid_t()`\

getuid(2) : returns the process user ID

### ioctl/4 {.function}

`ioctl(Task::task(), Arg1::fd(), Arg2::constant(), Arg3::cstruct()) -> {ok, iodata()} | {error, posix()}`\

ioctl(2) : control device

Controls a device using a file descriptor previously obtained using
open/5.

Argp can be either a binary or a list represention of a C struct. See
prctl/7 below for a description of the list elements.

An example of creating a tap device in a net namespace on Linux:

      {ok, Child} = prx:clone(Task, [clone_newnet]),
      {ok, FD} = prx:open(Child, "/dev/net/tun", [o_rdwr], 0),
      {ok, <<"tap", N, _/binary>>} = prx:ioctl(Child, FD,
          tunsetiff, <<
          0:(16*8), % generate a tuntap device name
          (16#0002 bor 16#1000):2/native-unsigned-integer-unit:8, % IFF_TAP, IFF_NO_PI
          0:(14*8)
          >>),
      {ok, <<"tap", N>>}.

### jail/2 {.function}

`jail(Task::task(), Arg1::#{version => alcove:uint32_t(), path => iodata(), hostname => iodata(), jailname => iodata(), ip4 => [inet:ip4_address()], ip6 => [inet:ip6_address()]} | cstruct()) -> {ok, int32_t()} | {error, posix()}`\

(FreeBSD only) jail(2) : restrict the current process in a system jail

### kill/3 {.function}

`kill(Task::task(), Arg1::pid_t(), Arg2::constant()) -> ok | {error, posix()}`\

kill(2) : terminate a process

### lseek/4 {.function}

`lseek(Task::task(), Arg1::fd(), Arg2::off_t(), Arg3::int32_t()) -> ok | {error, posix()}`\

lseek(2) : set file offset for read/write

### mkdir/3 {.function}

`mkdir(Task::task(), Arg1::iodata(), Arg2::mode_t()) -> ok | {error, posix()}`\

mkdir(2) : create a directory

### mkfifo/3 {.function}

`mkfifo(Task::task(), Arg1::iodata(), Arg2::mode_t()) -> ok | {error, posix()}`\

mkfifo(3) : create a named pipe

### mount/6 {.function}

`mount(Task::task(), Arg1::iodata(), Arg2::iodata(), Arg3::iodata(), Arg4::uint64_t() | [constant()], Arg5::iodata()) -> ok | {error, posix()}`\

mount(2) : mount a filesystem, Linux style

On BSD systems, the Source argument is ignored and passed to the system
mount call as:

mount(FSType, Target, Flags, Data);

On Solaris, some mount options are passed in the Options argument as a
string of comma separated values terminated by a NULL. Other platforms
ignore the Options parameter.

### mount/7 {.function}

`mount(Task::task(), Arg1::iodata(), Arg2::iodata(), Arg3::iodata(), Arg4::uint64_t() | [constant()], Arg5::iodata(), Arg6::iodata()) -> ok | {error, posix()}`\

### open/3 {.function}

`open(Task::task(), Arg1::iodata(), Arg2::int32_t() | [constant()]) -> {ok, fd()} | {error, posix()}`\

open(2) : returns a file descriptor associated with a file

Lists of values are OR'ed:

      prx:open(Task, "/tmp/test", [o_wronly,o_creat], 8#644)

### open/4 {.function}

`open(Task::task(), Arg1::iodata(), Arg2::int32_t() | [constant()], Arg3::mode_t()) -> {ok, fd()} | {error, posix()}`\

### pivot\_root/3 {.function}

`pivot_root(Task::task(), Arg1::iodata(), Arg2::iodata()) -> ok | {error, posix()}`\

pivot\_root(2) : change the root filesystem

### prctl/6 {.function}

`prctl(Task::task(), Arg1::constant(), Arg2::prctl_arg(), Arg3::prctl_arg(), Arg4::prctl_arg(), Arg5::prctl_arg()) -> {ok, integer(), prctl_val(), prctl_val(), prctl_val(), prctl_val()} | {error, posix()}`\

(Linux only) prctl(2) : operations on a process

This function can be used to set BPF syscall filters on processes
(seccomp mode).

A list can be used for prctl operations requiring a C structure as an
argument. List elements are used to contiguously populate a buffer (it
is up to the caller to add padding):

-   binary(): the element is copied directly into the buffer

    On return, the contents of the binary is returned to the caller.

-   {ptr, N}: N bytes of memory is allocated and zero'ed. The pointer is
    placed in the buffer.

    On return, the contents of the memory is returned to the caller.

-   {ptr, binary()}:

    Memory equal to the size of the binary is allocated and initialized
    with the contents of the binary.

    On return, the contents of the memory is returned to the caller.

For example, to enforce a seccomp filter:

      % NOTE: this filter will cause the port to receive a SIGSYS
      % See test/alcove_seccomp_tests.erl for all the syscalls
      % required for the port process to run
     
      Arch = alcove:define(Drv, [], alcove:audit_arch()),
      Filter = [
          ?VALIDATE_ARCHITECTURE(Arch),
          ?EXAMINE_SYSCALL,
          sys_read,
          sys_write
      ],
     
      {ok,_,_,_,_,_} = alcove:prctl(Drv, [], pr_set_no_new_privs, 1, 0, 0, 0),
      Pad = (erlang:system_info({wordsize,external}) - 2) * 8,
     
      Prog = [
          <<(iolist_size(Filter) div 8):2/native-unsigned-integer-unit:8>>,
          <<0:Pad>>,
          {ptr, list_to_binary(Filter)}
      ],
      alcove:prctl(Drv, [], pr_set_seccomp, seccomp_mode_filter, Prog, 0, 0).

### read/3 {.function}

`read(Task::task(), Arg1::fd(), Arg2::size_t()) -> {ok, binary()} | {error, posix()}`\

read(2) : read bytes from a file descriptor

### readdir/2 {.function}

`readdir(Task::task(), Arg1::iodata()) -> {ok, [binary()]} | {error, posix()}`\

readdir(3) : retrieve list of objects in a directory

### replace\_process\_image/1 {.function}

`replace_process_image(Task::task()) -> ok | {error, eacces}`\

Replace the port process image using exec()

The call stack of the child processes grow because the port process
forks recursively. The stack layout will also be the same as the parent,
defeating ASLR protections.

For most processes this is not a concern: the process will call exec()
after performing some operations.

Some "system" or "supervisor" type processes may remain in call mode:
these processes can call replace\_process\_image/1 to exec() the port.

### replace\_process\_image/2 {.function}

`replace_process_image(Task::task(), Argv::[iodata()]) -> ok | {error, eacces}`\

### rmdir/2 {.function}

`rmdir(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

rmdir(2) : delete a directory

### select/5 {.function}

`select(Task::task(), Readfds::[fd()], Writefds::[fd()], Exceptfds::[fd()], Timeout::<<>> | #{sec => int64_t(), usec => int64_t()}) -> {ok, [fd()], [fd()], [fd()]} | {error, posix()}`\

select(2) : poll a list of file descriptor for events

select/6 will block until an event occurs on a file descriptor, a
timeout is reached or interrupted by a signal.

The Timeout value may be:

an empty binary (`<<>>`) signifying no value (block forever)

a map with these fields:

-   sec : number of seconds to wait
-   usec : number of microseconds to wait

### setenv/4 {.function}

`setenv(Task::task(), Arg1::iodata(), Arg2::iodata(), Arg3::int32_t()) -> ok | {error, posix()}`\

setenv(3) : set an environment variable

### setgid/2 {.function}

`setgid(Task::task(), Arg1::gid_t()) -> ok | {error, posix()}`\

setgid(2) : set the GID of the process

### setgroups/2 {.function}

`setgroups(Task::task(), Arg1::[gid_t()]) -> ok | {error, posix()}`\

setgroups(2) : set the supplementary groups of the process

### sethostname/2 {.function}

`sethostname(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

sethostname(2) : set the system hostname

This function is probably only useful if running in a uts namespace:

      {ok, Child} = prx:clone(Task, [clone_newuts]),
      ok = prx:sethostname(Child, "test"),
      Hostname1 = prx:gethostname(Task),
      Hostname2 = prx:gethostname(Child),
      Hostname1 =/= Hostname2.

### setns/2 {.function}

`setns(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

(Linux only) setns(2) : attach to a namespace

A process namespace is represented as a path in the /proc filesystem.
The path is `/proc/<pid>/ns/<ns>`, where:

pid = the system PID ns = a file representing the namespace

The available namespaces is dependent on the kernel version. You can see
which are supported by running:

       ls -al /proc/$$/ns

For example, to attach to another process' network namespace:

      {ok, Child1} = prx:clone(Task, [clone_newnet]),
      {ok, Child2} = prx:fork(Task),
     
      % Move Child2 into the Child1 network namespace
      {ok,FD} = prx:open(Child2,
       ["/proc/", integer_to_list(Child1), "/ns/net"], [o_rdonly], 0),
      ok = prx:setns(Child2, FD, 0),
      ok = prx:close(Child2, FD).

### setns/3 {.function}

`setns(Task::task(), Arg1::iodata(), Arg2::constant()) -> ok | {error, posix()}`\

### setpgid/3 {.function}

`setpgid(Task::task(), Arg1::pid_t(), Arg2::pid_t()) -> ok | {error, posix()}`\

setpgid(2) : set process group

### setpriority/4 {.function}

`setpriority(Task::task(), Arg1::constant(), Arg2::int32_t(), Arg3::int32_t()) -> ok | {error, posix()}`\

setpriority(2) : set scheduling priority of process, process group or
user

### setproctitle/2 {.function}

`setproctitle(Task::task(), Name::iodata()) -> ok`\

setproctitle(3) : set the process title

Uses prctl(2) on Linux.

### setresgid/4 {.function}

`setresgid(Task::task(), Arg1::gid_t(), Arg2::gid_t(), Arg3::gid_t()) -> ok | {error, posix()}`\

setresgid(2) : set real, effective and saved group ID

Supported on Linux and BSD's.

### setresuid/4 {.function}

`setresuid(Task::task(), Arg1::uid_t(), Arg2::uid_t(), Arg3::uid_t()) -> ok | {error, posix()}`\

setresuid(2) : set real, effective and saved user ID

Supported on Linux and BSD's.

### setrlimit/3 {.function}

`setrlimit(Task::task(), Resource::constant(), Rlim::#{cur => uint64_t(), max => uint64_t()}) -> ok | {error, posix()}`\

setrlimit(2) : set a resource limit

### setsid/1 {.function}

`setsid(Task::task()) -> {ok, pid_t()} | {error, posix()}`\

setsid(2) : create a new session

### setuid/2 {.function}

`setuid(Task::task(), Arg1::uid_t()) -> ok | {error, posix()}`\

setuid(2) : change UID

### sh/2 {.function}

`sh(Task::task(), Cmd::iodata()) -> binary() | {error, posix()}`\

### sigaction/3 {.function}

`sigaction(Task::task(), Arg1::constant(), Arg2::atom()) -> {ok, atom()} | {error, posix()}`\

sigaction(2) : set process behaviour for signals

-   sig\_dfl : uses the default behaviour for the signal
-   sig\_ign : ignores the signal
-   sig\_catch : catches the signal and sends the controlling Erlang
    process an event, {signal, atom()}

Multiple caught signals of the same type may be reported as one event.

### start\_link/1 {.function}

`start_link(Owner::pid()) -> {ok, task()} | {error, posix()}`\

### stdin/2 {.function}

`stdin(Task::task(), Buf::iodata()) -> ok`\

Send data to the standard input of the process.

### stop/1 {.function}

`stop(Task::task()) -> ok`\

terminate the task

### task/4 {.function}

`task(Task::task(), Owner::pid(), Call::atom(), Argv::[constant()]) -> {ok, task()} | {error, posix()}`\

### umount/2 {.function}

`umount(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

umount(2) : unmount a filesystem

On BSD systems, calls unmount(2).

### unlink/2 {.function}

`unlink(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

unlink(2) : delete references to a file

### unsetenv/2 {.function}

`unsetenv(Task::task(), Arg1::iodata()) -> ok | {error, posix()}`\

unsetenv(3) : remove an environment variable

### unshare/2 {.function}

`unshare(Task::task(), Arg1::int32_t() | [constant()]) -> ok | {error, posix()}`\

(Linux only) unshare(2) : allows creating a new namespace in the current
process

unshare(2) lets you make a new namespace without calling clone(2):

      % The port is now running in a namespace without network access.
      ok = prx:unshare(Task, [clone_newnet]).

### write/3 {.function}

`write(Task::task(), Arg1::fd(), Arg2::iodata()) -> {ok, ssize_t()} | {error, posix()}`\

write(2): writes a buffer to a file descriptor and returns the number of
bytes written.

* * * * *

  ----------------------------------- ------------------------------------------------------
  [Overview](overview-summary.html)   [![erlang logo](erlang.png)](http://www.erlang.org/)
  ----------------------------------- ------------------------------------------------------

*Generated by EDoc, Jan 16 2016, 10:25:13.*
