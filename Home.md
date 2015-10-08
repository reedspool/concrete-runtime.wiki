
## Ideas from awwaiid

"apply" primitive
* 2 inputs: value and function
* 1 output: return value
* "function" is a [] block
* value is put into first _ in block
* evaluate block

... now I'm thinking that this is tricky in a non-growing-program world. Maybe we need to be allowed to insert or copy a block?

For Loop:
```
[
  // Loop var and range
  _#index [ _#from [ _#to [ _#action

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
]]]#for

// what we really want is some useful 1-argument curry...

0 1 5 [ _ 1 + ] @for apply apply apply apply _

@for 0 apply 1 apply 5 apply [_ 1 +] apply

[_ 1 +] [5 [1 [0 @for apply] apply] apply] apply _

// I guess we could pass a list?
[0 1 5 [_ 1 +]] @for apply


```