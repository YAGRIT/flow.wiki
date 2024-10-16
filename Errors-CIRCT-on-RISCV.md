# Errors

### error: unpacked arrays in 'inside' expressions not supported 

[csr.sv](#csrsv)

### Assertion failed: (detail::isPresent(Val) && "dyn_cast on a non-existent value")

[mux.sv](#muxsv)

### error: unsupported set membership case statement

[cu.sv](#cusv), [cpu.sv](#cpusv)

### error: only simple bit vectors supported in 'inside' expressions

[cu.sv](#cusv)

### error: failed to legalize operation 'moore.variable'

[regfile.sv](#regfilesv), [ram.sv](#ramsv)

### error: expression is not assignable

[testbench.sv](#testbenchsv)

# Files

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
_________________________________________

### register.sv 


`circt-verilog register.sv` - compiled


### counter.sv


`circt-verilog register.sv counter.sv` - compiled


### le_to_be.sv

`circt-verilog le_to_be.sv` - compiled

</details>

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