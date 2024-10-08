

# Цель
Цель — (в идеале) скомпилировать с помощью Slang и запустить симуляцию процессорного ядра SCR1 архитектуры RISC-V в симуляторе Arcilator, для чего починить все проблемы в софте (симулятор, тулчейн CIRCT), которые этому препятствуют.
Задача - ? 

# Backlog
## Ядро
### 26.09.24 - 02.09.24 
Собрать и запустить 
* Slang
* Arcilator 
* Circt
* LLVM (MLIR)
* Chisel (?)

### 02.10.24  - 08.10.24 
* Воспроизвести локально ошибки, при сборке ядра Саши с помощью CIRCT
* Настроить flow разработки

### 08.10.24 - 22.10.24
* Кластеризовать ошибки и сделать каталог по типам
* Узнать, почему в CIRCT используется Slang 3.0
## ИТМО
### 02.09.24  - 08.09.24 
* Настроить организацию на github с базовыми настройками dev окружения
* Оформить доску с задачами 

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
