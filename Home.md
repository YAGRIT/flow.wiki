

# Цель
Цель — (в идеале) скомпилировать с помощью Slang и запустить симуляцию процессорного ядра SCR1 архитектуры RISC-V в симуляторе Arcilator, для чего починить все проблемы в софте (симулятор, тулчейн CIRCT), которые этому препятствуют.
Задача - ? 

# Backlog
## Ядро
### 26.09.24 - 02.09.24 
- [x] Собрать и запустить 
* Slang
* Arcilator 
* Circt
* LLVM (MLIR)
* Chisel (?)

### 02.10.24  - 08.10.24 
- [x] Воспроизвести локально ошибки, при сборке ядра Саши с помощью CIRCT
- [x] Настроить flow разработки

### 08.10.24 - 22.10.24
- [x] Кластеризовать ошибки и сделать каталог по типам
- [ ] :arrow_right: Узнать, почему в CIRCT используется Slang 3.0
## ИТМО
### 02.10.24  - 10.10.24 
- [x] Настроить организацию на github с базовыми настройками dev окружения
- [x] Оформить доску с задачами 

### 10.10.24 - 17.10.24
- [ ] :arrow_right: Реализовать Makefile для автоматического запуска всех шагов обработки (sv → mlir → opt mlir → llvm ir → asm → so → executable) для всего проекта 
- [x] Составить на GitHub Wiki каталог ошибок, возникающих при обработке следующих файлов RTL и связанных с недостаточной поддержкой языка тулчейном CIRCT:
  * register.sv, counter.sv, le_to_be.sv, regfile.sv, led_mmap.sv, datapath.sv
  * enums.sv, alu.sv, csr.sv, adder.sv, mux.sv, cu.sv, cpu.sv
  * mmu.sv, ram.sv, rom.sv, word_mmap.sv, dut_bus_slave.sv, testbench.sv
- [x] Обобщить результаты предыдущей задачи в отчёте на GitHub Wiki, определив сложность и способ устранения каждой группы ошибок 

### 17.10.24  - 24.10.24 
- [X] Реализовать Makefile для автоматического запуска всех шагов обработки (sv → mlir → opt mlir → llvm ir → asm → so → executable) для всего проекта 
- [X] Распределить типы задач между участниками
- [ ] Начать раскапывать темы по распределенным задачам

### 24.10.24  - 31.10.24 
# Материалы 

* CIRCT - https://circt.llvm.org/  https://github.com/llvm/circt
* Arcilator - https://llvm.org/devmtg/2023-10/slides/techtalks/Erhart-Arcilator-FastAndCycleAccurateHardwareSimulationInCIRCT.pdf
* Arcilator source:[ https://github.com/llvm/circt/tree/main/tools/arcilator](https://github.com/llvm/circt/tree/main/tools/arcilator)
* SCR-1 - https://github.com/syntacore/scr1
* Slang - https://github.com/MikePopoloski/slang
* Chisel - https://www.chisel-lang.org/
* Лекции по RTL https://www.youtube.com/@chipdesignschool/videos
* CIRCT docs:[ https://circt.llvm.org/docs/Charter/](https://circt.llvm.org/docs/Charter/)
* https://docs.google.com/document/d/1fOSRdyZR2w75D87yU2Ma9h2-_lEPL4NxvhJGJd-s5pk/edit – минутки по CIRCT
* Arcilator E2E tests:[ https://github.com/circt/arc-tests](https://github.com/circt/arc-tests) (include rocket and boom cores)
* Verilog importer:[ https://github.com/llvm/circt/blob/main/tools/circt-verilog/circt-verilog.cpp](https://github.com/llvm/circt/blob/main/tools/circt-verilog/circt-verilog.cpp)
