
## Ideas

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

  // Do the action...?
  @action

  @loop jump

  @index#done
]#for

0 1 5 [ "hello" . ] for```