# Usage

Forgot and remember myself... some notes here.

## Quick build

`configure && make` does well, but I want only `as` and `objdump`...

```
$ ./configure --target=mips-elf
$ make maybe-all-gas
$ make TARGET-binutils=objdump maybe-all-binutils
```

`gas/new-as` and `binutils/objdump` are built.

Target `mips64-elf` will be ok too. (but no difference expected)

## Disassembling 

Some binary:

```
./binutils/objdump -b binary -EB -m mips -M rsp -D somemicrocode.bin
```

Assembled by yourself:

```
./binutils/objdump -M rsp -d somemicrocode.o
```

note: load/store disassemble has a bug that does not prefix register name with `$`?

```
$ echo -en '\xc8\x81\x20\x00' > lqv.bin
$ ./binutils/objdump -b binary -EB -m mips -M rsp -D lqv.bin

lqv.bin:     file format binary


Disassembly of section .data:

00000000 <.data>:
   0:   c8812000        lqv     $v1[0],0(a0)       ##<- a0 does not prefixed with '$'
```

## Assembling

```
./gas/as-new -mips1 -mrsp -g -o somemicrocode.o somemicrocode.S
```

note: Register must be prefixed by `$`!

```
$ echo 'lqv $v1[0],0(a0)' > somemicrocode.s && ./gas/as-new -mips1 -mrsp -g -o somemicrocode.o somemicrocode.s
somemicrocode.s: Assembler messages:
somemicrocode.s:1: Error: invalid operands `lqv $v1[0],0(a0)'
$ echo 'lqv $v1[0],0($a0)' > somemicrocode.s && ./gas/as-new -mips1 -mrsp -g -o somemicrocode.o somemicrocode.s
$
```

## Restrictions

Currently only supports O32 ABI, so if your project is not O32 you cannot link the RSP-code object directly.

Use objcopy etc. to pull RSP .text/.data binary and "incbin" it manually.