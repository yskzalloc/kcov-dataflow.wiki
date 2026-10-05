# LPC 26 slide notes

# 1

Hello, everyone. My name is Yunseong Kim, and I work at Ericsson Software. Today, I'd like to introduce a compiler supported feature that lets us observe values crossing function boundaries in a selected task.​

The current RFC v3 series on the kernel mailing list works end-to-end, from the compiler all the way to the Linux kernel. However, the interface, including the callback ABI, is still an RFC.​

I'd first like to share the proof-of-concept work I've done: inspecting the contracts of observed functions, finding security vulnerabilities in kernel space.​

Then I'd like to discuss the direction for the compiler/runtime boundary, kernel integration, and the userspace record ABI.​

# 2

Existing KCOV trace-pc tells us which instrumented locations were executed. KCOV also provides trace-cmp, which records comparison operands and can be used as additional feedback.​

What I'm proposing is different: it observes values crossing function boundaries. In particular, values that are passed into or returned from functions without reaching an explicit comparison can be difficult to observe using trace-cmp alone.

One thing I'd like you to keep in mind is that two inputs can follow the same control flow while still producing different subsystem states.​
 
# 3

This diagram shows that even when we have the same coverage data, the kernel can produce semantically different results depending on the values crossing the smb2_write function boundary.​

# 4

The observation points I'm proposing are straightforward. At function frame start, we report observable argument values. And at instrumentable return points, we report the return value.​

# 5

Before getting into the main topic, I'd like to clarify what I'm not trying to discuss in this session.​
I'm not proposing that we solve provenance tracking or reconstruct data-flow graphs today. I'm also not focusing on LLM-based analysis and trace-args/ret support for userspace tooling.​

Those are potential consumers and follow-up work. Instead, toward the end of this talk, I'd like us to focus on three questions: ​
What should LLVM report? What should the kernel collect? And what should the callback ABI guarantee?​
So today, I'd primarily like to discuss the callback representation, the dependency on debug information, and Linux integration.​

# 6

To demonstrate why this prototype becomes useful when combined with a coverage consumer, I prepared a real-world example. I built an LLVM LibFuzzer-based fuzzing engine for ksmbd using function-boundary observations.​

The important point is that this approach helped find real issues in the stateful ksmbd and SMB Direct paths.

# 7

Clang or rustc inserts trace-args and trace-ret callbacks through the LLVM SanitizerCoverage pass. There are currently two consumers using the same callback ABI. In the kernel, KCOV-dataflow records typed records into a per-task mmap buffer.​

In userspace, compiler-rt provides weak default callbacks, and libFuzzer can use these observations as value-profile features. This session focuses mainly on Linux, but the LLVM primitive I've added is not Linux-specific. The support exists at the compiler level.​

# 8

Let me explain how this differs from ftrace-style dynamic text patching. The key differences are selection and representation. KCOV-dataflow records observations only for tasks where the session has been enabled. A global text probe, on the other hand, executes system-wide and then applies filtering.​

Because we use the representation provided by the compiler, we can apply the same observation model to both C and idiomatic Rust. We don't have to assume a fixed number of register arguments or restrict ourselves to repr(C)-style interfaces. And when work moves to a kworker, remote coverage allows the observations to be attributed back to the original session.​

# 9

Looking at the disassembly of ksmbd_open_durable_fd, the important point is that this mechanism is based on compiler-inserted instrumentation, rather than dynamic text patching.​

# 10

The image here shows the selftest for ru results validated through GitHub CI. You can see the structure argument and structure return value from first test, and remote collecting result from second test.​

# 11

Now let me explain how we identify an observation. A function can have multiple parameters, so we need arg_idx to tell us which one we're observing. For a return value, however, the source function has a single logical return value, and the callback symbol itself already identifies the event as a return.​

So trace-ret does not have an arg_idx.​

# 12

Let's first look at the trace-args callback ABI. arg_idx tell us where the observation came from. size and val carry the observation itself. And field_descs together with num_fields describe how an existing object should be interpreted.​

On the next slide, I'll distinguish between a direct value and an object address. So, in short,​

- Which argument is this? → arg_idx​
- Is there an observable value, and how large is it? → size​
- Is this a direct value or an object address? → val + num_fields​
- If it's an object, which fields should we read? → field_descs + num_fields​

# 13

1. First path is no argument function for trace-args​
2. Second path is for scalar argument function​
3. Third is for structure.​

# 14

save the object layout and  for the struct S. intstument for each function argument. You can check the first trace-args instrument send the ABI regarding object. This is void function so, trace-ret is have first path that I've mentioned.​

# 15

For aggregate return types, there are two cases we need to consider. One common case uses a caller-provided sret buffer. In that case, trace-ret reports the buffer address, the object size, and the field layout.​

# 16

You see the trace-ret ABI format in the below for the struct Big​

# 17

When usable debug records are available, LLVM can map IR values back to source-level parameters and obtain aggregate field layouts. But trace-args/ret still works even without debug information. without field information in the object.

# 18

This diagram is the brief diagram from LLVM SanitizerCoverage side to callback ABI.​

# 19

Now I'd like to move on to the parts where I'm specifically looking for direction from this conference and from the maintainers.​

1. First, Linux integration. The current prototype uses a dedicated debugfs device, ioctl namespace, buffer, and task state, which allows it to run alongside existing KCOV. This separation made the prototype easier to implement and avoided changing the existing KCOV record format.​ But for upstream, we need to decide whether this should remain a separate facility, become a new KCOV mode, or perhaps fit into a more general per-task value-observation infrastructure.​

2. Second, the callback representation. Is it reasonable for num_fields to serve both as a count and as a tag?​

3. Third, the userspace UAPI. The compiler callback passes size.​

So we can observe the values, but the current ABI does not tell us the piece number, source offset, total number of pieces, or source-field identity.​

That's a concrete ABI issue that I think we need to discuss. I prepared this session because I'd like to agree on these fundamental principles before polishing the implementation further.​

# 20

I'd especially like to hear perspectives from the LLVM, KCOV, tracing, Rust-for-Linux, and syzkaller communities. And I hope we can continue this discussion after the session as well. ​