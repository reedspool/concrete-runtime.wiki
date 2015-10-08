
## Ideas from awwaiid

"apply" primitive
* 2 inputs: function and value
* 1 output: return value
* "function" is a [] block
* value is put into first _ in block
* evaluate block

... now I'm thinking that this is tricky in a non-growing-program world. Maybe we need to be allowed to insert or copy a block?

For Loop:
```
[
  // Loop var and range
  _#index _#from _#to _#action

  // Initialize
  @from @index move
  
  // Are we done yet?
  @index#loop @to > @done @inc ? jump

  // Increment index
  @index#inc 1 + _ @index move

  // Do the action and save the result
  @action @index apply _ @done move

  @loop jump

  _#done
]#for

0 1 5 [ _ 1 + ] for

// Execution:
// 0 1 5 [ 1 1 + ] for _
// 0 1 5 [ 2 1 + ] for _
// 0 1 5 [ 3 1 + ] for _
// 0 1 5 [ 4 1 + ] for _
// 0 1 5 [ 5 1 + ] for _
// 0 1 5 [ 6 1 + ] for _
// 0 1 5 [ 6 1 + ] for 7
// END
```