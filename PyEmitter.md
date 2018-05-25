# PyEmitter
## Emitter.hh & Emitter.cc

* The Emitter class is in `namespace irpy`
* Member: an ostream and an indent level
* Only constructed by calling Emitter(stream = stream, indent_level = 0)
* Two methods: 
    1. line(string) indents for indent_level times and output the string
    2. line(void) output a return symbol

## PyEmitter.hh & PyEmitter.cc

* PyEmitter is a subclass of Emitter
* Constructed by calling PyEmitter(stream)
* Four methods:
    1. genBlock(string, function<void()>) output the block + ":"; indent; execute the function; unindent
    2. genDef(string, vector<string>, function<void()>) output "def " + function's name + "(" + args' names + ")" + ":"; indent; excute function; unindent
    3. genException(string) output an Exception message
    4. emitWarning(string) give warning that this file is automatically generate from another file.

## PyLLVMEmitter.hh && PyLLVMEmitter.cc

* PyLLVMEmitter is a subclass of PyEmitter
* Constructed by calling PyLLVMEmitter(stream, module) module is an instance of LLVM:Module
* Six methods:
    1. emitModule(void) 
    2. emitMetadata(void);
    3. emitBasicBlock(llvm::BasicBlock &bb);
    4. emitStructType(const llvm::StructType &type);
    5. emitFunction(llvm::Function &func);
    6. emitGlobalVariable(const llvm::GlobalVariable &type);