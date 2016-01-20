### Differences from Official J
The current differences from the latest J804 binary release are any undocumented differences from the official source release plus:

 + `9!:64 y` **Query Architecture.** Returns numerical `64` or `32`
 + Fixed wrong result from `_2 1  E.  1 2 _1 _2 1` and http://code.jsoftware.com/wiki/System/Interpreter/Bugs/Crashes#numeric_dyad_E._corrupts_memory
 + Fixed crash from 

           verb=: 0:`NOUN@.(0=#)
           NOUN =: 'string',LF
           verb ''
