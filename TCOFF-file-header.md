This is a description of the TCOFF file header.

| Byte | Width (Bits) | Size (Bytes) |      Name     |        Value       |                                     Description                                    |
|:----:|:------------:|:------------:|:-------------:|:------------------:|:----------------------------------------------------------------------------------:|
|  0x0 |      16      |       2      |  tcoff_magic  |       0x5725       |               The TCOFF magic number. It is the same for every file.               |
|  0x2 |      16      |       2      |  tcoff_nscns  |      Dependent     |                                 Number of sections.                                |
|  0x4 |      64      |       8      |  tcoff_timdat | File creation date |                                Date and time stamp.                                |
|  0xc |      32      |       4      |  tcoff_symptr |       Address      |                            File pointer to symbol table.                           |
| 0x10 |      32      |       4      |  tcoff_nsyms  |      Dependent     |                           Number of symbol table entries.                          |
| 0x14 |      16      |       2      |  tcoff_opthdr |        Size        |                              Size of optional header.                              |
| 0x16 |      16      |       2      |  tcoff_flags  |      Dependent     |                                     File flags.                                    |
| 0x18 |      16      |       2      | tcoff_version |      Dependent     | TCOFF version number. Dependent on the implementation by the compiler, and/or ABI. |
| 0x1a |      16      |       2      |   tcoff_cpu   |      Dependent     |                   Processor type. See below for possible values.                   |
| 0x1c |      16      |       2      |   tcoff_abi   |      Dependent     |              Operating system/ABI type. See below for possible values.             |