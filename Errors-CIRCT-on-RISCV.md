# Errors
This document contains a list of all errors found while processing the Menace RTL files, grouped by [error kind](#by-kind) and by [file](#by-file).

## By kind

### error: unpacked arrays in 'inside' expressions not supported

See: [csr.sv](#csrsv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Conversion/ImportVerilog/Expressions.cpp#L557-L558).
Fails at the ImportVerilog stage.

**Relevant standard clauses:** 11.4.13 (set membership operator).

> If an expression in the list is an unpacked array, its elements are traversed by descending into the array until reaching a singular value.

Should be relatively straightforward to add support for in CIRCT.

### Assertion failed: (detail::isPresent(Val) && "dyn_cast on a non-existent value")

See: [mux.sv](#muxsv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/include/circt/Dialect/HW/PortImplementation.h#L177).
Fails at the MooreToCore stage.

**Minimal repro:**

```mlir
module {
  moore.module @test(in %in : !moore.uarray<1 x l32>) {}
}
```

Run as `circt-opt --convert-moore-to-core`.

This seems to be caused by a lack of support for unpacked arrays in module ports.
As an interim solution we could implement a pass that would unpack ports with an `uarray` type into multiple "scalar" ports.
It's, however, far from trivial.

### error: unsupported set membership case statement

See: [cu.sv](#cusv), [cpu.sv](#cpusv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Conversion/ImportVerilog/Statements.cpp#L211).
Fails at the ImportVerilog stage.

**Relevant standard clauses:** 12.5.4 (set membership case statement).

> The keyword `inside` can be used after the parenthesized expression to indicate a set membership (see 11.4.13).
> In a *case-inside* statement, the *case_expression* shall be compared with each *case_item_expression* (*open_range_list*) using the set membership inside operator.

A set membership case statement can be translated into an equivalent case statement with do-not-cares (12.5.1).
This might be the easiest way to add support for it.

Or we could just change the RTL, since the use of `inside` is clearly extraneous.

### error: only simple bit vectors supported in 'inside' expressions

See: [cu.sv](#cusv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Conversion/ImportVerilog/Expressions.cpp#L561-L562).
Fails at the ImportVerilog stage.

In this case the canonical type of `csr_t` is an enumerated type.
However, the AST node class for an enumerated type inherits from the `IntegralType` class.
I think we can reimplement some of the code to work in terms of this base class, which would be ideal.
Alternately, we could extract the base type, which is also stored in the AST node class and, in this case, is (or, rather, can be converted to) a simple bit vector.

### error: failed to legalize operation 'moore.variable'

See: [regfile.sv](#regfilesv), [ram.sv](#ramsv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Conversion/MooreToCore/MooreToCore.cpp#L474-L476).
Fails at the MooreToCore stage.

Both of these errors are caused by the lack of support for unpacked array type legalization.
The type converter does not have a registered converter for `UnpackedArray`, causing the conversion to fail.
For some reason the warning in the code (linked to above) is not printed anywhere, but running under GDB confirms this analysis.

For smaller array sizes, we can consider unpacking an unpacked array variable definition into multiple variables.
However, it is likely unfeasible for the `ram` module, which is instantiated with tens of thousands of elements.

As far as I understand, there is no support for unpacked arrays in the core dialects.
On the other hand, they do support packed arrays, which we could lower unpacked array types to.
The packed and unpacked variants have a number of semantic differences, but there is already a precedent for this (see the unpacked struct type lowering).
The main concern is that it could make simulation much slower.
I do think it's worth trying it out anyway.

### error: expression is not assignable

See: [testbench.sv](#testbenchsv).

[Immediate cause](https://github.com/YAGRIT/slang/blob/v3.0/source/ast/Expression.cpp#L452-L453).
Fails at the ImportVerilog stage (in Slang).

Slang 3.0 does not support using array literals in port connections.
This is fixed in newer versions (I only tested 7.0, however), so fixing this would require updating the library.
On the other hand, I believe CIRCT won't support this either, given the aforementioned problems with using unpacked arrays in module ports.
See the previous discussion for more details.

### error: value must be positive

See: [mmu.sv](#mmusv).

A false positive due to `DEVICE_COUNT` being zero in a standalone instantiation.

### error: unknown name; note: no rvalue generated for Parameter

See: [rom.sv](#romsv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Conversion/ImportVerilog/Expressions.cpp#L61-L68).
Fails at the ImportVerilog stage.

While evaluation of the parameter succeeds, `materializeConstant` only supports integer types.
A string parameter probably shouldn't be rematerialized for every use, however.
We should probably add such parameters to the `valueSymbols` map.

### error: 'comb.extract' op from bit too large for input

See: [word_mmap.sv](#word_mmapsv).

[Immediate cause](https://github.com/YAGRIT/circt/blob/ab7e44457b64dccb712523f636d718154ea5f66e/lib/Dialect/Comb/CombOps.cpp#L281-L282).
Fails at the MooreToCore stage.

This is a deficiency in the RTL: the address should be explicitly truncated.

### error: top-level module has unconnected 'ref' port

See: [dut_bus_slave.sv](#dut_bus_slavesv).

A false positive due to the way we conducted tests.

### error: cannot mix continuous and procedural assignments to variable

See: [testbench.sv](#testbenchsv).

[Immediate cause](https://github.com/YAGRIT/slang/blob/v3.0/source/ast/symbols/ValueSymbol.cpp#L180).
Fails at the ImportVerilog stage (in Slang).

It could be just my limited understanding of SystemVerilog semantics, but given that it works in Verilator and XSIM, it could be a Slang bug: the `dus_bus_rx` variable is passed by reference, so there isn't really any continuous assignment taking place here.
Slang 7.0 still cannot handle this, by the way.

This needs more investigation, however, to determine whether this is mandated by the SV spec or a bug after all.

### error: cannot mix strings and integers in a concatenation (use a cast if this is desired)

See: [testbench.sv](#testbenchsv).

[Immediate cause](https://github.com/YAGRIT/slang/blob/v3.0/source/ast/expressions/OperatorExpressions.cpp#L1394-L1396).
Fails at the ImportVerilog stage (in Slang).

This is an RTL bug that can be easily fixed by adding an explicit cast.

### error: design element does not have a time scale defined but others in the design do

See: [testbench.sv](#testbenchsv).

This, too, is an RTL bug.
The module needs its own timescale directive.

## By file

### enums.sv

`circt-verilog  core/enums.sv` - compiled

### alu.sv

`circt-verilog  core/enums.sv core/alu.sv` - compiled

### csr.sv

`circt-verilog  core/enums.sv core/csr.sv`

<details> <summary> error: unpacked arrays in 'inside' expressions not supported </summary>

```bash
core/csr.sv:215:17: error: unpacked arrays in 'inside' expressions not supported
            if (mcause_t'({wd[31], wd[3:0]}) inside {recognized_causes} && wd[30:4] == 0) begin
                ^
```

</details>

### adder.sv

`circt-verilog  core/adder.sv` - compiled

### mux.sv

`circt-verilog  core/mux.sv`

<details> <summary> Assertion failed: (detail::isPresent(Val) && "dyn_cast on a non-existent value"), function dyn_cast, file Casting.h, line 656. </summary>

```bash
Assertion failed: (detail::isPresent(Val) && "dyn_cast on a non-existent value"), function dyn_cast, file Casting.h, line 656.
PLEASE submit a bug report to https://github.com/llvm/circt and include the crash backtrace.
Stack dump:
0.	Program arguments: /Users/ladisgin/git_proj/circt/build/bin/circt-verilog core/mux.sv
 #0 0x0000000103d7ba6c llvm::sys::PrintStackTrace(llvm::raw_ostream&, int) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101c3ba6c)
 #1 0x0000000103d7c090 PrintStackTraceSignalHandler(void*) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101c3c090)
 #2 0x0000000103d79cbc llvm::sys::RunSignalHandlers() (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101c39cbc)
 #3 0x0000000103d7d358 SignalHandler(int) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101c3d358)
 #4 0x000000018bb0c184 (/usr/lib/system/libsystem_platform.dylib+0x180484184)
 #5 0x000000018bad6f70 (/usr/lib/system/libsystem_pthread.dylib+0x18044ef70)
 #6 0x000000018b9e3908 (/usr/lib/system/libsystem_c.dylib+0x18035b908)
 #7 0x000000018b9e2c1c (/usr/lib/system/libsystem_c.dylib+0x18035ac1c)
 #8 0x0000000102242be0 decltype(auto) llvm::dyn_cast<circt::hw::InOutType, mlir::Type>(mlir::Type&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100102be0)
 #9 0x00000001022b75fc circt::hw::ModulePortInfo::sanitizeInOut() (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1001775fc)
#10 0x00000001022b7230 circt::hw::ModulePortInfo::ModulePortInfo(llvm::ArrayRef<circt::hw::PortInfo>, llvm::ArrayRef<circt::hw::PortInfo>) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100177230)
#11 0x00000001022b6ba0 circt::hw::ModulePortInfo::ModulePortInfo(llvm::ArrayRef<circt::hw::PortInfo>, llvm::ArrayRef<circt::hw::PortInfo>) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100176ba0)
#12 0x00000001022b65b0 (anonymous namespace)::getModulePortInfo(mlir::TypeConverter const&, circt::moore::SVModuleOp) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1001765b0)
#13 0x00000001022b5b7c (anonymous namespace)::SVModuleOpConversion::matchAndRewrite(circt::moore::SVModuleOp, circt::moore::SVModuleOpAdaptor, mlir::ConversionPatternRewriter&) const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100175b7c)
#14 0x00000001022b5a30 mlir::OpConversionPattern<circt::moore::SVModuleOp>::matchAndRewrite(mlir::Operation*, llvm::ArrayRef<mlir::Value>, mlir::ConversionPatternRewriter&) const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100175a30)
#15 0x0000000103894480 mlir::ConversionPattern::matchAndRewrite(mlir::Operation*, mlir::PatternRewriter&) const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101754480)
#16 0x0000000103925068 mlir::PatternApplicator::matchAndRewrite(mlir::Operation*, mlir::PatternRewriter&, llvm::function_ref<bool (mlir::Pattern const&)>, llvm::function_ref<void (mlir::Pattern const&)>, llvm::function_ref<llvm::LogicalResult (mlir::Pattern const&)>)::$_0::operator()() const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017e5068)
#17 0x0000000103924eb8 void llvm::function_ref<void ()>::callback_fn<mlir::PatternApplicator::matchAndRewrite(mlir::Operation*, mlir::PatternRewriter&, llvm::function_ref<bool (mlir::Pattern const&)>, llvm::function_ref<void (mlir::Pattern const&)>, llvm::function_ref<llvm::LogicalResult (mlir::Pattern const&)>)::$_0>(long) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017e4eb8)
#18 0x0000000102384b90 llvm::function_ref<void ()>::operator()() const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100244b90)
#19 0x0000000103918a74 void mlir::MLIRContext::executeAction<mlir::ApplyPatternAction, mlir::Pattern const&>(llvm::function_ref<void ()>, llvm::ArrayRef<mlir::IRUnit>, mlir::Pattern const&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017d8a74)
#20 0x000000010391851c mlir::PatternApplicator::matchAndRewrite(mlir::Operation*, mlir::PatternRewriter&, llvm::function_ref<bool (mlir::Pattern const&)>, llvm::function_ref<void (mlir::Pattern const&)>, llvm::function_ref<llvm::LogicalResult (mlir::Pattern const&)>) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017d851c)
#21 0x00000001038a14c0 (anonymous namespace)::OperationLegalizer::legalizeWithPattern(mlir::Operation*, mlir::ConversionPatternRewriter&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017614c0)
#22 0x0000000103894be0 (anonymous namespace)::OperationLegalizer::legalize(mlir::Operation*, mlir::ConversionPatternRewriter&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101754be0)
#23 0x00000001038945a4 mlir::OperationConverter::convert(mlir::ConversionPatternRewriter&, mlir::Operation*) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1017545a4)
#24 0x0000000103894f04 mlir::OperationConverter::convertOperations(llvm::ArrayRef<mlir::Operation*>) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x101754f04)
#25 0x000000010389be08 mlir::applyFullConversion(llvm::ArrayRef<mlir::Operation*>, mlir::ConversionTarget const&, mlir::FrozenRewritePatternSet const&, mlir::ConversionConfig) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x10175be08)
#26 0x000000010389bec4 mlir::applyFullConversion(mlir::Operation*, mlir::ConversionTarget const&, mlir::FrozenRewritePatternSet const&, mlir::ConversionConfig) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x10175bec4)
#27 0x000000010222033c (anonymous namespace)::MooreToCorePass::runOnOperation() (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1000e033c)
#28 0x0000000103a10504 mlir::detail::OpToOpPassAdaptor::run(mlir::Pass*, mlir::Operation*, mlir::AnalysisManager, bool, unsigned int)::$_1::operator()() const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018d0504)
#29 0x0000000103a10488 void llvm::function_ref<void ()>::callback_fn<mlir::detail::OpToOpPassAdaptor::run(mlir::Pass*, mlir::Operation*, mlir::AnalysisManager, bool, unsigned int)::$_1>(long) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018d0488)
#30 0x0000000102384b90 llvm::function_ref<void ()>::operator()() const (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100244b90)
#31 0x0000000103a034c8 void mlir::MLIRContext::executeAction<mlir::PassExecutionAction, mlir::Pass&>(llvm::function_ref<void ()>, llvm::ArrayRef<mlir::IRUnit>, mlir::Pass&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018c34c8)
#32 0x0000000103a031b0 mlir::detail::OpToOpPassAdaptor::run(mlir::Pass*, mlir::Operation*, mlir::AnalysisManager, bool, unsigned int) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018c31b0)
#33 0x0000000103a038e8 mlir::detail::OpToOpPassAdaptor::runPipeline(mlir::OpPassManager&, mlir::Operation*, mlir::AnalysisManager, bool, unsigned int, mlir::PassInstrumentor*, mlir::PassInstrumentation::PipelineParentInfo const*) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018c38e8)
#34 0x0000000103a05d74 mlir::PassManager::runPasses(mlir::Operation*, mlir::AnalysisManager) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018c5d74)
#35 0x0000000103a05b58 mlir::PassManager::run(mlir::Operation*) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x1018c5b58)
#36 0x000000010215c9d8 executeWithSources(mlir::MLIRContext*, llvm::SourceMgr&) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x10001c9d8)
#37 0x0000000102144388 execute(mlir::MLIRContext*) (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x100004388)
#38 0x000000010214400c main (/Users/ladisgin/git_proj/circt/build/bin/circt-verilog+0x10000400c)
#39 0x000000018b754274
zsh: abort      ~/git_proj/circt/build/bin/circt-verilog core/mux.sv
```

</details>

### cu.sv

`circt-verilog core/enums.sv core/mux.sv core/cu.sv`

<details> <summary> error: unsupported set membership case statement </summary>

```bash
core/cu.sv:360:25: error: unsupported set membership case statement
                        unique case (funct3) inside
                        ^
```

</details>

after deleate `unique` and `inside`

<details> <summary> error: only simple bit vectors supported in 'inside' expressions </summary>

```bash
core/cu.sv:547:14: error: only simple bit vectors supported in 'inside' expressions
        ro = csr_id inside {CSR_MVENDORID, CSR_MARCHID, CSR_MIMPID, CSR_MHARTID};
             ^
```

</details>

### cpu.sv

`circt-verilog core/enums.sv core/mux.sv core/cu.sv core/register.sv core/counter.sv core/le_to_be.sv core/regfile.sv core/alu.sv core/csr.sv core/adder.sv core/datapath.sv core/cpu.sv`

<details> <summary> error: unsupported set membership case statement </summary>

```bash
core/cu.sv:360:25: error: unsupported set membership case statement
                        unique case (funct3) inside
                        ^
```
</details>

### register.sv

`circt-verilog register.sv` - compiled

### counter.sv

`circt-verilog register.sv counter.sv` - compiled

### le_to_be.sv

`circt-verilog le_to_be.sv` - compiled

### regfile.sv

`circt-verilog register.sv counter.sv regfile.sv`

<details> <summary>  error: failed to legalize operation 'moore.variable' </summary>

```bash
regfile.sv:16:18: error: failed to legalize operation 'moore.variable'
    logic [31:0] registers[1:31];
                 ^
regfile.sv:16:18: note: see current operation: %32 = "moore.variable"() <{name = "registers"}> : () -> !moore.ref<uarray<31 x l32>>
```
</details>

### led_mmap.sv

`circt-verilog register.sv led_mmap.sv` - compiled

### datapath.sv

`circt-verilog register.sv counter.sv le_to_be.sv regfile.sv led_mmap.sv enums.sv datapath.sv cu.sv adder.sv alu.sv mux.sv csr.sv`

There are no errors in datapath.sv, but it didn't compile due to an error in cu.sv.

### mmu.sv

`circt-verilog mmu.sv`

<details> <summary>  error: value must be positive </summary>

```bash
mmu.sv:17:34: error: value must be positive
    output logic [31:2] dev_addr[DEVICE_COUNT],
                                 ^
mmu.sv:19:32: error: value must be positive
    output logic        dev_re[DEVICE_COUNT],
                               ^
mmu.sv:20:32: error: value must be positive
    input  logic [31:0] dev_rd[DEVICE_COUNT],
                               ^
mmu.sv:22:32: error: value must be positive
    output logic        dev_we[DEVICE_COUNT],
                               ^
mmu.sv:23:32: error: value must be positive
    output logic [31:0] dev_wd[DEVICE_COUNT],
                               ^
mmu.sv:25:39: error: value must be positive
    input logic        dev_rw        [DEVICE_COUNT],
                                      ^
mmu.sv:26:39: error: value must be positive
    input logic [31:0] dev_addr_start[DEVICE_COUNT],
                                      ^
mmu.sv:27:39: error: value must be positive
    input logic [31:0] dev_addr_end  [DEVICE_COUNT]
                                      ^
mmu.sv:134:31: error: value must be positive
    logic [31:0] addr_base_in[DEVICE_COUNT];
                              ^
mmu.sv:135:29: error: value must be positive
    logic access_fault_r_in[DEVICE_COUNT];
                            ^
mmu.sv:136:29: error: value must be positive
    logic access_fault_w_in[DEVICE_COUNT];
                            ^
mmu.sv:137:28: error: value must be positive
    logic [31:0] word_r_in[DEVICE_COUNT];
                           ^
mmu.sv:156:30: error: value must be positive
                chosen_dev = ChosenDevWidth'(i);
```
</details>

### ram.sv

`circt-verilog ram.sv`

<details> <summary>  error: failed to legalize operation 'moore.variable' </summary>

```bash
ram.sv:15:18: error: failed to legalize operation 'moore.variable'
    logic [31:0] ram[WORDS];
```
</details>

### rom.sv

`circt-verilog rom.sv`

<details> <summary>  error: unknown name `INITIAL_FILE` </summary>

```bash
rom.sv:27:13: error: unknown name `INITIAL_FILE`
        if (INITIAL_FILE != "") begin
            ^
rom.sv:5:22: note: no rvalue generated for Parameter
    parameter string INITIAL_FILE = ""
```
</details>


### word_mmap.sv

`circt-verilog word_mmap.sv`

<details> <summary>  error: 'comb.extract' op from bit too large for input </summary>

```bash
./word_mmap.sv:22:26: error: 'comb.extract' op from bit too large for input
    assign rd = rd_words[addr[31:2]];
                         ^
./word_mmap.sv:22:26: note: see current operation: %18 = "comb.extract"(%17) <{lowBit = 2 : i32}> : (i30) -> i30
```
</details>

### dut_bus_slave.sv

`circt-verilog dut_bus_slave.sv`

<details> <summary>  error: top-level module 'dut_bus_slave' has unconnected 'ref' port 'bus_rx' (Как я понимаю, в данном случае это ок)</summary>

```bash
./dut_bus_slave.sv:3:25: error: top-level module 'dut_bus_slave' has unconnected 'ref' port 'bus_rx'
    ref    logic [ 7:0] bus_rx[$],
```
</details>

### testbench.sv

`circt-verilog testbench.sv rom.sv ram.sv led_mmap.sv word_mmap.sv mmu.sv dut_bus_slave.sv cpu.sv enums.sv cu.sv datapath.sv mux.sv le_to_be.sv regfile.sv register.sv adder.sv alu.sv csr.sv counter.sv`

<details> <summary> error: expression is not assignable </summary>

```bash
./testbench.sv:101:19: error: expression is not assignable
        .dev_addr('{rom_addr, ram_addr, led_addr, mtime_addr, mtimecmp_addr, dut_bus_addr}),
                  ^
./testbench.sv:102:17: error: expression is not assignable
        .dev_re('{rom_re, ram_re, led_re, mtime_re, mtimecmp_re, dut_bus_re}),
                ^
./testbench.sv:104:17: error: expression is not assignable
        .dev_we('{rom_we, ram_we, led_we, mtime_we, mtimecmp_we, dut_bus_we}),
                ^
./testbench.sv:105:17: error: expression is not assignable
        .dev_wd('{rom_wd, ram_wd, led_wd, mtime_wd, mtimecmp_wd, dut_bus_wd}),
                ^
```
</details>

<details> <summary> error: cannot mix continuous and procedural assignments to variable 'dut_bus_rx' </summary>

```bash
./testbench.sv:141:35: error: cannot mix continuous and procedural assignments to variable 'dut_bus_rx'
            logic [7:0] rx_byte = dut_bus_rx.pop_front();
                                  ^
./testbench.sv:80:17: remark: also assigned here
        .bus_rx(dut_bus_rx),
                ^
```
</details>

<details> <summary> error: cannot mix strings and integers in a concatenation (use a cast if this is desired) </summary>

```bash
./testbench.sv:142:25: error: cannot mix strings and integers in a concatenation (use a cast if this is desired)
            str = {str, rx_byte};
                        ^
```
</details>

<details> <summary> error: design element does not have a time scale defined but others in the design do </summary>

```bash
./dut_bus_slave.sv:1:8: error: design element does not have a time scale defined but others in the design do
module dut_bus_slave (
```
</details>
